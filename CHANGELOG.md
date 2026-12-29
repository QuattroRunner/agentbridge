# 版本记录

## 调度器 1.5.0 · 功能预览

- Windows x64 和 macOS 通用版可直接连接本机 Ollama 或 llama.cpp。管理页支持刷新模型列表、设置上下文、调整监听端口和登录自启。[原生部署与设置预览](docs/DEPLOY.md#preview)
- 联网设置可以分别授权主导模型和直连的本地模型。支持 DuckDuckGo、Wikipedia 和外部搜索 MCP。本地模型搜索时释放推理槽，取得结果后重新排队。

当前[公开下载](https://github.com/QuattroRunner/agentbridge/releases/tag/v1.4.0)和仓库内的 Docker Compose 文件对应 v1.4.0。

## 1.4.0 · 首个公开发行版

- 提供 macOS Apple Silicon、Windows x64 桌面端，以及 Linux amd64 和 arm64 的 Docker 调度镜像。[下载与安装](README.md)
- 支持 llama 直连和 Qwen4 MCP。调度器串行分配推理槽，可将网页查询转发到单独配置的搜索 MCP。排队任务在调度进程重启后退回主导助手。
- 提供六类 MCP 接入文档、项目级授权、文件发送预览、本机测试预设和回执验收。桌面端和管理页均支持七种语言及深浅主题。
- 主导模型首次接入需通过 `bridge_identify` 申报供应商和具体型号。两端在内存中保存申报，最长有效期为 168 小时。适用的模型限制与使用范围见[免费软件专有许可](LICENSE)。
- Windows 安装程序支持选择安装目录、升级保留用户数据及从系统应用列表卸载。卸载时会单独询问每个外部项目源码目录的处理方式。[升级和卸载](docs/INSTALL.md)

请配套使用 1.4.0 桌面端和调度器。升级后在桌面端重新生成接入文档，重载 MCP 并申报主导模型。四个发行文件的 SHA-256 可在[校验清单](SHA256SUMS)中查看。
