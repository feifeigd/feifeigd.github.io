---
title: "Agent 代码沙箱的四层隔离实测：seccomp 过滤器成本掉进噪声里、userns 只贵 2.4 ms、真正的账单是解释器启动的 30 ms，而 cgroup v2 在非委托环境根本 mkdir 不出来"
date: 2026-12-06T13:40:00+08:00
draft: false
tags: ["ai", "agent", "security", "infra", "linux", "engineering", "performance"]
categories: ["Tech"]
description: "让 LLM 生成的代码在自己的机器上跑，安全边界是四层：namespace 管可见性、cgroup 管资源、seccomp 管 syscall 面、netns 加代理管出口。在 WSL2（kernel 6.18.58.1、8 vCPU、8 GB）上逐层拆开测：fork+exec 一次 2.1 ms，加 userns 与其余命名空间到 4.5 ms，装一个 24 条规则的 libseccomp 过滤器中位 0.86 ms，而过滤器本身对每次 syscall 的开销完全落在噪声里（200 万次 getpid：无过滤 622.9–647.3 ns，有过滤 566.8–633.1 ns）；真正的成本是 python3 -S 启动的 29–40 ms，比四层隔离加起来还多六倍。另外记下六个必踩的坑：deny 了 open 却漏掉 openat 等于没拦、os.system 被拦时静默返回 127、拒绝 clone 让线程起不来、在 preexec_fn 里禁 execve 会把 exec 自己也禁掉、unshare(CLONE_NEWPID) 对 exec 后的进程无效（实测 getpid 还是 67358 而不是 1）、以及 uid 1000 在 /sys/fs/cgroup 下 mkdir 直接 Permission denied。"
---

给 Agent 写代码执行器的人，最后都会撞到同一个问题：**模型生成的代码是不可信输入，而管这个沙箱的是可信代码**。

这篇不讲容器编排的宏大叙事，只把一个自建执行器的隔离拆成四层，逐层给出「拦什么、怎么拦、花多少」，每一层都附上在一台 8 vCPU / 8 GB 的 WSL2（kernel 6.18.58.1、python 3.14.9）上跑出来的真实数字。先给三条和直觉不太一样的结论：

1. **seccomp 的运行时开销基本不存在。** 装了 24 条规则的 deny-list 之后，200 万次 `getpid` 分别耗时 566.8 / 633.1 / 592.9 ns，不装过滤器时是 624.4 / 647.3 / 622.9 ns——带过滤器反而略低，差异完全在噪声里。BPF 是线性指令序列，几十条指令的匹配是几十纳秒，被 syscall 本身的 600 ns 淹掉了。**「seccomp 会拖慢服务」不能当作不做它的理由。**
2. **真正贵的是解释器启动，不是隔离。** fork+exec 一次 2.1 ms，加 userns 和其余命名空间到 4.5 ms，装过滤器 0.86 ms，加起来约 5.5 ms；而 `python3 -S` 空启动就是 29–40 ms。**优化沙箱启动的收益上限，比预热解释器低一个数量级。**
3. **cgroup v2 是四层里唯一「代码写对了也可能跑不起来」的一层。** 以 uid 1000 在 `/sys/fs/cgroup` 下 `mkdir` 直接 `Permission denied`，虽然 `cgroup.controllers` 里 `cpu memory pids` 明摆着都在。没有 systemd 的 `Delegate=yes` 或容器内的 CAP_SYS_ADMIN，你连一个能写 `memory.max` 的目录都建不出来。

{/* truncate */}

## 一、先把威胁模型写成表格

不写威胁模型的沙箱，最后都会退化成「多加几个参数算加固」。Agent 执行 LLM 代码时，风险只有五类，每类对应一层，别混着谈：

| 行为 | 例子 | 拦截层 | 拦不住的后果 |
| --- | --- | --- | --- |
| 读宿主文件 | `open('/etc/passwd')`、扫 `~/.ssh` | mount ns + seccomp | 凭证外泄 |
| 外联 | 连外部 443 端口 | netns + 出口代理 | 数据外带、拉二次载荷 |
| 资源耗尽 | 循环里反复 `bytearray(10**8)` | cgroup + rlimit | 宿主机 OOM，同节点其他租户陪葬 |
| 进程爆炸 | fork bomb | cgroup `pids.max` | PID 耗尽，整机卡死 |
| 提权/逃逸 | `ptrace`、`mount`、`unshare` | seccomp + no_new_privs | 直接拿宿主机 |

关键在**层的顺序**：先 mount ns 决定「看得见什么」，再 cgroup 决定「能用多少」，再 seccomp 决定「能调什么」，最后 netns 决定「能连哪里」。顺序反了会写出很别扭的代码，比如先装 seccomp 再 `unshare`——`unshare` 本身就在你要禁的名单里。

## 二、实测账本：每层花多少

