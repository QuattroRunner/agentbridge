# 部署调度器

当前公开版为 [v1.4.0](https://github.com/QuattroRunner/agentbridge/releases/tag/v1.4.0)。在推理主机上运行一个 Docker 调度器，每台使用编程助手的电脑各自[安装桌面端](INSTALL.md)，连接同一个调度器。文末附有 [v1.5.0 原生部署与设置预览](#preview)。

## Docker 部署 · v1.4.0

使用 Docker 和支持 `docker compose up --wait` 的 Compose v2 或更高版本。选择 Docker 引擎的架构，`x86_64` 对应 `amd64`，`aarch64` 对应 `arm64`。下载同一版本的镜像压缩包、[Compose 文件](../docker-compose.yml) 和 [环境变量示例](../.env.example)，放在同一目录。下文的命令均在该目录执行。

### 先试运行

以 Linux x86-64 为例。首次部署时复制配置文件。已有配置的主机请沿用现有 `.env`。

```sh
docker info --format '{{.Architecture}}'
docker load -i Agent-Bridge-Scheduler-1.4.0-linux-amd64.tar.gz
test -e .env || cp .env.example .env
chmod 600 .env
docker compose up -d --wait
docker compose exec scheduler scheduler admin-token
```

ARM64 主机改用 `Agent-Bridge-Scheduler-1.4.0-linux-arm64.tar.gz`，在启动前将 `.env` 的 `SCHEDULER_ARCH` 改为 `arm64`。镜像从本地加载。Compose 会按架构选择 `agent-bridge-scheduler:1.4.0-amd64` 或 `agent-bridge-scheduler:1.4.0-arm64`。

在 Docker 主机打开 [调度管理页](http://127.0.0.1:18420/)，用终端显示的管理员 Token 登录。首次启动会在数据卷中生成该 Token。每台桌面设备单独签发一个设备 Token，完整值仅显示一次。请将设备 Token 填入桌面端的「设置」。

默认 `BACKEND=mock` 返回模拟结果，适合先做[纯文本联调](MCP.md)。上游推理和网页搜索均可由管理员自行部署。

### 让其他设备连接

默认端口只绑定到调度主机的回环地址。局域网使用时将 `LISTEN_IP` 改成主机可达的网卡地址，将 `PUBLIC_URL` 设成客户端实际使用的完整地址，端口与 `HOST_PORT` 一致。首次初始化后还需在管理页同步更新展示地址。地址示例为 `http://scheduler.lan:18420`，需确保各设备能解析该主机名。

修改配置后执行 `docker compose up -d --wait`。HTTP 明文传输凭据及任务内容。跨不可信网络时请通过受信任的 HTTPS 反向代理访问，转发 Authorization，请求超时建议至少 60 秒。

### 配置推理服务

修改 `.env` 前，先在管理页暂停收单，等待执行中的任务完成或主动退回，核对推理槽和本地测试资源已释放。切换后端类型要求处于暂停状态且推理槽空闲。

#### llama 直连

以下内容使用示例主机名。请替换为容器可以访问的推理地址以及 `GET /v1/models` 返回的实际模型 ID。

```dotenv
BACKEND=llama_direct
BACKEND_URL=http://inference.lan:8080/v1
MODEL=your-model-id
BACKEND_TOKEN=
```

接口需要支持 `GET /v1/models` 和 `POST /v1/chat/completions`。使用 Bearer 认证时在 `BACKEND_TOKEN` 填写凭据值，省略前缀。容器内的 `127.0.0.1` 指向容器自身。

#### Qwen4 MCP

```dotenv
BACKEND=qwen4_mcp
BACKEND_URL=http://inference.lan:13001/mcp
MODEL=your-model-id
BACKEND_TOKEN=
```

需要可通过 HTTP 访问、兼容 `delegate_to_qwen4` 和 `close_qwen4_task` 工具契约的服务。模型 ID 和凭据按实际后端填写。

#### 可选的搜索 MCP

设置 `WEB_SEARCH_URL` 和所需的 `WEB_SEARCH_TOKEN`，留空 URL 可关闭搜索。调度器通过 `tools/list` 发现支持的网页工具。检查管理页中的可用状态后重载宿主 MCP。查询直接发往搜索服务，使用该服务的网络出口。

#### 应用配置

```sh
docker compose up -d --wait
docker compose exec scheduler scheduler admin status
```

确认管理页显示目标后端、模型和探测结果，恢复收单，再发起一次纯文本任务。模型探测约每 30 秒执行一次。检查进程可用 `GET /healthz`，实际推理能力请通过试单确认。

### 日常维护

- **查看日志**　执行 `docker compose exec scheduler scheduler logs`。诊断日志与推理槽核实记录共用 7 天和 512 MiB 限额。
- **撤销申报**　在管理页选中对应设备、接入配置和客户端的申报记录并撤销。下一次业务调用需要重新申报。设备丢失时请吊销或轮换设备 Token。
- **重启**　排队和执行中的任务会交还原主导，原幂等键只取回已有记录。先核对正在运行的测试和上游请求，再决定是否重新派单。推理槽显示 `unknown` 时，核实上游已停止后在管理页提供依据并释放。
- **升级**　先暂停、处理活动任务，再执行 `docker compose down`。备份 `.env` 和命名卷 `state`，导入新镜像，在同一 Compose 项目下更新配置并启动。升级后重新申报模型。回退时使用匹配的旧版镜像、配置和数据备份。
- **停用**　`docker compose down` 保留命名卷。卷内有管理员凭据、设备设置、任务记录及证据摘要，请按实际留存需求处理。

<a id="preview"></a>

## v1.5.0 原生部署与设置预览

以下截图使用演示数据。Windows 和 macOS 原生程序、Ollama 直连和内置搜索属于 v1.5.0 预览功能。当前下载和仓库内的 Compose 文件对应 v1.4.0。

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

- **同机使用**　保留 `127.0.0.1:18420`。原生版监听端口可填 1–65535。修改地址或端口后点击「保存服务设置」，按 `Ctrl+C` 停止调度器，再重新启动。从新地址打开管理页，并同步修改桌面端的「调度地址」。启动环境中的 `BIND` 和 `PORT` 分别优先于已保存的地址和端口。
- **登录自启**　原生版勾选「登录系统时启动调度器」并保存，当前用户下次登录时会打开调度器终端。移动启动文件后，在新位置重新启用。登录启动项记录程序位置和显式指定的 `DATA_DIR`，临时设置的其他环境变量需在登录环境中另行提供。
- **局域网共享**　原生版可绑定主机的局域网 IPv4 地址，`0.0.0.0` 监听所有 IPv4 网卡。Docker 版在 `.env` 设置 `LISTEN_IP`、`HOST_PORT` 和 `PUBLIC_URL`，再执行 `docker compose up -d --wait`。管理页显示容器内监听地址，宿主机端口可用 `docker compose port scheduler 18420` 查看。Compose 的 `restart` 策略控制容器重启。
- **桌面端访问地址**　在「部署地址与预算设置」核对「客户端可达的服务地址」，例如 `http://scheduler.lan:18420`，确保桌面电脑能解析该主机名。HTTP 以明文传输凭据和任务内容。跨不可信网络时使用受信任的 HTTPS 反向代理，转发 `Authorization`，读取超时建议至少 60 秒。

### 联网设置

![调度器联网设置中的两项搜索授权、搜索引擎、代理和每单限额](images/search-zh-CN.png)

默认关闭联网。已配置 `WEB_SEARCH_URL` 且尚未保存联网设置的实例沿用主导端的外部 MCP 访问权限。两项权限可以分别开启，搜索词会发送给选定的服务。

- **允许主导模型联网搜索**　主导 Agent 通过桌面端调用搜索工具，独立于任务队列和推理次数。保存后等待桌面端同步，重载宿主 MCP，用 `tools/list` 和 `bridge_info.connection.web_search` 检查。
- **允许本地模型自主搜索**　直连 Ollama 或 llama.cpp 时，本地模型可提出公开关键词。调度器释放推理槽，搜索完成后把结果写入任务历史并重新排队。每次最多请求 5 条，每单默认最多 2 次，可设 1–10 次。每次解读搜索结果还需一轮推理，请为 `max_inference_calls` 留出额度。Qwen4 MCP 的内部联网策略由其服务管理。

选择 **DuckDuckGo** 或 **Wikipedia** 即可通过调度器检索公开资料。Wikipedia 根据关键词选择中文或英文站点。代理留空时直连，也可填带端口且不含用户名、密码的 HTTP、HTTPS 或 SOCKS5 地址，例如 `http://127.0.0.1:7890`。容器版请使用容器可达的代理地址。

使用外部搜索 MCP 时，在启动环境中设置 `WEB_SEARCH_URL`，按需设置 `WEB_SEARCH_TOKEN`，重启原生程序或重新创建容器。选择 `MCP` 并点击「保存联网设置」。调度器定期探测上游支持的工具，搜索服务负责对外访问和代理配置。
