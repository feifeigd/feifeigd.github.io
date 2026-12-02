---
title: "多 LoRA 在线服务：64 个 adapter 混批只掉 18% 吞吐，按 adapter 分组批却掉 5.4 倍，而 prefill 只慢 1.46%"
date: 2026-11-26T16:00:00+08:00
draft: false
tags: ["ai", "llm", "inference", "lora", "peft", "performance", "vllm"]
categories: ["Tech"]
description: "一个 8B base 加 64 个 r=16 的租户 adapter，直觉上「adapter 越多越慢」，但把字节账算出来是反的：batch=32、ctx=2048 时 K=64 只掉 17.6% 吞吐，ctx 拉到 32k 只掉 3.3%；真正致命的是按 adapter 分组批——为了少读 1.4 GiB 的 adapter 字节，多读了 7 遍 15 GiB 的 base，吞吐从 2190 掉到 403 tok/s。prefill 也只慢 1.46%，因为 LoRA 只占 0.46% 的 FLOPs。剩下的账：段对齐 padding 让 LoRA 那部分白算 44%~83%、max_lora_rank 补齐让 r=8 的 adapter 白读 8 倍字节、naive 逐 adapter 循环在 64 个 adapter 时每步要发 14336 个 kernel（57 ms，比整个 decode step 还长）、以及 prefix cache 为什么必须按 adapter 分区——2000 token 前缀乘 64 个 adapter 就是 15.6 GiB。"
---

一租户一模型、一租户一 adapter，是现在企业 LLM 服务最常见的落地形态：一个 8B 的 base 共享，每个客户挂一个几十 MB 的 LoRA。听起来很美，直到你把 64 个客户塞进同一个 GPU 的同一个 batch 里。

直觉会说"adapter 越多越慢"。我按内存带宽把账算了一遍，结论是反的：**混批几乎不掉**，掉的是你可能以为能省字节的那个优化。先摆数字（Llama-3-8B 形态：32 层、d=4096、ff=14336、8 个 KV head，bf16，A100-80GB，2.0 TB/s，有效带宽系数 0.85；r=16，adapter 41.9M 参数 = 80 MiB）：

- decode（batch=32、ctx=2048）：K=8 掉 **2.3%**，K=16 掉 4.8%，K=32 掉 9.5%，K=64 掉 **17.6%**。ctx 拉到 32768，K=64 只掉 **3.3%**——上下文越长，adapter 越无所谓。
- 按 adapter 分组批（每组一个独立 batch）：K=8 时总吞吐 **403 tok/s**，同一批负载走混批是 **2190 tok/s**，掉 **5.4 倍**。K=32（每组一条）是 106 tok/s，掉 19 倍。
- prefill 只慢 **1.46%**（T=4096：301.2 → 305.6 ms）。LoRA 在算力账上真的是零头。
- 真正会咬人的是另外四个：段对齐 padding、max_lora_rank 补齐、kernel 发射数量、prefix cache 分区。

## 一、先算清楚为什么不能 merge

最省钱的做法永远是"把 adapter merge 进 base，一租户一个完整模型"。8B bf16 是 14.96 GiB，8 个租户 119.7 GiB，一张 80G 卡连两个都装不下，而且每次 base 升级要 merge 几十遍。

换成热挂载：r=16 的 adapter 每个 80 MiB，64 个是 5.0 GiB。adapter 参数只有 base 的 0.52%，这个比例就是后面所有结论的根。

但共享 base 就意味着一个 decode step 里同时有多个 adapter 的请求。数学上每条线性层变成：

```
h = x @ W0  +  ((x @ A) @ B) * (alpha / r)
```

A 是 r×d_in，B 是 d_out×r，W0 是 d_in×d_out。不同 adapter 的 B 不同，所以**不能把不同 adapter 的 token 拼成一个 GEMM**——这是所有实现分歧的起点。

## 二、SGMV：一次 kernel 服务所有 adapter

为每个 adapter 单独发 GEMM（所谓的 naive 实现）在小 batch 下是对的，在多租户混批下不是。Punica 提出的 SGMV（Segmented Gather Matrix-Vector）思路是：把 batch 按 adapter 切成段（segment），一次 kernel 内部遍历这些段，每段用自己的 A/B。

```python
# 伪代码：一层 linear 的 LoRA 增量，batch 内按 adapter 分段
def sgmv(x, segments, lora_weights, scale):
    # x: [total_tokens, d_in]；segments: [(start, end, adapter_id), ...]
    out = x.new_zeros(x.shape[0], segments[0].d_out)
    for (s, e, aid) in segments:
        A, B = lora_weights[aid]           # A: [r, d_in], B: [d_out, r]
        h = x[s:e] @ A.T                   # [n, r]
        out[s:e] = (h @ B.T) * scale
    return out
```