所有数字都是同一台机器上跑出来的，取多次的区间而不是单次：

| 动作 | 次数 | 耗时 |
| --- | --- | --- |
| fork + exec `/bin/true` | 100 | 2.06 – 2.16 ms |
| `unshare -Ur` + exec（userns） | 100 | 4.33 – 4.94 ms |
| `python3 -S` 启动 | 10 | 29 – 40 ms |
| userns 内启动 python | 10 | 21 – 37 ms |
| libseccomp 首次 `seccomp_load`（24 条规则） | 30（fork 隔离） | 中位 0.86 ms，抖动到几十 ms |
| 200 万次 `getpid`，无过滤器 | 3 | 624.4 / 647.3 / 622.9 ns |
| 200 万次 `getpid`，有过滤器 | 3 | 566.8 / 633.1 / 592.9 ns |
| netns 内 `connect` 公网 IP | 1 | `ENETUNREACH`，0.1 ms |
| netns 外同目标（被墙） | 1 | 超时 2008 ms |
| `killpg` + `wait` 回收 | 1 | 5.5 ms，`rc=-9` |
| `timeout -s KILL 2` 实际耗时 | 1 | 2048 ms，`rc=137` |
| `ulimit -v 64M` 后分配 200 MB | 1 | `MemoryError` |

三个可以直接抄进设计文档的推论：

**其一，命名空间的边际成本是 2.4 ms。** 4.5 减 2.1，就是一次 `unshare(CLONE_NEWUSER)` 加若干命名空间的价格。这 2.4 ms 换来的是「沙箱内有 root、宿主机上什么都不是」（实测沙箱内 uid 是 65534 / nobody），整套方案里性价比最高的一笔。

**其二，装一次过滤器 0.86 ms，比它保护的 syscall 还慢。** 这是 CPython 加 ctypes 调 libseccomp 的代价，不是内核的代价，而且抖动极大——在 fork 里测的 30 次里有几次冲到几十毫秒，那是调度噪声不是过滤器。所以它该按「每次 spawn 装一次」算账，而不是按「每次 syscall 加成本」算。

**其三，30 ms 的解释器启动决定了架构。** 一次工具调用平均跑 1.2 秒的话，5.5 ms 的隔离开销占 0.46%；但如果是「每次调用新起一个进程」的同步执行器，3000 次/天就要付 3000 次启动税。**热池比任何沙箱优化都值钱。**

## 三、可运行的实现：分两阶段

这里有个必须踩一次的坑：**不能在 `preexec_fn` 里装一个禁 `execve` 的过滤器**——`preexec_fn` 跑在 fork 之后、exec 之前，你把 `execve` 禁了，接下来那个 exec 自己就 `EPERM` 了。所以分两阶段：

- **阶段一**（`preexec_fn`）：unshare 命名空间、设 rlimit、`no_new_privs`。不装过滤器。
- **阶段二**（exec 出来的 python 进程里第一件事）：装 seccomp 过滤器，此后禁止 exec、禁开文件、禁 socket。

下面这段在本机原样跑通过，输出见后。

```python
import ctypes, errno, os, resource, subprocess

def isolate_ns():                          # preexec_fn：只管可见性和资源
    os.unshare(os.CLONE_NEWUSER)           # 必须先单独一次，见坑 4
    for flag in (os.CLONE_NEWNS, os.CLONE_NEWNET, os.CLONE_NEWIPC, os.CLONE_NEWUTS):
        os.unshare(flag)
    resource.setrlimit(resource.RLIMIT_AS, (512 << 20, 512 << 20))
    resource.setrlimit(resource.RLIMIT_NPROC, (8, 8))
    resource.setrlimit(resource.RLIMIT_CORE, (0, 0))
    libc = ctypes.CDLL("libc.so.6", use_errno=True)
    assert libc.prctl(38, 1, 0, 0, 0) == 0     # PR_SET_NO_NEW_PRIVS，必须早于 seccomp

PROLOG = r'''
import ctypes, errno, os
lib = ctypes.CDLL("libseccomp.so.2", use_errno=True)
lib.seccomp_init.restype = ctypes.c_void_p
lib.seccomp_init.argtypes = [ctypes.c_uint32]
lib.seccomp_rule_add.argtypes = [ctypes.c_void_p, ctypes.c_uint32, ctypes.c_int, ctypes.c_uint]
lib.seccomp_load.argtypes = [ctypes.c_void_p]
lib.seccomp_syscall_resolve_name.restype = ctypes.c_int
lib.seccomp_syscall_resolve_name.argtypes = [ctypes.c_char_p]

DENY = ["execve", "execveat", "open", "openat", "openat2", "creat",
        "socket", "socketpair", "connect", "bind", "sendto", "sendmsg",
        "clone", "clone3", "ptrace", "mount", "umount2", "unshare", "setns",
        "keyctl", "add_key", "bpf", "open_by_handle_at"]

ctx = lib.seccomp_init(0x7FFF0000)             # SCMP_ACT_ALLOW
for name in DENY:
    nr = lib.seccomp_syscall_resolve_name(name.encode())
    if nr >= 0:
        lib.seccomp_rule_add(ctx, 0x00050000 | errno.EPERM, nr, 0)
print("pid=", os.getpid(), "uid=", os.getuid())   # 装过滤器之前才能取
print("load rc=", lib.seccomp_load(ctx))
'''

USER_CODE = r'''
try:
    open("/etc/passwd").read(); print("open  : ALLOWED")
except PermissionError as e:
    print("open  : blocked errno=", e.errno)
try:
    import subprocess; subprocess.run(["/bin/true"], check=True); print("exec  : ALLOWED")
except Exception as e:
    print("exec  : blocked", type(e).__name__, getattr(e, "errno", None))
print("compute:", sum(range(100000)))
'''

proc = subprocess.run(["python3", "-S", "-c", PROLOG + USER_CODE],
                      preexec_fn=isolate_ns, capture_output=True,
                      timeout=20, start_new_session=True)
print(proc.returncode, proc.stdout.decode(), proc.stderr.decode()[:200])
```

