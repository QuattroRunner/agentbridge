# Agent Bridge

**简体中文** · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Deutsch](README.de.md)

在 Cursor 或 ChatGPT（Codex）中继续使用你选定的云端模型，让本地大模型在同一段对话里参与开发。Agent Bridge 通过本机 MCP 服务连接两者，你无需切换模型，也无需为本地模型另开聊天窗口。

[下载桌面端和调度器 v1.5.0](https://github.com/QuattroRunner/agentbridge/releases/tag/v1.5.0) · [SHA-256](SHA256SUMS) · [使用许可](LICENSE) · [问题反馈](https://github.com/QuattroRunner/agentbridge/issues)

![桌面端概览，显示 Cursor 和 Codex 通过本机 MCP 连接调度器和 Ollama](docs/images/overview-zh-CN.png)

*截图中的项目、设备和任务均为演示数据。*

<details>
<summary>查看 Agent 接入与项目授权</summary>

![为 ChatGPT（Codex）选择允许访问的项目并生成 MCP 接入文档](docs/images/access-zh-CN.png)

</details>

## 云端主导，本地模型参与开发

云端模型负责理解需求、拆分工作和确定验收标准。它可以把部分设计、推算或代码复核交给本地模型，同时继续推进其他工作。每次委派只传递任务所需的上下文，结论和测试证据直接返回原对话，有助于减少重复输入，节省部分云端 Token。云端模型按最初的项目目标验收和整合结果，及时纠正理解偏差。

![Agent Bridge 架构图。Cursor 或 Codex 中的云端模型通过本机 MCP 向桌面端派单。桌面端读取授权文件、执行测试，调度器为多个项目排队调用本地模型并按权限搜索。报告和证据返回原会话验收。](docs/images/architecture-zh-CN.png)

以给下载器增加**断点续传**为例。

1. **并行开发。** 云端模型定义接口并接入下载进度条。本地模型根据选定的代码设计续传逻辑，给出关键代码片段和测试用例。
2. **独立验证。** 本地模型可以用反例检验云端方案。如果服务器忽略 `Range` 请求并返回完整文件，直接追加就会导致数据重复。本地模型可以提议运行已授权的测试预设，由桌面端在本机执行并回传结果。
3. **回到原对话验收。** 本地模型通过只读接口返回建议和证据。云端模型核对文件长度和内容，决定如何修改代码、是否需要补测，再将通过验证的改动整合进项目。

**多个项目可以共用一个推理服务。** 调度器对来自不同项目和电脑的本地推理请求排队，每次处理一个请求。Mac 上的项目运行本机测试时，调度器可让本地模型为 Windows 上的另一个项目复核代码。两个云端会话都可以继续各自的工作。

## 调度器 v1.5.0

想用自己电脑的显卡推理，可以在 Windows 或 macOS 上直接运行调度器，连接本机的 Ollama 或 llama.cpp。推理引擎负责加载模型和调用 GPU。管理页可以查看哪些设备在线、还有几轮推理在排队，以及当前模型的上下文长度。

![调度器正在通过 Ollama 推理，两台设备在线，另有两轮推理等待执行](docs/images/scheduler-zh-CN.png)

<details>
<summary>查看服务和联网设置</summary>

原生调度器默认只在本机 `127.0.0.1:18420` 监听。可设置登录自启。更改地址或端口后，重启调度器并更新桌面端的调度地址。Docker 版通过 Compose 配置端口和重启策略。

![服务设置中的监听地址、端口和登录自启选项](docs/images/service-zh-CN.png)

主导模型与直连的本地模型有独立的搜索开关。全新安装默认关闭。启用后可选 DuckDuckGo、Wikipedia 或已配置的搜索 MCP。可以为本地模型设置每单搜索上限。修改主导模型权限后请重载 MCP。

![联网设置示例，已开启两种搜索权限，选用 DuckDuckGo，每单最多搜索两次](docs/images/search-zh-CN.png)

</details>

## 下载与安装

本版本可自行部署，供个人及企业内部免费使用。桌面端和调度管理页支持简体中文、繁体中文、英语、日语、法语、俄语和德语，主题可选浅色、深色或跟随系统。

每台开发电脑安装桌面端 v1.5.0。在运行模型的电脑上选择一种调度器 v1.5.0。多台电脑可共用一个调度器。下载后核对 [SHA256SUMS](SHA256SUMS)。

| 组件 | 平台 | 下载 |
|---|---|---|
| 桌面端 | macOS · Apple Silicon | [Agent-Bridge-1.5.0-mac-arm64.dmg](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-1.5.0-mac-arm64.dmg) |
| 桌面端 | Windows · x64 | [Agent-Bridge-1.5.0-win-x64.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-1.5.0-win-x64.zip) |
| 调度器 | macOS · Apple Silicon / Intel | [Agent-Bridge-Scheduler-1.5.0-mac-universal.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-mac-universal.zip) |
| 调度器 | Windows · x64 | [Agent-Bridge-Scheduler-1.5.0-win-x64.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-win-x64.zip) |
| 调度器 | Linux Docker · x86-64 | [Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz) |
| 调度器 | Linux Docker · ARM64 | [Agent-Bridge-Scheduler-1.5.0-linux-arm64.tar.gz](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-linux-arm64.tar.gz) |

### 启动调度器

#### Windows · macOS

1. 在本机启动 Ollama（默认端口 `11434`）或 llama.cpp 的 `llama-server`（默认端口 `8080`），准备好本地模型。
2. 完整解压调度器 ZIP。Windows 双击 `Agent-Bridge-Scheduler.exe`，macOS 双击 `Start.command`。保持终端窗口打开。
3. 用终端显示的 `Admin token` 登录[调度管理页](http://127.0.0.1:18420/)。选择推理引擎，刷新模型列表，选择并保存模型。点击「添加设备」，为每台开发电脑单独签发设备 Token。

#### Linux · Docker

下载或克隆本仓库，将镜像压缩包放到 [docker-compose.yml](docker-compose.yml) 和 [.env.example](.env.example) 所在目录。以下命令适用于 Linux x86-64 和支持 `--wait` 的 Docker Compose v2。ARM64 用户请将镜像文件名中的 `amd64` 换为 `arm64`，并在启动前将 `.env` 中的 `SCHEDULER_ARCH` 设为 `arm64`。

```sh
docker load -i Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz
test -e .env || cp .env.example .env
chmod 600 .env
docker compose up -d --wait
docker compose exec scheduler scheduler admin-token
```

在 Docker 主机上用终端显示的管理员 Token 登录[调度管理页](http://127.0.0.1:18420/)，为每台电脑单独签发设备 Token。默认只允许本机访问。要连接其他电脑，请在 `.env` 中设置 `LISTEN_IP` 和 `PUBLIC_URL`，重新运行 `docker compose up -d --wait`，并在管理页同步客户端访问地址。

默认的 `BACKEND=mock` 可用于验证流程。要连接模型，请先暂停收单，等待推理空闲。在 `.env` 中将 `BACKEND` 设为 `ollama`、`llama_direct` 或 `qwen4_mcp`，填写容器可达的 `BACKEND_URL` 和实际的 `MODEL`。重新运行 `docker compose up -d --wait`，确认后端可用后恢复收单。 [调度部署指南](docs/DEPLOY.md)

### 连接编程助手

1. **安装桌面端。** 在 macOS 上打开 DMG，将应用拖入「应用程序」。在 Windows 上完整解压 ZIP 并运行 `Install.cmd`。打开「设置」，填写设备名、调度地址和设备 Token，点击「测试连接」，再点击「保存并应用」。[安装与升级](docs/INSTALL.md)
2. **配置 MCP。** 在「Agent 接入」中选择 Cursor、ChatGPT（Codex）、QoderCN、Qoder、Cline 或通用 MCP 客户端，生成接入文档。按文档合并客户端配置并重载 MCP。[接入与派单](docs/MCP.md)
3. **完成自检。** 先执行 `tools/list`，用 `bridge_identify` 申报主导模型的供应商和具体型号，再用 `bridge_info` 核对接入配置、授权项目和推理后端。
4. **试用纯文本任务。** 请云端助手通过 `bridge_submit` 把一个问题交给本地模型。需要读文件或运行测试时，再导入项目并明确授权文件范围和测试预设。[项目配置](docs/PROJECTS.md)

## 任务与数据

- **队列。** 排队状态保存在内存中。调度器重启后，原主导助手核对已有结果，再决定是否重新派单。
- **文件与测试。** 桌面端只读取已授权项目中明确选定的内容，按本机登记的预设执行测试。选中的内容和测试回执摘要会发送到调度器和配置的推理服务。
- **网页查询。** 启用搜索后，调度器会将查询发给选定的搜索引擎或外部 MCP。请只发送可以公开查询的关键词和网址。
- **日志。** 桌面测试日志与调度诊断日志各保留至多 7 天、512 MiB。任务记录、测试证据和配置各有独立的留存规则。

## 模型准入与许可

本项目声援 [MITNC 倡议](https://github.com/the-shop/mitnc/blob/v1.1/versions/MITNC-1.0/LICENSE)，采用自己的 [Agent Bridge 免费软件专有许可协议 1.0](LICENSE)。允许个人及企业内部使用、自行部署和免费分享完整原版发行包。协议列明了转售、修改、商业托管和模型接入限制。

Anthropic 及其关联公司的模型（含 Claude 系列）禁止接入。主导助手须如实申报供应商和具体型号。Bridge 与调度器分别检查自报信息，申报记录仅在两端内存中保留 168 小时。切换模型时须重新申报。此机制依赖调用方如实声明。

## 反馈

一般问题和建议可通过 [Issues](https://github.com/QuattroRunner/agentbridge/issues) 提交。涉及凭据或安全问题时请先阅读[安全反馈说明](SECURITY.md)。

[版本记录](CHANGELOG.md) · [第三方声明](THIRD-PARTY-NOTICES.txt)