真实实现里循环是在 kernel 内被展开成 grid 的（每段一组 block），而不是 Python for——重点是**整个 layer 只发一个 kernel**，段数只影响 grid 大小，不影响 launch 次数。这一点决定了它和 naive 实现相差一个数量级：

| adapter 数 | naive（每层每线性每 adapter 一个 kernel） | SGMV |
|---|---|---|
| K=1 | 224 个 kernel，0.9 ms | 224 个，0.9 ms |
| K=8 | 1792 个，7.2 ms | 224 个，0.9 ms |
| K=64 | 14336 个，**57.3 ms** | 224 个，0.9 ms |

按 4 µs/kernel 的发射成本估。64 个 adapter 时 naive 实现光是发 kernel 就要 57 ms，而 batch=32 的一个 decode step 本来只有 35~45 ms——**服务不是算不完，是 CPU 发不完**。这类故障的症状很有特点：GPU 利用率 30% 上下，`nvidia-smi` 显示 SM 空闲，而服务端 CPU 有一个核跑满、延迟随 adapter 数量线性上涨。

## 三、decode 的字节账

decode 是纯带宽游戏，一步要读的字节是：

```
bytes = base_weights + Σ_distinct_adapter(adapter_bytes) + batch × ctx × 128 KiB
```

- base：14.96 GiB（含 lm_head，每步都要读一遍）
- adapter：r=16 是 80 MiB/个，只按**本步出现的 distinct adapter 数**计，不按 token 计
- KV：2 × 32 层 × 1024（8 个 KV head × 128）× 2 字节 = **128 KiB/token**

代入 tok/s = batch × 2.0 TB/s × 0.85 / bytes：

| K（distinct adapter） | ctx=512 | ctx=2048 | ctx=8192 | ctx=32768 |
|---|---|---|---|---|
| 1 | 3032 | 2242 | 1098 | 361 |
| 8 | 2966 | 2190 | 1071 | 358 |
| 16 | 2896 | 2134 | 1054 | 356 |
| 64 | 2352 | 1848 | 994 | 349 |

三件事值得记住：

1. **相对损失随上下文变长而消失**。K=64 在 ctx=512 时掉 22.4%，在 ctx=32768 时只掉 3.3%。因为 32k 上下文的 KV 是 4 GiB/batch，adapter 的 5.0 GiB 被摊薄。
2. **adapter 的成本是"每步固定"，不是"每 token 固定"**。所以 batch 越大越划算：batch=32 摊下来 64 个 adapter 只让每 token 多读 3.4% 的字节。
3. **缓存 adapter 权重的价值有限**。冷 adapter 从 host 换入是 80 MiB / 26 GB/s ≈ 2.9 ms，比一个 decode step 还短。我见过团队在 adapter LRU 上花两周调优，收益是 0——先把 `max_loras` 和 padding 搞对。

## 四、分组批：省了 adapter 字节，赔掉整个 base

看到"adapter 字节按 distinct 数计"，很容易得出"那就把同一 adapter 的请求攒在一起，一步只服务一个 adapter"。这是把账算反了。

分组意味着 K 个独立 batch，每个 batch 都要**把 14.96 GiB 的 base 权重重读一遍**：

```
bytes_grouped = Σ_k (base + kv_k + adapter_k) ≈ K × base  （batch 小时）
```

| 策略 | batch=32 时的吞吐 |
|---|---|
| 混批（SGMV），K=8 | 2190 tok/s |
| 分组批，8 组 × 4 条 | **403 tok/s** |
| 混批，K=16 | 2134 tok/s |
| 分组批，16 组 × 2 条 | **208 tok/s** |
| 分组批，32 组 × 1 条 | **106 tok/s** |

为了省下 8 × 80 MiB = 0.62 GiB 的 adapter 读取，多读了 7 遍 14.96 GiB。**在 decode 里，batch 的合并比 adapter 的局部性重要一到两个数量级**。

这也是"每租户一个队列 / 每 adapter 一个 worker"这类设计的死因：它把 batch 碎了。正确的结构是单一全局队列 + 每步 distinct adapter 上限（vLLM 的 `--max-loras`，SGLang 的 `--max-loras-per-batch`），超出的请求留在队列里等下一步，而不是各自成组。