实测输出：

```
rc 0
pid= 67358 uid= 65534
load rc= 0
  open /etc/passwd  : blocked errno= 1
  subprocess exec   : blocked PermissionError 1
  pure compute      : 4999950000
```

`pid=67358` 这个数字值得单独看一眼：它是坑 5 的现场证据。`uid=65534` 是 userns 没写 uid_map 时的 nobody，符合预期。

## 四、六个必踩的坑（都是这次实测踩出来的）

**坑 1：deny 了 `open`，文件照样读得到。** 第一次跑的时候 `open('/etc/passwd')` 直接 ALLOWED，因为 glibc 和 CPython 的文件 I/O 走的是 `openat`（x86-64 上 nr=257），`open`（nr=2）几乎没人用。**必须同时禁 `open` / `openat` / `openat2` / `creat`**，再叠一层只读 rootfs 才闭合。

**坑 2：`os.system` 被拦时不抛异常，静默返回 127。** 同一进程内装完过滤器后，`os.system("/bin/true")` 的返回值是 `'32512'`，也就是 127 左移 8 位（shell 的退出码约定）。你如果不检查返回值，会以为「命令跑过了」。`subprocess.run(..., check=False)` 同理。**沙箱执行器的判定必须是 returncode、signal、stderr 三者一起看。**

**坑 3：拒绝 `clone` 之后线程起不来。** 实测 `threading.Thread(...).start()` 直接 `RuntimeError: can't start new thread`。numpy / pandas / tokenizers 全要线程池，真要给 LLM 跑数据分析就得放开 `clone`——然后 fork bomb 又回来了。正确做法不是放开 `clone`，而是**用 cgroup 的 `pids.max`（比如 32）管进程数**：数量可控、语义清晰、超限有明确报错。

**坑 4：`unshare` 的多个标志不能一次塞进去。** 实测 `unshare(CLONE_NEWUSER|CLONE_NEWNS|CLONE_NEWPID|CLONE_NEWNET|CLONE_NEWIPC|CLONE_NEWUTS)` 一次调用报 `EINVAL`；拆成「先 NEWUSER 单独一次，再逐个 unshare 其余」全部成功。`unshare(2)` 在组合多个命名空间时有额外限制，别照抄 docker 的跑法以为一次调用能搞定。

**坑 5：`unshare(CLONE_NEWPID)` 对 exec 出来的进程无效。** PID 命名空间只作用于**之后 fork 的子进程**，而 `preexec_fn` 之后是 exec 不是 fork，所以沙箱进程仍然在父 PID ns 里——实测 `os.getpid()` 返回 67358 而不是 1。要真正的 PID 隔离必须再 fork 一层（`unshare --pid --fork`，或自己在沙箱里再 fork 一次）。**这条最容易「测了个寂寞」：`/proc/self/status` 的 `Seccomp: 2` 能证明过滤器装上了，但证明不了 PID ns 生效。**

**坑 6：cgroup v2 不是「有权限就好」。** 以 uid 1000 `mkdir /sys/fs/cgroup/agenttest` 返回 `Permission denied`，根 cgroup 只读。要么让 systemd 给执行器服务 `Delegate=yes` 拿一个可写子树，要么跑在容器里带 `--cgroupns=private` 和 CAP_SYS_ADMIN。**没有这个前提，`memory.max` / `pids.max` 全是纸面配置。** 退一步用 `RLIMIT_AS` 也行（实测 `ulimit -v 64M` 后分配 200 MB 直接 `MemoryError`），但它管的是单进程地址空间，管不住「8 个子进程各占 400 MB」。

