# 主流 AI Agent 的记忆机制与设计取舍

这篇笔记比较 Claude Code、Codex、GitHub Copilot 和 OpenClaw 如何管理跨会话记忆。一次任务中，哪些信息会被记下来？下一次任务开始时，模型已经看到了什么，还要自己查什么？如果记忆和当前代码冲突，谁来纠正？

## 四种记忆架构概览

系统把已有内容放进模型本次可见的上下文，称为**自动注入**。模型根据任务决定是否打开文件、搜索记录或核对代码，称为**按需读取**。下表比较四款工具启用记忆后的主要读取路径。

| Agent | 自动注入的时机与内容 | 模型接下来能查什么 |
|---|---|---|
| Claude Code | 新会话开始时，加载项目记忆的索引开头 | 按索引打开某一篇主题笔记 |
| Codex 本地记忆 V2 | 组装初始上下文时，加载已有的总摘要 | 回查单次会话摘要中的操作、证据和未完成事项 |
| GitHub Copilot | 处理请求时，选出部分仓库事实和个人偏好 | 对照当前分支的代码，核实仓库事实 |
| OpenClaw | 启动时加载偏好和长期记忆，部分消息还能触发额外注入 | 搜索笔记和日志，按需读取原文 |

回查笔记和会话摘要，能还原当时的判断依据。要确认代码是否依旧如此，还得读当前分支。

## 一、Claude Code 与 Codex 的两层记忆架构

两者都把详细记录留在文件里。区别在于，模型刚开始工作时，Claude Code 先告诉它“哪篇笔记可能有用”，Codex 的总摘要还会告诉它“上次得出了什么结论”。

### Claude Code 如何从一行索引找到一篇笔记

