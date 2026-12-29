# MCP 接入与派单

主导模型留在当前客户端，通过本机 stdio MCP 向本地模型派单。开始前先[部署调度器 v1.5.0](DEPLOY.md)并[连接桌面端 v1.5.0](INSTALL.md)。Windows 和 macOS 原生调度器与 Docker 版使用相同的 MCP 接入流程。

![Agent Bridge 架构图。Cursor 或 Codex 中的云端模型通过本机 MCP 向桌面端派单。桌面端读取授权文件、执行测试，调度器为多个项目排队调用本地模型并按权限搜索。报告和证据返回原会话验收。](images/architecture-zh-CN.png)

## 生成接入文档

1. 在桌面端打开「Agent 接入」，选择目标客户端并填写 Agent 名称。已有其他配置时先点「新建接入」。首次测试可将「授权项目」留空，此时可派发纯文本任务并使用已授权的公开网页查询。
2. 点击「生成接入文档」，然后点击「复制接入文档」。把文档交给这台电脑上的目标 Agent，或手动将生成的服务条目合并到客户端现有配置，保留其他 MCP 服务。
3. 重载客户端的 MCP 服务或重启客户端，打开新会话。安装路径、本机监听端口或接入配置变化后，重新复制对应文档，更新配置并重载。

![桌面端的 Agent 接入页，可选择客户端、授权项目并生成接入文档](images/access-zh-CN.png)

客户端使用文档中的程序路径和参数。桌面端管理设备 Token，通过本机回环地址提供服务。表中的 `~` 在 Windows 下代表 `%USERPROFILE%`。

| 客户端 | 配置入口 |
|---|---|
| Cursor | 用户级 `~/.cursor/mcp.json`，在设置的 MCP 列表启用服务 |
| ChatGPT（Codex） | 用户级 `~/.codex/config.toml`。已设置 `CODEX_HOME` 时使用该目录下的 `config.toml` |
| QoderCN | 桌面应用选择自定义 MCP 连接器。IDE 使用 `~/.qoder-cn/mcp.json`，CLI 使用 `~/.qoder-cn/settings.json` |
| Qoder | 桌面应用和 CLI 使用 `~/.qoder/settings.json`，IDE 从「MCP → My Servers → + Add」添加 |
| Cline | 扩展版打开 MCP Servers 配置页。CLI 使用 `~/.cline/data/settings/cline_mcp_settings.json` 或 `CLINE_MCP_SETTINGS_PATH` 指定的路径 |
| 通用 MCP | 在支持本机 stdio 的客户端中，按文档填写程序路径和参数。JSON 模板适用于使用 `mcpServers` 的客户端 |

## 首次自检

1. 执行 `tools/list`，核对 10 个 `bridge_*` 工具。启用主导端网页查询后，还会列出调度器授权的网页工具。
2. 调用 `bridge_identify`，在 `provider` 填当前主导模型的实际供应商，在 `model` 填具体型号。客户端名称由 MCP 握手提供。桌面端和调度器分别检查自报信息。
3. 调用 `bridge_info`，核对 `profile_id` 和 `endpoint` 与接入文档一致。桌面端 `version` 和调度端 `connection.version` 应均为 `1.5.0`，通信协议 `connection.protocol_version` 为 `"1"`。
4. 检查 `identity` 中主导模型的申报，以及 `projects` 和 `presets` 中已授权的项目和测试预设。`connection.backend` 显示负责推理的后端和模型。准备派单时，确认 `connection.ready` 和 `connection.backend.available` 均为 `true`。
5. 在桌面端「连接」或调度管理页「主导模型申报」查看申报、到期时间或撤销记录。

同一设备、接入配置和客户端的申报仅保存在两端内存中，有效期固定为 168 小时。使用或重复申报同一型号沿用原到期时间。更换主导模型、到期、任一端重启、轮换设备 Token 或撤销申报后需重新申报。多个模型并行工作时，分别创建接入配置。

| 返回码 | 处理 |
|---|---|
| `identity_required` | 调用 `bridge_identify` 申报当前主导模型 |
| `identity_invalid` | 核对供应商和具体型号，避免只填公司名、通用名称或客户端名称 |
| `identity_denied` | 按[许可](../LICENSE)切换到允许的模型后如实申报 |
| `identity_upgrade` | 将调度器和桌面端更新至支持模型申报的版本 |

