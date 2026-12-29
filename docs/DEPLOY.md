# 部署调度器 v1.5.0

推荐使用同一份 [v1.5.0 发行版](https://github.com/QuattroRunner/agentbridge/releases/tag/v1.5.0) 中的调度器和桌面端。在运行本地模型的电脑上启动调度器，每台使用编程助手的电脑各自[安装桌面端](INSTALL.md)。多台电脑和多个项目可以共用同一个推理服务。

- 使用本机显卡运行 Ollama 或 llama.cpp 时，选择 [Windows 或 macOS 原生版](#native)。
- 已有 Docker 主机时，按引擎架构选择 [Linux 容器镜像](#docker)。
- 正在使用 v1.4.0 调度器时，先阅读[升级步骤](#upgrade)。

按平台下载发行包并核对 SHA-256。下方截图使用演示数据。[下载与安装](../README.md) · [SHA256SUMS](../SHA256SUMS)

![Agent Bridge 架构图。Cursor 或 Codex 中的云端模型通过本机 MCP 向桌面端派单。桌面端读取授权文件、执行测试，调度器为多个项目排队调用本地模型并按权限搜索。报告和证据返回原会话验收。](images/architecture-zh-CN.png)

<a id="native"></a>

## Windows 和 macOS 原生部署

### 1. 在本机启动一种推理服务

**Ollama**　打开 Ollama 应用，或在终端运行 `ollama serve` 并保持服务运行。在另一个终端执行 `ollama list` 查看已下载模型。首次使用可下载一个适合本机内存的模型，例如运行 `ollama pull qwen3:4b`。调度器通过 `127.0.0.1:11434` 读取模型列表，过滤标记为云端的模型。

**llama.cpp**　准备支持本机 GPU 的 llama.cpp 和 GGUF 模型文件。将下面的文件路径换成实际路径，按可用显存调整 `-ngl` 指定的 GPU 层数。`--alias` 决定管理页显示的模型名。

```sh
llama-server -m "path/to/model.gguf" --alias my-model --host 127.0.0.1 --port 8080 -ngl 99
```

推理引擎负责加载模型和分配 GPU。完成一次实际推理后，可用 `ollama ps` 查看模型使用的处理器，或查看 `llama-server` 启动日志中的 GPU 层数。

### 2. 启动调度器

完整解压 ZIP 并双击对应的启动文件。macOS 通用版适用于 Apple Silicon 和 Intel。Windows 包采用 x64 架构。

| 平台 | 调度器压缩包 | 启动文件 |
|---|---|---|
| Windows | `Agent-Bridge-Scheduler-1.5.0-win-x64.zip` | `Agent-Bridge-Scheduler.exe` |
| macOS | `Agent-Bridge-Scheduler-1.5.0-mac-universal.zip` | `Start.command` |

保持终端窗口打开。浏览器会打开[本机管理页](http://127.0.0.1:18420/)，用终端中显示的 `Admin token` 登录。若浏览器未自动打开，访问终端里的 `Dashboard` 地址。右上角可以选择语言和外观，浏览器按访问地址记忆选择。

### 3. 选模型并配对桌面端

1. 打开「模型设置 → 本地推理服务」，选择 Ollama 或 llama.cpp，核对本机端口。点击「刷新模型列表」，选中本地模型并点击「保存模型」。首次保存成功后，调度器即可收单。
2. 点击「添加设备」，输入设备名，点击「签发 Token」。每台开发电脑单独签发，完整的设备 Token 仅显示一次。
3. 同机桌面端使用默认调度地址 `http://127.0.0.1:18420` 和刚签发的设备 Token。按[桌面端安装指南](INSTALL.md)测试连接，再通过 [MCP 发送纯文本任务](MCP.md)核验推理。

![示例调度器使用 Ollama，已有两台设备在线，另有两轮推理在排队](images/scheduler-zh-CN.png)

原生版默认采用 `BACKEND=local`，推理地址固定为本机回环地址。服务需要 Bearer 认证时，在启动调度器的环境中提供 `BACKEND_TOKEN_FILE` 或 `BACKEND_TOKEN`。设置 `NO_BROWSER=1` 可自行打开管理页。

<a id="docker"></a>

## Linux Docker 部署

使用支持 `docker compose up --wait` 的 Compose v2 或更高版本。将对应架构的镜像压缩包、[docker-compose.yml](../docker-compose.yml) 和 [.env.example](../.env.example) 放在同一目录，在该目录执行命令。

### 1. 导入镜像并准备环境

```sh
docker info --format '{{.Architecture}}'
```

| Docker 引擎架构 | 镜像压缩包 | `.env` 中的 `SCHEDULER_ARCH` |
|---|---|---|
| `x86_64` / `amd64` | `Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz` | `amd64` |
| `aarch64` / `arm64` | `Agent-Bridge-Scheduler-1.5.0-linux-arm64.tar.gz` | `arm64` |

以 Linux x86-64 为例。ARM64 主机请替换镜像文件名，并在启动前修改 `SCHEDULER_ARCH`。升级时沿用已有的 `.env`。

```sh
docker load -i Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz
test -e .env || cp .env.example .env
chmod 600 .env
```

### 2. 选择后端并启动

默认 `BACKEND=mock` 可先验证配对、派单和验收流程，返回固定的模拟报告。要获得真实回答，请在 `.env` 中选用下表的一行，将示例主机名换成容器可达的地址。容器内的 `127.0.0.1` 指向容器自身。

| `BACKEND` | `BACKEND_URL` 示例 | `MODEL` 的取值 |
|---|---|---|
| `ollama` | `http://inference.lan:11434` | `GET /api/tags` 返回的本地完整名称，例如 `qwen3:4b` |
| `llama_direct` | `http://inference.lan:8080/v1` | `GET /v1/models` 返回的模型 ID 或别名 |
| `qwen4_mcp` | `http://inference.lan:13001/mcp` | 实际模型名。服务需提供 `delegate_to_qwen4` 和 `close_qwen4_task` |

以 Ollama 为例，在推理主机运行 `ollama list` 确认模型名和标签。将 `.env` 中的对应字段改为实际值。

```dotenv
BACKEND=ollama
BACKEND_URL=http://inference.lan:11434
MODEL=qwen3:4b
```

Ollama 要在容器可达的接口上监听。若它只监听推理主机的回环地址，可在推理主机通过 `OLLAMA_HOST` 指定容器可达的网卡地址和端口，重启 Ollama，并限制该端口只允许受信任的调度主机访问。使用 Docker Desktop 时，容器通常可以通过 `host.docker.internal` 访问宿主机。Ollama 需要支持 `GET /api/tags` 和 `POST /api/chat`，llama.cpp 需要支持 `GET /v1/models` 和 `POST /v1/chat/completions`。

使用本版 Compose 文件中的 `BIND: 0.0.0.0` 让调度器在**容器内部**接收转发到 `18420` 的连接，Ollama 后端也依赖此设置。**宿主机**通过 `.env` 的 `LISTEN_IP` 和 `HOST_PORT` 控制发布范围，默认只允许本机访问 `127.0.0.1:18420`。`PUBLIC_URL` 填桌面端实际使用的完整调度地址。

推理服务要求认证时，在 `BACKEND_TOKEN` 填写凭据值，省略 `Bearer` 前缀。`UPSTREAM_TIMEOUT_SECONDS` 记录上游实际超时时间，`0` 表示未知。任务的单次推理时限在管理页另设。

```sh
docker compose up -d --wait
docker compose exec scheduler scheduler admin-token
docker compose exec scheduler scheduler admin status
```

在 Docker 主机打开[调度管理页](http://127.0.0.1:18420/)，使用终端显示的管理员 Token 登录，核对后端和模型。点击「添加设备」，为每台开发电脑签发设备 Token，再[连接桌面端](INSTALL.md)。`GET /healthz` 检查调度进程，后端探测约每 30 秒执行一次，实际推理请用[纯文本任务](MCP.md)核验。

已启动实例切换后端前，先点击「暂停收单」，等待完成或点击「退回任务」，核实推理槽空闲、设备资源已释放。修改 `.env` 后再次执行 `docker compose up -d --wait`，确认探测成功，再点击「恢复收单」。

## 调度管理页

### 模型设置与任务预算

更换模型、端口或上下文前，先完成或退回在办任务，验收待审报告并确认推理槽及设备资源已释放。原生版从管理页选模型，Docker 版从部署环境读取后端。两种部署都可以调整以下参数。

| 参数 | 如何设置 |
|---|---|
| 单次推理输入上限（字节） | 初始值来自 `CONTEXT_BYTES`，默认 524288。可设 1024–16777216，统计任务、历史、搜索结果和测试回执等内容。管理页保存的值优先。 |
| Ollama 上下文长度（Token） | `0` 跟随引擎，或指定 512–1048576。实际容量受模型和显存限制。llama.cpp 在启动 `llama-server` 时用 `-c` 设置。 |
| 任务预算 | 展开「部署地址与预算设置」，调整排队时间、整单时限、单次推理时限、推理次数、输入大小及测试次数等默认值和上限。保存后对新任务生效。 |

`max_input_bytes` 限制提交时的请求大小。多轮推理会增加历史内容，遇到 `context_too_large` 时可缩小输入范围或调整单次推理输入上限。`max_queue_wait_seconds` 跨轮累计，设为 `0` 时每轮都要求立即取得空闲推理槽。

### 服务设置

![原生调度器的服务设置，显示当前监听地址、端口和登录启动选项](images/service-zh-CN.png)

- **同机使用**　保留 `127.0.0.1:18420`。原生版监听端口可填 1–65535。修改地址或端口后点击「保存服务设置」，按 `Ctrl+C` 停止调度器，再重新启动。从新地址打开管理页，同步修改桌面端的「调度地址」并重新填写设备 Token。启动环境中的 `BIND` 和 `PORT` 分别优先于已保存的地址和端口。
- **登录自启**　原生版勾选「登录系统时启动调度器」并保存，当前用户下次登录时会打开调度器终端。移动启动文件后，在新位置重新启用。登录启动项记录程序位置和显式指定的 `DATA_DIR`，临时设置的其他环境变量需在登录环境中另行提供。
- **局域网共享**　原生版可绑定主机的局域网 IPv4 地址，`0.0.0.0` 监听所有 IPv4 网卡。Docker 版在 `.env` 设置 `LISTEN_IP`、`HOST_PORT` 和 `PUBLIC_URL`，再执行 `docker compose up -d --wait`。管理页显示容器内监听地址，宿主机端口可用 `docker compose port scheduler 18420` 查看。Compose 的 `restart` 策略控制容器重启。
- **桌面端访问地址**　在「部署地址与预算设置」核对「客户端可达的服务地址」，例如 `http://scheduler.lan:18420`，确保桌面电脑能解析该主机名。HTTP 以明文传输凭据和任务内容。跨不可信网络时使用受信任的 HTTPS 反向代理，转发 `Authorization`，读取超时建议至少 60 秒。

<a id="search"></a>

### 联网设置

![调度器联网设置中的两项搜索授权、搜索引擎、代理和每单限额](images/search-zh-CN.png)

新建实例使用默认配置时，两项联网权限都关闭。配置了 `WEB_SEARCH_URL` 且尚未保存联网设置时，调度器沿用 v1.4.0 的行为，为主导端启用外部搜索 MCP。选定搜索引擎后，按需要分别勾选下列两项，点击「保存联网设置」。两项均取消勾选并保存即可关闭调度器提供的网页查询。

- **允许主导模型联网搜索**　主导 Agent 通过桌面端调用搜索工具，独立于任务队列和推理次数。保存后等待桌面端同步，重载宿主 MCP。桌面端 v1.5.0 会按调度器选定的引擎更新 `tools/list` 中的工具说明和参数。[检查搜索工具](MCP.md#search)
- **允许本地模型自主搜索**　直连 Ollama 或 llama.cpp 时，本地模型可提出公开关键词。调度器释放推理槽，搜索完成后把结果写入任务历史并重新排队。每次最多请求 5 条，每单默认最多 2 次，可设 1–10 次。每次解读搜索结果还需一轮推理，请为 `max_inference_calls` 留出额度。Qwen4 MCP 的内部联网策略由其服务管理。

内置 **DuckDuckGo** 和 **Wikipedia** 支持关键词查询。调度器把查询词发送给所选服务。Wikipedia 根据关键词选择中文或英文站点。代理留空时直连，也可填带端口且不含用户名、密码的 HTTP、HTTPS 或 SOCKS5 地址，例如 `http://127.0.0.1:7890`。容器版请使用容器可达的代理地址。

使用外部搜索 MCP 时，在启动环境中设置 `WEB_SEARCH_URL`，按需设置 `WEB_SEARCH_TOKEN`，重启原生程序或重新创建容器。在「联网设置」选择 `MCP`，勾选所需权限并保存。调度器定期探测上游支持的工具，搜索服务负责对外访问和代理配置。

## 纯文本核验

在桌面端创建接入配置时将「授权项目」留空。完成 `bridge_identify` 后调用 `bridge_info`，确认 `connection.ready` 和 `connection.backend.available` 均为 `true`。通过 `bridge_submit` 提交一道简单的计算题。等到 `review_ready` 后，用 `bridge_result` 检查答案，确认正确再调用 `bridge_review` 验收。模拟后端只验证流程，实际模型还应答对问题。[纯文本调用示例](MCP.md)

<a id="upgrade"></a>

## 从 v1.4.0 升级

建议先更新调度器，再逐台更新桌面端。两版使用同一套 v1 协议，过渡期间桌面端 v1.4.0 可继续向调度器 v1.5.0 派单。要保留原 Docker 实例的设备配对、管理员 Token、预算和任务记录，请在原 Compose 项目中沿用 `state` 命名卷。

1. **停止接单。** 在旧版管理页点击「暂停收单」，等待任务完成或点击「退回任务」。验收待审报告，核对推理槽已空闲、设备测试资源已释放。
2. **备份。** 在原部署目录执行 `docker compose down`，保留数据卷。备份 `.env`、原 Compose 文件和 `state` 卷，记录原项目名与镜像版本。
3. **更新。** 按[容器部署说明](#docker)导入 v1.5.0 对应架构的镜像，换用新版 [docker-compose.yml](../docker-compose.yml)，保留原 `.env`。如有自定义配置，合并时核对镜像标签、容器内 `BIND: 0.0.0.0`、端口映射和 `state:/data`。更换后端时同步修改 `BACKEND`、`BACKEND_URL` 和 `MODEL`。
4. **启动核对。** 在原 Compose 项目下执行 `docker compose up -d --wait` 和 `docker compose exec scheduler scheduler admin status`。核对版本、模型、设备和[联网权限](#search)，确认探测成功后恢复收单。需要回退时，停服并恢复匹配的旧版镜像、配置和数据备份。
5. **更新桌面端并试单。** 逐台[升级到桌面端 v1.5.0](INSTALL.md#upgrade)，重载 MCP 并重新申报主导模型。调用 `bridge_info`，确认 `version` 和 `connection.version` 均为 `1.5.0`。查收退回的任务，再做一次纯文本核验。

**改用原生版。** 从 Docker 转到 Windows 或 macOS 原生版时，先处理原实例的任务并停服，保留原卷备份。原生版使用独立的用户数据目录。按[原生部署步骤](#native)选择本地模型，为各桌面端重新签发设备 Token，更新调度地址和凭据后测试连接。

## 日常维护

- **原生版更新。** 完成活动任务后按 `Ctrl+C` 停止原程序，备份用户数据目录，解压新版并沿用原数据目录启动。Windows 默认为 `%LOCALAPPDATA%\AgentBridgeScheduler`，macOS 默认为 `~/Library/Application Support/AgentBridgeScheduler`。自定义目录由 `DATA_DIR` 指定。
- **重启与接管。** 排队状态仅保存在内存中。重启后在途任务交回主导，已交付的报告可继续验收。重用原幂等键只会取回旧记录。需要重做时，由主导用新键派单。推理槽显示 `unknown` 时，先核实上游请求已经结束，再在「核实在途推理」填写依据并确认释放。
- **管理凭据。** 在解压目录运行 `.\Agent-Bridge-Scheduler.exe admin-token`（Windows PowerShell）或 `./agent-bridge-scheduler admin-token`（macOS）可再次查看管理员 Token。容器版使用 `docker compose exec scheduler scheduler admin-token`。设备丢失时请吊销或轮换设备 Token。
- **状态和日志。** 将上述命令的末尾参数换成 `admin status`、`health` 或 `logs` 可查看状态、检查进程或读取日志。诊断日志与推理槽核实记录共用 7 天、512 MiB 的留存限额。