Claude Code 有两类容易混淆的文件。开发者在 `CLAUDE.md` 里写项目约定。开启[自动记忆（Auto Memory）](https://code.claude.com/docs/en/memory#auto-memory)后，Claude 还会在工作中自行记笔记，用 `MEMORY.md` 给这些笔记编索引。

**哪些信息值得单独记？** 用户的工作偏好、反复纠正过的做法、项目决策的背景，以及外部资料的入口，都可能被记下来。已有项目约定，或能从代码直接查到的目录结构、文件路径，通常会跳过。一次会话可以不产生任何新笔记。

```mermaid
flowchart TD
    A["工作中发现可复用的信息"] --> B["写入或更新主题笔记"]
    B --> C["在 MEMORY.md 维护一行索引"]
    C --> D["新会话加载索引开头"]
    D --> E{"需要这篇笔记的细节吗？"}
    E -->|需要| F["模型用文件工具读取正文"]
    E -->|不需要| G["继续当前任务"]
    F --> G
```

**索引写得好不好，会影响模型是否翻到正文。** 假设有一篇笔记解释测试环境的限制。索引只写“测试说明”，模型做支付联调时未必会打开。写成“支付联调时，哪些回调只能在沙箱验证”，模型还没读正文就能判断这条经验是否适用。

每次启动，[自动加载的范围](https://code.claude.com/docs/en/memory#auto-memory)限于 `MEMORY.md` 的前 200 行或 25 KB，先达到哪个上限就在哪里截断。写入后接近上限，系统会提醒 Claude 精简索引。即使写入成功，超出范围的行在下次启动时也不会自动出现。主题笔记仍在磁盘上。

这些文件默认放在本机的 `~/.claude/projects/<project>/memory/`。同一 Git 仓库的多个工作树共用这个目录，清理旧对话也会保留笔记。用户可以通过 `/memory` 查看和修订。共用目录省去了重复记录，也让适用范围变得重要。只在某个分支成立的做法，最好在索引里就标明分支。

### Codex 什么时候整理历史，什么时候读取摘要

[Codex 本地记忆](https://developers.openai.com/codex/memories/)允许分别控制一段对话能否使用已有记忆、能否为未来的记忆提供材料。V2 在 `$CODEX_HOME/memories_v2/` 下保存两类摘要。总摘要 `memory_summary.md` 供模型快速了解已有经验，`rollout_summaries/` 下的单次会话摘要保留更详细的经过。

**同一会话里再发一条消息，会触发整理吗？** 一次会话可以包含多轮任务。在本文查阅的版本中，处理客户端请求的 Codex 服务端（app-server）会先[判断这条消息是否开启了新一轮](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/app-server/src/request_processors/turn_processor.rs#L839-L876)。

- 上一轮已经结束，这条消息开启了新一轮。即使还在同一个会话里，也会检查能否启动整理。
- 上一轮仍在运行，这条消息只是补充要求。这次就不会从这个入口触发整理。

如果运行环境已配置、记忆功能已开启，服务端就会为普通主会话[启动独立的后台任务](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/memories/write/src/start.rs#L20-L101)。临时会话和子 Agent 会话会跳过这一步。后台还要检查数据库和剩余额度，通过后才会筛选历史记录。

**触发整理和历史会话入选是两件事。** 这一版会[排除当前会话，并按最后更新时间筛选](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/state/src/runtime/memories.rs#L246-L258)。最低闲置时长[默认是 6 小时](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/config/src/types.rs#L56-L65)，可以调整。

假设会话 A 最后一次更新是上午 10 点。10 点 05 分在会话 B 发起任务，即使触发了整理，A 也还太新。到下午 4 点，A 才满足闲置条件。**这 6 小时只决定何时有资格入选。** 什么时候能看到摘要，还取决于下一次筛选何时发生、A 能否通过其他检查，以及有没有值得保留的内容。

```mermaid
flowchart TD
    A["输入开启新一轮"] --> B["检查整理条件"]
    B -->|通过| C["后台筛选历史会话"]
    C --> D["提取单次会话摘要"]
    D -->|需要整合| E["更新磁盘上的总摘要"]
    F["组装初始上下文"] --> G["检查读取开关"]
    G -->|允许| H["读取磁盘上的总摘要"]
    H -->|有内容| I["裁剪并附上读取指引"]
    I --> J["加入开发者指令"]
```

**两条路径通过同一份文件衔接。** 后台负责更新总摘要，当前任务读取文件时无须等待这次整理结束。

Codex [组装初始上下文](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/core/src/session/mod.rs#L5780-L5799)时，会向[记忆扩展](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/ext/memories/src/extension.rs#L46-L106)索取内容。允许读取时，扩展就[打开已有的总摘要](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/ext/memories/src/prompts.rs#L35-L64)，加上如何回查历史的指引，一起放进发给模型的开发者指令。文件读不到或内容为空，就跳过这段指令。

写入和读取各有一道长度限制。[写作指令](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/memories/write/templates/memories/consolidation_v2.md#L23-L27)要求总摘要控制在 1 万个 UTF-8 字节以内。读取代码还会按模型处理文本的单位（token）计算长度，[超过 2,500 个 token 的部分会被截断](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/ext/memories/src/lib.rs#L16)。因此，写在文件里的内容不一定全部进入上下文。

所以，同一会话里再发一条消息，可能触发整理，却不代表模型重新读过总摘要。需要核对当时的报错、操作顺序或用户原话时，模型可以按[读取指引](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/ext/memories/templates/memories/read_path_v2.md#L3-L11)回查对应的单次会话摘要。

**后台怎样把多次经历整理成一条经验？**

1. [逐个提取会话摘要](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/memories/write/templates/memories/stage_one_system_v2.md)。保留用户要求、操作经过、验证结果和未完成事项。关键命令和报错可以原样保留。没有可复用内容时，允许返回空结果。
2. [跨会话整合](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/memories/README.md#L81-L96)。程序排除长期未用的材料，优先选取经常使用、最近使用过的记录。材料没有变化且已有产物通过检查时，可以[跳过重写](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/memories/write/src/phase2.rs#L146-L164)。需要更新时，专门负责整理的 Agent 会对照来源修订总摘要。

[整合指令](https://github.com/openai/codex/blob/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs/memories/write/templates/memories/consolidation_v2.md#L13-L47)还约束了经验的适用范围。“这篇文章先别发布”应当留在这次任务里。只有用户明确设为默认做法，或多次独立任务提供了一致证据，整理时才应归入长期偏好。后续更正优先于早期说法。

Claude Code 的索引只要写清楚“去哪里查”，就能让细节留在上下文之外。Codex 的总摘要直接给出部分结论，省去了回查步骤。代价是经过两次提炼，一条原本只在特定条件下成立的经验，可能丢掉关键限定。

## 二、Copilot 与 OpenClaw 如何按请求选择记忆

即使一条记忆和当前任务相关，它也可能已经过期。GitHub Copilot 对仓库事实多做了一步代码核验。OpenClaw 则把长期保留、自动提供和主动搜索分开处理。一条记录可以搜得到，却从未被系统主动带进对话。

### GitHub Copilot 如何核验一条仓库事实

[Copilot Memory](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory)区分个人偏好和仓库事实。个人偏好可以随用户跨仓库使用。仓库事实只属于一个仓库，符合权限条件的协作者可以共享。写代码时积累的经验，之后做代码审查时也可能用到。

**为什么要保留代码出处？** 假设 Copilot 在一个开发分支上记下“新增接口都要注册到某个文件”，但这次改动最终没有合入主分支。只看这句话，下一次任务很难判断它是否适用。为此，Copilot 在保存仓库事实时，还会[记录结论所依据的代码位置和记录理由](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/)。

```mermaid
flowchart TD
    A["记录仓库事实和代码出处"] --> B["系统选出部分记忆"]
    B --> C["随请求进入模型上下文"]
    C --> D{"当前分支的代码支持结论吗？"}
    D -->|支持| E["可以采纳并投赞成票"]
    D -->|已经失效| F["放弃采纳，可投反对票"]
    E --> G["重置有效期，更容易再次入选"]
    F --> H["反对票达到阈值后停用"]
```

核验发生在**记忆进入上下文之后、采纳结论之前**。系统只挑选部分记忆随请求提供给模型。模型拿到仓库事实后，再去当前分支读取引用的代码。这个顺序能降低沿用旧结论的风险，但无效记忆已经占用了上下文，读代码也有额外开销。引用不完整时，模型仍可能漏掉变化。

[投票和过期](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory#how-memories-are-reinforced-and-retired)由 Copilot 自动处理。仓库事实默认有效期为 90 天，组织或企业可调整。仅仅被检索到不会续期。投赞成票才会重置有效期，同时提高再次入选的机会。反对票达到阈值后，条目会停止使用。

GitHub 另有一项后台整理功能 [Copilot Dreaming](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-dreaming)。它可以根据已同步的会话和代码审查反馈自动增删、修订记忆。涉及仓库内的指令文件或技能时，它会发起拉取请求，维护者合并后才改变文件。前面的逐条核验不依赖这项功能。

### OpenClaw 如何从每日日志中提炼长期记忆

OpenClaw 的内置记忆引擎也使用 `MEMORY.md`。在 Claude Code 里，这个文件告诉模型去哪里找笔记。在 OpenClaw 里，模型打开它就能读到长期保留的事实和决策。

| 工作区文件 | 保存内容 | 何时自动读取 |
|---|---|---|
| `USER.md` | 稳定的用户偏好和沟通方式 | 会话开始时 |
| `MEMORY.md` | 长期事实、决策及简短结论 | 会话开始时，受加载长度限制 |
| `memory/YYYY-MM-DD.md` | 当天的观察、操作和会话细节 | 单独执行 `/new` 或 `/reset` 时，加载今天和昨天的日志 |

**先把信息留下。** Agent 可以在工作中直接写入这些[工作区文件](https://docs.openclaw.ai/concepts/memory#how-it-works)。对话太长时，系统会把前面的内容压缩成摘要。压缩前，OpenClaw 默认会[提醒模型保存重要信息](https://docs.openclaw.ai/concepts/memory#automatic-memory-flush)。这给了模型一次写入日志的机会。工作区不可写或模型没有选出要保存的内容时，压缩仍会继续。

**再决定什么值得长期保留。** OpenClaw 把这项定期整理工作也叫 [Dreaming](https://docs.openclaw.ai/concepts/dreaming#phase-model)。启用定时调度时，内置引擎默认每天凌晨 3 点运行一次，[时间可以配置](https://docs.openclaw.ai/concepts/dreaming#key-defaults)。它借用睡眠阶段的名字，把一次整理分成三个依次执行的步骤。

| 阶段 | 这一步要回答什么 | 处理结果 |
|---|---|---|
| 整理材料（Light，浅睡） | 最近有哪些内容可以考虑保留？ | 汇集日志、近期查到的记录和可用的会话内容，去重后列出候选 |
| 归纳主题（REM，快速眼动睡眠） | 哪些问题或做法反复出现？ | 归纳主题，为下一步给候选记录评分提供线索 |
| 筛选与写入（Deep，深睡） | 哪些记录有足够依据成为长期记忆？ | 检查评分、被查到的次数和不同查询的数量，复核来源后决定新增、合并或替换哪些条目 |

这三步中，**只有最后一步会改写 `MEMORY.md`**。某个主题多次出现，只能增加相关记录入选的机会。比如候选内容来自每日日志，最后复查时发现原文已被删除，这条记录就会被跳过。

**模型什么时候能看到这些记忆？** 除了启动时读取的文件，收到消息后还有两条获取路径。

```mermaid
flowchart TD
    A["收到消息"] --> B{"符合自动召回条件且强匹配？"}
    B -->|是| C["额外提供最多 3 条可信记录"]
    B -->|否| D["模型判断已有信息是否够用"]
    C --> D
    D -->|够用| E["继续任务"]
    D -->|缺少细节| F["用 memory_search 搜索片段"]
    F --> G["按需用 memory_get 读取原文"]
```

- **系统主动提供。** 对符合条件的消息，系统把消息和记录上的触发短语进行比对。只有根目录 `MEMORY.md`、`USER.md` 中符合条件的可信条目能参与这类[自动召回](https://docs.openclaw.ai/concepts/memory-search#rule-based-trigger-recall)。强匹配时最多额外带入 3 条。这个上限只约束本次额外注入。
- **模型主动查找。** `memory_search` 可以搜到更广的材料，包括已建立索引的每日日志。启用[混合检索](https://docs.openclaw.ai/concepts/memory-search)时，关键词搜索适合找函数名、报错等精确文本，向量搜索能补上措辞不同但含义相近的片段。系统合并、排序，尽量减少相似结果。模型需要上下文时，再用 `memory_get` 按文件和行号读取原文。

上周的日志即使没有被整理进长期记忆，模型仍可以主动查到它。若模型漏读，先看原文是否还在，再查索引是否收录，最后确认模型在这次任务里有没有发起搜索。

## 三、四种设计的取舍

### 多记一条经验，下一次任务要多读多少？

| Agent | 新增一条记录的直接影响 | 容易出问题的地方 |
|---|---|---|
| Claude Code | 新主题通常只在索引中增加一行，正文按需读取 | 索引描述含糊或位置超出加载范围，模型可能找不到正文 |
| Codex V2 | 单次会话摘要留在磁盘，整合进总摘要的部分才会自动带入 | 整理有延迟，短摘要可能漏掉原结论的适用条件 |
| GitHub Copilot | 本次被选中的记忆占用上下文，核验时还要读代码 | 过期条目可能先入选，核验也可能遗漏变化 |
| OpenClaw | 记在日志里可供检索，写进长期文件则占用启动时的加载预算 | 长期文件增长后可能被截断，原文仍在磁盘上 |

### 一条记忆放了 90 天，会发生什么？

对 Copilot 和 OpenClaw，90 天有两种不同的含义。

- Copilot 的仓库事实按默认设置，创建后或上次获赞成票后满 90 天，若未续期就会过期。
- OpenClaw 在[搜索排序](https://docs.openclaw.ai/concepts/memory-search)中给带日期的日志设置时间权重。默认每 30 天减半，90 天后剩下原来的 1/8。降低的是排序中的时间权重，日志原文仍然可查。`MEMORY.md` 和 `USER.md` 不受这项衰减影响。

Claude Code 清理旧对话时会保留项目笔记，用户或 Claude 需要另行修订。Codex 则会把长期未使用的材料排除在本轮整合之外。整合时，如果一条结论仅有的来源已经删除，整理指令要求一并移除这条结论。

时间和使用次数能帮助系统决定优先展示什么。要判断一条经验今天还能不能用，得知道它当初基于哪段代码、哪个分支或哪种环境，再对照当前状态核实。**维护记忆时，值得和结论一起保留的，是它的适用条件和可复查的出处。**

---

资料核对于 2026 年 12 月 13 日。本文依据产品文档与公开源码分析设计取舍，未对四款产品做同题实测。Codex 的触发条件和默认值限于[本文查阅的源码版本](https://github.com/openai/codex/tree/6837a0f91427b6e31a8b360befacdab0552bbc36/codex-rs)，不同客户端和配置可能有差异。OpenClaw 以其内置记忆引擎为例。
