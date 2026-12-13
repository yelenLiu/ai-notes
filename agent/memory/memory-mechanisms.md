# 主流 AI Agent 的记忆机制与设计取舍

这篇笔记讨论 Claude Code、Codex、GitHub Copilot 和 OpenClaw 如何管理跨会话记忆。一次任务结束后，Agent 会留下哪些信息？新会话何时能看到这些记忆？哪些内容由系统自动注入，哪些要靠模型主动查找？如果记忆过期了，谁负责发现和纠正？

这里的“注入”指系统把已有记忆放进模型本次可见的上下文。“按需读取”指模型根据当前任务，主动调用工具获取更多细节。前者由系统决定带入哪些信息，后者由模型决定是否值得继续查。

## 四种记忆架构概览

下表列出各家开启记忆功能后的主要读取路径。

| Agent | 自动进入上下文的内容 | 模型还可以主动获取什么 |
|---|---|---|
| Claude Code | 会话开始时加载项目记忆索引 | 索引指向的主题笔记 |
| Codex 本地记忆 V2 | 会话开始时加载跨任务总摘要 | 某次会话的操作过程、证据和未完成事项 |
| GitHub Copilot | 发送请求时，系统选出部分仓库事实和个人偏好 | 仓库事实所引用的当前分支代码 |
| OpenClaw | 启动时加载常驻文件，部分请求还会触发额外召回 | 从已索引的笔记和日志中搜索片段、读取原文 |

## 一、Claude Code 与 Codex 的两层记忆架构

两者都把记忆分成两层。第一层随会话加载，第二层由模型按需读取。Claude Code 的第一层主要回答“哪些主题有笔记”，Codex 的第一层还会直接给出偏好、经验和近期任务的结论。

### Claude Code 的项目索引与主题笔记

