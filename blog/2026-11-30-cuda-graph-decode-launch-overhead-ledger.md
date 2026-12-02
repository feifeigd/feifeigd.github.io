---
title: "CUDA Graph 的账本：decode 每一步 1000 个 kernel，你省下的 4ms 是从哪借来的"
date: 2026-11-30T10:45:00+08:00
draft: false
tags: ["ai", "llm", "inference", "performance", "gpu", "kv-cache", "vllm", "llama-cpp", "engineering"]
categories: ["Tech"]
description: "decode 一步要发几百到上千个 kernel，每个 launch 花掉 CPU 三四微秒，于是「CUDA Graph 把 decode 提速 2 倍」成了标准话术。但 launch 开销只有在 CPU 追不上 GPU 时才暴露：batch 1 时 CPU 每发一个 kernel 花 4µs、GPU 每跑一个只花 5µs，余量薄得像纸；batch 32 时 GPU 一步 12ms，4ms 的 launch 完全藏得住，graph 收益趋零。而为了拿回这点余量，你付出的是分桶 padding 的带宽放大（2 的幂分桶平均放大 1.386 倍，最坏 2 倍）、每张图一份私有显存池、按桶数线性增长的冷启动，以及和投机解码、prefix cache、多 LoRA 热切换的连环冲突。"
---

先看一个具体场景。82 tok/s，意味着 decode 一步 12.2 毫秒（1/82）。这 12.2 毫秒里，GPU 真正在算的时间可能只有 7 到 8 毫秒，剩下的被一件事吃掉：CPU 逐条告诉 GPU「下一个 kernel 是什么」。

一个几十层的模型，decode 一步要发的 kernel 数量很容易到一千量级——每一层里 norm、qkv 投影、RoPE、KV 写入、attention、o_proj、gate/up、激活、down_proj、两次残差，加上融合与量化 kernel。按每次 launch 约 4 微秒算，1000 次就是 4 毫秒，占掉 12.2 毫秒预算的三分之一。这就是 CUDA Graph 的全部卖点：把这 1000 次 launch 录成一张图，重放时只发一次。

但「省下 4 毫秒」这句话缺了三个前提，缺了它们，账会算反。这篇把这三个前提拆开。

## 一、launch 开销不是「浪费时间」，是「余量消失」

这是最容易搞错的一点。launch 开销从来不是串行叠加在 GPU 执行时间上的，CPU 是异步排队：只要 CPU 能赶在 GPU 消费完之前把下一条命令塞进队列，那 4 毫秒就完全不体现在延迟里。

于是判断标准不是「launch 占比多少」，而是**CPU 侧发一条命令的时间和 GPU 侧执行一条命令的时间谁更短**。

| 场景 | GPU 每步 | 单 kernel GPU 时间 | CPU 每 launch | 结论 |
|---|---|---|---|---|
| batch 1，7B fp16 | 约 5 ms | 约 5 µs | 约 4 µs | 临界，任何抖动都踩空 |
| batch 8，7B | 约 7 ms | 约 7 µs | 约 4 µs | 勉强够，尾部长 |
| batch 32，7B | 约 12 ms | 约 12 µs | 约 4 µs | 完全藏得住 |
| batch 1，int4 7B | 约 1.5 ms | 约 1.5 µs | 约 4 µs | CPU 直接成为瓶颈 |

表里的 GPU 时间是按显存带宽反推的（14 GB 权重 ÷ 实际有效带宽 2.7 TB/s 约等于 5.2 ms，int4 的 3.5 GB 约等于 1.3 ms），不是实测；launch 4 µs 是 CUDA runtime 公开的量级，2 到 8 µs 之间浮动。但这张表的结构是真的：

- **batch 越大，graph 越没用**。GPU 每步的时间随 batch 线性增长，launch 开销是常数，占比自然趋零。跑到 batch 32 时你为了 4 毫秒的 launch 去背一堆显存和冷启动，纯属负收益。
- **量化越狠，graph 越有用**。int4 把权重读时间砍到四分之一，但 kernel 数量一个没少——每个 kernel 的 GPU 时间掉到 1.5 µs，CPU 的 4 µs 就变成了 2.7 倍的缺口。这就是为什么所有 4-bit 推理引擎都在死磕 CUDA Graph。
- **一旦 GPU 比 CPU 快，缺口就是非线性的**。不是「慢 30%」，是队列见底、GPU 空转、每个 kernel 之间插一段空洞。这也是为什么 profiler 上看 kernel 之间全是缝，而你以为自己在算力上还有余量。

所以正确的问法不是「CUDA Graph 能提速多少」，而是「我的 CPU 前端还剩多少余量」。余量厚，graph 是零收益；余量薄，graph 是把命续上。

