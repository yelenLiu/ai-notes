# AI Notes

一个开发者关于 AI 的实践、研究与思考。

这里记录我在使用和探索 AI 过程中遇到的问题，以及我怎样通过阅读源码、查阅资料和动手实验去理解它们。随着理解的深入，我也会回头修订之前的文章。

## 文章

### 模型

- [GPT-6.3 新增哪些能力？](models/gpt-6-3-astra.md) · 2026-12-15

  对照 GPT-6.2 与 GPT-6.3 Astra，拆解原生音频输入、视频的按需读取与多帧联合编码，以及持续推理如何跨请求安排多轮尝试。

### Agent

**我的 AI 工作流**

- [如何搭建自己的 AI Agent 工作环境](agent/coding-workflow/overview.md) · 2026-12-15

  本文介绍如何用 `AGENTS.md` 管理长期规则，用 Skill 搭建知识库、复用工作流程，用 Hook 在特定操作前自动执行检查。

**记忆机制**

- [有了 AGENTS.md，还需要记忆吗？](agent/memory/agents-md-and-memory.md) · 2026-12-14

  从 Pi 的跨仓库开发和搜索插件实践出发，讨论哪些经验该写进规则、知识库和 Skills，哪些可以交给工具或自动记忆。

- [主流 AI Agent 的记忆机制与设计取舍](agent/memory/memory-mechanisms.md) · 2026-12-13

  从记忆与遗忘的关系出发，对比 Claude Code、Codex、GitHub Copilot 和 OpenClaw 如何筛选、归纳、核验和使用过去的经验。

  2026-12-20 修订，新增四款 Agent 的设计取舍对照图，附录保留 Codex 本地记忆 V2 的读写时机分析。

  2026-12-14 修订，澄清 Codex 触发后台整理与读取摘要的时机，补充 OpenClaw 整理长期记忆的三个阶段。

## 关于

欢迎在 [Issues](https://github.com/yelenLiu/ai-notes/issues) 交流或指正。
