# 仓颉与刻刀：一个 Agent 上下文系统的两层治理

> **Lammmmmm1987 · 技术札记 001**  
> 面向 Agent 开发者的实现思路分享。  
> Version: 2026-06-18  
> 本文只讲原理、模块边界和实现条件，不包含核心代码。

**作者 / Author**: Lammmmmm1987  
**Canonical source / 原始出处**: 本仓库。转载请保留署名与链接。  
**License**: CC BY 4.0

---

## 目录 / Table of Contents

- [中文版](#中文版)
- [English Version](#english-version)

---

# 中文版

## 0. 先说结论

很多人做 Agent，第一反应是：

- 给模型塞更多上下文；
- 做更大的 memory；
- 接更多工具；
- 把历史记录全部压进去；
- 靠更强模型兜底。

但真正跑长任务、跑开发任务、跑多工具任务之后，会发现瓶颈不是“模型不知道”，而是：

> **模型每一轮看到的上下文没有被治理。**

上下文没有治理，就会出现几个典型问题：

1. 稳定信息反复注入，浪费 token；
2. 工具输出一大坨，污染注意力；
3. 当前任务变化量被埋在历史噪声里；
4. prompt 前缀经常漂移，缓存命中率低；
5. 失败日志、路径、文件名被错误压缩，后续诊断断链；
6. Agent 每一轮都像重新开机，无法保持工作线连续。

所以我们做了两层东西：

| 系统 | 定位 | 解决什么 |
|---|---|---|
| **仓颉 Cangjie** | Context Assembly / 上下文装配治理层 | 决定这一轮该给模型看什么、怎么分层、怎么复用、怎么缓存 |
| **刻刀 Chisel** | Tool Output Shaper / 工具输出整形器 | 把工具输出刻成“足够诊断、足够省、不会破坏证据链”的形状 |

一句话：

> **仓颉管“上下文进模型之前的装配秩序”，刻刀管“工具结果进入上下文之前的形状”。**

---

## 1. 为什么不能只靠 Memory？

很多 Agent 系统会把问题抽象成 memory：长期记忆、短期记忆、向量库、摘要、RAG。

这些当然有用，但它们不是全部。

因为一次模型调用实际看到的内容，不只是 memory，而是一个混合体：

```text
system prompt
+ identity / policy / behavior rules
+ project context
+ recent conversation
+ tool results
+ attachments
+ retrieved docs
+ current user message
+ runtime metadata
```

如果这些东西没有装配纪律，那么 memory 再强也会被噪声冲掉。

仓颉的第一性原理不是“记住更多”，而是：

> **在每一轮调用前，重新判断哪些内容应该稳定存在，哪些内容应该只引用，哪些内容应该变成 delta，哪些内容应该被摘要。**

这就是 Context Assembly。

---

## 2. 仓颉的核心分层

仓颉把上下文粗略分成四类。

### 2.1 Stable Context：稳定上下文

稳定上下文是那些多数轮次都不应该变的内容，例如：

- Agent 身份；
- 安全边界；
- 工作空间规则；
- 项目骨架；
- 工具使用纪律；
- 长期有效的系统约束。

稳定上下文的关键不是“多”，而是“稳”。

因为现代模型和很多 API 都支持 prompt caching。一旦稳定前缀频繁变化，缓存收益就会被打掉。

所以仓颉会强调一个原则：

> **稳定内容尽量放在稳定位置，减少无意义漂移。**

### 2.2 Delta Context：本轮变化量

Delta 是当前任务真正新增的信息，例如：

- 用户这轮的新指令；
- 刚刚读到的关键文件差异；
- 最新工具调用结果；
- 当前决策点；
- 新出现的 blocker。

Delta 的价值在于让模型知道：

```text
之前都是什么背景，现在到底变了什么？
```

如果没有 delta discipline，模型会在一堆历史材料里猜重点。

### 2.3 Raw Ref：引用而非全文注入

有些材料很重要，但不一定每轮都要全文塞进上下文。

例如：

- 大型设计文档；
- 验收报告；
- 历史日志；
- 长文件；
- 可按需读取的真源路径。

仓颉会把它们变成 raw_ref：

```text
这个材料存在；
它是什么；
什么时候需要读；
路径在哪里；
当前是否已经读过全文。
```

关键点：

> **raw_ref 不是“模型已经知道全文”，而是“模型知道有这个真源，必要时应该去读”。**

这条边界非常重要。很多 Agent 系统会犯一个错：把“引用路径”当成“已读内容”。这会制造幻觉。

### 2.4 Tool Summary：工具输出摘要

工具输出是上下文污染的重灾区。

一次 `find`、一次 `grep`、一次 test log、一次 build log，都可能产生大量文本。

但模型真正需要的往往是：

- 命令是什么；
- 成功还是失败；
- 关键路径；
- 关键错误；
- 截断了多少；
- 原始结果是否可追溯。

所以仓颉要求工具结果进入上下文时，不应该无脑全文灌入，而应该优先形成 tool summary。

---

## 3. 仓颉不是“省 token 脚本”

外部看仓颉，很容易以为它只是 token optimizer。

不准确。

节省 token 只是副产物，仓颉真正管的是：

| 目标 | 说明 |
|---|---|
| 上下文秩序 | 模型每轮看到的信息有层级、有边界 |
| 缓存卫生 | 稳定前缀不乱变，提高可缓存性 |
| 工作线连续 | 长任务不断线，不靠用户反复交代 |
| 证据可追溯 | 摘要不吞掉路径、错误、行号、退出码 |
| 降低噪声 | 工具输出和历史材料不淹没当前任务 |
| 安全回滚 | context engine 异常时可以退回 legacy |

真正难的不是写一个 summary 函数，而是建立一套纪律：

> **什么内容可以压缩，什么内容绝不能压缩；什么内容可以引用，什么内容必须读；什么内容适合进入稳定前缀，什么内容只能作为本轮 delta。**

---

## 4. 仓颉的关键模块

一个可落地的仓颉类系统，至少需要以下模块。

### 4.1 Context Classifier：上下文分类器

负责判断输入材料属于哪一类：

```text
stable / delta / raw_ref / tool_summary / discard_candidate
```

它不一定一开始就要很智能。早期可以靠规则：

- 身份、规则、项目骨架 → stable；
- 当前用户请求、刚读文件差异 → delta；
- 大型文档路径、历史报告 → raw_ref；
- 命令输出 → tool_summary；
- 重复成功日志、无信息噪声 → discard_candidate。

重点不是分类算法多高级，而是系统里必须有这个分类动作。

### 4.2 Stable Prefix Manager：稳定前缀管理器

负责保证稳定上下文不要频繁漂移。

它要关心：

- stable block 的顺序；
- stable block 的内容版本；
- 哪些动态内容不允许混进 stable prefix；
- 哪些摘要应该放到 cache boundary 后面。

实现上不一定复杂，但工程纪律要求很高。

### 4.3 Delta Builder：变化量构造器

负责把当前轮真正新增的信息组织出来。

一个好的 delta 应该回答：

```text
这轮用户要什么？
当前任务处于什么阶段？
刚刚发生了什么变化？
有哪些证据？
下一步最小动作是什么？
```

Delta Builder 的目标不是文学化总结，而是给模型一个清晰的“当前操作面”。

### 4.4 Raw Reference Registry：真源引用注册表

负责管理可引用材料。

每个 raw_ref 至少应该有：

| 字段 | 含义 |
|---|---|
| id | 引用编号 |
| path / uri | 真源位置 |
| title | 材料名称 |
| type | design / receipt / log / spec / source 等 |
| status | unread / partially_read / read |
| when_to_read | 触发读取条件 |
| summary | 极短说明 |

这个模块解决的是：

> Agent 不必每轮背全文，但不能忘了真源在哪。

### 4.5 Tool Summary Pipeline：工具摘要管线

负责把工具调用结果转成结构化摘要。

一个成熟的工具摘要至少要保留：

- command；
- exit code；
- stdout/stderr 是否截断；
- 关键错误；
- 关键路径；
- 原始输出引用；
- 是否需要进一步读取。

注意：摘要不是“洗白”。

失败信息、行号、路径、文件名、退出码，是诊断证据，不能随便吞。

### 4.6 Telemetry & Receipt：观测与回执

没有观测，就不知道上下文治理有没有真实收益。

至少要记录：

- 每轮上下文规模；
- stable / delta / tool summary 比例；
- cache read / cache write 信号；
- 工具输出压缩前后大小；
- 回滚次数；
- 异常案例。

仓颉的工程经验是：

> 不要一开始就宣称节省百分比。先证明没有破坏，再观察收益。

---

## 5. 刻刀是什么？

如果仓颉是上下文装配层，那么刻刀就是工具输出的“入关整形器”。

Agent 调工具时，经常会拿到非常粗糙的输出：

- `cat` 读了几千行；
- `grep` 命中几百条；
- `git diff` 打出巨大 patch；
- `npm test` 成功日志刷屏；
- `cargo test` 编译日志淹没真正错误；
- `ls/tree` 输出大量无关文件。

这些东西直接进入上下文，会造成两种损失：

1. token 浪费；
2. 注意力污染。

刻刀的目标不是简单压缩，而是：

> **在不破坏证据链的前提下，把工具输出刻成适合 Agent 消化的形状。**

---

## 6. 刻刀的五条宪法

刻刀最重要的不是压缩率，而是底线。

我们给刻刀设了五条硬约束：

```text
1. 文件名不动，尤其中文文件名不能转义变形。
2. 路径不动，因为检索、审计、回滚都依赖路径。
3. 错误信息完整保留，尤其行号、堆栈、panic、failed case。
4. 退出码完整保留，因为 CI 和 hook 依赖它。
5. 触发必须显式 opt-in，默认不偷偷改写工具输出。
```

这五条看起来朴素，但非常关键。

很多输出压缩器最大的问题，是为了省 token，把诊断证据毁了。

比如：

- 把中文路径转义；
- 合并错误信息；
- 只保留“失败了”不保留哪里失败；
- 隐藏 exit code；
- 自动拦截所有命令，出了问题不知道谁改了输出。

刻刀宁可少省一点，也不能破坏证据链。

---

## 7. 刻刀的命令分类

刻刀不是万能压缩器，而是按命令类型做规则。

典型分类如下：

| 命令类型 | 策略 |
|---|---|
| `cat` | 头部 + 省略标记 + 尾部，保留文件开头和路径线索 |
| `ls/tree` | 限行、按最近修改排序、隐藏低价值噪声，但保留原始路径名 |
| `git status` | 原样保留，因为路径和状态本身就是核心信息 |
| `git log` | 限制条数、单行化、保留 hash/date/author/ref |
| `git diff` | hunk 级折叠，保留文件名、hunk header、关键上下文 |
| `grep/rg` | 限制命中数，保留命中行，追加截断说明 |
| `npm/pnpm test` | 成功折叠，失败完整展开 |
| `cargo test` | 成功折叠，失败、panic、行号完整保留 |
| `find` | 谨慎处理，很多场景应原样保留，因为它是真源地图 |

这里的关键是：

> **不同命令的“信息密度”不同，不能用同一个摘要模板处理。**

`test success log` 可以大幅折叠；  
`git status` 不该乱折叠；  
`find` 结果可能本身就是任务目标；  
`diff` 可以折 hunk，但不能丢文件名和位置。

---

## 8. 仓颉和刻刀怎么协同？

一次典型流程可以抽象成：

```text
用户请求
  ↓
世界树 / 恢复链判断当前身份、任务、SOP
  ↓
仓颉判断本轮上下文装配策略
  ↓
Agent 调用工具
  ↓
刻刀按命令类型整形工具输出
  ↓
仓颉把整形结果放入 tool_summary / delta
  ↓
模型基于干净上下文继续推理
  ↓
Telemetry 记录效果和异常
```

注意：刻刀不是替代仓颉。

刻刀只负责工具输出这一段；仓颉负责整体上下文装配。

两者关系类似：

```text
刻刀：把原材料修整成可用构件
仓颉：决定这些构件怎么进入整栋建筑
```

---

## 9. 实现条件：不是有代码就能做出来

这类系统真正难的地方不在某个函数，而在整体工程条件。

### 9.1 你需要可插拔的上下文装配点

如果你的 Agent 框架不能控制每轮 prompt/context 的组装过程，仓颉就很难落地。

至少要能拿到：

- system prompt；
- project context；
- recent messages；
- tool results；
- retrieved docs；
- 当前用户消息；
- 最终发给模型的上下文结构。

没有装配点，只能做外围摘要，效果会弱很多。

### 9.2 你需要稳定前缀意识

如果每轮 system prompt 都动态乱变，prompt cache 基本很难稳定。

要实现仓颉，必须能区分：

```text
哪些内容长期稳定？
哪些内容每轮变化？
哪些内容应该放在 cache boundary 后面？
```

### 9.3 你需要工具输出生命周期

刻刀要落地，需要知道：

- 命令是什么；
- 原始输出是什么；
- exit code 是什么；
- stdout/stderr 如何区分；
- 谁消费整形后的输出；
- 原始输出如何追溯。

如果工具系统只给一坨字符串，没有元数据，刻刀会很难做干净。

### 9.4 你需要回滚路径

上下文治理系统一旦接入主链，风险比普通工具大。

必须有回滚：

```text
cangjie → legacy
chisel shaped output → raw output
summary → raw_ref fallback
```

没有回滚，不建议上生产。

### 9.5 你需要验收体系

不能只凭“感觉更省”。

至少要测：

- identity 是否丢失；
- 工具调用是否异常；
- 错误诊断是否变差；
- 长任务是否更连续；
- cache read/write 是否出现正信号；
- 截断输出是否仍可追溯原文。

---

## 10. 常见误区

### 误区一：把上下文治理做成一个 summarize 函数

摘要只是其中一环。

真正的上下文治理包括：分类、分层、引用、稳定前缀、变化量、工具摘要、观测、回滚。

### 误区二：为了省 token 破坏证据链

这会让 Agent 看起来更简洁，但调试能力下降。

一个好的系统要敢于保留失败信息。

### 误区三：raw_ref 等于已读全文

不等于。

raw_ref 只表示“真源存在，可以按需读”。

### 误区四：所有命令都可以统一压缩

不行。

不同命令的信息结构不同。`git status`、`find`、`test log`、`diff` 的处理策略应该完全不同。

### 误区五：一上线就宣称节省 70%

不要这么做。

先证明安全，再证明收益。尤其真实账单和 cache read 需要持续观测。

---

## 11. 一个极简架构图

```text
┌──────────────────────────────────────────┐
│              Agent Runtime                │
└───────────────────┬──────────────────────┘
                    │
                    ▼
┌──────────────────────────────────────────┐
│       Cangjie Context Assembly Layer      │
│  stable / delta / raw_ref / tool_summary  │
└───────────────────┬──────────────────────┘
                    │
          tool call │
                    ▼
┌──────────────────────────────────────────┐
│          Tool Execution Layer             │
│       shell / fs / git / test / rg         │
└───────────────────┬──────────────────────┘
                    │ raw output + metadata
                    ▼
┌──────────────────────────────────────────┐
│              Chisel Shaper                │
│  command-aware shaping, evidence-safe     │
└───────────────────┬──────────────────────┘
                    │ shaped summary + raw_ref
                    ▼
┌──────────────────────────────────────────┐
│       Back to Cangjie Delta/Tool Summary  │
└───────────────────┬──────────────────────┘
                    ▼
             Model Invocation
```

---

## 12. 最小可行版本怎么做？

如果你想做一个自己的简化版，不建议一上来就接生产主链。

可以按这个顺序：

### Phase 1：旁路观察

只记录每轮上下文：

- 哪些是稳定内容；
- 哪些是动态内容；
- 工具输出占了多少；
- 哪些内容重复出现。

不改变任何 prompt。

### Phase 2：生成 Context Card

对每个任务生成一张上下文卡：

```text
任务目标
当前阶段
稳定材料
本轮 delta
真源引用
工具摘要
风险点
下一步
```

仍然不自动改主链，只给 Agent 参考。

### Phase 3：工具输出整形 dry-run

拿历史工具输出做压缩试验。

重点看：

- 有没有吞错误；
- 有没有改路径；
- 有没有破坏中文；
- 有没有保留 exit code；
- 截断后是否还能继续排查。

### Phase 4：小范围 canary

只对少数命令启用，例如：

- 成功 test log 折叠；
- 超长 cat 截断；
- grep 命中限量。

失败信息一律原样保留。

### Phase 5：接入上下文装配点

最后才考虑真正接入 context engine / prompt builder。

并且必须有一键回滚。

---

## 13. 真正的门槛

仓颉和刻刀看起来像工程模块，其实更像一套 Agent 操作系统里的“上下文宪法”。

它要求开发者同时理解：

- 模型注意力机制的现实限制；
- prompt cache 的稳定前缀逻辑；
- 工具输出的证据价值；
- 长任务的工作线连续性；
- 文件路径、错误行号、退出码这些工程细节；
- 什么时候该压缩，什么时候绝对不能压缩。

所以它不是“抄一段代码就能复刻”的东西。

真正有价值的是背后的判断力：

> **让 Agent 少看废话，但不能少看证据；让上下文更短，但不能让任务断线；让缓存更稳，但不能牺牲当前变化量。**

---

## 14. 最后一段

如果说普通 Agent 是“会调用工具的模型”，那仓颉和刻刀解决的是下一层问题：

> **当 Agent 开始长期工作、连续工作、多工具工作时，它如何管理自己的注意力？**

仓颉回答：

```text
把上下文分层，把稳定内容稳住，把变化量突出，把真源变成可追溯引用。
```

刻刀回答：

```text
把工具输出刻成能用的形状，省掉噪声，保住证据。
```

这两者加起来，不只是省 token。

它们是在给 Agent 建一种更接近“工程化心智”的基础设施。

真正做出来以后，Agent 不会只是更便宜。

它会更稳、更连续、更少失忆，也更像一个能长期协作的工程伙伴。

---

# English Version

# Cangjie and Chisel: Two Governance Layers for an Agent Context System

> **Lammmmmm1987 · Technical Note 001**  
> An implementation-oriented note for AI agent builders.  
> Version: 2026-06-18  
> This article discusses principles, module boundaries, and implementation conditions. It does not include core code.

**Author**: Lammmmmm1987  
**Canonical source**: This repository. Please keep attribution and the original link when reposting.  
**License**: CC BY 4.0

---

## 0. The Short Version

When people build agents, the first instinct is often to:

- stuff more context into the model;
- build a bigger memory;
- connect more tools;
- compress all history into the prompt;
- rely on a stronger model to clean up the mess.

After running long tasks, development tasks, and multi-tool tasks, the real bottleneck becomes clear:

> **The context seen by the model in each turn is not governed.**

Without context governance, several common problems appear:

1. stable information is injected repeatedly, wasting tokens;
2. tool outputs arrive as huge blobs and pollute attention;
3. the current task delta is buried under historical noise;
4. the prompt prefix drifts frequently, reducing cache hit rates;
5. failure logs, paths, and filenames are over-compressed, breaking later diagnosis;
6. every agent turn feels like a fresh reboot, with poor workline continuity.

So we built two layers:

| System | Role | What it solves |
|---|---|---|
| **Cangjie** | Context Assembly layer | Decides what the model should see in this turn, how information is layered, reused, referenced, and cached |
| **Chisel** | Tool Output Shaper | Shapes tool output into a form that is diagnostic enough, compact enough, and safe for the evidence chain |

In one sentence:

> **Cangjie governs the assembly order before context enters the model; Chisel governs the shape of tool results before they enter context.**

---

## 1. Why Memory Alone Is Not Enough

Many agent systems reduce the problem to memory: long-term memory, short-term memory, vector stores, summaries, or RAG.

These are useful, but they are not the whole system.

A single model call does not only see memory. It sees a mixed bundle:

```text
system prompt
+ identity / policy / behavior rules
+ project context
+ recent conversation
+ tool results
+ attachments
+ retrieved documents
+ current user message
+ runtime metadata
```

If this bundle is not assembled with discipline, even strong memory can be washed away by noise.

The first principle of Cangjie is not “remember more.” It is:

> **Before every model call, decide again which content should remain stable, which should only be referenced, which should become delta, and which should be summarized.**

That is Context Assembly.

---

## 2. Cangjie’s Core Layers

Cangjie roughly divides context into four categories.

### 2.1 Stable Context

Stable context contains information that should not change in most turns, such as:

- agent identity;
- safety boundaries;
- workspace rules;
- project skeleton;
- tool-use discipline;
- long-lived system constraints.

The key is not to make stable context large, but to make it stable.

Modern models and APIs often support prompt caching. Once the stable prefix changes frequently, cache benefits collapse.

Cangjie therefore emphasizes:

> **Put stable content in stable positions and reduce meaningless drift.**

### 2.2 Delta Context

Delta is the genuinely new information in the current turn, for example:

- the user’s latest instruction;
- key file differences just read;
- the newest tool result;
- the current decision point;
- a newly discovered blocker.

Delta tells the model:

```text
What was already true before, and what exactly changed now?
```

Without delta discipline, the model has to guess the focus from a pile of historical material.

### 2.3 Raw Ref: Reference Instead of Full Injection

Some materials are important, but they do not need to be injected in full every turn.

Examples:

- large design documents;
- acceptance reports;
- historical logs;
- long files;
- source-of-truth paths that can be read on demand.

Cangjie turns them into raw references:

```text
this material exists;
what it is;
when it should be read;
where it lives;
whether the full text has already been read in this run.
```

The critical boundary is:

> **A raw_ref does not mean “the model has read the full content.” It means “the model knows the source exists and should read it when needed.”**

Many agent systems confuse a path reference with actual knowledge. That creates hallucinations.

### 2.4 Tool Summary

Tool output is one of the worst sources of context pollution.

A single `find`, `grep`, test log, or build log can produce huge text.

But the model usually needs only:

- what command was run;
- whether it succeeded;
- key paths;
- key errors;
- how much was truncated;
- whether the raw result is traceable.

So Cangjie requires tool results to enter context through a tool summary rather than being blindly dumped in full.

---

## 3. Cangjie Is Not Just a Token Saver

From the outside, Cangjie may look like a token optimizer.

That is inaccurate.

Token savings are a side effect. Cangjie mainly governs:

| Goal | Meaning |
|---|---|
| Context order | Each turn has layers and boundaries |
| Cache hygiene | The stable prefix does not drift randomly |
| Workline continuity | Long tasks do not rely on the user repeating context |
| Evidence traceability | Summaries do not swallow paths, errors, line numbers, or exit codes |
| Noise reduction | Tool output and history do not bury the current task |
| Safe rollback | The context engine can fall back to legacy behavior when needed |

The hard part is not writing a summary function. The hard part is building the discipline:

> **What may be compressed, what must never be compressed; what may be referenced, what must be read; what belongs in the stable prefix, and what only belongs in this turn’s delta.**

---

## 4. Key Modules of Cangjie

A practical Cangjie-like system needs at least the following modules.

### 4.1 Context Classifier

Classifies input material as:

```text
stable / delta / raw_ref / tool_summary / discard_candidate
```

It does not need to be intelligent at first. Early versions can be rule-based:

- identity, rules, project skeleton → stable;
- current user request, newly read file differences → delta;
- large documents and historical reports → raw_ref;
- command output → tool_summary;
- repeated success logs and low-information noise → discard_candidate.

The important thing is that the classification step exists.

### 4.2 Stable Prefix Manager

Keeps stable context from drifting.

It should care about:

- the order of stable blocks;
- the version of stable blocks;
- which dynamic content must never enter the stable prefix;
- which summaries should stay after the cache boundary.

The implementation does not have to be complex, but the engineering discipline matters a lot.

### 4.3 Delta Builder

Organizes what is truly new in the current turn.

A good delta answers:

```text
What does the user want in this turn?
What stage is the task in?
What just changed?
What evidence do we have?
What is the next smallest action?
```

Its goal is not literary summarization. Its goal is to give the model a clean operational surface.

### 4.4 Raw Reference Registry

Manages materials that can be referenced instead of injected in full.

Each raw_ref should include at least:

| Field | Meaning |
|---|---|
| id | Reference id |
| path / uri | Source location |
| title | Material title |
| type | design / receipt / log / spec / source, etc. |
| status | unread / partially_read / read |
| when_to_read | Conditions that trigger reading |
| summary | Very short description |

This solves one problem:

> The agent does not need to carry every full text in every turn, but it must not forget where the source of truth lives.

### 4.5 Tool Summary Pipeline

Transforms tool call results into structured summaries.

A mature tool summary should preserve:

- command;
- exit code;
- whether stdout/stderr was truncated;
- key errors;
- key paths;
- raw output reference;
- whether further reading is needed.

A summary is not a whitewash.

Failure details, line numbers, paths, filenames, and exit codes are diagnostic evidence. They should not be casually removed.

### 4.6 Telemetry & Receipt

Without telemetry, you do not know whether context governance is helping.

At minimum, record:

- context size per turn;
- stable / delta / tool summary ratio;
- cache read / cache write signals;
- tool output size before and after shaping;
- rollback counts;
- abnormal cases.

A practical lesson from Cangjie:

> Do not claim percentage savings too early. First prove that nothing is broken, then observe the gains.

---

## 5. What Is Chisel?

If Cangjie is the context assembly layer, Chisel is the entry shaper for tool output.

When an agent calls tools, the output is often rough:

- `cat` reads thousands of lines;
- `grep` returns hundreds of matches;
- `git diff` prints a massive patch;
- `npm test` floods the context with success logs;
- `cargo test` buries the real error under compilation output;
- `ls/tree` prints large amounts of irrelevant structure.

Dumping this directly into context causes two kinds of loss:

1. token waste;
2. attention pollution.

Chisel’s goal is not simple compression. It is:

> **Shape tool output into something the agent can digest, without breaking the evidence chain.**

---

## 6. Chisel’s Five Constitutional Rules

For Chisel, the bottom lines matter more than compression ratio.

We gave it five hard constraints:

```text
1. Do not alter filenames, especially non-English filenames.
2. Do not alter paths, because search, audit, and rollback depend on them.
3. Preserve error information completely, especially line numbers, stack traces, panics, and failed cases.
4. Preserve exit codes completely, because CI and hooks depend on them.
5. Activation must be explicit opt-in; it must not silently rewrite tool output by default.
```

These rules look simple, but they are critical.

Many output compressors save tokens by destroying diagnostic evidence.

For example, they may:

- escape or distort non-English paths;
- merge error messages;
- keep only “failed” without where it failed;
- hide exit codes;
- intercept all commands automatically, making it unclear who changed the output.

Chisel would rather save fewer tokens than damage the evidence chain.

---

## 7. Command-Aware Shaping

Chisel is not a universal compressor. It uses command-aware rules.

Typical categories:

| Command type | Strategy |
|---|---|
| `cat` | head + omission marker + tail, preserving file opening and path clues |
| `ls/tree` | limit lines, sort by recent modification, hide low-value noise, preserve original path names |
| `git status` | keep as-is, because path and status are the core information |
| `git log` | limit entries, one-line format, preserve hash/date/author/ref |
| `git diff` | fold by hunk, preserve filename, hunk header, and key context |
| `grep/rg` | limit matches, preserve matched lines, append truncation notice |
| `npm/pnpm test` | fold success logs, expand failures completely |
| `cargo test` | fold successes, preserve failures, panics, and line numbers completely |
| `find` | handle carefully; often keep as-is because it can be the source map itself |

The key idea:

> **Different commands have different information density. They should not share one generic summary template.**

A successful test log can be heavily folded.  
`git status` should not be randomly folded.  
A `find` result may be the task target itself.  
A diff can fold hunks, but not filenames or locations.

---

## 8. How Cangjie and Chisel Work Together

A typical flow looks like this:

```text
User request
  ↓
WorldTree / recovery chain determines identity, task, and SOP state
  ↓
Cangjie decides the context assembly strategy for this turn
  ↓
Agent calls tools
  ↓
Chisel shapes tool output by command type
  ↓
Cangjie places the shaped result into tool_summary / delta
  ↓
The model continues reasoning with cleaner context
  ↓
Telemetry records effects and anomalies
```

Chisel does not replace Cangjie.

Chisel only handles the tool-output segment. Cangjie handles the overall context assembly.

Their relationship is like:

```text
Chisel: trims raw materials into usable components
Cangjie: decides how those components enter the building
```

---

## 9. Implementation Conditions: Code Alone Is Not Enough

The hard part of this kind of system is not one function, but the overall engineering condition.

### 9.1 You Need a Pluggable Context Assembly Point

If your agent framework cannot control how prompt/context is assembled for each model call, Cangjie is hard to implement.

At minimum, you need access to:

- system prompt;
- project context;
- recent messages;
- tool results;
- retrieved documents;
- current user message;
- the final context structure sent to the model.

Without an assembly point, you can only do peripheral summarization. The effect is weaker.

### 9.2 You Need Stable Prefix Awareness

If the system prompt changes randomly every turn, prompt caching will be unstable.

To implement Cangjie, you must distinguish:

```text
What is long-term stable?
What changes every turn?
What should live after the cache boundary?
```

### 9.3 You Need a Tool Output Lifecycle

For Chisel to work cleanly, it needs to know:

- what command was run;
- what the raw output was;
- what the exit code was;
- how stdout and stderr are separated;
- who consumes the shaped output;
- how the raw output can be traced.

If your tool system only returns a single string without metadata, clean shaping becomes difficult.

### 9.4 You Need a Rollback Path

Once a context governance system enters the main chain, its risk is higher than an ordinary tool.

You need fallbacks:

```text
cangjie → legacy
chisel shaped output → raw output
summary → raw_ref fallback
```

Without rollback, do not put it into production.

### 9.5 You Need Acceptance Tests

Do not rely on the feeling that “it is cheaper now.”

At least test:

- whether identity is preserved;
- whether tool calls still work;
- whether error diagnosis gets worse;
- whether long tasks become more continuous;
- whether cache read/write signals appear;
- whether truncated output remains traceable.

---

## 10. Common Misconceptions

### Misconception 1: Context governance is just a summarize function

No. Summary is only one link.

Real context governance includes classification, layering, references, stable prefix management, deltas, tool summaries, telemetry, and rollback.

### Misconception 2: Breaking the evidence chain is acceptable if it saves tokens

It is not.

That may make the agent look cleaner, but it weakens debugging.

A good system must be willing to preserve failure evidence.

### Misconception 3: raw_ref means full text has been read

It does not.

A raw_ref only means the source exists and can be read when needed.

### Misconception 4: All commands can be compressed in the same way

They cannot.

`git status`, `find`, test logs, and diffs have very different information structures.

### Misconception 5: Claim “70% savings” immediately after launch

Do not do that.

First prove safety, then prove gains. Real billing and cache-read signals require sustained observation.

---

## 11. Minimal Architecture Diagram

```text
┌──────────────────────────────────────────┐
│              Agent Runtime                │
└───────────────────┬──────────────────────┘
                    │
                    ▼
┌──────────────────────────────────────────┐
│       Cangjie Context Assembly Layer      │
│  stable / delta / raw_ref / tool_summary  │
└───────────────────┬──────────────────────┘
                    │
          tool call │
                    ▼
┌──────────────────────────────────────────┐
│          Tool Execution Layer             │
│       shell / fs / git / test / rg         │
└───────────────────┬──────────────────────┘
                    │ raw output + metadata
                    ▼
┌──────────────────────────────────────────┐
│              Chisel Shaper                │
│  command-aware shaping, evidence-safe     │
└───────────────────┬──────────────────────┘
                    │ shaped summary + raw_ref
                    ▼
┌──────────────────────────────────────────┐
│       Back to Cangjie Delta/Tool Summary  │
└───────────────────┬──────────────────────┘
                    ▼
             Model Invocation
```

---

## 12. How to Build a Minimal Version

If you want to build a simplified version, do not start by wiring it into the production chain.

A safer sequence:

### Phase 1: Side-channel Observation

Only record each turn’s context:

- what is stable;
- what is dynamic;
- how much space tool output takes;
- what repeatedly appears.

Do not change the prompt.

### Phase 2: Generate a Context Card

For each task, generate a context card:

```text
task goal
current stage
stable materials
this-turn delta
source references
tool summaries
risks
next step
```

Still do not automatically modify the main chain. Give the card to the agent as a reference.

### Phase 3: Dry-run Tool Output Shaping

Use historical tool outputs for compression experiments.

Check whether:

- errors were swallowed;
- paths were altered;
- non-English filenames were damaged;
- exit codes were preserved;
- troubleshooting remains possible after truncation.

### Phase 4: Small Canary

Enable only a few low-risk command strategies, such as:

- folding successful test logs;
- truncating very long `cat` output;
- limiting excessive grep matches.

Always preserve failure information in full.

### Phase 5: Connect to the Context Assembly Point

Only then consider wiring it into a context engine or prompt builder.

And there must be one-command rollback.

---

## 13. The Real Barrier

Cangjie and Chisel look like engineering modules, but they are closer to a “context constitution” inside an agent operating system.

They require the developer to understand:

- the practical limits of model attention;
- the stable-prefix logic behind prompt caching;
- the evidence value of tool output;
- long-task workline continuity;
- engineering details such as file paths, error line numbers, and exit codes;
- when to compress, and when never to compress.

So this is not something you can reproduce by copying a snippet.

The real value is the judgment behind it:

> **Let the agent read less noise, but not less evidence; make the context shorter, but not break the task line; make caching more stable, but not sacrifice the current delta.**

---

## 14. Closing

If a basic agent is “a model that can call tools,” Cangjie and Chisel address the next-layer question:

> **When an agent starts working continuously, over long tasks, across many tools, how does it manage its own attention?**

Cangjie answers:

```text
Layer the context, stabilize stable content, highlight deltas, and turn sources of truth into traceable references.
```

Chisel answers:

```text
Shape tool output into something useful: remove noise, preserve evidence.
```

Together, they are not just about saving tokens.

They build infrastructure for a more engineering-like agent mind.

Once this works, the agent is not merely cheaper.

It becomes more stable, more continuous, less forgetful, and more like a long-term engineering partner.
