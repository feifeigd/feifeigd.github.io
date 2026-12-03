---
title: "40 个工具定义 6,425 个 token：MCP 工具块的显式开销账与门控实测"
date: 2026-12-03T16:00:00+08:00
draft: false
tags: ["ai", "llm", "agent", "tool-use", "function-calling", "benchmark", "engineering"]
categories: ["Tech"]
description: "手写 40 个真实感的 MCP 工具 schema（filesystem/github/postgres/k8s/slack），用手写 GPT-2 BPE 逐字节计数：完整 JSON Schema 6,425 token，平均每个工具 160 token，20 步 Agent 循环里工具块被重发 128,500 token；$schema + title + additionalProperties 三项纯噪音占 19.3%，描述占 34.3%，enum 只占 1.1%（和直觉相反）。四种压缩变体分别省 41.6%/60.2%/78.7%/80.6%，代价是边界条件被删。门控实测：英文 query BM25 recall@1 60%、@5 88%，中文 query 有 14/20 分数为 0，recall@1 只有 5%——词法门控跨语言会静默崩塌成「永远选第一个工具」。附两段式注入（stub + 按需拉全 schema）省 75.4% 的做法。"
---

先说三个数字，后面是全部证明。

在 40 个工具、5 个 server（filesystem、github、postgres、k8s、slack）上，用同一份 schema、同一个计数器：

1. **工具块本身 6,425 token**，27,133 个字符，平均每个工具 160.6 token。一个 2,000 token 的系统提示，工具块是它的 3.2 倍。
2. **它会被重发**：一个 20 步的 Agent 循环，工具块累计 128,500 token。按输入 $3/百万 token 计，每个请求仅工具定义一项就是 $0.386；命中文档缓存（$0.3/百万）也要 $0.0386。
3. **其中 1,240 token 是纯噪音**：`$schema`、`title`、`additionalProperties` 三个字段，模型一次都不会用到，占整个块的 19.3%。

## 一、为什么自己数 token，而不是用 chars/4

写这篇文章的第一动机是：所有"上下文优化"的文章都在讲感觉，没有人贴账。而账必须用真实 tokenizer 算，因为 JSON 的标点密度和自然语言完全不同。

我这个环境没有 tiktoken、装不了 transformers（pip 卡在网络上），但 GPT-2 的 `vocab.json` + `merges.txt` 在 HF 缓存里躺着。于是手写了一个 40 行的字节级 BPE，并做了两件事：decode 回原文逐字符比对（2,009 字符 / 473 token 的样本通过），以及对照 `encode("hello world")` 等于 `[31373, 995]`。

```python
import json, re, glob, os

snap = glob.glob(os.path.expanduser('~/.cache/huggingface/hub/models--gpt2/snapshots/*/vocab.json'))[0]
VOCAB = json.load(open(snap, encoding='utf-8'))
RANK = {t: i for i, t in enumerate(sorted(VOCAB, key=VOCAB.get))}

def bytes_to_unicode():
    bs = list(range(33, 127)) + list(range(161, 173)) + list(range(174, 256))
    cs = bs[:]; n = 0
    for b in range(256):
        if b not in bs:
            bs.append(b); cs.append(256 + n); n += 1
    return dict(zip(bs, map(chr, cs)))

B2U = bytes_to_unicode()
CACHE = {}

def bpe(tok):
    if tok in CACHE: return CACHE[tok]
    w = tuple(tok)
    while len(w) > 1:
        pairs = {(w[i], w[i+1]) for i in range(len(w)-1)}
        big = min(pairs, key=lambda p: RANK.get(p[0]+p[1], 1 << 30))
        if big[0] + big[1] not in RANK: break
        out, i = [], 0
        while i < len(w):
            if w[i:i+2] == big:
                out.append(big[0]+big[1]); i += 2
            else:
                out.append(w[i]); i += 1
        w = tuple(out)
    CACHE[tok] = w
    return w

# GPT-2 的 pre-tokenize 正则；这里把下划线单独成一支，否则 JSON 里的 max_bytes 会被整段吞掉
PAT = re.compile(r"""'(?:[sdmt]|ll|ve|re)| ?[^\W\d_]+| ?\d+| ?_+| ?[^\s\w]+|\s+(?!\S)|\s+""")

def ntok(text):
    n = 0
    for m in PAT.findall(text):
        piece = ''.join(B2U[b] for b in m.encode())
        n += len(bpe(piece))
    return n

print(ntok(json.dumps({"type": "object"}, separators=(',', ':'))))
```