[Auto Memory](https://code.claude.com/docs/en/memory#auto-memory) 在常规本地会话中默认开启。团队维护的 `CLAUDE.md` 保存工作约定，Claude 自己积累的笔记则保存在本机的 `~/.claude/projects/<project>/memory/`。同一 Git 仓库的多个工作树默认共用这个目录。

```mermaid
flowchart TD
    A["工作中发现可复用的信息"] --> B["Claude 写入或更新主题笔记"]
    B --> C["在 MEMORY.md 维护一行索引"]
    C --> D["新会话自动加载索引开头"]
    D --> E{"当前任务需要相关细节吗？"}
    E -->|需要| F["用文件工具读取主题笔记"]
    E -->|不需要| G["继续任务"]
    F --> G
```

Claude 在工作中自行判断哪些信息值得留下，一场会话也可能不写任何笔记。笔记按内容分为用户背景与偏好（user）、用户反馈（feedback）、项目背景与决策（project）、外部资料入口（reference）。已经写入 `CLAUDE.md` 的约定，以及能从代码库直接推导的路径、架构和调试方法，通常会跳过。

**会话开始时，系统只加载索引的开头。** 具体上限是 `MEMORY.md` 的前 200 行或 25 KB，以先达到的限制为准。每行索引指向一份主题文件。模型根据当前任务和索引描述决定是否打开文件，主题正文到这一步才进入上下文。

Claude 写完索引后，系统检查长度。接近上限时，系统会提醒 Claude 精简索引、合并或删除旧条目。即使超限，写入仍能成功，但下次启动看不到超出的部分。清理旧对话不会连带清理笔记，用户可以通过 `/memory` 查看和修改。

用 Markdown 管理项目记忆，用户能直接检查和修订原文，模型也能用普通文件工具读取。主要限制在索引上。即使主题笔记完整准确，索引漏掉了适用条件，模型也可能跳过它。多个工作树共享记忆时，分支特有的结论还需要注明范围。

### Codex V2 的会话摘要与后台整合

[Codex 本地记忆](https://developers.openai.com/codex/memories/)默认关闭。开启后，可以分别控制当前会话是否使用已有记忆、是否参与后续记忆生成。V2 的主要文件位于 `$CODEX_HOME/memories_v2/`，其中 `memory_summary.md` 保存总摘要，`rollout_summaries/` 保存单次会话摘要。

主会话启动时，Codex 可以一边读取已有总摘要，一边在后台整理历史会话。**当前任务不必等待后台整理完成，上一场对话也可能还没写进摘要。**

```mermaid
flowchart TD
    A["主会话启动"] --> B["当前任务读取已有总摘要"]
    A --> C["后台筛选历史会话"]
    B --> D["将摘要和读取指引加入上下文"]
    D --> E["必要时回查单次会话摘要"]
    C --> F["逐个提取会话摘要"]
    F --> G["筛选并跨会话整合"]
    G --> H["更新总摘要，供后续会话读取"]
```

[后台整理任务](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/memories/write/src/start.rs)由符合条件的主会话触发，临时会话和子 Agent 会话不会触发这项任务。处理过程分两个阶段。

1. [逐会话提取](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/memories/write/templates/memories/stage_one_system_v2.md)。后台跳过仍在进行或刚结束的会话，并行处理符合条件的记录。摘要按任务保留用户要求、操作过程、验证结果和未完成事项。对后续任务有用的文件路径、命令和报错可以原样保留，没有可复用信息时允许返回空结果。
2. [跨会话整合](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/memories/write/src/phase2.rs)。程序先排除长期未使用的材料，再按[使用次数和最近使用时间](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/memories/README.md)筛选。材料未变且已有产物通过检查时，可以跳过整理。需要更新时，由专门的 Agent 对照来源修订总摘要。

[整合提示词](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/memories/write/templates/memories/consolidation_v2.md)明确区分单次要求和长期偏好。单次要求随任务保存。只有用户明确设为默认做法，或多个任务提供一致证据时，才写进长期偏好。来源被删除后，仅靠该来源支撑的结论也要移除。

允许读取且摘要非空时，Codex 把摘要和读取指引加入[会话的开发者指令](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/ext/memories/src/extension.rs)。整合提示词要求将总摘要控制在 1 万字节以内（UTF-8），[读取代码](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/ext/memories/src/prompts.rs)还会按 [2,500 token 的预算](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/ext/memories/src/lib.rs)截断。前者约束生成，后者约束实际注入。

总摘要按项目、日期提供任务线索和文件路径。[读取指引](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/ext/memories/templates/memories/read_path_v2.md)要求模型在历史证据、先后顺序或不确定性可能改变判断时，才回查对应的会话摘要。缺少明确路径时可以选择性搜索。启用专用记忆工具后，这版[本地搜索实现](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/ext/memories/src/local/search.rs)支持按文本匹配并返回命中行附近的内容。

两种架构对路径、命令等具体信息的取舍尤其明显。Claude Code 倾向于从当前代码重新获取，减少需要同步维护的副本。Codex 可以把查找过程留在会话摘要里，便于追溯当时的依据。代价是后台整理有延迟，经过两轮提炼，影响判断的细节也可能丢失。

## 二、Copilot 与 OpenClaw 如何按请求选择记忆

Copilot 将筛选和核验分开。系统先挑选记忆，模型再对照当前代码核验仓库事实。OpenClaw 将自动召回和主动搜索分开，允许模型搜索比自动注入范围更广的资料。

### GitHub Copilot 的仓库事实与代码核验

[Copilot Memory](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory) 在交互中积累两类信息。个人偏好跟随用户跨仓库使用。仓库事实限定在单个仓库，符合权限要求的协作者可以共享，编程阶段记录的经验也能在代码审查时复用。

```mermaid
flowchart TD
    A["工作中发现仓库事实"] --> B["保存结论、代码出处与记录理由"]
    B --> C["系统筛选部分记忆，随请求提供给模型"]
    C --> D["使用前核对当前分支的代码"]
    D --> E["验证通过，可投赞成票"]
    D --> F["发现错误，可投反对票"]
    E --> G["重置有效期，提高后续入选机会"]
    F --> H["累计到阈值后停用"]
```

[GitHub 公布的仓库事实结构](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/)包括主题、结论、代码出处和记录理由。系统只把部分记忆随提示发送给模型，获得赞成票的条目更容易入选。公开文档没有给出完整的候选排序算法或每次注入的固定条数。

**核验发生在记忆进入上下文之后。** 对于仓库事实，Copilot 在采纳之前需要对照当前分支检查引用的代码。投票由 Copilot 自动完成。仓库事实默认 90 天到期，组织或企业可调整期限。取出记忆不会续期，投赞成票才会重置有效期。

公开预览中的 [Copilot Dreaming](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-dreaming) 还可以在后台分析符合条件的会话和审查反馈，自动增删、修订记忆。涉及版本库中的指令文件或技能时，它通过拉取请求提交修改，由维护者审核。普通记忆功能不依赖 Dreaming。

代码出处让不同会话可以复核同一结论，尤其适合分支之间存在差异的仓库。核验需要额外读取代码。即使模型最终否定了某条记忆，它也已占用了上下文。引用只覆盖部分结论时，模型仍可能漏掉已经变化的条件。

### OpenClaw 的分层文件与混合检索

[OpenClaw 内置记忆引擎](https://docs.openclaw.ai/concepts/memory)将内容保存在工作区的 Markdown 文件中，再为搜索建立索引。它与 Claude Code 都有 `MEMORY.md`，但这里存放的是长期记忆正文。

| 文件 | 保存内容 | 自动加载时机 |
|---|---|---|
| `USER.md` | 稳定偏好和沟通方式 | 会话开始时 |
| `MEMORY.md` | 整理后的长期事实和决策 | 会话开始时 |
| `memory/YYYY-MM-DD.md` | 日常观察、工作记录和会话细节 | 单独执行 `/new` 或 `/reset` 时加载今天和昨天的日志 |

Agent 可以在工作中直接写入文件。默认开启的[压缩前记忆保存](https://docs.openclaw.ai/concepts/memory#automatic-memory-flush)还会在对话即将压缩时安排一次静默操作，提醒模型把重要信息追加到当天的日志。内置文件写入需要工作区可写，触发这一步也不保证一定产生记录。

定期运行的 [Dreaming](https://docs.openclaw.ai/concepts/dreaming) 负责从近期材料中提炼长期记忆。Light 汇集并去重日志、召回记录和可用的会话材料。REM 提取反复出现的主题。Deep 根据评分、召回次数和查询多样性筛选候选，复核原始记录后，决定新增、合并或替换哪些条目。三个阶段里只有 Deep 会更新 `MEMORY.md`。新写入的长期条目还会附带触发短语和重要性信息，供后续召回使用。

启动时加载的文件、收到消息后触发的记录，以及模型主动搜索到的片段，分别在三个时点进入上下文。

```mermaid
flowchart TD
    A["会话启动"] --> B["加载用户偏好与长期事实"]
    C["收到符合条件的消息"] --> D["比对可信条目的触发短语"]
    D --> E["强匹配时额外注入最多 3 条"]
    B --> F["模型结合当前任务判断信息是否足够"]
    E --> F
    F -->|足够| G["直接处理任务"]
    F -->|缺少信息| H["memory_search 检索片段"]
    H --> I["按需用 memory_get 读取原文"]
```

[自动召回](https://docs.openclaw.ai/concepts/memory-search)的候选限于根目录 `MEMORY.md` 和 `USER.md` 中符合条件的可信条目。每日日志不参与这条触发规则，但仍可主动搜索。三条的上限也只适用于这条额外注入路径。

主动搜索时，`memory_search` 在已索引的片段中查找。启用向量模型后，关键词匹配负责精确标识，向量匹配补充语义相近的内容。系统合并候选，结合相关性、时间和重要性排序，再用最大边际相关性（MMR）减少重复。片段缺少上下文时，模型可以用 `memory_get` 按文件和行号继续读。

这套设计能保留大量可检索的历史，又不必在每轮对话中加载全部日志。代价是要同时维护常驻文件、搜索索引和后台整理流程。触发条件过窄时更依赖模型主动查询，过宽时则容易引入无关信息。

## 三、四种设计的取舍

| Agent | 设计侧重与优势 | 主要局限 |
|---|---|---|
| Claude Code | 项目笔记易审阅，按需读取正文 | 索引过长或描述不清时，模型容易漏读笔记 |
| Codex V2 | 总摘要保留跨任务经验，单次摘要提供依据 | 后台整理有延迟，多次提炼可能丢失条件 |
| GitHub Copilot | 共享事实带出处，能在当前分支复核 | 核验依赖模型判断，错误记忆也可能先进入上下文 |
| OpenClaw | 可搜索范围大，自动召回范围可单独限制 | 漏掉记忆时，要分别排查文件、索引、触发规则和模型是否发起查询 |

### 记忆越来越多，哪一部分会增加上下文开销？

Claude Code 增加一份主题笔记，启动时通常只多一行索引。Codex 增加一份会话摘要，只有整合进总摘要的部分才会随新会话加载。OpenClaw 把日志整理进 `MEMORY.md` 后，这条经验就从按需搜索的材料变成了常驻内容。Copilot 的开销则取决于本次请求选中了哪些记忆，以及核验时又读了多少代码。

### 时间、使用次数和核验结果分别影响什么？

Claude Code 清理旧对话时保留笔记。Codex 将长期未用的材料排除在本轮整合之外。OpenClaw 对带日期的日志采用默认 30 天的半衰期，90 天后时间权重剩 1/8，原文仍然可查，长期文件不受这项衰减影响。Copilot 的 90 天则是默认有效期，未经续期的条目会到期。

使用频率可以帮助筛选值得保留的经验，时间权重可以调整结果的顺序。两者都无法证明一条记忆仍然正确。对容易变化的事实，保留可复核的出处，才能让下一个 Agent 在采纳前检查当前代码或环境。

---

资料查阅于 2026 年 12 月 13 日。本文依据产品文档与公开源码分析设计取舍，未做四款产品的同题实测。Codex 以本地记忆 V2 为例，不同客户端和已有配置可能使用其他版本。OpenClaw 以内置记忆引擎为例。