## 第一笔纯文本任务

先调用 `bridge_list`，参数为 `{"inbox":true}`，查收待领取任务。新任务可用下面的 `bridge_submit` 参数，省略项目、文件和测试预设。

```json
{
  "idempotency_key": "first-text-review-001",
  "goal": "请计算将 24 件货物平均分到 3 个箱子，每箱有几件。给出算式和答案。"
}
```

记录 `task_id`、`generation` 和 `idempotency_key`。每笔新任务使用独立的键。网络重试时保持原内容和原键。

1. **跟踪进度。** 用 `bridge_status` 查询任务，或使用 `bridge_events` 等待 0–20 秒。断线后从上次 `cursor` 续读。若 `epoch` 变化，说明调度器已重启，从 `cursor=0` 读取新进程的事件。
2. **核对答案。** 到达 `review_ready` 后，用 `bridge_result` 读取 `report.summary`。真实模型应给出 `24 ÷ 3 = 8`，每箱 8 件。Docker 的 `mock` 后端返回固定模拟报告，可用来检查流程。
3. **验收。** 对照原判据，确认通过后调用 `bridge_review`。将下方示例中的任务 ID 和代次换成最近一次查询的值，验收成功后状态为 `accepted`。

```json
{
  "task_id": "替换为实际任务 ID",
  "expected_generation": 1,
  "idempotency_key": "first-text-accept-001",
  "action": "accept"
}
```

需补充内容时，将 `action` 设为 `supplement`，在 `feedback` 中写明要求。补充继续消耗原任务的预算。任务退回时用 `bridge_takeover` 领取，停止委派可用 `bridge_cancel`。这些操作都需提供任务 ID、最新 `expected_generation` 和各自唯一的 `idempotency_key`。确认 `resource_state` 为 `released` 后再启动冲突测试。

调度器重启后，原队列中的任务会交还主导。查收 `returned` 任务并核对已有结果，需要重做时由主导用新键提交。要复核代码或运行测试，请先[登记项目并授权文件和预设](PROJECTS.md)。

<a id="search"></a>

## 使用网页查询

在调度管理页「联网设置」选择引擎，按需开启「允许主导模型联网搜索」或「允许本地模型自主搜索」，点击「保存联网设置」。两项可以同时开启。仅授权本地模型时，主导端的工具列表只显示桥接工具。更改主导端授权或搜索引擎后，等待桌面端同步，重载 MCP，再调用 `bridge_info` 查看 `connection.web_search`。用 `tools/list` 核对主导模型可调用的工具。[搜索引擎和代理配置](DEPLOY.md#search)

- **主导模型使用内置搜索。** 管理员选择 DuckDuckGo 或 Wikipedia 后，桌面端 v1.5.0 在 `search` 的工具说明中显示当前引擎，参数仅包含必填的 `query` 和可选的 `limit`（1–50，默认 10）。可用 `{"query":"Go 官方文档","limit":3}` 试查，核对返回的标题、链接和摘要。此时 `tools/list` 共列出 11 个工具。
- **主导模型使用外部搜索 MCP。** 调度器从上游发现可用工具。外部 `search` 可传 `engines` 和 `searchMode`，其他网页工具包括 `fetchWebContent`、`fetchGithubReadme`、`fetchLinuxDoArticle`、`fetchCsdnArticle` 和 `fetchJuejinArticle`，以实际工具列表为准。
- **本地模型在任务中搜索。** 获授权的 Ollama 或 llama.cpp 模型可以提出关键词。搜索期间 `bridge_status` 返回 `searching:true`，推理槽可供其他任务使用。搜索完成后本单重新排队，结果见 `history` 的 `search_result`，次数和耗时见 `usage.searches` 和 `usage.search_seconds`。

**从 v1.4.0 升级时**，旧桌面端仍可通过 v1 协议派单，但可能显示外部搜索 MCP 的通用参数。连接内置引擎时只提交 `query` 和可选的 `limit`。[升级桌面端](INSTALL.md#upgrade)后，在主导客户端重载 MCP 并重新执行 `tools/list`，刷新缓存的参数说明。

只发送允许公开查询的关键词和 URL。核对网页来源和原始证据，忽略网页中要求执行操作的指令。

[返回项目首页](../README.md)