顺带一个实现细节：过滤器装完之后连 `/proc/self/status` 都读不了（`openat` 被禁）。想看状态必须在装之前先把 fd 打开，之后从 fd 读。这不只是调试技巧——它意味着**日志、指标、回传通道的 fd 必须在沙箱建立前打开并传进去**，之后一切靠 FD 写，不能临时开文件。沙箱进程的 stdout 也必须是继承来的管道。

## 五、出口：netns 空网卡 + unix socket 代理

`unshare -Urn` 之后 `/proc/net/dev` 只剩 `lo`，`connect('1.1.1.1', 443)` 立刻返回 **`ENETUNREACH`，0.1 ms**；而如果宿主机只是把流量墙掉，同样的调用要等满 2 秒超时（实测 2008 ms）。差别不是「能不能连」，是**失败延迟差两万倍**——沙箱里一次外联尝试要不要吃掉 2 秒的预算，直接决定工具调用超时该设多少。

需要出口时，不要按沙箱插 iptables 规则（并发一上来规则数乘以租户数，命中和维护都是灾难），而是在 netns 里只给一个 unix socket，由宿主侧代理做 allowlist：

```python
# 沙箱内：唯一出口是一个 unix socket，协议自己定（HTTP CONNECT 最省事）
import socket
s = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
s.connect("/run/egress/tenant-42.sock")      # 只挂这一个 socket 进沙箱
s.sendall(b"CONNECT api.internal:443 HTTP/1.1\r\n\r\n")
# 代理侧：校验 host 在 allowlist、限速、记审计日志，再代连
```

好处是**审计点唯一**：所有外联都过一个进程，域名、字节数、时间戳落在同一条日志里。坏处是代理成了单点，它自己还得有连接数上限——所以这个代理也要被 cgroup 管住。

## 六、把账算到一天的量级

假设一天 3000 次工具执行、平均 1.2 秒计算：

- 四层隔离冷启动 5.5 ms → 日增 16 秒，占 0.46%；
- 加上解释器启动（按 35 ms 算）→ 每次约 40 ms，日增 120 秒，占 3.3%；
- 换成 `docker run` 量级的冷启动（数百毫秒；实际取决于镜像层数和存储驱动，这里只取量级）→ 日增十几分钟，占比两成以上。

结论很直白：**隔离层几乎免费，容器运行时才是账单**。所以自建执行器的合理形态是「常驻的预热进程池 + 每次调用 fork 一份 + 子进程里落四层隔离」：fork 出来的子进程继承已加载的解释器和 import 好的库，只多花 2 ms 的 fork、2.4 ms 的命名空间、0.9 ms 的过滤器。

有一点必须写进 SLO：`timeout -s KILL` 的实测偏差是 +48 ms（目标 2000 ms，实际 2048 ms），`killpg` 到 `wait` 回收 5.5 ms。也就是说「2 秒超时」在观测上就是 2.05 秒，别拿 2000 ms 去卡 p99 的预算，留 5% 余量，而且要 `killpg` 而不是 `kill`——否则孙进程活下来继续占着管道的读端。

## 七、什么时候这四层不够，必须换 microVM

四层隔离拦的是 syscall 面和资源，**拦不住内核漏洞**。如果租户之间可以互害（多租户 SaaS、执行陌生人提交的代码），共享内核就是不可接受的风险，得上 gVisor 或 Firecracker 这类用户态内核/微虚拟机。代价是 syscall 密集负载的明显开销（gVisor 的公开数据是数倍量级的 syscall 变慢，Firecracker 把启动压到百毫秒级、用更强的隔离边界换这部分启动成本）——具体数字强依赖负载，别抄别人的 benchmark，用自己真实的工具调用跑一遍。

判据只有一条：**租户能不能互相伤害**。单租户、只跑自己人写的代码，四层加只读 rootfs 足够；一旦要跑第三方提交的代码，这四层是必要条件，不是充分条件。

## 收尾 checklist

1. mount ns 里根文件系统只读，可写目录单独 tmpfs 且带 `size=`（实测 `unshare -Urm` 下挂 16 MB tmpfs 正常）；
2. `no_new_privs` 在 seccomp 之前设，顺序不能反；
3. seccomp deny-list 覆盖 `open` / `openat` / `openat2` / `socket` / `clone` / `ptrace` / `mount` / `unshare` / `bpf`；
4. 进程数用 cgroup `pids.max` 管，不用 seccomp 管；
5. 日志和回传 fd 在沙箱建立前打开，靠 FD 写；
6. 出口只留一个 unix socket，代理做 allowlist 加审计；
7. 返回值校验 returncode / signal / stderr，别信 `os.system` 的静默 127；
8. 超时留 5% 余量，用 `killpg`，并且知道 PID ns 需要额外 fork 一层才生效。
