# Agent Bridge

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · **日本語** · [Français](README.fr.md) · [Русский](README.ru.md) · [Deutsch](README.de.md)

Cursor や ChatGPT（Codex）で、いつものクラウドモデルを使いながら、同じチャットでローカル LLM にも開発を分担してもらえます。Agent Bridge が手元の PC で動く MCP サービスを通じて両者をつなぐので、モデルを切り替えたり、別のチャットを開いたりする必要はありません。

[デスクトップ版とスケジューラー v1.5.0 をダウンロード](https://github.com/QuattroRunner/agentbridge/releases/tag/v1.5.0) · [SHA-256](SHA256SUMS) · [ライセンス](LICENSE) · [問題を報告](https://github.com/QuattroRunner/agentbridge/issues)

![デスクトップ版の概要。Cursor と Codex がローカル MCP 経由でスケジューラーと Ollama に接続](docs/images/overview-ja.png)

*画面内のプロジェクト、端末、タスクはすべてサンプルです。*

<details>
<summary>エージェントの接続とプロジェクトのアクセス許可を見る</summary>

![ChatGPT（Codex）に許可するプロジェクトを選び、MCP の設定手順を生成する画面](docs/images/access-ja.png)

</details>

## クラウドモデルの主導でローカルモデルと共同開発

クラウドモデルが要件を整理し、作業を分割して受け入れ基準を決めます。設計の一部や試算、コードレビューをローカルモデルに任せ、その間にほかの作業を進められます。タスクに必要な情報だけを渡し、結論とその裏付けとなるテスト結果を元のチャットで受け取ることで、同じ情報を繰り返し入力する手間を省き、クラウド側のトークン消費を抑えられます。クラウドモデルはプロジェクトの当初の目標に照らして成果を検証し、認識のずれを修正したうえで変更を取り込みます。

![Agent Bridge の構成図。Cursor や Codex のクラウドモデルがローカル MCP 経由でタスクを委任します。デスクトップ版が許可されたファイルを読み、テストを実行します。スケジューラーは複数のプロジェクトの推論を順番にローカルモデルへ割り当て、検索権限を管理します。元の会話でレポートと検証記録を確認できます。](docs/images/architecture-ja.png)

例として、ダウンローダーに**中断したダウンロードを再開する機能**を追加する場面を考えます。

1. **並行して開発する。** クラウドモデルがインターフェースを定義し、進捗表示を組み込みます。ローカルモデルは選択したコードを基に再開処理を設計し、実装の要点を示すコード例とテストケースを提案します。
2. **別の視点から検証する。** ローカルモデルは反例を挙げてクラウドモデルの設計を検証できます。たとえば、サーバーが `Range` リクエストを無視してファイル全体を返した場合、そのまま追記するとデータが重複します。ローカルモデルが許可済みのテストプリセットの実行を提案すると、デスクトップアプリが手元の PC でテストを実行し、結果を返します。
3. **元のチャットで成果を確認する。** ローカルモデルは読み取り専用のインターフェースを通じて提案と根拠を返します。クラウドモデルはファイルのサイズと内容を確認し、コードの修正方針や追加テストの要否を判断して、検証が済んだ変更をプロジェクトに取り込みます。

**複数のプロジェクトで 1 つの推論サービスを共有できます。** スケジューラーは異なるプロジェクトや PC から届くローカルモデルへの推論リクエストをキューに入れ、1 件ずつ処理します。Mac 側のプロジェクトが手元でテストを実行している間に、ローカルモデルは Windows 側の別のプロジェクトのコードをレビューできます。どちらのクラウドセッションでも、それぞれの作業を続けられます。

## スケジューラー v1.5.0

手元の GPU で推論するには、Windows または macOS でスケジューラーを直接起動し、同じパソコンの Ollama または llama.cpp に接続します。モデルの読み込みと GPU の利用は推論エンジンが担当します。管理画面では接続中の端末、推論の待ち件数、モデルのコンテキスト長の設定を確認できます。

![Ollama で推論中の管理画面。端末が 2 台接続され、次の 2 件が待機中](docs/images/scheduler-ja.png)

<details>
<summary>サービス設定とウェブ検索設定を見る</summary>

既定の待受アドレスは `127.0.0.1:18420` です。ログイン時の自動起動も設定できます。アドレスやポートを変えたらスケジューラーを再起動し、デスクトップ版の接続先も更新してください。Docker 版のポートと再起動ポリシーは Compose で設定します。

![待受アドレス、ポート、ログイン時の自動起動を設定する画面](docs/images/service-ja.png)

主導モデルと直接接続したローカルモデルに対して、検索を個別に許可できます。新規インストール時は両方ともオフです。DuckDuckGo、Wikipedia、設定済みの検索用 MCP サーバーから選び、ローカルモデルがタスクごとに検索できる回数を指定します。主導モデルの権限を変更したら MCP を再読み込みしてください。

![両方の検索を許可し、DuckDuckGo でタスクあたり 2 回まで検索できるようにした例](docs/images/search-ja.png)

</details>

## ダウンロードとインストール

このバージョンはセルフホストに対応し、個人利用と企業内での利用は無料です。デスクトップアプリとスケジューラーの管理画面は、簡体字中国語、繁体字中国語、英語、日本語、フランス語、ロシア語、ドイツ語に対応しています。テーマは「ライト」「ダーク」「システム設定」から選べます。

開発用の各パソコンにデスクトップ版 v1.5.0 をインストールし、モデルを実行するマシンに合わせてスケジューラー v1.5.0 を 1 つ選びます。複数のパソコンから同じスケジューラーを利用できます。ダウンロード後、[SHA256SUMS](SHA256SUMS) と照合してください。

| 種類 | プラットフォーム | ダウンロード |
|---|---|---|
| デスクトップ版 | macOS · Apple Silicon | [Agent-Bridge-1.5.0-mac-arm64.dmg](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-1.5.0-mac-arm64.dmg) |
| デスクトップ版 | Windows · x64 | [Agent-Bridge-1.5.0-win-x64.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-1.5.0-win-x64.zip) |
| スケジューラー | macOS · Apple Silicon / Intel | [Agent-Bridge-Scheduler-1.5.0-mac-universal.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-mac-universal.zip) |
| スケジューラー | Windows · x64 | [Agent-Bridge-Scheduler-1.5.0-win-x64.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-win-x64.zip) |
| スケジューラー | Linux Docker · x86-64 | [Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz) |
| スケジューラー | Linux Docker · ARM64 | [Agent-Bridge-Scheduler-1.5.0-linux-arm64.tar.gz](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-linux-arm64.tar.gz) |

### スケジューラーを起動する

#### Windows · macOS

1. ローカルモデルを用意し、Ollama（既定のポートは `11434`）または llama.cpp の `llama-server`（既定のポートは `8080`）を起動します。
2. スケジューラーの ZIP をすべて展開します。Windows では `Agent-Bridge-Scheduler.exe`、macOS では `Start.command` をダブルクリックし、ターミナルを開いたままにします。
3. ターミナルに表示された `Admin token` で[管理画面](http://127.0.0.1:18420/)にログインします。推論エンジンを選び、一覧を更新してモデルを選択し、保存します。「端末を追加」で開発用パソコンごとにトークンを発行します。

#### Linux · Docker

このリポジトリをダウンロードまたはクローンし、イメージの圧縮ファイルを [docker-compose.yml](docker-compose.yml) と [.env.example](.env.example) があるディレクトリに置きます。以下のコマンドは Linux x86-64 で、`--wait` に対応した Docker Compose v2 を使用する場合の例です。ARM64 では、イメージのファイル名の `amd64` を `arm64` に置き換え、起動前に `.env` の `SCHEDULER_ARCH` を `arm64` に設定してください。

```sh
docker load -i Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz
test -e .env || cp .env.example .env
chmod 600 .env
docker compose up -d --wait
docker compose exec scheduler scheduler admin-token
```

Docker ホストで[スケジューラーの管理画面](http://127.0.0.1:18420/)を開き、ターミナルに表示された管理者トークンでログインします。PC ごとに個別のデバイストークンを発行してください。初期設定ではホスト自身からのみアクセスできます。ほかの PC から接続するには、`.env` に `LISTEN_IP` と `PUBLIC_URL` を設定し、`docker compose up -d --wait` を再実行します。管理画面でもクライアントの接続先を同じアドレスに更新してください。

既定の `BACKEND=mock` で一連の動作を確認できます。モデルを接続するには、タスクの受付を停止し、実行中の推論が終わるのを待ちます。`.env` の `BACKEND` に `ollama`、`llama_direct`、`qwen4_mcp` のいずれかを設定し、コンテナから接続できる `BACKEND_URL` と実際の `MODEL` を指定します。`docker compose up -d --wait` を再実行し、接続を確認してから受付を再開してください。 [スケジューラーの導入ガイド（簡体字中国語）](docs/DEPLOY.md)

### コーディングアシスタントを接続する

1. **デスクトップアプリをインストールします。** macOS では DMG を開き、アプリを「アプリケーション」フォルダにドラッグします。Windows では ZIP をすべて展開し、`Install.cmd` を実行します。「設定」でデバイス名、スケジューラーの URL、デバイストークンを入力し、「接続テスト」を実行してから「保存して適用」を選びます。[インストールと更新（簡体字中国語）](docs/INSTALL.md)
2. **MCP を設定します。** 「Agent 接続」で Cursor、ChatGPT（Codex）、QoderCN、Qoder、Cline、汎用 MCP クライアントのいずれかを選び、接続ガイドを生成します。ガイドに従ってクライアントの既存の設定に項目を追加し、MCP を再読み込みします。[接続とタスクの依頼（簡体字中国語）](docs/MCP.md)
3. **接続と権限を確認します。** `tools/list` を実行し、`bridge_identify` で主導するモデルのプロバイダーと正確なモデル名を申告します。次に `bridge_info` で接続設定、許可されたプロジェクト、推論バックエンドを確認します。
4. **テキストだけのタスクを試します。** クラウドのアシスタントに、`bridge_submit` を使ってローカルモデルに質問を 1 つ送るよう依頼します。ファイルの読み取りやテストの実行が必要になったら、プロジェクトを読み込み、アクセスを許可するファイルの範囲と実行を許可するテストプリセットを明示します。[プロジェクトの設定（簡体字中国語）](docs/PROJECTS.md)

## タスクとデータの扱い

- **キュー。** キューの状態はメモリ上に保持されます。スケジューラーの再起動後は、依頼元のアシスタントが既存の結果を確認して、再度依頼するかどうかを決めます。
- **ファイルとテスト。** デスクトップアプリは許可されたプロジェクトのうち明示的に選択した内容だけを読み取り、手元の PC に登録されたプリセットに従ってテストを実行します。選択した内容とテスト結果の要約は、スケジューラーと設定済みの推論サービスに送信されます。
- **ウェブ検索。** 検索を有効にすると、選択した検索エンジンまたは外部 MCP サーバーにクエリが送信されます。外部に送信してよいキーワードと URL だけを使用してください。
- **ログ。** デスクトップのテストログとスケジューラーの診断ログは、それぞれ最長 7 日間、最大 512 MiB まで保存されます。タスクの記録、テストの証跡、設定にはそれぞれ別の保存ルールが適用されます。

## モデルの利用条件とライセンス

本プロジェクトは [MITNC の取り組み](https://github.com/the-shop/mitnc/blob/v1.1/versions/MITNC-1.0/LICENSE)を支持し、独自のプロプライエタリライセンスである [Agent Bridge Freeware License 1.0](LICENSE) を採用しています。個人利用、企業内での利用、セルフホスト、および公式配布パッケージを改変せず完全な形で無償配布することを許可しています。転売、改変、商用ホスティング、モデルの接続に関する制限はライセンスをご確認ください。

Claude シリーズを含む Anthropic およびその関連会社のモデルの接続は禁止されています。主導するアシスタントは、実際のプロバイダーと正確なモデル名を申告する必要があります。Bridge とスケジューラーは申告内容をそれぞれ確認し、記録を両者のメモリ上にのみ 168 時間保持します。モデルを切り替えたら再度申告してください。この仕組みは、呼び出し側が正しく申告することを前提としています。

## フィードバック

一般的な質問や提案は [Issues](https://github.com/QuattroRunner/agentbridge/issues) にお寄せください。認証情報やセキュリティに関する問題は、まず[セキュリティ上の問題の報告方法（簡体字中国語）](SECURITY.md)をご確認ください。

[変更履歴（簡体字中国語）](CHANGELOG.md) · [サードパーティに関する表記](THIRD-PARTY-NOTICES.txt)
