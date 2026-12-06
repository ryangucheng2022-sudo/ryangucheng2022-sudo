# Ryan Song · Ryan打工记

「Ryan打工记」记录我对企业管理的实践：从战略经营、组织与人才，到业务流程、数据与智能。我关注怎样把各领域的真实工作变成可复用、可验收的 AI 工作流。公众号写实践和踩坑，这里分享工具与示例，也写清楚怎么验证结果。

Ryan at Work is my field journal on enterprise management, from strategy and people to business processes, data, and AI. I turn real work across these areas into reusable AI workflows with clear acceptance criteria. I write about what worked and what didn’t on WeChat; here I share tools, examples, and ways to verify the results.

## 代表作 · Featured project

### [DCET Agent Playbook](https://github.com/ryangucheng2022-sudo/dcet-agent-playbook)

从领域能力出发，判断该建什么 Agent，再把人机边界、任务书和验收证据写清楚。含 DCET V0.1 一页框架、可复制的模板和完整虚构案例。

A practical playbook for turning domain capabilities into verifiable AI agent projects. Includes the one-page DCET V0.1 framework, reusable task brief and acceptance templates, and a worked fictional example.

## 开源工具 · Open-source tools

### 经营分析与报表 · Analytics & reporting

- [powerbi-agent-kit](https://github.com/ryangucheng2022-sudo/powerbi-agent-kit) · `v0.1.0` — 跨平台 Power BI 开发工具包：在 macOS/Linux 上解析 PBIX、开发和校验原生 PBIP（TMDL 语义模型、PBIR 报表），在 Windows 上对账 DAX 结果并截图验收。

  A cross-platform Power BI development toolkit. Inspect PBIX files and author and lint native PBIP projects (TMDL semantic models and PBIR reports) on macOS/Linux. Reconcile DAX results and capture report screenshots on Windows.
- [finreport-cli](https://github.com/ryangucheng2022-sudo/finreport-cli) — 从公开披露的 A 股财报提取报表，输出标准 Excel 和 JSON。

  Extract financial statements from public filings by mainland China A-share companies and export them to standardized Excel and JSON.
- [excel-recalc-gate](https://github.com/ryangucheng2022-sudo/excel-recalc-gate) — 交付前重算 Excel 公式，检查工作簿能否得到可靠的结果。

  Recalculate Excel formulas before delivery and check the recalculated workbook.

### 办公工作流 · Office workflows

- [omail-cli](https://github.com/ryangucheng2022-sudo/omail-cli) · `v1.3.0` — 用命令行处理 Outlook 邮件和日历，提供便于 Agent 使用的 JSON 输出。

  Work with Outlook mail and calendars from the command line, with JSON output for agents.

### 跨平台执行 · Cross-platform execution

- [win-remote-bridge](https://github.com/ryangucheng2022-sudo/win-remote-bridge) · `v0.1.0` — 让 macOS/Linux 上的 Agent 通过 SSH 在 Windows 上执行任务。

  Run Windows tasks over SSH from agents on macOS or Linux.
