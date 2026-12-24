---
title: "模型权重冷加载账本：SATA 盘上 70B bf16 要读 270 秒，mmap 随机触碰退化 86 倍，4 线程把乱序加载从 3.2 秒拉回 2.3 秒"
date: 2026-12-24T10:55:00+08:00
draft: false
tags: ["ai", "llm", "inference", "infra", "storage", "performance", "engineering"]
categories: ["Tech"]
description: "在 WSL2 宿主（i7-4710MQ / SATA SSD / 7.8 GB 内存）上对 1 GiB 权重文件做冷加载实验：posix_fadvise 驱逐 + mincore 校验驻留率归零；顺序 preadv 1 线程 1 MiB 缓冲 2.07 s，4 KiB 缓冲退化到 3.97 s，8 线程仍然卡在 0.50 GiB/s 的设备墙；mmap 冷读与 read 同速（8.3 µs/页），MADV_RANDOM 变成 717.7 µs/次（86.6 倍），1 GiB 要 188 秒；46 个 4~64 MiB tensor 的乱序加载 1 线程 3.21 s，4 线程收敛到 2.30 s；同一 inode 第二个读者靠 page cache 快 6.28 倍；DrvFS 只有 0.06 GiB/s。附 vLLM/SGLang 实测对照（DeepSeek-R1 702 s 到 112 s，6.26 倍）与 safetensors 顺序 loader 写法。"
---

先给三个数字，后面全部可复算，脚本在第三节。

1. **1 个线程读 1 GiB 冷权重，1 MiB 缓冲 2.07 s（0.48 GiB/s）；缓冲缩到 4 KiB 变 3.97 s；线程加到 8 个还是 0.50 GiB/s。** 这台机器的盘是 SATA SSD（约 500 MB/s 线速），单线程 + 大块 pread 已经打满设备，多线程在 SATA 上买不到带宽。换成 NVMe 就不一样：SGLang 实测 DeepSeek-R1 冷加载 702 s 到 112 s（6.26 倍），因为单线程同步 pread 只能吃到 NVMe 的六分之一。**同一个「多线程加速」结论，在两类盘上的收益差 5 倍，原因是设备墙的位置不同。**
2. **mmap 冷读不比 read() 快（8.29 对 8.61 µs/页），但 `MADV_RANDOM` 之后每次 4K 缺页 717.7 µs，是顺序预读模式的 86.6 倍，1 GiB 要 188 秒。** 页故障的代价就是一次 4 KiB 随机 IO 的延迟；顺序访问之所以快，是内核 readahead（本机 `read_ahead_kb = 8192`，8 MiB 窗口）把 256 个页故障合并成一个 1 MiB 的 IO。**把权重 mmap 起来做随机访问（MoE 专家 offload、KV 分页落盘），你付的是 717 µs/4K 那个价目表，不是顺序读那个。**
3. **46 个 4~64 MiB tensor 的加载：1 线程 file-order 2.52 s、reverse 4.00 s、random 3.21 s（顺序值 1.6 倍）；4 线程后三种顺序都收敛到 2.30~2.33 s。** 线程和顺序买的是同一件东西——in-flight IO 深度，所以能互相替代；但它们都不能突破设备带宽，所以想再快只能加盘（shard 数 × 设备数）。

模型冷启动的整体账（请求预热、排空、TTFT）见 [零中断发布](/blog/2026/11/18/llm-serving-zero-downtime-drain)，全链路存储优化见 [推理存储 I/O 优化](/blog/2026/07/27/llm-inference-storage-io-optimization)。这篇只算一件事：**从磁盘把一个权重文件读进内存，每一毫秒花在哪。**

{/* truncate */}

## 一、环境与口径（以及一次被污染的实验）