## 五、prefill 为什么只慢 1.46%

LoRA 的 FLOPs 占比 = adapter 参数 / base 参数 = 41.9M / 8030M = **0.52%**，换算成 FLOPs 是 0.46%（adapter 只挂在注意力与 MLP 的线性层上，不含 embedding）。

但它跑的是 r=16 的小 GEMM，效率远低于大 GEMM。按大 GEMM 70%、小 GEMM 25% 的有效算力估：

```
T=1024:  75.3 ms  →  76.4 ms   (+1.46%)
T=4096: 301.2 ms  → 305.6 ms   (+1.46%)
T=16384: 1204.8 ms → 1222.4 ms (+1.46%)
```

也就是说，**prefill 阶段的 LoRA 开销小到可以忽略**。如果有人告诉你"加了 LoRA 之后 TTFT 涨了一倍"，那不是 LoRA 的算术成本，是下面三件事之一：

**(1) 段对齐 padding。** SGMV 内部每段要补齐到 tensor core 的对齐宽度（4/8/16），段越短浪费越大。64 个 adapter、段长服从均值 3 的指数分布时：

| 对齐宽度 | padding 浪费（均值） | p95 |
|---|---|---|
| 4 | 44.4% | 51.0% |
| 8 | 66.6% | 72.2% |
| 16 | 82.5% | 85.8% |

浪费的是 LoRA 那 0.46%，所以放大后总共也就多 2~4 ms。**但如果 engine 把 padding 做在 base GEMM 上（把 batch 补到段边界再算 W0），浪费就乘到 100% 的算力上了**——这是实现细节，不是数学必然，看引擎版本。

**(2) 逐 adapter 发 kernel。** 见第二节的 57.3 ms。

**(3) max_lora_rank 补齐。** 大多数引擎要求所有 adapter 用同一个 rank 上界，r=8 的 adapter 会被补到 r=64 参与计算：

```
r=8 实际需要: 40 MiB
补齐到 r=64: 320 MiB     ← 白读 8 倍
```

在混批里这条最阴——你以为只有几个 r=64 的重型 adapter，实际上所有 adapter 都在按 64 的字节数计费。**K=64、全部 r=8、max_lora_rank=64 时，adapter 字节从 2.5 GiB 涨到 20 GiB，decode 立刻从"掉 5%"变成"掉 60%"**。要么按 rank 分池部署，要么把所有 adapter 统一训练到同一个 rank。

## 六、prefix cache 必须按 adapter 分区

这是我认为最容易出错误答案的一条。多租户场景里，几十个客户共用同一套 system prompt 太常见，直觉是"那 prefix cache 应该能共享"。

不能。KV cache 里的 K、V 是 hidden state 经过 `k_proj`/`v_proj` **之后**的结果，而这两个投影都带 LoRA 增量。同一段前缀在不同 adapter 下算出来的 KV 是不同的张量，混用等于让模型在 A 客户的权重下生成、却用 B 客户的注意力键值——输出不会报错，只会变差，且随上下文变长越来越差。

所以 prefix cache 的 key 是 `(adapter_id, prefix_hash)`。代价可以量化：一个 2000 token 的 system prompt，KV 是 2000 × 128 KiB = **250 MiB**，64 个 adapter 各存一份是 **15.6 GiB**，8000 token 的前缀是 **62.5 GiB**——比 base 权重还大。这一条直接把"长 system prompt + 多租户"的组合打成负收益，落地时要按 `(adapter, prefix)` 做容量上限，而不是按 prefix 做。

顺带一个容易忽略的推论：**base 的 hidden state 和 adapter 无关的部分可以共享，KV 不行**。所以有些实现在 base 层（比如 embedding、归一化）做了跨 adapter 的中间结果缓存，那是对的；把它扩展到 attention 的 KV 就是错的。

## 七、显存：adapter 吃的是 KV 池

A100-80GB，减 base 14.96 GiB、减 4 GiB activation/workspace：

| adapter 数 | adapter 显存 | KV 池 | 可容纳 token（ctx 不限时） |
|---|---|---|---|
| 8 | 0.62 GiB | 60.4 GiB | 494.9k |
| 64 | 5.00 GiB | 56.0 GiB | 459.1k |
| 256 | 20.0 GiB | 41.0 GiB | 336.2k（比 8 个少 32%） |
| 1024 | 80.0 GiB | — | 装不下 |

256 个 adapter 看起来只占 25% 显存，实际是 KV 容量掉三分之一——并发上限跟着掉三分之一。这就是为什么"几千个租户"的 SaaS 必须做 adapter 分片（按租户哈希到多张卡），而不是把所有 adapter 塞进一张卡再靠 LRU 换出。