## 二、capture 到底记了什么，为什么形状一变就废

一张 CUDA graph 里，每个节点记的是：kernel 句柄、**参数的值**、**指针的值**、依赖边。重放就是把这张图按拓扑顺序再发一遍，期间 CPU 不参与决策。

由此推出三条硬约束，它们决定了后面所有的工程取舍：

1. **形状固定**。kernel 的 grid/block 维度在 capture 时就编进了节点，batch 从 1 变成 2，图不能用。
2. **地址固定**。输入输出 tensor 的 device 指针写死在节点参数里，重放前必须把新数据 copy 到同一块静态 buffer。
3. **capture 期间不能有 CPU-GPU 同步**。任何 `.item()`、任何依赖 GPU 结果的 Python 分支，都会在 capture 时报错或录进错误的值。

第二条最容易踩：很多人 capture 完直接把新 tensor 传给 replay，跑出来的数字一直是第一次的输入，而且**不报错**。

第三条的变通是 CUDA 提供的两条更新路径，理解它们就理解了 llama.cpp 和 vLLM 为什么长成那样：

- `cudaGraphExecUpdate`：结构不变、参数变，开销远小于重新 capture，适合低频变化。
- `cudaGraphExecKernelNodeSetParams`：只改某个节点的指针或标量参数，微秒级，适合每步都变的量。

NVIDIA 官方在讲 llama.cpp 接入 CUDA Graph 的那篇博客里说的就是这套组合：结构变化走 `cudaGraphExecUpdate`，KV cache 这种高频变化走手工更新节点参数。

问题在于，**decode 每生成一个 token，序列长度就加一**。attention kernel 看到的形状每步都在变。三种解法，代价各不相同：

**解法 A：把长度藏进 mask。** KV 视图按固定倍数 pad 上去，真实长度用 mask 表达，kernel 形状只在跨过 padding 边界时才变。llama.cpp 上游把倍数硬编码在 256 上，长会话每 256 个 token 就跨一次边界、付一次 recapture。有一位做 fork 的工程师把它改成可配置的下限 4096（`LLAMA_KV_PAD_MIN`），代价是短上下文时 masked 位置变多。

**解法 B：把长度变成参数。** padding 到桶，长度作为 kernel 标量参数每步 `SetParams` 更新。vLLM 走的是这条，配合分桶。

**解法 C：切开。** 把注意力这些「形状天然动态」的 op 排除在图外，只把其余部分（GEMM、norm、激活）录进图。这就是 vLLM V1 的 piecewise 模式：在 attention 处切分，得到若干段可 capture 的子图，attention 本身 eager 执行。

vLLM 现在把这套做成了一个开关 `cudagraph_mode`，取值 `NONE` / `PIECEWISE` / `FULL` / `FULL_DECODE_ONLY` / `FULL_AND_PIECEWISE`，v1 默认 `FULL_AND_PIECEWISE`：uniform decode（纯 decode，或投机解码固定 k）走整图，prefill 与混合批走分段图，运行时按 batch 组成动态派发。文档里两句原话值得记住：

- `FULL_AND_PIECEWISE` 是「大多数模型上性能最好」的模式，但「也最费内存、capture 时间最长」。
- `FULL` 模式需要 attention 后端支持整图 capture。FlashAttention-2 只支持 uniform batch，所以设 `FULL` 会被自动降级成 `FULL_AND_PIECEWISE`；FA3 才真正能把 attention 一起录进去。

也就是说，「开 CUDA Graph」不是一个是/否开关，而是一个**在内存、冷启动、注意力后端能力之间选组合**的开关。选错的症状很有意思：性能没变，但你也不知道为什么没变。

## 三、代价一：分桶的 padding 浪费，乘在带宽上

为了复用图，batch 必须 pad 到预先 capture 过的桶。业界惯例是 2 的幂：1、2、4、8、……、256。

假设请求到达的 batch 大小在区间内均匀分布，每次 pad 到下一个 2 的幂，放大量是 `2^(k+1) / B`，在区间上积分求期望：

```
E[放大] = ∫(1→2) (2/x) dx = 2·ln2 ≈ 1.386
```

**平均 38.6% 的冗余，最坏接近 2 倍**（batch 恰好是 2^k + 1 时）。

这笔浪费乘在哪儿，取决于 decode 处在哪个区间，这一点很反直觉：