- **硬件**：WSL2（内核 `6.18.58.1-microsoft-standard-WSL2`），宿主 Intel i7-4710MQ（2014 年 Haswell，4 核 8 线程），7.8 GB 内存，根文件系统 ext4 在 vhdx 里，块设备 `sdd`，`read_ahead_kb = 8192`，THP 设置 `always [madvise] never`，页大小 4096。
- **文件**：1 GiB，`os.urandom` 8 MiB 块重复写，`fsync` 落盘。
- **驱逐**：`posix_fadvise(fd, 0, 0, POSIX_FADV_DONTNEED)`，然后用 `mincore` 统计驻留页比例，**实测 0.0000 才算冷**。
- **读**：`os.preadv` 进预分配的 `bytearray`（避免每次分配 1 MiB 的 bytes 影响计时）；多线程用 `ThreadPoolExecutor`，`preadv` 会释放 GIL。
- **口径**：每点跑 2~3 次，报全部原始值或中位数。vhdx 上的方差约 ±15%，所以下面给单点时同时给区间。

> **第一轮实验被污染了。** 我写文件的时候同机另一个 cron 正在跑 `pnpm run build`（`docusaurus.mjs build`，164% CPU、吃 4.6 GB 内存），同一台机器上跑出来的「tensor 加载 file-order 1 线程 60 s」比干净环境下慢 24 倍；等 build 退出重测是 2.52 s。**先 `ps` 确认没有别的进程抢盘和内存，再开始计时**——这条比任何调参都值钱，尤其在有多个 cron / 多个 pod 的共享节点上。

## 二、复现脚本的核心三件事

```python
import os, mmap, ctypes, time
from concurrent.futures import ThreadPoolExecutor

PAGE = os.sysconf("SC_PAGE_SIZE")
libc = ctypes.CDLL("libc.so.6")

def evict(path):
    fd = os.open(path, os.O_RDONLY)
    os.posix_fadvise(fd, 0, 0, os.POSIX_FADV_DONTNEED)
    os.close(fd)

def residency(path, size):
    """mincore: 页表里真正驻留的比例，用于证明 fadvise 生效"""
    fd = os.open(path, os.O_RDONLY)
    mm = mmap.mmap(fd, size, prot=mmap.PROT_READ)
    addr = ctypes.addressof(ctypes.c_char.from_buffer(mm))
    npages = (size + PAGE - 1) // PAGE
    vec = (ctypes.c_ubyte * npages)()
    libc.mincore(ctypes.c_void_p(addr), ctypes.c_size_t(size), vec)
    mm.close(); os.close(fd)
    return sum(b & 1 for b in vec) / npages

def cold_scan(path, size, bs, threads=1):
    evict(path)
    fd = os.open(path, os.O_RDONLY)
    chunk = size // threads
    t0 = time.perf_counter()
    def work(i):
        buf = bytearray(bs); mv = memoryview(buf)
        off, end = i * chunk, (i + 1) * chunk
        while off < end:
            n = min(bs, end - off)
            got = os.preadv(fd, [mv[:n]], off)
            if got <= 0: break
            off += got
    if threads == 1:
        work(0)
    else:
        with ThreadPoolExecutor(threads) as ex:
            list(ex.map(work, range(threads)))
    dt = time.perf_counter() - t0
    os.close(fd)
    return dt
```

两个坑先说掉：

- **`fadvise` 不一定立刻生效。** 第一版脚本刚写完文件就驱逐，`mincore` 读回来是 **0.9717**——脏页还在回写路径上。先 `fsync` 再 `fadvise`，驻留率才归零。
- **不校验驻留率的冷读基准是玄学。** 没有 `mincore` 这一句，你分不清 2.07 s 和 2.65 s 是盘冷热的差别还是抖动。

## 三、冷读：缓冲大小和线程，都在买同一件东西

```text
[冷 preadv 顺序读 1 GiB，1 线程，缓冲扫描]
   4 KiB   3.973 s / 5.92 s   0.25 GiB/s
  64 KiB   3.081 s / 4.41 s   0.32 GiB/s
 256 KiB   2.448 s / 2.91 s   0.41 GiB/s
   1 MiB   2.069 s / 2.65 s   0.48 GiB/s

[1 MiB 缓冲，线程数对照]        冷读                       热读（page cache 命中）
 1 线程   2.607 / 2.07 s   0.38~0.48   0.439 s   2.28 GiB/s
 2 线程   2.038 s          0.49         0.290 s   3.45 GiB/s
 4 线程   1.994 s          0.50         0.328 s   3.05 GiB/s
 8 线程   2.086 s          0.48         0.326 s   3.07 GiB/s
```