## 八、调度：一步里有 18 个 adapter 是常态

租户流量是重尾分布。假设 64 个 adapter、Zipf(s=1)：第一名占 21.1% 的请求，前 8 名占 57.3%。混批里每步出现的 distinct adapter 数（coupon collector 的期望）：

| batch 大小 | E[distinct adapter] |
|---|---|
| 8 | 6.5 |
| 16 | 11.1 |
| 32 | 18.0 |
| 64 | 27.8 |

也就是说，**batch=32 的稳态服务，每个 step 都在读 18 个 adapter**。这解释了为什么"adapter 字节很小、不用管"的直觉在 batch=64、r=64 时失效：27.8 × 320 MiB = 8.7 GiB，超过 base 的一半。

一个能用的准入函数（把 adapter 字节折算成"等效 token"再和 batch 预算比较）：

```python
import math

def admit(queue, max_loras, max_batch, base_bytes, adapter_mib, kv_per_tok):
    running, batch, skipped = set(), [], []
    for req in queue:
        if len(batch) >= max_batch:
            break
        new_ad = req.adapter not in running
        if new_ad and len(running) >= max_loras:
            skipped.append(req)            # 不是拒绝, 是留到下一步
            continue
        # 代价模型: 新增一个 adapter 相当于多读 adapter_bytes, 折成 token 数
        cost = adapter_mib * 2**20 / kv_per_tok if new_ad else 0
        if cost + len(batch) > max_batch * 8:   # 预算: 平均每请求 8 token 的 KV
            skipped.append(req)
            continue
        batch.append(req); running.add(req.adapter)
    return batch, skipped + queue[len(batch):]
```

注意几个工程细节：`max_loras` 是硬上限（决定 kernel 的 grid 与显存驻留），代价模型里只算"本步新增的 adapter"；被跳过的请求必须保持 FIFO 顺序回队，否则冷门租户会被饿死。这类饥饿在压测里看不出来，只在真实流量里表现为"某个客户投诉延迟偶尔几百毫秒"。

## 九、一份可跑的账本

把上面的模型压成 25 行，改两个常数就能给你们的硬件和 adapter 配置报数：

```python
BASE_BYTES = 8.03e9 * 2            # 8B bf16 = 16.06 GB
KV_PER_TOK = 2 * 32 * 1024 * 2     # 128 KiB
BW, EFF = 2039e9, 0.85
KERNELS_PER_ADAPTER = 32 * 7       # 32 层 × 7 条线性

def adapter_bytes(r):
    # q,k,v,o + gate,up,down, 每层 r*(d_in+d_out)
    per_layer = r*(4096+4096) + r*(4096+1024)*2 + r*(4096+4096) \
              + r*(4096+14336)*2 + r*(14336+4096)
    return 32 * per_layer * 2

def decode_tok_s(batch, ctx, k, r=16):
    by = BASE_BYTES + batch*ctx*KV_PER_TOK + k*adapter_bytes(r)
    return batch * BW * EFF / by

def launch_ms(k, us_per_kernel=4):
    return k * KERNELS_PER_ADAPTER * us_per_kernel / 1000

for k in (1, 8, 16, 32, 64):
    print(k, round(decode_tok_s(32, 2048, k)), round(launch_ms(k), 1))
```

## 落地清单

1. **默认混批，永远不要按 adapter 分组**。分组批省下的 adapter 字节，代价是重读 base，差距 5 倍量级。
2. **`max_loras` 设成 8~16，不是 64**。超过的请求排队等下一步；硬上限要按"最坏情况 adapter 字节"算，而不是按均值。
3. **所有 adapter 统一 rank**。要么都 r=16，要么按 rank 分池；max_lora_rank 补齐的 8 倍字节是真金白银。
4. **prefix cache 的 key 加 adapter 维度**，并给 `(adapter, prefix)` 设容量上限。别指望跨租户共享长前缀。
5. **adapter 换入不是瓶颈**（80 MiB / 2.9 ms），别在这上面调优；瓶颈永远是 padding、发射次数和 KV 容量。
6. **监控三个指标**：每步 distinct adapter 数、LoRA kernel 发射次数、段对齐浪费率。前两个能在事故前报警，第三个只在换 engine 版本时才变。

一句话：多 LoRA 服务的成本不在"adapter 有多少"，在"一个 step 里挤了几个 adapter、以及你有没有为了省它把 batch 打碎"。
