# Agent Bridge

Agent Bridge connects cloud coding agents to local LLMs through a self-hosted MCP server. Ask a local model to review selected code, run preconfigured tests on your machine and get the results in the same chat. Multiple computers can share one inference server.

Agent Bridge 通过自托管的 MCP 服务让云端编程助手与本地大模型协作。你可以把选定的代码交给本地模型审查，在自己的电脑上执行预设测试，直接在原对话中查看结果。多台电脑可以共用一个推理服务。

**v1.4.0** · macOS / Windows · Linux Docker · Codex / Cursor / QoderCN / Qoder / Cline / MCP

[Downloads · 下载](https://github.com/QuattroRunner/agentbridge/releases) · [SHA-256](SHA256SUMS) · [License · 许可](LICENSE) · [Issues · 反馈](https://github.com/QuattroRunner/agentbridge/issues)

**繁體中文**

Agent Bridge 透過可自行架設的 MCP 服務，讓雲端程式開發助理與本機大型語言模型協作。你可以請本機模型審查選取的程式碼，在自己的電腦上執行預先設定的測試，並在同一個對話中查看結果。多部電腦可共用同一套推論服務。

**日本語**

Agent Bridge は、クラウドのコーディングエージェントとローカルLLMをつなぐセルフホスト型のMCPブリッジです。選択したコードのレビューをローカルLLMに依頼し、手元のPCで設定済みのテストを実行できます。結果は同じチャットで確認でき、複数のPCで1台の推論サーバーを共有できます。

**Français**

Agent Bridge est une passerelle MCP auto-hébergée qui relie les assistants de programmation dans le cloud aux modèles de langage locaux (LLM). Confiez la revue du code sélectionné à un LLM local, lancez des tests prédéfinis sur votre machine et consultez les résultats dans la même conversation. Plusieurs postes peuvent partager un même serveur d’inférence.

**Русский**

Agent Bridge — это MCP-шлюз, который можно развернуть на своём сервере для подключения облачных ИИ-ассистентов к локальным языковым моделям (LLM). Поручите локальной модели ревью выбранного кода, запустите заранее настроенные тесты на своём компьютере и получите результаты в том же чате. Несколько компьютеров могут использовать один сервер для запуска модели.

**Deutsch**

Agent Bridge verbindet cloudbasierte Programmierassistenten über einen selbst gehosteten MCP-Server mit lokalen Sprachmodellen (LLMs). Lass ein lokales Modell den ausgewählten Code prüfen, führe vorkonfigurierte Tests auf deinem Rechner aus und sieh dir die Ergebnisse im selben Chat an. Mehrere Rechner können sich einen Inferenzserver teilen.

## 下载与安装

本版本供个人及企业内部免费使用。桌面端和管理页支持简体中文、繁体中文、英语、日语、法语、俄语和德语，以及浅色、深色和跟随系统。

打开本仓库 **Releases → v1.4.0 → Assets**。按运行调度服务的机器选择一个 Linux 镜像，按使用编程助手的电脑选择桌面安装包。用仓库中的 [SHA256SUMS](SHA256SUMS) 核对下载文件。

| 环境 | 下载文件 |
|---|---|
| macOS · Apple Silicon | `Agent-Bridge-1.4.0-mac-arm64.dmg` |
| Windows · x64 | `Agent-Bridge-1.4.0-win-x64.zip` |
| Linux Docker · x86-64 | `Agent-Bridge-Scheduler-1.4.0-linux-amd64.tar.gz` |
| Linux Docker · ARM64 | `Agent-Bridge-Scheduler-1.4.0-linux-arm64.tar.gz` |

1. 下载或克隆本仓库以取得部署配置。在 Docker 主机导入调度镜像，启动管理页并签发设备 Token。[部署调度器](docs/DEPLOY.md)
2. 安装桌面端，填写调度地址和设备 Token，测试连接并保存。每台电脑各用一个 Token。[安装与升级](docs/INSTALL.md)
3. 在「Agent 接入」生成宿主配置，完成模型申报和自检。支持 Cursor、ChatGPT（Codex）、QoderCN、Qoder、Cline 和通用 MCP 客户端。[MCP 接入与派单](docs/MCP.md)
4. 先用纯文本跑通一单，再按需为项目授权文件和本机测试预设。[项目配置](docs/PROJECTS.md)

默认设置使用模拟后端，便于检查接入流程。实际推理需要自己提供兼容的 llama 直连接口或 Qwen4 MCP。模型权重、推理服务和可选的网页搜索服务由部署者准备。

## 如何协作

例如，Mac 上的主导助手可以请本地模型比较两组测试参数。Mac 负责运行事先登记的测试，调度器在等待回执时可以先处理 Windows 上的代码复核。最后，原主导助手读取回执并决定验收、补充测试或接管任务。

- 每次只调度一个上游推理请求。排队状态保存在内存中，调度器重启后由原主导助手决定是否重新派单。
- 桌面端只允许读取已授权项目中明确选定的内容，按本机登记的预设执行测试。选中的内容和回执摘要会发送到调度器和配置的推理服务。
- 网页工具由调度端转发给另行配置的搜索 MCP。启用后，请只发送允许公开查询的关键词和网址。
- 桌面测试日志与调度诊断日志各保留至多 7 天、512 MiB。任务记录、测试证据和配置各有独立的留存规则。

## 模型准入与许可

本项目声援 [MITNC 倡议](https://github.com/the-shop/mitnc/blob/v1.1/versions/MITNC-1.0/LICENSE)，采用自己的 [Agent Bridge 免费软件专有许可协议 1.0](LICENSE)。允许个人及企业内部使用、自行部署和免费分享完整原版发行包。协议列明了转售、修改、商业托管和模型接入限制。

Anthropic 及其关联公司的模型（含 Claude 系列）禁止接入。主导助手须如实申报供应商和具体型号。Bridge 与调度器分别检查自报信息，申报记录仅在两端内存中保留 168 小时。切换模型时须重新申报。此机制依赖调用方如实声明，无法独立证明实际推理模型。

## 反馈

一般问题和建议可通过 Issues 提交。涉及凭据或安全问题时请先阅读 [安全反馈说明](SECURITY.md)。

[版本记录](CHANGELOG.md) · [第三方声明](THIRD-PARTY-NOTICES.txt)