读法有三条：

1. **4 KiB 缓冲损失 1.92 倍。** 1 GiB 被切成 262144 次 `pread`，多出来的 1.9 s 摊到每次是 7.3 µs——和第四节测到的 mmap minor fault（0.73 µs/页）同一量级，量级上说得通（这是解释，不是证明）。**写 loader 用 `f.read(4096)` 的那批代码，就是在给盘交 2 倍的过路费。** 1 MiB 以上基本持平（256 KiB 到 1 MiB 还有 15%）。
2. **冷读 2 线程之后不再涨，0.50 GiB/s 就是这台的设备墙。** 1 GiB / 2.07 s = 496 MB/s，正好是 SATA SSD 的线速。**此时多线程不是加速手段，只是把单线程里没榨干的 readahead 补齐。**
3. **热读（page cache 命中）2 线程封顶 3.45 GiB/s，4/8 线程反而回到 3.05。** 这是 Haswell 上的 `copy_to_user` 上限：2 线程吃满内存带宽，再多的线程只在抢同一个带宽。这一行的意义是给出**第二个天花板**——即使盘无限快（比如 NVMe 或 CXL 内存池），只要数据要拷进用户态，你在 8 核 Haswell 上就超不过 3.45 GiB/s；130 GiB 权重要 38 秒。

### 和公开实测对照：为什么 SGLang 拿到 6.26 倍，我只拿到 1.3 倍

| 场景 | 前 | 后 | 加速 | 推算单线程带宽 |
|---|---|---|---|---|
| 本机 SATA SSD，1 GiB（1T → 2T） | 2.61 s | 2.04 s | 1.28x | 0.38 → 0.49 GiB/s |
| SGLang DeepSeek-R1，单块 NVMe PCIe4 x4（1T → 8T） | 702 s | 112 s | 6.26x | 1.00 → 6.25 GB/s |
| SGLang DeepSeek-R1，4 块 NVMe RAID0（1T → 8T） | 656 s | 62 s | 10.58x | 1.07 → 11.3 GB/s |
| vLLM QwQ-32B 62 GB，单块 NVMe（1T → 8T） | 20 s | 14 s | 1.43x | 3.1 → 4.42 GB/s |
| SGLang longchat-13b-16k，pyTorch bin 分片 | 11 s | 3 s | 3.6x | 1.5 → 5.6 GB/s |

vLLM 侧对应的开关是 `--model-loader-extra-config` 里的 `enable_multithread_load` 和 `num_threads`（PR #23928，2025-09 合入，默认 8 线程，校验时只允许这两个 key）；SGLang 是同一组 key 名（PR #7277，2025-06 合入）。两条数据的对照很干净：**单线程同步 pread 的上限大约 1~1.5 GB/s，和盘多快关系不大**（DeepSeek-R1-0528 按 fp8 权重约 700 GB 估，702 s 约 1.00 GB/s）；盘的线速在 500 MB/s（SATA）时这个上限绰绰有余，在 6~7 GB/s（NVMe Gen4 x4）时就是 6 倍的缺口。RAID0 四块 NVMe 里 8 线程拿到 11.3 GB/s，是因为有 4 块盘、每个线程 1 个文件（shard 级并行），**总带宽 = 线程数 × 每线程 1~1.5 GB/s，直到撞到盘**。vLLM 那次只有 1.43 倍，是因为它单线程起手就有 3.1 GB/s（大概受益于更大的读块和已经成熟的 readahead 路径），留给多线程的空间本来就小。

## 四、mmap：省掉的不是磁盘，是把代价挪到第一次访问

```text
[冷 mmap + 逐 4K 页触碰 1 GiB]
advice=None         2.256 s   0.44 GiB/s   8.61 µs/页
MADV_SEQUENTIAL     2.173 s   0.46 GiB/s   8.29 µs/页
MADV_WILLNEED       2.138 s   0.47 GiB/s   8.16 µs/页
MADV_RANDOM 抽样 1500 页随机  1.076 s              717.7 µs/次
   （按 262144 页推算：1 GiB 顺序 = 188 s，130 GiB = 24531 s）

[页已在 page cache 里的 minor fault（热 mmap 触碰 1 GiB）]
1 线程 0.190 s  0.73 µs/页     2 线程 0.147 s  0.56 µs/页     4 线程 0.167 s  0.64 µs/页
```