- **小 batch 时几乎免费**。decode 每步必须把全部权重读一遍，这是固定成本，padding 不增加权重读；多出来的 attention 行只多读一点点 KV，激活矩阵本来就小。所以 batch 3 pad 到 4，实测往往没差别。
- **大 batch 时直接乘在 KV 带宽上**。decode 的算术强度约等于 2·B（每读一个权重做 B 次乘加），当 B 大到 KV cache 读取代了权重读取成为主项，padding 出来的空行是实打实的 HBM 流量。batch 33 pad 到 64，你付的是 64 份 KV 读的钱。

所以桶的密度要跟着你的实际 batch 分布走。vLLM 暴露了 `cudagraph_capture_sizes`、`max_cudagraph_capture_size` 这类旋钮，本质就是让你在「浪费」和「图数量」之间画曲线：换成 1、2、3、4、6、8、12、16 这种密桶，平均放大能从 1.386 压到 1.1 出头，代价是图的数量翻三倍——capture 时间、显存池、启动时间同比涨。

## 四、代价二：每张图一份私有显存，冷启动按桶数线性增长

capture 期间所有 `cudaMalloc` 都被录进这张图自己的内存池，重放时复用。这意味着：

- 显存占用不是「一份」，是「每个桶一份」再乘以 `FULL` 与 `PIECEWISE` 两套。这就是文档里那句「最费内存」的由来，也是为什么开了 `FULL_AND_PIECEWISE` 之后 KV cache 能用的 block 数会明显变少——两者争的是同一块 HBM。
- 冷启动不是「加载权重的时间」，而是「加载权重 + warmup × 桶数」。每个桶要真跑一次 forward 才能 capture。桶表 20 个、每个几百毫秒，扩容时新 pod 的 readiness 就要多等十几秒。这条在 k8s 上会直接和你上一篇文章里那套「in-flight 排空 + grace period」打架：探针过了但图还没录完，流量进来第一批请求全落在 eager 路径上，p99 直接翻倍。

还有一类更隐蔽的账单：**图不回收**。llama.cpp 上有实测 issue，ROCm 后端并行 slot 的场景下 cgraph cache 从不淘汰，系统内存一路涨到 OOM；RPC server 同样是「推理过程中泄漏 CUDA graph」。这类问题在你只跑一个 slot、只测十分钟的时候永远看不到。

## 五、代价三：和别的优化互相打架

CUDA Graph 不是一层独立的加速，它是一层**形状契约**，而现代推理栈里几乎所有优化都在破坏形状稳定性：

- **投机解码**：验证阶段 query 长度是 1+k。k 变了形状就变了，于是每个 k 一套 decode 图（vLLM 里就是 `decode_query_lens` 那个维度）。k 调到 7，图的数量乘 7。
- **多 LoRA 混批**：adapter 权重指针在换。要么把 adapter 装进静态 buffer 原地 copy，要么按「活跃 adapter 数」分桶重新 capture——vLLM 的 capture 逻辑里确实带着 `num_active_loras` 这个维度，这从 `cudagraph_utils.py` 的分组代码里能直接读出来。这解释了一件我之前单独写过的事：64 个 adapter 混批掉 18% 吞吐，按 adapter 分组批反而掉 5.4 倍——分组批把每组的 batch 变小了，一变小就进了「launch 开销占比高」的区间，图形同虚设。
- **prefix cache**：命中长度是运行时才知道的随机值，attention 元数据随之随机。只要前缀长度进图，图就得废——这是 piecewise 模式存在的根本原因。
- **采样**：top-p 保留的 token 数是数据相关的，图里没法做分支。采样只能留在图外，于是 CPU 侧那条热线程上仍然有采样、调度、投机 bookkeeping。graph 把 launch 从 4 ms 压到 0.01 ms，但这条线程的活儿一点没少。
- **Python 与服务层**：graph 只管 GPU launch。分词、HTTP、JSON 序列化、调度器（vLLM 里 Scheduler 每步都要跑）依然在关键路径上，按占比折算，端到端收益远小于单步收益。

一句话总结这一节：**每一个让吞吐变好的优化，都在给 CUDA Graph 制造新的形状。**

## 六、手写一次，看它怎么炸

最小可运行的正确写法，核心是三个静态 buffer 加一个 side stream：