**第一处踩坑就在这里**：GPT-2 论文里的正则是 `\p{L}`、`\p{N}`，Python 的 `re` 不支持这两个类，最简单的转写是 `[^\s\w]+`——但它把 `_` 排除在外（`\w` 包含下划线），于是 `max_bytes` 里的下划线被整段丢弃，token 数直接少算 1.4%。这个 bug 是我把 decode 回原文的断言打开之后才暴露的：`encode` 再 `decode` 不能还原原文。所有"我估了一下 token"的文章，建议都做这个 round-trip 断言。

需要声明的是：GPT-2 的 BPE 是**替身**。真实 API 用 cl100k/o200k，Llama 用自己 128k 词表，同一个字符串的 token 数能差 10%~20%，中文差更多（GPT-2 一个汉字常常 2~3 token）。所以下面的绝对值不可移植，**比例和结构项的可移植性要好得多**——`$schema` 这种字段占 19% 这类结论，换 tokenizer 不会翻盘。

## 二、40 个 schema 长什么样

5 个 server，工具数按真实 MCP server 的手感配：filesystem 8 个、github 10 个、postgres 6 个、k8s 9 个、slack 7 个。每个工具的完整形态长这样（`read_file` 是全文最重的一个，264 token）：

```json
{"type":"function","function":{"name":"read_file",
 "description":"Read the complete contents of a file from the local filesystem. The path must be an absolute path. Large files are truncated at max_bytes; use offset_bytes to page through the remainder. Binary files are rejected with an error rather than returned as mojibake.",
 "parameters":{"$schema":"http://json-schema.org/draft-07/schema#","title":"input","type":"object",
  "properties":{
   "path":{"type":"string","description":"Absolute path of the file to read. Relative paths are resolved against the server root."},
   "max_bytes":{"type":"integer","description":"Maximum number of bytes to return in a single call. Defaults to 262144 (256 KiB).","minimum":1,"maximum":8388608,"default":262144},
   "offset_bytes":{"type":"integer","description":"Byte offset to start reading from, for paging through large files.","minimum":0,"default":0},
   "encoding":{"type":"string","description":"Text encoding used to decode the file bytes.","enum":["utf-8","latin-1","utf-16"],"default":"utf-8"}},
  "required":["path"],"additionalProperties":false}}}
```

这是按"生产级 MCP server 该有的样子"写的：绝对路径约束、截断语义、二进制拒绝、默认值、取值范围。每一条都有用，问题是它们**每轮都在付费**。

四种变体：

| 变体 | 规则 | token | 每工具 | 相对完整 |
|---|---|---|---|---|
| full | 上面的原样 | 6,425 | 160.6 | — |
| trim | 去掉 `$schema`/`title`/`additionalProperties`，描述压成一句，参数描述压到 12 词 | 3,755 | 93.9 | -41.6% |
| min | 描述 6 词，参数只留 `type` + `enum` | 2,554 | 63.9 | -60.2% |
| name_only | 只留 `name` + 6 词描述 + 参数名串在描述里 | 1,370 | 34.2 | -78.7% |
| dsl | 自建 prompt 格式时的 TypeScript 式签名 | 1,244 | 31.1 | -80.6% |

`dsl` 那行长这样，只有在你能自己控制 prompt 拼装（自建推理栈、llama.cpp 的 grammar 场景）时可用，走 OpenAI/Anthropic 兼容接口时没有这个自由度：

```text
read_file(path:string; max_bytes:integer?, offset_bytes:integer?, encoding:string?) -> Read a file from the local filesystem. [encoding=utf-8|latin-1|utf-16]
update_rows(table:string, set:object, where:string; params:array?) -> Update rows matching a WHERE clause.
```

## 三、钱到底花在哪：三个反直觉的分布

**1) `$schema` + `title` + `additionalProperties` 占 19.3%（1,240 token）。**

这不是"稍微啰嗦"，是每 5 个 token 里有 1 个专门用来给校验器看，而校验器根本不在这条链路上。模型不会拿 `$schema` 去校验任何东西，`title` 只是一个恒等于 `"input"` 的标签，`additionalProperties: false` 对自由文本生成毫无约束力。唯一例外是你在下游用 constrained decoding（JSON schema → grammar），那时 `additionalProperties` 是真的能限制住模型，保留它；否则删掉，一行代码省 19%。