三点：

1. **冷读时 mmap 和 `preadv` 打平。** 0.44~0.47 对 0.48 GiB/s。mmap 没有「绕过拷贝所以更快」这回事：页故障处理里照样要把页映射进来、CPU 照样要访问它，只是省了 `copy_to_user`。**它改变的是时间分布**：`load()` 立刻返回，代价压到第一次 `forward`——这就是 mmap 权重启动的服务首 token 尖刺的来源。
2. **热的时候 mmap 确实更便宜。** 0.73 µs/页 对 0.439 s/GiB（1.68 µs/页）：130 GiB 的纯页故障 CPU 是 25 秒，而同样的量走 `preadv` 拷贝是 57 秒（1 线程）。**所以权重已经在 page cache 里时，mmap 值得；冷的时候不值得。** 顺带说明：「mmap 零拷贝」是错觉——它零的是 copy，页故障本身每页 0.7 µs 的税照收，130 GiB 就是 3400 万页 × 0.73 µs = 25 秒单线程；这个税在 `mmap_lock` 上串行，本机 4 线程没测到退化（0.56~0.64 µs），但在 fault 密集的并发场景它是个真实争用点。
3. **`MADV_RANDOM` 是灾难按钮。** 717.7 µs/次 = 86.6 倍。这个数字本身就是一次 4 KiB 随机读的延迟（含 WSL 虚拟化层）。顺序模式下每次「页故障」摊到 8.3 µs，是因为内核一次预读 128 KiB~8 MiB，你付出的每 4 KiB 只是 `1/256` 或 `1/2048` 次 IO 的分摊。**把这两条写成一个公式：**

```text
顺序访问每页代价 ≈ max(IO 带宽账, 页故障 CPU 账)      → 纳秒~微秒级
随机访问每页代价 ≈ 一次 4K 随机 IO 延迟                → 百微秒级，差 2~3 个数量级
```

所以：**MoE 专家 offload 到盘上、KV 分页落盘、mmap 权重之后随机取 tensor**，这三种设计付的都是 717 µs 那一栏。130 GiB 全量随机触碰 = 24531 秒（6.8 小时）——这就是为什么 [MoE 路由的负载账本](/blog/2026/12/13/moe-routing-load-ledger) 里说 offload 的瓶颈是 per-expert 的随机 IO 而不是总量，也是 [CPU MoE page cache 抖动](/blog/2026/11/17/cpu-moe-page-cache-thrash) 那篇里抖动的真实成本来源。要 mmap 随机访问，就得提前 `MADV_WILLNEED` / `MADV_POPULATE_READ` 把块预取进来，或者干脆用 `pread` 大块读（`MADV_POPULATE_READ` 需要 Linux 5.14+；本机 Python 3.12 的 `mmap` 没暴露这个常量，实测只能用 `ctypes` 走 `madvise` 系统调用，或者退回 `MADV_WILLNEED`——后者在顺序场景只省 5%（8.16 对 8.61 µs），因为它只是异步建议，返回时页不一定到位）。

## 五、safetensors：顺序性和线程谁替代谁

把 1 GiB 切成 46 个 4~64 MiB 的区间模拟 safetensors 的 tensor，三种顺序 × 4 种线程数，每点 3 次取中位：

```text
顺序          1T         2T         4T         8T
file-order    2.52 s     2.33 s     2.90 s     2.43 s
reverse       4.00 s     2.51 s     2.33 s     2.79 s
random        3.21 s     3.04 s     2.30 s     2.40 s
（吞吐：0.25 ~ 0.43 GiB/s；单点 3 次极差约 ±15%）
```

