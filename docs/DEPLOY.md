# 部署调度器

使用 Docker 和支持 `docker compose up --wait` 的 Compose v2 或更高版本。选择 Docker 引擎的架构，`x86_64` 对应 `amd64`，`aarch64` 对应 `arm64`。下载同一版本的镜像压缩包、[Compose 文件](../docker-compose.yml) 和 [环境变量示例](../.env.example)，放在同一目录。下文的命令均在该目录执行。

## 先试运行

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

## 让其他设备连接

默认端口只绑定到调度主机的回环地址。局域网使用时将 `LISTEN_IP` 改成主机可达的网卡地址，将 `PUBLIC_URL` 设成客户端实际使用的完整地址，端口与 `HOST_PORT` 一致。首次初始化后还需在管理页同步更新展示地址。地址示例为 `http://scheduler.lan:18420`，需确保各设备能解析该主机名。

修改配置后执行 `docker compose up -d --wait`。HTTP 明文传输凭据及任务内容。跨不可信网络时请通过受信任的 HTTPS 反向代理访问，转发 Authorization，请求超时建议至少 60 秒。

## 配置推理服务

修改 `.env` 前，先在管理页暂停收单，等待执行中的任务完成或主动退回，核对推理槽和本地测试资源已释放。切换后端类型要求处于暂停状态且推理槽空闲。

### llama 直连

以下内容使用示例主机名。请替换为容器可以访问的推理地址以及 `GET /v1/models` 返回的实际模型 ID。

```dotenv
BACKEND=llama_direct
BACKEND_URL=http://inference.lan:8080/v1
MODEL=your-model-id
BACKEND_TOKEN=
```

接口需要支持 `GET /v1/models` 和 `POST /v1/chat/completions`。使用 Bearer 认证时在 `BACKEND_TOKEN` 填写凭据值，省略前缀。容器内的 `127.0.0.1` 指向容器自身。

### Qwen4 MCP

```dotenv
BACKEND=qwen4_mcp
BACKEND_URL=http://inference.lan:13001/mcp
MODEL=your-model-id
BACKEND_TOKEN=
```

需要可通过 HTTP 访问、兼容 `delegate_to_qwen4` 和 `close_qwen4_task` 工具契约的服务。模型 ID 和凭据按实际后端填写。

### 可选的搜索 MCP

设置 `WEB_SEARCH_URL` 和所需的 `WEB_SEARCH_TOKEN`，留空 URL 可关闭搜索。调度器通过 `tools/list` 发现支持的网页工具。检查管理页中的可用状态后重载宿主 MCP。查询直接发往搜索服务，使用该服务的网络出口。

### 应用配置

```sh
docker compose up -d --wait
docker compose exec scheduler scheduler admin status
```

确认管理页显示目标后端、模型和探测结果，恢复收单，再发起一次纯文本任务。模型探测约每 30 秒执行一次。检查进程可用 `GET /healthz`，实际推理能力请通过试单确认。

## 日常维护

- **查看日志**　执行 `docker compose exec scheduler scheduler logs`。诊断日志与推理槽核实记录共用 7 天和 512 MiB 限额。
- **撤销申报**　在管理页选中对应设备、接入配置和客户端的申报记录并撤销。下一次业务调用需要重新申报。设备丢失时请吊销或轮换设备 Token。
- **重启**　排队和执行中的任务会交还原主导，原幂等键只取回已有记录。先核对正在运行的测试和上游请求，再决定是否重新派单。推理槽显示 `unknown` 时，核实上游已停止后在管理页提供依据并释放。
- **升级**　先暂停、处理活动任务，再执行 `docker compose down`。备份 `.env` 和命名卷 `state`，导入新镜像，在同一 Compose 项目下更新配置并启动。升级后重新申报模型。回退时使用匹配的旧版镜像、配置和数据备份。
- **停用**　`docker compose down` 保留命名卷。卷内有管理员凭据、设备设置、任务记录及证据摘要，请按实际留存需求处理。
