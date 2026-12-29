# Agent Bridge

[简体中文](README.md) · **繁體中文** · [English](README.en.md) · [日本語](README.ja.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Deutsch](README.de.md)

在 Cursor 或 ChatGPT（Codex）裡，你可以繼續使用原先選定的雲端模型，讓本機大型語言模型在同一段對話中參與開發。Agent Bridge 透過本機的 MCP 服務串接兩者，省去切換模型或另外開啟聊天視窗的步驟。

[下載桌面版與排程器 v1.5.0](https://github.com/QuattroRunner/agentbridge/releases/tag/v1.5.0) · [SHA-256](SHA256SUMS) · [使用授權](LICENSE) · [回報問題](https://github.com/QuattroRunner/agentbridge/issues)

![桌面版總覽，顯示 Cursor 和 Codex 透過本機 MCP 連接排程器與 Ollama](docs/images/overview-zh-TW.png)

*螢幕截圖中的專案、裝置與任務皆為示範資料。*

<details>
<summary>查看 Agent 接入與專案授權</summary>

![選擇 ChatGPT（Codex）可存取的專案並產生 MCP 接入文件](docs/images/access-zh-TW.png)

</details>

## 由雲端模型主導，與本機模型協作開發

雲端模型負責釐清需求、拆分工作並訂定驗收標準。它可以把部分設計、推算或程式碼審查工作交給本機模型，同時繼續處理其他任務。只傳送任務所需的上下文，再將結論和測試佐證帶回原本的對話，有助於減少重複輸入，節省部分雲端模型的 Token 用量。雲端模型依照專案最初的目標驗收並整合成果，及早發現並修正理解上的落差。

![Agent Bridge 系統架構圖。Cursor 或 Codex 中的雲端模型透過本機 MCP 將任務交給桌面版。桌面版讀取已授權的檔案並執行測試，排程器將多個專案的推論請求排入佇列，並依權限提供搜尋。報告與證據會回到原本的對話供驗收。](docs/images/architecture-zh-TW.png)

假設要為下載工具加入**斷點續傳**功能。

1. **平行開發。** 雲端模型定義介面，串接下載進度顯示功能。本機模型根據選取的程式碼設計續傳邏輯，提供關鍵的程式碼片段和測試案例。
2. **獨立驗證。** 本機模型可以用反例檢驗雲端模型的設計。如果伺服器忽略 `Range` 請求並傳回整份檔案，直接將內容附加到原檔末尾就會造成資料重複。本機模型可以提議執行已授權的測試預設集，由桌面應用程式在本機執行並回傳結果。
3. **在原本的對話中驗收。** 本機模型透過唯讀介面傳回建議和佐證。雲端模型核對檔案大小與內容，決定如何修改程式碼、是否需要追加測試，再將通過驗證的變更整合到專案中。

**多個專案可以共用同一套推論服務。** 排程器會將不同專案與電腦送出的本機推論請求排入佇列，每次處理一筆。當 Mac 上的專案正在執行本機測試時，排程器可以讓本機模型為 Windows 上的另一個專案審查程式碼。兩個雲端對話都能繼續各自的工作。

## 排程器 v1.5.0

若想用自己電腦的顯示卡進行推論，可以在 Windows 或 macOS 上直接執行排程器，連接本機的 Ollama 或 llama.cpp。推論引擎負責載入模型與使用 GPU。管理頁面會顯示上線的裝置、等候推論的輪數，以及目前模型的上下文長度。

![排程器正透過 Ollama 進行推論，兩台裝置上線，另有兩輪推論等候執行](docs/images/scheduler-zh-TW.png)

<details>
<summary>查看服務與連網設定</summary>

原生排程器預設僅在本機 `127.0.0.1:18420` 監聽，可設定登入時自動啟動。變更位址或連接埠後，請重新啟動排程器並更新桌面版的排程器位址。Docker 版透過 Compose 設定連接埠與重新啟動原則。

![服務設定中的監聽位址、連接埠與登入時自動啟動選項](docs/images/service-zh-TW.png)

主導模型和直接連線的本機模型各有獨立的搜尋權限。首次安裝時預設關閉。可選用 DuckDuckGo、Wikipedia 或已設定的搜尋 MCP，也能限制本機模型每筆任務的搜尋次數。變更主導模型的權限後，請重新載入 MCP。

![連網設定範例，兩項搜尋權限皆已開啟，使用 DuckDuckGo，每筆任務最多搜尋兩次](docs/images/search-zh-TW.png)

</details>

## 下載與安裝

本版本可自行部署，供個人及企業內部免費使用。桌面應用程式與排程管理頁面支援簡體中文、繁體中文、英文、日文、法文、俄文和德文，可選擇淺色、深色或跟隨系統的佈景主題。

每台開發電腦安裝桌面版 v1.5.0。在執行模型的電腦上選擇一種排程器 v1.5.0。多台電腦可共用一個排程器。下載後請比對 [SHA256SUMS](SHA256SUMS)。

| 元件 | 平台 | 下載 |
|---|---|---|
| 桌面版 | macOS · Apple Silicon | [Agent-Bridge-1.5.0-mac-arm64.dmg](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-1.5.0-mac-arm64.dmg) |
| 桌面版 | Windows · x64 | [Agent-Bridge-1.5.0-win-x64.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-1.5.0-win-x64.zip) |
| 排程器 | macOS · Apple Silicon / Intel | [Agent-Bridge-Scheduler-1.5.0-mac-universal.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-mac-universal.zip) |
| 排程器 | Windows · x64 | [Agent-Bridge-Scheduler-1.5.0-win-x64.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-win-x64.zip) |
| 排程器 | Linux Docker · x86-64 | [Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz) |
| 排程器 | Linux Docker · ARM64 | [Agent-Bridge-Scheduler-1.5.0-linux-arm64.tar.gz](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-linux-arm64.tar.gz) |

### 啟動排程器

#### Windows · macOS

1. 在本機啟動 Ollama（預設連接埠 `11434`）或 llama.cpp 的 `llama-server`（預設連接埠 `8080`），並準備好本機模型。
2. 完整解壓縮排程器 ZIP。在 Windows 按兩下 `Agent-Bridge-Scheduler.exe`，在 macOS 按兩下 `Start.command`。請保持終端機視窗開啟。
3. 使用終端機顯示的 `Admin token` 登入[排程管理頁面](http://127.0.0.1:18420/)。選擇推論引擎，重新整理模型清單，選取並儲存模型。按一下「新增裝置」，為每台開發電腦分別核發裝置權杖。

#### Linux · Docker

下載或複製這個儲存庫，將映像檔的壓縮檔放到 [docker-compose.yml](docker-compose.yml) 和 [.env.example](.env.example) 所在的目錄。以下指令適用於 Linux x86-64 和支援 `--wait` 的 Docker Compose v2。使用 ARM64 時，請將下方映像檔名中的 `amd64` 改為 `arm64`，並在啟動前將 `.env` 裡的 `SCHEDULER_ARCH` 設為 `arm64`。

```sh
docker load -i Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz
test -e .env || cp .env.example .env
chmod 600 .env
docker compose up -d --wait
docker compose exec scheduler scheduler admin-token
```

在 Docker 主機上，使用終端機顯示的管理員權杖登入[排程管理頁面](http://127.0.0.1:18420/)，為每台電腦分別核發裝置權杖。預設只允許從本機存取。如需讓其他電腦連線，請在 `.env` 設定 `LISTEN_IP` 和 `PUBLIC_URL`，重新執行 `docker compose up -d --wait`，並在管理頁面同步更新用戶端的連線位址。

預設的 `BACKEND=mock` 可用來驗證流程。要連接模型，請先暫停接收任務，等候推論完成。在 `.env` 將 `BACKEND` 設為 `ollama`、`llama_direct` 或 `qwen4_mcp`，填入容器能連線的 `BACKEND_URL` 和實際的 `MODEL`。再次執行 `docker compose up -d --wait`，確認後端可用後恢復接收任務。 [排程器部署指南（簡體中文）](docs/DEPLOY.md)

### 連接程式開發助理

1. **安裝桌面應用程式。** 在 macOS 上開啟 DMG，將程式拖到「應用程式」資料夾。在 Windows 上完整解壓縮 ZIP 後執行 `Install.cmd`。開啟「設定」，填入裝置名稱、排程位址和裝置 Token，按一下「測試連線」，再按「儲存並套用」。[安裝與升級（簡體中文）](docs/INSTALL.md)
2. **設定 MCP。** 在「Agent 接入」中選擇 Cursor、ChatGPT（Codex）、QoderCN、Qoder、Cline 或通用 MCP 用戶端，產生連線說明文件。依照文件將設定合併至用戶端原有的設定，然後重新載入 MCP。[連線與指派任務（簡體中文）](docs/MCP.md)
3. **檢查連線與授權。** 先執行 `tools/list`，用 `bridge_identify` 申報主導模型的供應商和確切型號，再用 `bridge_info` 核對連線設定、授權專案和推論後端。
4. **試用純文字任務。** 請雲端助理透過 `bridge_submit` 把一個問題交給本機模型。需要讀取檔案或執行測試時，再匯入專案，明確指定允許讀取的檔案範圍和可執行的測試預設集。[專案設定（簡體中文）](docs/PROJECTS.md)

## 任務與資料

- **佇列。** 佇列狀態儲存在記憶體中。排程器重新啟動後，由原本的主導助理核對已有的結果，再決定是否重新指派任務。
- **檔案與測試。** 桌面應用程式只讀取已授權專案中明確選取的內容，並依照本機登錄的預設集執行測試。選取的內容與測試結果摘要會送至排程器和已設定的推論服務。
- **網頁查詢。** 啟用搜尋後，排程器會將查詢傳送至選定的搜尋引擎或外部 MCP。請只傳送允許公開查詢的關鍵字和網址。
- **記錄。** 桌面端的測試記錄和排程器的診斷記錄各自最多保留 7 天，容量上限各為 512 MiB。任務記錄、測試佐證和設定各有獨立的保留規則。

## 模型使用限制與授權

本專案響應 [MITNC 倡議](https://github.com/the-shop/mitnc/blob/v1.1/versions/MITNC-1.0/LICENSE)，採用自訂的 [Agent Bridge 免費軟體專有授權條款 1.0](LICENSE)。授權範圍包含個人與企業內部使用、自行部署，以及免費分享完整且未經修改的官方發行套件。條款列明轉售、修改、商業代管和模型連線的限制。

禁止接入 Anthropic 及其關係企業的模型，包含 Claude 系列。主導助理須如實申報供應商和確切型號。Bridge 與排程器會分別檢查申報資料，申報記錄僅保留在兩端的記憶體中，有效期為 168 小時。切換模型時須重新申報。此機制仰賴呼叫端如實申報。

## 意見回饋

一般問題和建議可透過 [Issues](https://github.com/QuattroRunner/agentbridge/issues) 提交。如涉及存取憑證或安全問題，請先閱讀[安全問題回報說明（簡體中文）](SECURITY.md)。

[版本記錄（簡體中文）](CHANGELOG.md) · [第三方聲明](THIRD-PARTY-NOTICES.txt)