1. **1 线程时顺序性值 1.6 倍**（2.52 对 4.00）。顺序 pread 让 readahead 在你拷贝当前 tensor 时把后面的页先读进来；逆序/乱序每块都要等自己的 IO 完成，每次 `pread` 是同步的，in-flight 深度只有 1。
2. **4 线程时三种顺序全部压到 2.30~2.33 s，且 8 线程不再变好。** 线程替代了顺序性——买的是同一个 in-flight 深度。注意 `file-order 4T = 2.90 s` 不是反常，是 vhdx 的方差（那一点的三次是 2.60 / 2.89 / 2.94，和 1T 的 2.52 没法区分）。
3. **所有格子都在 0.43~0.50 GiB/s 之间，也就是第三节那条设备墙。** 换句话说：**shard 内部再怎么优化，你能拿到的最好结果就是盘速；要更快的唯一办法是让 N 块盘同时工作（SGLang 的 RAID0 四块 NVMe：656 s 到 62 s）。**

safetensors 的文件布局决定了 loader 该怎么做——8 字节小端长度 + 一段 JSON 头，每个 tensor 的 `data_offsets` 是相对数据区起点的连续区间：

```python
import json, struct, os
from concurrent.futures import ThreadPoolExecutor

BLOCK = 1 << 20  # 1 MiB

def parse_header(path):
    with open(path, "rb") as f:
        n = struct.unpack("<Q", f.read(8))[0]
        header = json.loads(f.read(n))
    meta = header.pop("__metadata__", None)
    base = 8 + n
    items = sorted(((v["data_offsets"][0], v["data_offsets"][1], k)
                    for k, v in header.items()))
    return base, items, meta

def load_shard(path, want=None):
    """顺序 + 大块 pread，一个 shard 一个线程；want 是 {tensor_name} 过滤集"""
    base, items, _ = parse_header(path)
    fd = os.open(path, os.O_RDONLY)
    out = {}
    for lo, hi, name in items:                      # 已按 offset 排序
        if want is not None and name not in want:   # 读取前就跳过，省 IO
            continue
        buf = bytearray(hi - lo)
        mv = memoryview(buf)
        for off in range(0, hi - lo, BLOCK):        # 1 MiB 块，别用 4 KiB
            os.preadv(fd, [mv[off:min(off + BLOCK, hi - lo)]], base + lo + off)
        out[name] = buf
    os.close(fd)
    return out

def load_model(shards, threads=8):
    with ThreadPoolExecutor(min(threads, len(shards))) as ex:
        parts = list(ex.map(load_shard, shards))    # 线程数 = shard 数上限
    return {k: v for p in parts for k, v in p.items()}
```

三个实现要点，按收益排序：

1. **读取前过滤，而不是读了再丢。** vLLM 的 `safetensors_weights_iterator` 收 `local_expert_ids`，EP 下非本 rank 的专家**在从盘上读之前**就被跳过——这条省的是 IO 总量，比任何线程调参都值钱（MoE 模型 EP=8 时可能是 7/8 的字节）。
2. **线程数 = min(shard 数, 设备能吃的并发)。** 一个 shard 内部顺序读、shard 之间并行；SATA/NFS 上 2~4 个线程就够，NVMe 上 8 个（vLLM 默认值），RAID 上按盘数 × 2。**同一块盘上开 32 个线程不会更快**，只会把 readahead 打乱成随机读（第五节的 reverse/random 行就是预演）。
3. **读块 1 MiB 起步。** 4 KiB 直接损失 1.92 倍。vLLM 里配套的那组参数 `safetensors_prefetch_num_threads` / `safetensors_prefetch_block_size` 就是干这个的：**预取块，不要预取页。**

## 六、page cache 的两种账：白嫖和超卖

```text
[同一个文件，两个连续读者（1 线程，1 MiB 缓冲）]
第一个（冷） 2.359 s   0.42 GiB/s
第二个（热） 0.376 s   2.66 GiB/s    差 6.28 倍
```

page cache 是 **inode 级**的，跨进程、跨容器共享。同一节点上同一份权重的第二个副本冷启动，读的是同一个 inode，只需要 49 秒（130 GiB）而不是 261 秒——**而且是 2.66 GiB/s，比第三个读者单线程拷贝的天花板（3.45）也就差一点**。所以「每个副本拷一份权重到 emptyDir」是纯浪费：既占盘又丢掉共享缓存，还要付 260 秒。

