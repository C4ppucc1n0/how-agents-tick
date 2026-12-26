# How Agents Tick

这个仓库用来阅读和解读讲 Claude Code 原理与源码的文章，包括拿 Claude Code 和 Codex 等系统做对比的文章。每篇文章解读成一个单文件 HTML 页面，用浏览器直接打开即可离线阅读，里面有流程图、对比表和事实核对附录。

## 目录

| 目录 | 内容 | 解读方式 |
|---|---|---|
| [`Claude_cli_Design_核对版/`](./Claude_cli_Design_核对版/) | 《Harness Engineering：Claude Code 设计指南》的解读页，共 8 章 | **以事实为准**：以原文为纲，同时对照官方文档、观察、实测和 CHANGELOG 核对原文说法，改写处标“事实核对”，文末附“附录：事实核对” |
| [`claude_src/`](./claude_src/) | How Claude Code Works 的 source 系列文章解读页，共 9 篇 | **以原文为准**：按原文讲清代码和逻辑，不核对源码，不加事实核对附录 |

## 页面一览

### Claude_cli_Design_核对版

原文：[Harness Engineering：Claude Code 设计指南](https://harness-books.agentway.dev/book1-claude-code/)

| 章节 | 页面 |
|---|---|
| 总览 | [一页看懂 Agent Harness](./Claude_cli_Design_核对版/ch00-一页看懂-Agent-Harness-核对版.html) |
| 01 | [为什么需要 Harness Engineering](./Claude_cli_Design_核对版/ch01-为什么需要-Harness-Engineering-核对版.html) |
| 02 | [Prompt 不是人格，Prompt 是控制平面](./Claude_cli_Design_核对版/ch02-Prompt-不是人格-Prompt-是控制平面-核对版.html) |
| 03 | [Query Loop：代理系统的心跳](./Claude_cli_Design_核对版/ch03-Query-Loop-代理系统的心跳-核对版.html) |
| 04 | [工具、权限与中断：为什么代理不能直接碰世界](./Claude_cli_Design_核对版/ch04-工具-权限与中断-为什么代理不能直接碰世界-核对版.html) |
| 05 | [上下文治理：Memory、CLAUDE.md 与 Compact 是预算制度](./Claude_cli_Design_核对版/ch05-上下文治理-Memory-CLAUDE-md-与-Compact-是预算制度-核对版.html) |
| 06 | [错误与恢复：出错后仍能继续工作的代理系统](./Claude_cli_Design_核对版/ch06-错误与恢复-出错后仍能继续工作的代理系统-核对版.html) |
| 07 | [多代理与验证：用分工和验证管理不稳定性](./Claude_cli_Design_核对版/ch07-多代理与验证-用分工和验证管理不稳定性-核对版.html) |

### claude_src

原文：How Claude Code Works · source 系列（https://jwangkun.github.io/how-claude-code-works/）

| 页面 | 原文 |
|---|---|
| [Daemon 与 Bridge 系统深度分析](./claude_src/Daemon-与-Bridge-系统深度分析.html) | [daemon-bridge-deep](https://jwangkun.github.io/how-claude-code-works/source/daemon-bridge-deep) |
| [AgentTool 深度解析：子代理系统架构](./claude_src/AgentTool-深度解析-子代理系统架构.html) | [agent-tool-deep](https://jwangkun.github.io/how-claude-code-works/source/agent-tool-deep) |
| [Claude Code API 客户端深度解析](./claude_src/Claude-Code-API-客户端深度解析.html) | [api-client-deep](https://jwangkun.github.io/how-claude-code-works/source/api-client-deep) |
| [Ink TUI 渲染引擎](./claude_src/Ink-TUI-渲染引擎.html) | [ink-tui](https://jwangkun.github.io/how-claude-code-works/source/ink-tui) |
| [Plugins System Deep Dive：插件系统深度剖析](./claude_src/Plugins-System-Deep-Dive.html) | [plugins-system-deep](https://jwangkun.github.io/how-claude-code-works/source/plugins-system-deep) |
| [Print/Output 系统深度分析](./claude_src/Print-Output-系统深度分析.html) | [print-system-deep](https://jwangkun.github.io/how-claude-code-works/source/print-system-deep) |
| [REPL Screen 深度解析](./claude_src/REPL-Screen-深度解析.html) | [repl-screen-deep](https://jwangkun.github.io/how-claude-code-works/source/repl-screen-deep) |
| [会话存储系统深度分析](./claude_src/会话存储系统深度分析.html) | [session-storage-deep](https://jwangkun.github.io/how-claude-code-works/source/session-storage-deep) |
| [附件系统深度剖析](./claude_src/附件系统深度剖析.html) | [attachments-system-deep](https://jwangkun.github.io/how-claude-code-works/source/attachments-system-deep) |

## 页面怎么来的

- 页面用 answer-me-with-html（`am`）生成，模板为 `template: doc`，输出是带内嵌样式与脚本的单个 HTML 文件，不依赖外部资源。
- 写作与核对规则见 [`CLAUDE.md`](./CLAUDE.md)（通用原则）和 [`claude_src/CLAUDE.md`](./claude_src/CLAUDE.md)（source 系列专用规则）。
- 每个页面顶部都有原文链接和核对依据，正文中的“**本页归纳**”“**示意**”“**事实核对**”“**无法核对**”等标记用来区分原文内容与本页补充或修正的内容。
