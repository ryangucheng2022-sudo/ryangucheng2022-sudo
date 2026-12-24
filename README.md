# Ryan Song · Ryan打工记

「Ryan打工记」记录我对企业管理的实践：从战略经营、组织与人才，到业务流程、数据与智能。我关注怎样把各领域的真实工作变成可复用、可验收的 AI 工作流。公众号写实践和踩坑，这里分享工具与示例，也写清楚怎么验证结果。

Ryan at Work is my field journal on enterprise management, from strategy and people to business processes, data, and AI. I turn real work across these areas into reusable AI workflows with clear acceptance criteria. I write about what worked and what didn’t on WeChat; here I share tools, examples, and ways to verify the results.

## 工具矩阵 · Portfolio at a Glance

| 仓库 / Repo | 版本 / Version | 平台 / Platform | 核心能力 / What It Does |
| :--- | :--- | :--- | :--- |
| [dcet-agent-playbook](https://github.com/chengdesong/dcet-agent-playbook) | `DCET V0.1` | Docs & Templates | 领域能力驱动的 Agent 立项框架、任务书与独立验收清单模板 |
| [business-agent-skill-builder](https://github.com/chengdesong/business-agent-skill-builder) | `v1.1.0` | Method & Validator | 将真实企业业务流转化为可验证 AI Skill 的 7 步方法论与校验器 |
| [company-knowledge-to-skill](https://github.com/chengdesong/company-knowledge-to-skill) | `v0.1.0` | Method & Validator | 多 AI/人工零散知识去重、冲突裁决、脱敏分级与 Skill 化流水线 |
| [ppt-skill-forge](https://github.com/chengdesong/ppt-skill-forge) | `v0.2.0` | Method & CLI | 从存量 PPTX 提取指纹与白名单，打包锁版改字、PDF 版式拆解、阶段规则切片与冷启动盲审 |
| [auditable-agent-pipeline](https://github.com/chengdesong/auditable-agent-pipeline) | `v1.0.0` | Method & Scaffold | 高可靠多阶段 Agent 可审计脚手架（期间锁、两阶段人工确认门禁、确定性校验与防爆窗探针） |
| [bi-blocks](https://github.com/chengdesong/bi-blocks) | `v2.1.0` | Web / Desktop / CLI | 离线优先 Power BI（PBIP/TMDL/PBIR）可视化工作台、7 类脏 Excel 自动清洗编译、16:9 离线预览与静态门禁（与 powerbi-agent-kit 配套） |
| [powerbi-agent-kit](https://github.com/chengdesong/powerbi-agent-kit) | `v0.5.0` | Windows + macOS/Linux | `.pbix` 逆向拆解、PBIP 开发与索引、20+ 门禁、ZIP 打包与 DAX/截图验收 |
| [finreport-cli](https://github.com/chengdesong/finreport-cli) | `v2.0.0` | Cross-platform | A 股单家/多公司对标 + 美股 SEC EDGAR XBRL 正式财报（Excel + JSON） |
| [finreport-global](https://github.com/chengdesong/finreport-global) | `v1.0.0` | Cross-platform | 非 A 股海外同业双源交叉核验、非自然年财季映射与期间汇率对标引擎 |
| [excel-recalc-gate](https://github.com/chengdesong/excel-recalc-gate) | `v2.0.0` | Cross-platform | Excel 交付前公式重算闸门、结构质量审计（`excel-qc`）与影响面对比（`excel-diff`） |
| [omail-cli](https://github.com/chengdesong/omail-cli) | `v1.4.0` | Cross-platform | 零依赖 Outlook 邮件（含 HTML 排版规范/内嵌图）与日程 CLI，输出 JSON |
| [win-remote-bridge](https://github.com/chengdesong/win-remote-bridge) | `v0.2.0` | macOS/Linux → Windows | 基于 SSH 的 Windows 安全调度（UTF-8 执行、无损同步、Session 0→1 多页 GUI 穿透） |
| [editable-ppt-reconstruction](https://github.com/chengdesong/editable-ppt-reconstruction) | `v1.0.0` | Cross-platform | 现场 PPT 照片、截图与讲授录音 1:1 还原全可编辑高保真 `.pptx` 与视觉校验 PDF |
| [web-system-reverse-engineering](https://github.com/chengdesong/web-system-reverse-engineering) | `v1.0.0` | Cross-platform | 不读源码的浏览器只读网络拦截采证、三态规则建档、洁净室交接与独立行为验收 |
| [agent-workbench-design](https://github.com/chengdesong/agent-workbench-design) | `v1.0.0` | Method & Auditor | 企业级 Agent 工作台（L1/L2/L3 同源视图、7 态 HITL 契约、AST/HTML 沙箱静态审计） |
| [agent-skill-sync](https://github.com/chengdesong/agent-skill-sync) | `v2.0.0` | Cross-platform | 跨平台 Skill 治理、发前安全门禁（`lint`）、双注册表原子合并与同机单源软链同步 |
| [agent-runtime-governance](https://github.com/chengdesong/agent-runtime-governance) | `v1.0.0` | Cross-platform | 运行时只读体检、PreToolUse 安全/零破坏上下文 Hook、防爆窗探针与 Token 账本 |
| [financial-knowledge-distillation](https://github.com/chengdesong/financial-knowledge-distillation) | `v1.0.0` | Method & CLI | 历史财务 Excel 底稿静默取证、跨月人工覆盖识别与独立回测逐键核对 |
| [industry-research-kit](https://github.com/chengdesong/industry-research-kit) | `v1.0.0` | Method & Validator | 可追溯细分行业研究：证据台账、自下而上模型、四层分离与 Q1–Q7 质量闸门 |

## 代表作 · Featured project

### [DCET Agent Playbook](https://github.com/chengdesong/dcet-agent-playbook)

从领域能力出发，判断该建什么 Agent，再把人机边界、任务书和验收证据写清楚。含 DCET V0.1 一页框架、可复制的模板和完整虚构案例。

A practical playbook for turning domain capabilities into verifiable AI agent projects. Includes the one-page DCET V0.1 framework, reusable task brief and acceptance templates, and a worked fictional example.

## 企业 AI 工程方法论 · Enterprise AI Engineering Playbooks

- [business-agent-skill-builder](https://github.com/chengdesong/business-agent-skill-builder) · `v1.1.0` — 把企业 SOP、底稿和审批流沉淀为有权限边界、来源优先级与数据管道规范的 AI Agent Skill。

  Turn enterprise SOPs, spreadsheets, and approval routines into validated AI agent skills with explicit authority boundaries, source priority, and data-pipeline standards.
- [company-knowledge-to-skill](https://github.com/chengdesong/company-knowledge-to-skill) · `v0.1.0` — 从多个 AI 与人类输入中收集组织知识、消解版本冲突、执行隐私分级并打包为可测试 Skill。

  Collect organization-specific knowledge from multiple AI/human sources, reconcile conflicts, enforce privacy controls, and generate tested downstream skills.
- [ppt-skill-forge](https://github.com/chengdesong/ppt-skill-forge) · `v0.2.0` — 从企业现有 PPT 资产逆向推导版式指纹与字号白名单，并捆绑锁版改字（`layout.lock.json`）、PDF 矢量拆解、阶段规则切片、16:9 内嵌矢量画布协议与冷启动视觉盲审。

  Reverse-engineer style fingerprints and font-size whitelists from existing PowerPoint decks, bundling lock-protected text editing, PDF layout extraction, phase-sliced rules, a 16:9 inline vector canvas protocol, and cold-start blind visual QA.
- [auditable-agent-pipeline](https://github.com/chengdesong/auditable-agent-pipeline) · `v1.0.0` — 面向复杂财务/经营分析与多阶段 AI 工作流的可审计工程脚手架：防错期间锁、两阶段人工确认收集/签核门禁、确定性校验与 `qc_summary.json` 回执、SHA-256 断点缓存、防爆窗数据探针及可运行虚构对账示例。

  Zero-dependency Python scaffold for auditable, fail-closed multi-stage business & accounting pipelines: deterministic period/input guards, two-phase human confirmation gates, accounting identity verifiers (`qc_summary.json`), SHA-256 checkpoints, bounded data probes, and a runnable reconciliation example.
- [agent-workbench-design](https://github.com/chengdesong/agent-workbench-design) · `v1.0.0` — 企业级 Agent 工作台设计规范：L1 业务/L2 审计/L3 开发三层同源披露、7 态 HITL 契约与静态 AST/HTML 沙箱门禁审计。

  UX architecture for enterprise AI Agent workbenches: L1 Business / L2 Audit / L3 Dev 3-layer progressive disclosure, 7-state HITL FSM, and static AST/HTML sandbox auditor.
- [web-system-reverse-engineering](https://github.com/chengdesong/web-system-reverse-engineering) · `v1.0.0` — 不接触原系统源码的受控只读采证、三态规则（`observed`/`inferred`/`unknown`）建档、黑盒复建交接与独立行为验收套件。

  Read-only browser reverse-engineering, tri-state rule extraction, clean-room rebuild handoff, and independent behavioral verification without reading legacy source code.
- [agent-skill-sync](https://github.com/chengdesong/agent-skill-sync) · `v2.0.0` — 跨平台 Agent Skill 治理中心：发前安全与隐私扫描（`lint --strict`）、双注册表原子合并与 Antigravity/Codex 同机单源软链同步。

  Cross-platform AI Agent skill governance: strict security/privacy pre-publish linter, atomic dual-registry merge, and same-machine symlink sync across Antigravity and Codex.
- [agent-runtime-governance](https://github.com/chengdesong/agent-runtime-governance) · `v1.0.0` — 只读 Agent 运行环境体检、`PreToolUse` 凭据拦截与零缓存破坏上下文水位 Hook、轻量防爆窗探针与多会话 Token 账本。

  Read-only AI Agent runtime auditor, PreToolUse secret/plugin guardrails, zero-cache-busting context-budget hook, lightweight probe, and multi-session token ledger.
- [financial-knowledge-distillation](https://github.com/chengdesong/financial-knowledge-distillation) · `v1.0.0` — 面向历史财务底稿的只读 OOXML 取证（`workbook_evidence.py`）、跨期公式变常量（人工覆盖）识别与独立回测逐键对账（`check_replay.py`）。

  Read-only forensic OOXML formula extractor, cross-period manual override detector, and Decimal composite-key replay verifier for historical finance workbooks.
- [industry-research-kit](https://github.com/chengdesong/industry-research-kit) · `v1.0.0` — 可审计细分行业研究模板与校验器：强制分离事实/估算/判断/建议，含证据台账、自下而上市场模型与 Q1–Q7 质量闸门（附 AI/HPC 电源管理芯片脱敏示例）。

  Auditable industry-research methodology and validator separating facts, estimates, judgments, and recommendations with evidence ledgers, bottom-up sizing, and Q1–Q7 release gates.

## 开源工具 · Open-source tools

### 经营分析与报表 · Analytics & reporting

- [bi-blocks](https://github.com/chengdesong/bi-blocks) · `v2.1.0`（[Web Playground](https://chengdesong.github.io/bi-blocks/)）— 离线优先、原生面向 AI 的 Power BI（PBIP/TMDL/PBIR）可视化工作台与编译器：7 类脏 Excel 自动清洗、星型模型与 DAX 配方、6 模板×6 主题、16:9 真实数据预览与静态门禁；与 `powerbi-agent-kit` 互补组成 Power BI 双仓开源套件（前者做 Studio/编译，后者做 `.pbix` 逆向与 Desktop 真机 DAX/截图验收）。

  Offline-first, AI-native Power BI (PBIP/TMDL/PBIR) studio, compiler, and linter with 7 dirty-Excel auto-fixes, Star Schema & DAX recipes, 6 templates × 6 themes, live 16:9 preview, and G1 gates — paired with `powerbi-agent-kit` for `.pbix` reverse-engineering and Desktop DAX/screenshot verification.
- [powerbi-agent-kit](https://github.com/chengdesong/powerbi-agent-kit) · `v0.5.0` — 全生命周期 Power BI 工具包与 Agent 技能（支持 Windows 原生与 macOS/Linux）：`.pbix` 逆向拆解、PBIP（TMDL+PBIR）开发与行号索引、20+ 静态门禁（含 UDF/HTML 安全/完整性）、clean ZIP 打包校验，以及自动化 DAX 对账与截图验收。

  Full-lifecycle Power BI CLI & AI Agent Skill (Windows-native + macOS/Linux): reverse-engineer `.pbix`, author & index PBIP (`TMDL`+`PBIR`), enforce 20+ static gates (incl. DAX UDF, HTML visual security, and file integrity), package verified delivery ZIPs, and automate Desktop DAX & screenshot verification.
- [finreport-cli](https://github.com/chengdesong/finreport-cli) · `v2.0.0` — 一条命令获取 A 股（单家与多公司对标）及美股 SEC EDGAR XBRL 公开正式财报（含自动差分推算 Q4），输出标准 Excel 与 JSON。

  One-command A-share & US SEC EDGAR XBRL financial statements + multi-company peer comparison (`compare`, `us` with automatic Q4 derivation), exporting standardized Excel and JSON from official filings only.
- [finreport-global](https://github.com/chengdesong/finreport-global) · `v1.0.0` — 面向非 A 股海外同业的跨市场财报流水线：东方财富美股 F10 + MSN Finance 双源交叉核验、非自然年财季映射与 ECB/台湾央行期间均价汇率折算（千美元）。

  Cross-market overseas peer financial benchmarking engine: Eastmoney US F10 + MSN Finance cross-check, non-calendar fiscal-year mapping, and period-average FX normalization to USD thousands.
- [excel-recalc-gate](https://github.com/chengdesong/excel-recalc-gate) · `v2.0.0` — Excel 交付前质检套件：无头 LibreOffice 公式重算闸门（`recalc-check`）、结构与内容审计（`excel-qc`）、逐格影响面对比（`excel-diff`）与建模规范。

  Pre-delivery QA suite for Excel workbooks: headless LibreOffice formula recalculation gate (`recalc-check`), structural QC audit (`excel-qc`), cell-by-cell blast-radius diff (`excel-diff`), and modeling standards.

### 办公工作流 · Office workflows

- [omail-cli](https://github.com/chengdesong/omail-cli) · `v1.4.0` — 零依赖 Outlook 邮件与日程 CLI（支持全球版与世纪互联 M365）：免管理员同意设备码登录、纯文本/HTML 内嵌图片发信、Outlook HTML 排版规范、`--dry-run` 防重与 JSON 输出。

  Zero-dependency Outlook mail & calendar CLI for Microsoft 365 (21Vianet + Global): no-admin-consent device-code auth, HTML/CID inline-image send, Outlook HTML email spec, `--dry-run` safety, and JSON output for agents.
- [editable-ppt-reconstruction](https://github.com/chengdesong/editable-ppt-reconstruction) · `v1.0.0` — 将现场投影照片、截图与讲授录音/转写稿 1:1 重建为全可编辑 `.pptx` 与结构化纪要，附带 SHA-256 清单验证的视觉预览 PDF 构建器。

  Reconstruct on-site slide photos and lecture audio into fully editable `.pptx` decks and structured notes, with a SHA-256 verified visual-preview PDF builder.

### 跨平台执行 · Cross-platform execution

- [win-remote-bridge](https://github.com/chengdesong/win-remote-bridge) · `v0.2.0` — 让 macOS/Linux 上的 Agent 通过 SSH 安全调度 Windows：UTF-16LE Base64 执行、`tar` 无损中文路径同步、Session 0→1 交互式多页 GUI 穿透与命令护栏。

  Let macOS/Linux AI agents safely control Windows over SSH: UTF-16LE Base64 execution, lossless `tar` UTF-8 sync, Session 0→1 interactive multi-page GUI bridge, and command guardrails.
