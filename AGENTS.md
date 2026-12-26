# AGENTS.md

通用规则基线，凡引用本文件的 `AGENTS.md` 都适用。引用方只写项目特有约定；冲突时以项目为准。

## 工作规则

- 主 agent 负责统筹、拆分任务。简单任务直接在主 agent 完成；需要调研资料或拆分执行的才交给子 agent。
- 开发期以正确性为先，不留 legacy 实现与妥协设计。
- 所有改动先确认设计，再动手：
  - feature：先讲清要解决的业务场景和业务规则（可用图说明），再用 Mermaid 讲清设计方案（有技术选型时说明理由），在 `tasks/` 写带日期任务文档，确认后写代码。
  - bug 修复：先讲清原因和修复方案；普通逻辑小修确认即可，架构或跨模块问题写入 `tasks/` 文档，确认后修复。
  - `docs/` 只放已确认的设计，任务期文档放 `tasks/`；两者都整体重写，不打补丁。
- 实现结束清理死方法、死设计。
- 每次任务在 `logs/` 写带日期总结，如 `logs/2026-11-11-任务名.md`。
- 测试只针对核心算法和核心业务逻辑，不为普通代码、胶水代码写测试。
- 只运行与本次改动相关的测试。
- 代码注释用英文。

## NSH 知识

- 以本机 `nsh -V` 版本为准，不混用其他版本写法。
- 先读本地已装 skill `nsh`（用法、组件、编码指南、示例）与 `nsh-design-guides`（设计规范），位于 `C:\Users\dw\.qoder-cn\skills\`；未装时运行 `npx skills add longbridge/nsh`。
- 命令用法看 `nsh --help` 与 `nsh <cmd> --help`；概念与架构看 https://nsh.dev/docs 与仓库 `website/docs/`、`examples/`。

## 回答规范

- 第一句直接给结论，不铺垫。
- 要点用列表，每条一句结论，不加话题名。
- 设计确认按「业务场景与规则 → 改什么 → 方案（怎么做）→ 需确认的问题」；Mermaid 只在结构关系本身是信息时用。
- Mermaid 只用 v10 稳定语法：flowchart、sequenceDiagram、classDiagram、stateDiagram-v2、erDiagram、gantt、pie；不用 *-beta 图型、v11 语法（`@{ shape: ... }`、反引号字符串、edge id、icon）、`%%{init}%%` 与 HTML；标签含括号、冒号、斜杠、引号、`<br/>` 时整体加双引号；图内文字简短。
- 术语首次出现附一句白话解释；未验证的事注明「未验证」。
- 询问、确认类回答不超过 5 行。
