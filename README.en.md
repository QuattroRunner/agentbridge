# Agent Bridge

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · **English** · [日本語](README.ja.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Deutsch](README.de.md)

Keep using your chosen cloud model in Cursor or ChatGPT (Codex) and bring a local LLM into the same development workflow. Agent Bridge connects them through an MCP server on your computer. You can delegate work and review the results in the same chat, without switching models or opening a second window.

[Download Desktop and Scheduler v1.5.0](https://github.com/QuattroRunner/agentbridge/releases/tag/v1.5.0) · [SHA-256](SHA256SUMS) · [License](LICENSE) · [Issues](https://github.com/QuattroRunner/agentbridge/issues)

![Desktop overview showing Cursor and Codex connected to the scheduler and Ollama through local MCP](docs/images/overview-en.png)

*All screenshots use sample projects, devices and tasks.*

<details>
<summary>View agent access and project permissions</summary>

![Choosing which projects ChatGPT (Codex) can access before generating the MCP setup guide](docs/images/access-en.png)

</details>

## How cloud and local models build features together

The cloud model leads the project. It clarifies requirements, breaks down the work and sets acceptance criteria. While it works on one part of a feature, it can ask a local model to design another part, check calculations or review code. Passing along only the relevant context and bringing the findings and test evidence back to the original chat can reduce repeated input and save cloud tokens. The cloud model checks the results against the original goal and resolves any misunderstandings before integrating the changes.

![Agent Bridge architecture. A cloud model in Cursor or Codex delegates through local MCP. The desktop app reads approved files and runs tests. The scheduler queues requests from multiple projects for a local model and controls web search. Reports and evidence return to the original chat for review.](docs/images/architecture-en.png)

Consider adding **resumable downloads** to an application.

1. **Develop in parallel.** The cloud model defines the interface and connects the progress indicator. The local model uses the selected code to design the resume logic and suggest code snippets and test cases.
2. **Check the design independently.** The local model can challenge an assumption with a counterexample. If a server ignores a `Range` request and returns the entire file, appending the response will duplicate data. The local model can propose a test from the approved presets. The desktop app runs it on your machine and reports the result.
3. **Review in the original chat.** The local model returns recommendations and evidence through a read-only interface. The cloud model checks the file size and contents, decides what to change and whether to run more tests, and integrates the verified changes.

**Multiple projects can share one inference server.** The scheduler queues local inference requests across projects and computers, processing one request at a time. While a Mac runs a test for one project, the local model can review code for another project on Windows. Both cloud agents can keep working in their own conversations.

## Scheduler v1.5.0

To use your computer’s GPU, run the scheduler directly on Windows or macOS and connect it to Ollama or llama.cpp on the same machine. The inference engine loads the model and handles GPU acceleration. The dashboard shows connected devices, queued requests and the model’s context setting.

![Scheduler running one inference request on Ollama with two devices online and two more requests queued](docs/images/scheduler-en.png)

<details>
<summary>View service and web search settings</summary>

The native scheduler listens on `127.0.0.1:18420` by default and can start at login. After changing the address or port, restart it and update the URL in the desktop app. For Docker, configure ports and the restart policy in Compose.

![Service settings for the listening address, port and launch at login](docs/images/service-en.png)

The lead model and the directly connected local model have separate search permissions. Both default to off on a fresh install. Choose DuckDuckGo, Wikipedia or a configured search MCP server and set a per-task search limit for the local model. Reload MCP after changing the lead model’s access.

![Web search example with both permissions enabled, DuckDuckGo selected and a limit of two local searches per task](docs/images/search-en.png)

</details>

## Download and install

You can self-host this release free of charge for personal and internal business use. The desktop app and scheduler dashboard support Simplified Chinese, Traditional Chinese, English, Japanese, French, Russian and German. Choose light mode, dark mode or the system theme.

Install Desktop v1.5.0 on each development computer. Choose one Scheduler v1.5.0 package for the machine running the model. Multiple computers can share that scheduler. Verify downloads against [SHA256SUMS](SHA256SUMS).

| Component | Platform | Download |
|---|---|---|
| Desktop | macOS · Apple Silicon | [Agent-Bridge-1.5.0-mac-arm64.dmg](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-1.5.0-mac-arm64.dmg) |
| Desktop | Windows · x64 | [Agent-Bridge-1.5.0-win-x64.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-1.5.0-win-x64.zip) |
| Scheduler | macOS · Apple Silicon / Intel | [Agent-Bridge-Scheduler-1.5.0-mac-universal.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-mac-universal.zip) |
| Scheduler | Windows · x64 | [Agent-Bridge-Scheduler-1.5.0-win-x64.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-win-x64.zip) |
| Scheduler | Linux Docker · x86-64 | [Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz) |
| Scheduler | Linux Docker · ARM64 | [Agent-Bridge-Scheduler-1.5.0-linux-arm64.tar.gz](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-linux-arm64.tar.gz) |

### Start the scheduler

#### Windows · macOS

1. Start Ollama (default port `11434`) or llama.cpp’s `llama-server` (default port `8080`) with a local model.
2. Extract the entire scheduler ZIP. Double-click `Agent-Bridge-Scheduler.exe` on Windows or `Start.command` on macOS. Keep the terminal open.
3. Sign in to the [dashboard](http://127.0.0.1:18420/) with the terminal’s `Admin token`. Select the engine, refresh the model list, choose a model and save it. Use **Add device** to issue a separate device token for each development computer.

#### Linux · Docker

Download or clone this repository. Put the image archive in the directory containing [docker-compose.yml](docker-compose.yml) and [.env.example](.env.example). Run the following commands there on Linux x86-64 with a version of Docker Compose v2 that supports `--wait`. On ARM64, replace `amd64` with `arm64` in the archive name and set `SCHEDULER_ARCH` to `arm64` in `.env` before starting the service.

```sh
docker load -i Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz
test -e .env || cp .env.example .env
chmod 600 .env
docker compose up -d --wait
docker compose exec scheduler scheduler admin-token
```

On the Docker host, sign in to the [scheduler dashboard](http://127.0.0.1:18420/) with the admin token printed in the terminal. Issue a separate device token for each computer. By default, the scheduler accepts connections only from the host. To connect other computers, set `LISTEN_IP` and `PUBLIC_URL` in `.env`, rerun `docker compose up -d --wait` and update the client URL in the dashboard.

The default `BACKEND=mock` lets you try the workflow. For inference, pause new tasks and wait for the current request to finish. In `.env`, set `BACKEND` to `ollama`, `llama_direct` or `qwen4_mcp`. Enter a `BACKEND_URL` reachable from the container and the actual `MODEL`. Run `docker compose up -d --wait` again, check the backend status and resume accepting tasks. [Deployment guide in Simplified Chinese](docs/DEPLOY.md)

### Connect your coding assistant

1. **Install the desktop app.** On macOS, open the DMG and drag the app into Applications. On Windows, extract the entire ZIP and run `Install.cmd`. In **Settings**, enter the device name, scheduler URL and device token. Select **Test connection**, then **Save and apply**. [Installation and upgrades in Simplified Chinese](docs/INSTALL.md)
2. **Configure MCP.** In **Agent access**, select Cursor, ChatGPT (Codex), QoderCN, Qoder, Cline or a generic MCP client. Generate the setup instructions, follow them to merge the new entry into your client configuration and reload MCP. [MCP guide in Simplified Chinese](docs/MCP.md)
3. **Verify the connection.** Run `tools/list`. Call `bridge_identify` with the lead model's provider and exact model name. Use `bridge_info` to check the profile, authorized projects and inference backend.
4. **Try a text task.** Ask the cloud assistant to send a question to the local model via `bridge_submit`. When a task needs files or tests, import the project and specify which files and test presets it may use. [Project setup in Simplified Chinese](docs/PROJECTS.md)

## Tasks and data

- **Queue.** The scheduler keeps the queue in memory. After a restart, the original cloud agent reviews the available results and decides whether to resubmit the task.
- **Files and tests.** The desktop app reads only explicitly selected content from authorized projects and runs locally registered test presets. It sends the selected content and test summaries to the scheduler and the configured inference service.
- **Web queries.** When search is enabled, the scheduler sends queries to the selected search engine or external MCP server. Only send keywords and URLs that are safe to share publicly.
- **Logs.** Desktop test logs and scheduler diagnostic logs each have a retention limit of 7 days and 512 MiB. Task records, test evidence and configuration have separate retention policies.

## Model access and license

This project supports the [MITNC initiative](https://github.com/the-shop/mitnc/blob/v1.1/versions/MITNC-1.0/LICENSE) and uses its own proprietary [Agent Bridge Freeware License 1.0](LICENSE). It permits personal and internal business use, self-hosting and free redistribution of complete, unmodified official packages. The license details restrictions on resale, modification, commercial hosting and model access.

The license prohibits connecting models from Anthropic and its affiliates, including the Claude family. The lead agent must declare its actual provider and exact model name. The desktop bridge and scheduler check the declaration independently and keep it only in memory for 168 hours. Declare again when switching models. This mechanism relies on accurate self-reporting.

## Feedback

For general questions and suggestions, open an [issue](https://github.com/QuattroRunner/agentbridge/issues). For security issues or anything involving credentials, first read the [security reporting instructions in Simplified Chinese](SECURITY.md).

[Changelog in Simplified Chinese](CHANGELOG.md) · [Third-party notices](THIRD-PARTY-NOTICES.txt)