这是所有变体里 ROI 最高的一刀，而且零语义损失。

**2) 描述占 34.3%（2,204 token），其中参数描述 999 token。**

工具描述 1,205 + 参数描述 999。参数描述才是隐形的：40 个工具共 128 个参数，平均每个参数描述 7.8 token。删参数描述（min 变体）就是 -60% 的主要来源。

但删它是有代价的，代价不在 token 账上，在行为上：

- `read_file` 的 `max_bytes` 不写"默认 262144，超出截断"，模型第一次调用就会以为拿到全文，然后在被截断的 JSON 上编造后半段；
- `update_rows` 的"必须带 where，否则拒绝执行"删掉，模型会把无 where 的 UPDATE 当成合法请求，拿到工具错误后重试两次，白烧两轮；
- `port_forward` 的"隧道在工具调用返回时关闭"删掉，模型会以为能靠它做长连接调试。

所以我的判断是：**删结构字段、压描述句式、不删边界条件**。把"Read the complete contents of a file from the local filesystem. The path must be..."压成"读文件内容；必须绝对路径；默认截断 256 KiB"，token 掉一半，边界全保留。这也是 trim 变体（-41.6%）比 min（-60.2%）更值得抄的原因。

**3) enum 只占 1.1%（70 token）。**

我原本以为是 enum 把块撑大的。实测 40 个工具里只有 9 个参数有 enum，`["merge","squash","rebase"]`、`["open","closed","all"]` 这种，加起来 70 token。真正的大头是 `"type":`、`"description":`、`"required":`、`"properties":` 这些键名，以及 JSON 的引号花括号。按字符算，全块 27,133 字符里有 14,175（52.2%）是结构性字符。**JSON 是给机器解析的格式，用在 prompt 里有一半带宽浪费在括号上**，这正是 dsl 变体能再砍 20 个点的原因。

顺带记一笔：`chars/4` 这个万能估算在 JSON 上偏保守。27,133 字符估 6,783，实际 6,425，误差 +5.6%；trim 变体误差 +13.9%（17,102 字符估 4,276，实际 3,755）。原因是紧凑 JSON 里短 token 多，压掉 `$schema` 这类长键名之后，字符降得比 token 快。用 chars/4 做预算会系统性高估 5%~15%。

## 四、重发 20 次之后

Agent 循环里工具块是每轮都要带的。一个 20 步任务，工具块累计 128,500 token：

| 配置 | 每请求工具块 token（20 步） | $/百万请求（无缓存，$3/M） | $/百万请求（缓存命中，$0.3/M） |
|---|---|---|---|
| full 40 工具 | 128,500 | 385,500 | 38,550 |
| min 40 工具 | 51,080 | 153,240 | 15,324 |
| top-5 min（门控后） | 6,820 | 20,460 | 2,046 |

（这 20 步里其他 token —— 系统提示、对话历史、工具返回值 —— 都不在内，工具块是纯附加成本。）

两点容易算错的地方：

- **缓存不是免单**。多数厂商缓存读按输入价的 10% 计费、缓存写有 1.25 倍溢价、TTL 默认 5 分钟。一个 20 步循环里如果中间有一步耗时超过 TTL（等长任务、等外部 webhook），缓存就断了，写回还要付溢价。所以"我开了 prompt cache"不能当成这笔账不存在，最多砍到 10%。
- **工具块在 prefix 里的位置决定了它能不能被缓存**。工具定义必须放在 system 之后、对话之前，且逐字节稳定（同一个 server 的工具顺序一变，整段 prefix 失效）。很多人把工具按 `dict` 遍历顺序拼，Python 3.7 之后虽然有序，但按需过滤后重新拼装会得到不同排列——缓存命中率从 90% 掉到 0，账面上看起来是"缓存没生效"，实际是自己在打乱 prefix。

## 五、门控实测：词法检索会静默崩塌

既然 token 集中在工具数量上，自然的做法是"先检索，只注入相关的 5 个"。这一步的失败率决定整个方案死活。

我构造了 40 条英文 query（每个工具一条，含口语化说法），用标准 BM25（k1=1.5、b=0.75）在"工具名 + 描述 + 参数名"上检索：

| query 集 | recall@1 | recall@3 | recall@5 |
|---|---|---|---|
| 英文 40 条 | 60% | 82% | 88% |
| 中文 20 条 | 5% | 25% | 30% |

