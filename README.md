# Ryan Song · Ryan打工记

「Ryan打工记」记录我对企业管理的实践：从战略经营、组织与人才，到业务流程、数据与智能。我关注怎样把各领域的真实工作变成可复用、可验收的 AI 工作流。公众号写实践和踩坑，这里分享工具与示例，也写清楚怎么验证结果。

Ryan at Work is my field journal on enterprise management, from strategy and people to business processes, data, and AI. I turn real work across these areas into reusable AI workflows with clear acceptance criteria. I write about what worked and what didn’t on WeChat; here I share tools, examples, and ways to verify the results.

## 工具矩阵 · Portfolio at a Glance

| 仓库 / Repo | 版本 / Version | 平台 / Platform | 核心能力 / What It Does |
| :--- | :--- | :--- | :--- |
| [dcet-agent-playbook](https://github.com/ryangucheng2022-sudo/dcet-agent-playbook) | `DCET V0.1` | Docs & Templates | 领域能力驱动的 Agent 立项框架、任务书与独立验收清单模板 |
| [powerbi-agent-kit](https://github.com/ryangucheng2022-sudo/powerbi-agent-kit) | `v0.4.0` | Windows + macOS/Linux | `.pbix` 逆向拆解、PBIP 开发与索引、IBCS/星型模型门禁、DAX 与截图验收 |
| [finreport-cli](https://github.com/ryangucheng2022-sudo/finreport-cli) | `v2.0.0` | Cross-platform | A 股单家/多公司对标 + 美股 SEC EDGAR XBRL 正式财报（Excel + JSON） |
| [excel-recalc-gate](https://github.com/ryangucheng2022-sudo/excel-recalc-gate) | `v2.0.0` | Cross-platform | Excel 交付前公式重算闸门、结构质量审计（`excel-qc`）与影响面对比（`excel-diff`） |
| [omail-cli](https://github.com/ryangucheng2022-sudo/omail-cli) | `v1.3.0` | Cross-platform | 零依赖 Outlook 邮件（含 HTML/内嵌图）与日程 CLI，专为 Agent 输出 JSON |
| [win-remote-bridge](https://github.com/ryangucheng2022-sudo/win-remote-bridge) | `v0.1.0` | macOS/Linux → Windows | 基于 SSH 的 Windows 安全调度（UTF-8 执行、无损同步、Session 0→1 GUI 穿透） |

## 代表作 · Featured project

### [DCET Agent Playbook](https://github.com/ryangucheng2022-sudo/dcet-agent-playbook)

从领域能力出发，判断该建什么 Agent，再把人机边界、任务书和验收证据写清楚。含 DCET V0.1 一页框架、可复制的模板和完整虚构案例。

A practical playbook for turning domain capabilities into verifiable AI agent projects. Includes the one-page DCET V0.1 framework, reusable task brief and acceptance templates, and a worked fictional example.

## 开源工具 · Open-source tools

### 经营分析与报表 · Analytics & reporting

- [powerbi-agent-kit](https://github.com/ryangucheng2022-sudo/powerbi-agent-kit) · `v0.4.0` — 全生命周期 Power BI 工具包与 Agent 技能（支持 Windows 原生与 macOS/Linux）：`.pbix` 逆向拆解、PBIP（TMDL+PBIR）开发与行号索引、IBCS 与星型模型规范、14+ 静态门禁，以及自动化 DAX 对账与截图验收。

  Full-lifecycle Power BI CLI & AI Agent Skill (Windows-native + macOS/Linux): reverse-engineer `.pbix`, author & index PBIP (`TMDL`+`PBIR`), enforce IBCS & Star Schema standards with 14+ lint gates, and automate Desktop DAX & screenshot verification.
- [finreport-cli](https://github.com/ryangucheng2022-sudo/finreport-cli) · `v2.0.0` — 一条命令获取 A 股（单家与多公司对标）及美股 SEC EDGAR XBRL 公开正式财报（含自动差分推算 Q4），输出标准 Excel 与 JSON。

  One-command A-share & US SEC EDGAR XBRL financial statements + multi-company peer comparison (`compare`, `us` with automatic Q4 derivation), exporting standardized Excel and JSON from official filings only.
- [excel-recalc-gate](https://github.com/ryangucheng2022-sudo/excel-recalc-gate) · `v2.0.0` — Excel 交付前质检套件：无头 LibreOffice 公式重算闸门（`recalc-check`）、结构与内容审计（`excel-qc`）、逐格影响面对比（`excel-diff`）与建模规范。

  Pre-delivery QA suite for Excel workbooks: headless LibreOffice formula recalculation gate (`recalc-check`), structural QC audit (`excel-qc`), cell-by-cell blast-radius diff (`excel-diff`), and modeling standards.

### 办公工作流 · Office workflows

- [omail-cli](https://github.com/ryangucheng2022-sudo/omail-cli) · `v1.3.0` — 零依赖 Outlook 邮件与日程 CLI（主力支持世纪互联 M365）：免管理员同意设备码登录、纯文本/HTML 内嵌图片发信、`--dry-run` 防重与 JSON 输出。

  Zero-dependency Outlook mail & calendar CLI for Microsoft 365 (21Vianet primary): no-admin-consent device-code auth, HTML/CID inline-image send, `--dry-run` safety, and JSON output for agents.

### 跨平台执行 · Cross-platform execution

- [win-remote-bridge](https://github.com/ryangucheng2022-sudo/win-remote-bridge) · `v0.1.0` — 让 macOS/Linux 上的 Agent 通过 SSH 安全调度 Windows：UTF-16LE Base64 执行、`tar` 无损中文路径同步、Session 0→1 交互式 GUI 穿透与命令护栏。

  Let macOS/Linux AI agents safely control Windows over SSH: UTF-16LE Base64 execution, lossless `tar` UTF-8 sync, Session 0→1 interactive GUI bridge, and command guardrails.
