# Ryan Song · Ryan打工记

「Ryan打工记」记录我对企业管理的实践：从战略经营、组织与人才，到业务流程、数据与智能。我关注怎样把各领域的真实工作变成可复用、可验收的 AI 工作流。公众号写实践和踩坑，这里分享工具与示例，也写清楚怎么验证结果。

I write about how organizations work, from strategy and people to processes, data, and AI. Here I share tools and examples for building reusable workflows and verifying that they work.

## 开源工具 · Open-source tools

### 经营分析与报表 · Analytics & reporting

- [powerbi-agent-kit](https://github.com/ryangucheng2022-sudo/powerbi-agent-kit) · `v0.1.0` — 在非 Windows 环境检查 PBIX、校验 PBIP，并通过 Windows 验证 DAX 和报表截图。
- [finreport-cli](https://github.com/ryangucheng2022-sudo/finreport-cli) — 从公开披露的 A 股财报提取报表，输出标准 Excel 和 JSON。
- [excel-recalc-gate](https://github.com/ryangucheng2022-sudo/excel-recalc-gate) — 交付前重算 Excel 公式，检查工作簿能否得到可靠的结果。

### 办公工作流 · Office workflows

- [omail-cli](https://github.com/ryangucheng2022-sudo/omail-cli) · `v1.3.0` — 用命令行处理 Outlook 邮件和日历，提供便于 Agent 使用的 JSON 输出。

### 跨平台执行 · Cross-platform execution

- [win-remote-bridge](https://github.com/ryangucheng2022-sudo/win-remote-bridge) · `v0.1.0` — 让 macOS/Linux 上的 Agent 通过 SSH 在 Windows 上执行任务。