英文 88% 的 recall@5 意味着：40 个工具里有 12% 的请求，正确的工具根本不在候选里。这个错不会报错，模型会拿着错工具硬做，或者在多轮里反复试——最终表现为"Agent 有点笨"，而不是"检索错了"。

然后是真正的坑。中文 query 的 20 条里有 **14 条，所有 40 个工具的 BM25 得分全是 0**：工具描述全英文，中文 query 分词后只剩 `pod`、`PR`、`SQL`、`yaml` 这类拉丁词，其余零重叠。得分为 0 时排序稳定退化成插入顺序，于是 **`read_file` 永远排第一**——因为它是 filesystem server 的第一个工具。

看那 14 条 miss 的 "top1" 列：`read_file` 出现 9 次，`port_forward`、`comment_on_issue` 各一次。这不是"效果差一点"，这是**门控在无重叠时返回了一个确定性的错误答案**，而且日志里看起来一切正常（有候选、有分数、有 top5）。

所以：

- **跨语言的工具文档必须用多语言 embedding 检索，不能用 BM25/TF-IDF**。工具描述是英文、用户说中文，在这套架构里是默认配置。
- 门控要有**兜底分支**：最高分低于阈值时不要注入 top-5，应该注入"全部工具名的列表 + 一句询问"，或者退回到小模型选择，而不是让插入顺序决定命运。
- 门控的评估集要**按语言分开统计**，混在一起算平均会把中文的 30% 稀释进英文的 88% 里，看不出问题。

## 六、两段式：stub 先给，schema 后拉

比"注入 top-5 完整 schema"更省的做法是两段式：第一轮只注入 40 个工具的极简 stub（name + 6 词描述 + 参数名），让模型说出要用哪个；确定之后再注入那一个工具的完整 schema。

- 40 个 stub：1,370 token
- 选中工具的完整 schema：211 token（`run_query`，最重的是 `read_file` 264）
- 合计 1,581 token，比 6,425 省 **75.4%**

代价是**多一次模型调用**（选工具那一步）。在 20 步循环里这多出来的一步通常是自摊销的，因为省下的 4,844 token 每轮都在省。但如果你的任务本身只有 2~3 步，多一次调用的延迟和 token 就未必划算——这不是无脑优化，得按任务的步数分布算。

工程上还有个细节：stub 到完整 schema 的映射必须在**服务端**做，不要让模型把 schema 内容"复述"进对话（模型复述的 schema 会缺字段、会改 enum，且这段复述本身又占 token）。正确做法是模型输出工具名 → 服务端把完整定义拼进下一轮的 `tools` 字段。

## 七、落地清单

按 ROI 排序，从今天就能改的开始：

1. 删 `$schema`、`title`、`additionalProperties`（除非用 constrained decoding）：**-19.3%**，零语义损失。
2. 参数描述从"完整句子"压成"约束短语"，保留默认值、范围、失败条件：**-40% 量级**。
3. 工具块前置且逐字节稳定，按 server 分组固定顺序，别让按需过滤打乱 prefix：决定缓存能不能命中。
4. 40 个以上的工具再考虑门控，且必须用多语言 embedding + 分数阈值兜底，评估集按语言分开算。
5. 在 tracing 里加一个 `tools_token / total_prompt_token` 指标。这个比例超过 50% 就说明工具块在主导成本，而不是用户在主导。我见过的配置里 6,425 / 12,000 这种（系统提示 + 工具块）很常见，工具比 prompt 还贵。

## 八、局限

- 40 个 schema 是我手写的，覆盖 5 个 server 的常见形态，但不是从某个真实 MCP server dump 的；绝对值不可移植，比例可移植。
- 计数用 GPT-2 BPE 替身，与 cl100k/o200k 有 ±10%~20% 的偏差，中文偏差更大。
- **没有测"工具数量对选择准确率的影响"**。门控省了 token，同时引入了一个新的失败模式（检索漏掉正确工具），这部分的量化必须在你自己的 eval 集上跑——我这台机器上没有可调用的模型，硬编数字就是造假。
- 两段式的"多一次调用"成本只给了定性分析，没做端到端时延实测。

一句话总结：工具定义是 Agent 里唯一"每轮都在付、且大部分可以免费砍掉"的成本项，先把 19.3% 的校验器噪音和 34% 的散文描述处理掉，再谈门控——顺序反了，你会在一个已经膨胀的基础上做检索，还多背一层失败模式。
