# モジュール 2 - 新しいホスト型エージェントを作成する

⏱️ 約5分

このモジュールでは、Foundry Toolkitを使って <strong>ホスト型エージェントのプロジェクトを雛形生成します</strong>. 雛形を生成すると、プロジェクト構造全体が作成されます — `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`、およびVS Codeのデバッグ構成も生成されるため、エージェントの動作のカスタマイズに集中できます。

> **重要な概念:** このラボの `agent/` フォルダーは、Foundry Toolkitが生成する内容の例です。これらのファイルを一から作成する必要はありません。

### 雛形生成ウィザードの手順

```mermaid
flowchart LR
    A["Command Palette:
    Create new Hosted Agent"] --> B["Language:
    Python"]
    B --> C["Framework:
    Agent Framework"]
    C --> D["API type:
    Response API"]
    D --> E["Template:
    Basic"]
    E --> F["Workspace folder
    & agent name"]
    F --> G["Generated project"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#7B68EE,color:#fff
    style E fill:#7B68EE,color:#fff
    style F fill:#7B68EE,color:#fff
    style G fill:#27AE60,color:#fff
```

---

## 手順1：Create Hosted Agentウィザードを開く

1. 次のキーを押して `Ctrl+Shift+P` で「 **コマンド パレット**.
2. 次のように入力します： **Foundry Toolkit: Create new Hosted Agent** を選択します。

> **別の方法：Foundry Portalから作成**
> ブラウザーを使いたい場合は、 [https://ai.azure.com](https://ai.azure.com)からプロジェクトを作成できます。プロジェクトのプロビジョニングが完了したら、VS Codeに戻り、 **Foundry Toolkit** サイドバーを使って接続します。

> **別の方法:** Foundry Toolkitサイドバーで、プロジェクトの下にある <strong>エージェント</strong> にカーソルを合わせ、 **+** アイコンをクリックして、 <strong>テンプレートを使ってコードで作成</strong>.

## 手順2：設定を選択する

![サンプルからホスト型エージェントを作成 - 言語、フレームワーク、プロトコル、テンプレートの各フィルターが表示されたAgent Detailsタブ](../../../../../translated_images/ja/02-hosted-agents-sample.0aabd1638936c591.webp)

1. 左側のナビゲーションにある/オプションセクションで、次の項目を選択します：

| メニュー | 選択内容 | 備考 |
|--------|-----------|-------|
| <strong>言語</strong> | Python | C# もサポートされています |
| <strong>フレームワーク</strong> | Agent Framework | Agent Framework SDKを使ったシンプルな開始点 |
| **APIの種類** | Response API | `POST /responses` - 会話型で、履歴はプラットフォームによって管理されます |
| <strong>テンプレート</strong> | Basic | Agent Framework SDKを使ったシンプルな開始点 |

2. 選択したら、 <strong>次へ</strong>

![ホスト型エージェントを作成 - Workspace Folder、Folder Name、Environment Setupの各オプションが表示されたCreateタブ](../../../../../translated_images/ja/02-create-hosted-agents.9f10b6a566df3053.webp)

3. 次のウィンドウで、以下を選択します：

| メニュー | 選択内容 | 備考 |
|--------|-----------|-------|
| <strong>ワークスペースフォルダー</strong> | 保存先のフォルダーを選択 | 例： `/workspace/Foundry_Toolkit_for_VSCode_Lab/` またはこのリポジトリ内のサブフォルダー |
| <strong>エージェント名</strong> | 名前を入力 | 例： `executive-summary-agent` |
| <strong>環境のセットアップ</strong> | 今はセットアップをスキップ |  |

クリックして <strong>作成</strong> すると、エージェント名の新しいフォルダーが作成されます。

## 手順3：生成されたプロジェクトを確認する

雛形の生成が完了したら、エクスプローラーに次のファイルが表示されていることを確認します (`Ctrl+Shift+E`):

```
📂 executive-summary-agent/
├── .env                ← Environment variables (placeholders)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Agent entry point (your main code)
└── requirements.txt    ← Python dependencies
```

### 主なファイルの説明

| ファイル | 用途 |
|------|---------|
| `agent.yaml` | エージェントを `kind: hosted`として宣言し、環境変数をマッピングして、 `/responses` プロトコルを定義します |
| `main.py` | を作成し、 `FoundryChatClient` でラップして、 `Agent` の指示を設定し、 `ResponsesHostServer` を介してポート8088で提供します |
| `Dockerfile` | を使用し、 `python:3.12-slim`依存関係をインストールし、ポート8088を公開して、 `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **重要:** 雛形生成されたエージェントのフォルダーをVS Codeで直接開いてください (その `agent/` フォルダー自体を) こうすることで、 `.vscode/launch.json` と `tasks.json` がF5デバッグで正しく動作します。

---

### ✅ チェックポイント

- [ ] 必要なファイルがすべて揃ったプロジェクトを雛形生成した
- [ ] `agent.yaml` には `kind: hosted` が表示され、 `protocol: responses`
- [ ] `main.py` をインポートしている `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] エージェントフォルダーがワークスペースのルートとしてVS Codeで開かれている

---

**前へ:** [01 - セットアップ](01-setup.md) · **次へ:** [03 - 構成とコード →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->