# 授权项目和本机测试

纯文本委派可以跳过项目登记。需要复核文件时，在持有项目的电脑上创建一个 UTF-8 JSON 文件，在「Agent 接入」中导入，创建接入配置时勾选对应项目。每台设备分别授权。

![Agent Bridge 架构图。Cursor 或 Codex 中的云端模型通过本机 MCP 向桌面端派单。桌面端读取授权文件、执行测试，调度器为多个项目排队调用本地模型并按权限搜索。报告和证据返回原会话验收。](images/architecture-zh-CN.png)

## 复核指定行

以下示例假定项目中有一个至少五行的 `README.md`。将 `root` 换成本机现有目录的绝对路径。Windows 可以使用正斜杠，macOS 可用 `/Users/用户名/work/demo`。

```json
{
  "project_id": "docs-review",
  "root": "D:/work/demo",
  "exclude": ["internal.md", "notes/*.txt"]
}
```

完成[模型申报](MCP.md)后，用 `bridge_info` 核对授权项目，再将下列参数交给 `bridge_submit`。

```json
{
  "idempotency_key": "review-readme-001",
  "project_id": "docs-review",
  "goal": "请检查这段安装说明是否漏掉前提条件。",
  "inputs": [{"path": "README.md", "lines": [1, 5]}],
  "preview": true
}
```

预览会核对申报并在本机生成清单。检查文件名、行号、字节数和摘要。确认内容可以发送给调度器和推理服务后，移除 `preview` 再提交。正式提交会重新读取文件，期间如有改动请重新预览。

- 路径相对于项目根目录，用 `/` 分隔。行号从 1 开始，含首尾两行。省略 `lines` 会选取整个文件。
- 选取内容应为 UTF-8 文本。`max_bytes` 默认限制总量为 1 MiB，调度端还会检查请求大小。请先移除密钥、凭据和无关内容。
- `exclude` 匹配项目相对路径，`*` 只匹配单层路径。符号链接、私钥和部分构建产物等会被拒绝。
- 可在 `dependencies` 中列出测试依赖的其他相对文件路径。这些依赖用于核对本机快照。遇到 `snapshot_changed` 时先检查文件、依赖和预设的变动，重新确认任务后用新键派单。

## 允许一个固定测试

下面的示例假定你已在本机准备好可直接运行的测试程序。请使用自己信任的可执行文件和参数，先在本机验证其行为。预设程序具有当前用户的系统访问权限。

```json
{
  "project_id": "demo-tests",
  "root": "D:/work/demo",
  "max_runs": 1,
  "max_run_seconds": 60,
  "presets": {
    "quick_check": {
      "executable": "D:/tools/demo-check.exe",
      "dir": ".",
      "args": ["--quick"],
      "params": {},
      "parser": "exit_code",
      "resource": "demo-runner",
      "version": "1"
    }
  }
}
```

导入并授权 `demo-tests` 后，核对 `bridge_info` 中的预设。连接实际推理服务，用 `bridge_submit` 发送以下请求。

```json
{
  "idempotency_key": "quick-check-001",
  "project_id": "demo-tests",
  "goal": "请提议运行一次 quick_check，按退出码报告通过或失败。",
  "allowed_presets": ["quick_check"],
  "max_runs": 1,
  "max_run_seconds": 60
}
```

- `allowed_presets` 限制本单可选的测试。调度器可在允许范围内提议运行，桌面端校验后执行。每次更改测试程序时更新 `version`。
- 动态参数在 `args` 中独占一项，例如 `"{mode}"`，并在 `params` 中声明为 `{"mode":{"type":"string","enum":["fast","full"]}}`。数值参数需要枚举或上下限。固定参数可用空对象。
- 多个预设共享独占资源时使用同一个 `resource`。场次数和单场限时受本机项目及本单预算约束。
- 使用 `exit_code` 解析器时，在 `bridge_result` 返回的 `receipts` 中检查 `status` 和 `exit_code`。正常退出码 0 对应 `passed`，其他正常退出码对应 `assertion_failed`。对照原始判据决定是否验收。接管任务后先确认资源释放，再启动占用相同资源的测试。

Windows 卸载时会逐个询问是否永久删除已登记的外部项目目录。选择「否」保留对应源码。[安装和卸载细节](INSTALL.md)
