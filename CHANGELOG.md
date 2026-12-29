# 版本记录

## 1.5.0 · 桌面端与调度器

- 桌面端提供 Windows x64 安装 ZIP 和 macOS Apple Silicon DMG。MCP 服务根据调度器选择的搜索引擎提供对应参数。选择内置引擎时，`search` 仅接收 `query` 和可选的 `limit`。[安装与升级](docs/INSTALL.md)
- 调度器新增 Windows x64 和 macOS 通用版，可直接连接本机 Ollama 或 llama.cpp。管理页支持刷新模型列表、设置上下文、调整监听端口和登录自启。[原生部署与设置](docs/DEPLOY.md)
- Linux amd64 和 arm64 镜像增加 Ollama 支持。Docker 用户请同时更新镜像和 Compose 文件，沿用原有 `.env` 与数据卷。[部署文件](docker-compose.yml)
- 联网设置可以分别授权主导模型和直连的本地模型。支持 DuckDuckGo、Wikipedia 和外部搜索 MCP。本地模型搜索时释放推理槽，取得结果后重新排队。

调度器 1.5.0 兼容桌面端 1.4.0。更新前请暂停收单，完成或退回在途任务。重启后重载 MCP，由主导助手重新申报模型，按需重新派单。[下载桌面端和调度器](https://github.com/QuattroRunner/agentbridge/releases/tag/v1.5.0) · [六个发行包的校验清单](SHA256SUMS)

![Agent Bridge 架构图。Cursor 或 Codex 中的云端模型通过本机 MCP 向桌面端派单。桌面端读取授权文件、执行测试，调度器为多个项目排队调用本地模型并按权限搜索。报告和证据返回原会话验收。](docs/images/architecture-zh-CN.png)

## 1.4.0 · 首个公开发行版

- 提供 macOS Apple Silicon、Windows x64 桌面端，以及 Linux amd64 和 arm64 的 Docker 调度镜像。[下载与安装](README.md)
- 支持 llama 直连和 Qwen4 MCP。调度器串行分配推理槽，可将网页查询转发到单独配置的搜索 MCP。排队任务在调度进程重启后退回主导助手。
- 提供六类 MCP 接入文档、项目级授权、文件发送预览、本机测试预设和回执验收。桌面端和管理页均支持七种语言及深浅主题。
- 主导模型首次接入需通过 `bridge_identify` 申报供应商和具体型号。两端在内存中保存申报，最长有效期为 168 小时。适用的模型限制与使用范围见[免费软件专有许可](LICENSE)。
- Windows 安装程序支持选择安装目录、升级保留用户数据及从系统应用列表卸载。卸载时会单独询问每个外部项目源码目录的处理方式。[升级和卸载](docs/INSTALL.md)

首次接入请在桌面端生成接入文档，重载 MCP 并申报主导模型。四个 1.4.0 发行文件的 SHA-256 可在[当版校验清单](https://github.com/QuattroRunner/agentbridge/releases/download/v1.4.0/SHA256SUMS)中查看。