反过来，在 cgroup v2 的 K8s 里这笔账会变得奇怪：page cache 页在**首次读入时**被记到那个 pod 的 `memory.current` 上，第二个 pod 读同一 inode 命中的页通常不重复计费；但内存紧张时（`memory.max` 逼近）这些页会被 reclaim 掉，第二个 pod 就被迫重新读盘，表现为「同一个模型，有的副本启动 50 秒有的 260 秒」。**权重放只读的 hostPath / 本地 PV（保证 inode 一致），别放 emptyDir，也别让模型的 memory limit 恰好卡在权重尺寸边上。**

### WSL 专项：DrvFS 比 ext4 慢 8 倍，而且 page cache 救不了

```text
[256 MiB 文件，/mnt/h（DrvFS）]
创建（写）        19.3 s             ≈ 13 MB/s
冷 preadv 1T      4.419 s    0.06 GiB/s
第二次读 1T       4.514 s    0.06 GiB/s   ← 热缓存没有变快
第二次读 4T       2.831 s    0.09 GiB/s
mmap 触碰 1T      4.591 s    0.05 GiB/s
```

对比 ext4 的 0.50 GiB/s：**慢 8.3 倍，而且「第二遍变快」这个特征完全消失**。130 GiB 权重放 `/mnt/c` 或 `/mnt/h` 要读 **2173 秒（36 分钟）**。WSL 这边跑推理/加载，模型一定要拷进 ext4（`~` 或 `/data`），或者干脆放 Linux 侧；这也解释了很多人在 Windows 上「怎么加载这么慢」的体感。另外写 DrvFS 只有 13 MB/s，把模型从 Windows 盘「拷进去」这一步本身要几十分钟，请当成部署预算的一部分。

## 七、把上面所有数字收进一个公式

```text
T_load ≈ max( W / min(B_dev, B_copy × 有效线程),  W / 4 KiB × t_fault )
```

代入 W = 130.4 GiB（70B bf16 = 140 GB）：

| 条件 | 带宽 | 70B 冷加载 |
|---|---|---|
| SATA SSD，1 MiB 缓冲，1~8 线程 | 0.48~0.50 GiB/s | **261~270 s** |
| 同上，4 KiB 缓冲 | 0.25 GiB/s | 518 s |
| DrvFS（/mnt/c、/mnt/h） | 0.06 GiB/s | 2173 s |
| NVMe Gen4 x4，1 线程（按 SGLang 的 1.0 GB/s） | 0.93 GiB/s | 140 s |
| NVMe Gen4 x4，8 线程（按 6.25 GB/s） | 5.8 GiB/s | 22 s |
| 全在 page cache：mmap minor fault | 0.73 µs/页 | 25 s（纯 CPU） |
| 全在 page cache：preadv 1T / 2T | 2.28 / 3.45 GiB/s | 57 / 38 s |
| 权重被 mmap 且随机访问（MADV_RANDOM） | 188 s/GiB | 24531 s |

上机清单：

1. 权重放本地盘（ext4/xfs，或直挂 NVMe）；同节点多副本共享同一个 inode，别复制。
2. 用 `pread` 大块（1 MiB 起）而不是 4 KiB；有 mmap 就以 `MADV_WILLNEED` / `MADV_POPULATE_READ` 提前导入，绝不用 `MADV_RANDOM` 去做大范围顺序触碰。
3. 多 shard 并行，线程数 = min(shard 数, 每设备 2~4)；NVMe 单盘 8 个、RAID 按盘数给。
4. 读之前先按 offset 排序、再按「本 rank 要不要」过滤——省字节比省毫秒便宜。
5. 加载和初始化重叠：layer i 搬 HBM 的同时读 layer i+1，冷启动的总墙是 max(盘, PCIe) 而不是两者相加。
6. 量基准之前 `ps` 一遍：有别人在跑构建/加载，你的数字会偏 1.3 倍到 24 倍（我这轮就栽了一次）。
7. 报告数字时带上 `mincore` 驻留率、缓冲大小、线程数和介质——缺一个就没法比。

**一句话**：冷加载的账只有三个变量——设备带宽、每线程的 in-flight IO 深度、4 KiB 页故障延迟；线程数、读取顺序、缓冲大小，都只是从这三个变量手里买时间的不同方式。
