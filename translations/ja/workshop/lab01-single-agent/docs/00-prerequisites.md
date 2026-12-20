# モジュール 0 - はじめに

⏱️ 約10分

> [!WARNING]
> **プレビューと制限事項:** [ホステッド エージェント](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) 現在 **パブリック プレビュー** 段階にあり、本番環境のワークロードには推奨されません。以下の点にご注意ください:
> - <strong>利用可能なリージョンは限られています</strong> - リソースを作成する前に [リージョンの利用状況](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) を確認してください。サポートされていないリージョンを選ぶと、デプロイに失敗します。
> - この `agent-framework-foundry-hosting` パッケージはプレリリース版です。API はバージョン間で変更される可能性があります。
> - スケール制限: ホステッド エージェントがサポートするレプリカ数は0～5です (ゼロへのスケールダウンを含む).
> - このワークショップで紹介する機能は、サービスが一般提供 (GA) に向けて進む中で変更される可能性があります。

## 作成するもの

このワークショップでは、 **"経営幹部向けにわかりやすく説明"** するエージェントを作成します。これは、複雑な技術的な更新情報を平易な英語の経営幹部向け要約に書き換える、ホステッド AI エージェントです。

```mermaid
flowchart LR
    A["🧑‍💻 You send a\ntechnical update"] --> B["🤖 Executive Summary\nAgent"]
    B --> C["📝 Plain-English\nexecutive summary"]
```

**このエージェントでは次を使用します:**
- **Microsoft Agent Framework** - エージェントのロジックと構造に使用
- **Foundry Toolkit for VS Code** - ひな形の作成、ローカルでのテスト、デプロイに使用
- **AI モデル** (例: `gpt-4.1-mini/gpt-5-mini`) - 要約の生成に使用

このラボを終えると、Agent Inspector でローカルにテストでき、必要に応じてクラウドにデプロイできる、動作するエージェントが完成します。

---

## ホステッド エージェントとは

ホステッド <strong>エージェント</strong> は、Microsoft Foundry でマネージド サービスとして実行される AI エージェントです。独自のインフラストラクチャを管理する代わりに、エージェントのコードをコンテナーにパッケージ化すると、Foundry がスケーリングとホスティングを行い、標準の HTTP エンドポイントを介して公開します。

| 概念 | 意味 |
|---------|--------------|
| <strong>エージェント</strong> | ユーザー メッセージを受け取り、AI モデルを呼び出して、構造化された応答を返す Python コード |
| <strong>ホステッド</strong> | Foundry がコンテナーを実行するため、VM、Kubernetes、管理が必要なインフラストラクチャはありません |
| **Responses プロトコル** | 標準の HTTP API (`POST /responses`) を使って、あらゆるクライアントがエージェントとやり取りできます |
| **Agent Inspector** | ローカル テスト用 UI (Foundry Toolkit に組み込まれており、) デプロイ前にエージェントとチャットできます |

このワークショップでは、ゼロから完全にホステッドされたエージェントを作成します。必要に応じて、ローカル テストまでで終了することもできます。

---

## 進め方を選択

> ⚠️ **続行する前に、いずれかの進め方を選んでください.** 選択した進め方によって、インストールするツールと対象となるモジュールが決まります。サブスクリプションを取得した後で、パス B からパス A に切り替えることもできます。

<details open>
<summary><strong>🅰️ パス A - Azure クラウド (Azure サブスクリプションが必要)</strong></summary>

| | 詳細 |
|---|---|
| **対象者?** | 有効な Azure サブスクリプションがあり、Foundry リソースを作成できる方 |
| <strong>モデル</strong> | Foundry 経由の Azure OpenAI (例: `gpt-4.1-mini/gpt-5-mini`) |
| <strong>対象モジュール</strong> | すべてのモジュール (00–07) |
| **クラウドへのデプロイ?** | ✅ はい - エンドツーエンドで完全にデプロイ |

</details>

<details open>
<summary><strong>🅱️ パス B - ローカル / 無料枠 (Azure サブスクリプション不要)</strong></summary>

| | 詳細 |
|---|---|
| **対象者?** | MVP、学生、または Azure にアクセスできない方 |
| <strong>モデル</strong> | **Foundry Local** (無料で、マシン上で実行) |
| <strong>対象モジュール</strong> | モジュール 00～04 (デプロイとクラウドでの検証はスキップ) |
| **クラウドへのデプロイ?** | ❌ いいえ - Agent Inspector によるローカル テストのみ |

</details>

---

## すべての進め方で必要なツール

以下の各ツールをインストールしてください。インストール後、確認コマンドを実行して正常に動作することを確かめてください。

| # | ツール | バージョン | インストール | 確認 (期待される出力) |
|---|------|---------|---------|---------------------------|
| 1 | **Visual Studio Code** | 最新 | [code.visualstudio.com](https://code.visualstudio.com/) | エラーなく起動する |
| 2 | **Python** | 3.12 以上| [python.org/ダウンロード](https://www.python.org/downloads/) | `python --version` $\rightarrow$ `Python 3.12.x` |
| 3 | **Foundry Toolkit for VS Code** | 最新 | 拡張機能 ID: `ms-windows-ai-studio.windows-ai-studio` | アクティビティ バーに Foundry アイコンが表示される |
| 4 | **VS Code 用 Python 拡張機能** | 最新 | 拡張機能 ID: `ms-python.python` | 拡張機能パネルにインストール済みと表示される |

> [!TIP]
> **インストールのヒント:**
> - **Python の PATH (Windows):** 必ず **"Add Python to PATH"** を Python インストーラーの最初の画面で選択してください。これを設定しないと、 `python` がターミナルで認識されません。
> - **複数の Python バージョン:** Python 3.10 と 3.12 の両方がインストールされている場合は、 `python3.12 -m venv .venv` を使って、仮想環境に正しいバージョンが使用されるようにしてください。
> - **Docker WSL 2 (Windows):** Docker Desktop のインストール時に、 **WSL 2 バックエンド** が選択されていることを確認してください。Hyper-V を使った Docker は動作が遅く、Foundry のコンテナー ビルドで問題が発生する可能性があります。
> - **Docker が起動しない?** Docker Desktop の起動後、30～60 秒待ってください。 `docker info` を実行してください。「Cannot connect to the Docker daemon」と表示される場合、Docker はまだ初期化中です。
> - **VS Code の拡張機能が読み込まれない?** 拡張機能をインストールした後、ウィンドウを再読み込みしてください: `Ctrl+Shift+P` → `Developer: Reload Window`.

> **Windows ユーザー:** Python のインストール中に **"Add Python to PATH"** が選択されていることを確認してください。



**次へ:** [01 - セットアップ →](01-setup.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->