```python
import torch, torch.nn as nn

class Block(nn.Module):
    def __init__(self, d=1024):
        super().__init__()
        self.ln = nn.LayerNorm(d)
        self.fc = nn.Linear(d, d)
    def forward(self, x):
        return x + self.fc(torch.relu(self.ln(x)))

dev = "cuda"
m = nn.Sequential(*[Block() for _ in range(4)]).to(dev).eval()

# 静态输入：整个生命周期里地址不变
static_in = torch.randn(8, 1024, device=dev)
static_out = torch.empty_like(static_in)

# warmup 必须在 side stream 上，且至少跑几次让 allocator 稳定
s = torch.cuda.Stream()
s.wait_stream(torch.cuda.current_stream())
with torch.cuda.stream(s):
    for _ in range(3):
        static_out = m(static_in)
torch.cuda.current_stream().wait_stream(s)

g = torch.cuda.CUDAGraph()
with torch.cuda.graph(g):          # 内部自动切到 capture stream
    static_out = m(static_in)

# 重放的唯一入口：先写进静态 buffer，再 replay
for step in range(100):
    static_in.copy_(next_batch())  # 形状必须与 capture 时一致
    g.replay()
    # static_out 此时是本次结果，不要再 copy 出来做 .item()
```

三个必踩的错误，每一个都不会给你红色报错：

**错误一：capture 里读 GPU 的值做分支。**

```python
with torch.cuda.graph(g):
    x = m(static_in)
    if x[0, 0].item() > 0:   # 报错：operation not permitted during capture
        x = x * 2
```

**错误二：把新 tensor 传给 replay 的模型。** 很多人写成 `static_out = m(new_tensor)`，图的参数里还是旧指针，输出永远是第一次的输入，数字看起来「很稳定」——稳定得可疑。

**错误三：capture 之后改权重。** `m[0].fc.weight.data.copy_(...)` 之后不 recapture，图里还是旧权重地址（如果原地 copy 则地址不变、能生效；如果换了个新 tensor，静默失效）。LoRA 热切换踩的就是这个坑。

vLLM 侧对应的两个开关：

```bash
# 默认就是 FULL_AND_PIECEWISE，想对照就显式关掉
vllm serve Qwen/Qwen3-8B \
  --compilation-config '{"cudagraph_mode": "NONE"}' \
  --max-num-seqs 32

# 桶表调密，压 padding 浪费（代价是图数量）
vllm serve Qwen/Qwen3-8B \
  --compilation-config '{"cudagraph_capture_sizes": [1,2,3,4,6,8,12,16,24,32]}'
```

llama.cpp 侧的对照实验更粗暴，一个环境变量：

```bash
GGML_CUDA_DISABLE_GRAPHS=1 llama-server -m model.gguf -ngl 999 -np 1
```

这个开关的价值不只是关功能，它是**最快的归因手段**。有人在 RTX 5090 Laptop（sm_120）上遇到 graph 让 GPU 通道挂死、报 Xid 8，加这个变量就完全恢复。也有人只跑短上下文测不出问题，一上 100k token 的 agent 负载就崩——因为图的数量和 KV 视图的形状都由上下文长度决定，短测根本走不到那些路径。

## 七、决策矩阵

| 场景 | 建议 | 理由 |
|---|---|---|
| batch 1 交互式（补全、首屏） | 开 `FULL` | 这里是 launch 开销的主场，公开论文在 LLaMA-2 7B、batch 1、prompt 10 到 500 token 上测到 TTFT 相比 TensorRT-LLM 降 66% |
| 大 batch 离线批处理 | `NONE` 或只留 piecewise | GPU 每步十几毫秒，launch 藏得住；图白占显存 |
| 长上下文 agent，单会话 | 开，并把 KV pad 倍数调大 | 减少跨边界 recapture；注意 masked 位置的内存 |
| 多 LoRA 在线混批 | 按 adapter 数分桶，或直接关 | 换 adapter 就是换形状，分桶会让 batch 碎掉 |
| 投机解码 k 常变 | 固定 k，别动态调 | 图数量随 k 线性膨胀 |
| 出现 hang / 显存不回收 | 先关图做对照 | 一边跑一边图缓存增长是最常见的静默故障 |

最后一句是这个题目的本质：**CUDA Graph 卖的不是算力，是余量。** 它把 CPU 前端从关键路径上摘下来，让 GPU 不再等指令；它一秒算力都没多给你，反而要借走一块显存、一段启动时间、和一批形状自由度。所以任何「开了 CUDA Graph 提速 X 倍」的结论，都必须附上关掉图的对照组——否则你测到的很可能不是图救了你，而是图把 CPU 侧的尾部延迟藏起来了，让 p99 看起来漂亮了一截。

顺带说一句我这套环境的反例：手上那台 30 GB 内存、4 核的 CPU 节点跑 16B MoE，瓶颈是 page cache 抖动和内存带宽，launch 开销那一套完全不适用——CPU 后端没有 capture，ggml 图复用的收益小一个数量级，真正管用的是把 KV 命中率提上去。同一个词「graph」，在 GPU 上是省 4 毫秒的把戏，在 CPU 上是另一本账。做优化之前先确认自己在哪本账上。
