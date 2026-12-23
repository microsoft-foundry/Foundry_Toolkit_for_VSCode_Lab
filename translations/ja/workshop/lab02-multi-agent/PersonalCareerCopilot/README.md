# PersonalCareerCopilot - 履歴書→求人適合度評価ツール

ワークフローを中心としたマルチエージェントアプリです。履歴書と求人内容の適合度を評価し、不足を補うための個別学習ロードマップを生成します。

---

## エージェント

| エージェント | 役割 | ツール |
|-------|------|-------|
| **ResumeParser** | 履歴書のテキストからスキル、経験、資格を構造化データとして抽出します | - |
| **JobDescriptionAgent** | 必須/スキル、経験、資格と、JDで優先される項目を抽出します | - |
| **MatchingAgent** | プロフィールと要件を比較し、適合度スコアを算出します (0-100) 一致する/不足しているスキル | - |
| **GapAnalyzer** | Microsoft Learnのリソースを使った個別学習ロードマップを作成します | `search_microsoft_learn_for_plan` (MCP) |

## ワークフロー

```mermaid
flowchart LR
    UserInput["User Input: Resume + Job Description"] --> ResumeParser
    ResumeParser -- "parsed resume + JD relay" --> JobDescriptionAgent
    JobDescriptionAgent -- "JD requirements + resume relay" --> MatchingAgent
    MatchingAgent -- "fit report + gaps" --> GapAnalyzerMCP["Gap Analyzer +\nMicrosoft Learn MCP"]
    GapAnalyzerMCP --> FinalOutput["Final Output:\nFit Score + Roadmap"]
```

---

## クイックスタート

### 1. 環境をセットアップする

このフォルダーは、ワークフローベースのLab 02スキャフォールドのリファレンス実装です。 `main.py` は既存のプロンプトブロックと `WorkflowBuilder` を使用して、4つのエージェントを連携させます。

```powershell
cd workshop\lab02-multi-agent\PersonalCareerCopilot
python -m venv .venv
.\.venv\Scripts\Activate.ps1          # Windows PowerShell
# source .venv/bin/activate            # macOS / Linux
pip install -r requirements.txt
```

### 2. 認証情報を設定する

このフォルダーに `.env` ファイルを作成します:

```powershell
copy .env .env.bak 2>$null; echo $null > .env
```

編集する `.env`:

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

| 値 | 確認場所 |
|-------|------------------|
| `FOUNDRY_PROJECT_ENDPOINT` | Foundry Toolkitのサイドバー → プロジェクトを右クリック → <strong>プロジェクトのエンドポイントをコピー</strong> |
| `AZURE_AI_MODEL_DEPLOYMENT_NAME` | Foundryのサイドバー → プロジェクトを展開 → <strong>モデルとエンドポイント</strong> → デプロイ名 |

### 3. ローカルで実行する

```powershell
python -m debugpy --listen 127.0.0.1:5679 main.py --port 8088
```

または、VS Codeのタスクを使用します: `Ctrl+Shift+P` → **タスク: タスクの実行** → **Agent HTTP Serverを実行**.

F5でデバッグする場合は、 **ローカルのAgent HTTP Serverをデバッグ**.

### 4. Agent Inspectorでテストする

Agent Inspectorを開きます: `Ctrl+Shift+P` → **Foundry Toolkit: Agent Inspectorを開く**.

次のテストプロンプトを貼り付けます:

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**期待される結果:** 適合度スコア (0-100)、一致した/不足しているスキル、およびMicrosoft LearnのURLを含む個別学習ロードマップ。

### 5. Foundryにデプロイする

`Ctrl+Shift+P` → **Foundry Toolkit: ホステッドエージェントをデプロイ** → プロジェクトを選択 → 確認します。

---

## プロジェクトの構成

```
PersonalCareerCopilot/
├── .env                ← Your credentials (git-ignored)
├── agent.yaml          ← Hosted agent definition (name, resources, env vars)
├── Dockerfile          ← Container image for Foundry deployment
├── main.py             ← 4-agent workflow (instructions, MCP tool, WorkflowBuilder)
└── requirements.txt    ← Python dependencies
```

## 主なファイル

### `agent.yaml`

Foundry Agent Service用のホステッドエージェントを定義します:
- `kind: hosted` - マネージドコンテナーとして実行
- `protocols` - `responses` プロトコルを使用し、 `version: 2.0.0`を公開する `/responses` HTTPエンドポイント
- `environment_variables` - `AZURE_AI_MODEL_DEPLOYMENT_NAME` はここで宣言されます。 `FOUNDRY_PROJECT_ENDPOINT` はデプロイ時に自動的に注入されます

### `main.py`

以下を含みます:
- <strong>エージェントの指示</strong> - 4つの `*_INSTRUCTIONS` 定数（エージェントごとに1つ）
- **MCPツール** - `search_microsoft_learn_for_plan()` 呼び出し `https://learn.microsoft.com/api/mcp` Streamable HTTP経由
- <strong>エージェントの作成</strong> - 4つの `Agent()` + `AgentExecutor()` 1つの `FoundryChatClient`
- <strong>を共有するインスタンス</strong> - `WorkflowBuilder` エージェントを順次パイプラインとして接続します: ResumeParser → JD Agent → MatchingAgent → GapAnalyzer
- <strong>サーバーの起動</strong> - `ResponsesHostServer` ポート8088で実行

### `requirements.txt`

| パッケージ | 目的 |
|---------|----------|
| `agent-framework-foundry` | コアランタイム: `Agent`, `AgentExecutor`, `WorkflowBuilder`, `@tool`, `FoundryChatClient` |
| `agent-framework-foundry-hosting` | `ResponsesHostServer` とFoundryホスティング統合 |
| `mcp<2,>=1.24.0` | GapAnalyzer用MCPクライアント (`streamable_http_client`) |
| `debugpy` | Pythonのデバッグ (VS CodeでF5) |

---

## トラブルシューティング

| 問題 | 解決方法 |
|-------|-----|
| `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` または `KeyError: 'AZURE_AI_MODEL_DEPLOYMENT_NAME'` | 作成する `.env` 両方を指定して `FOUNDRY_PROJECT_ENDPOINT` と `AZURE_AI_MODEL_DEPLOYMENT_NAME` を設定する |
| `ModuleNotFoundError: No module named 'agent_framework'` | 仮想環境を有効化して実行します `pip install -r requirements.txt` |
| 出力にMicrosoft LearnのURLがない | 次へのインターネット接続を確認します `https://learn.microsoft.com/api/mcp` |
| ギャップカードが1件しかない (（truncated）) | 次を確認します: `GAP_ANALYZER_INSTRUCTIONS` に次の `CRITICAL:` ブロックが含まれていること |
| ポート8088が使用中 | 他のサーバーを停止します: `netstat -ano \| findstr :8088` |

詳細なトラブルシューティングについては、 [Module 8 - トラブルシューティング](../docs/08-troubleshooting.md).

---

**手順の全体:** [Lab 02ドキュメント](../docs/README.md) · **戻る::** [Lab 02 README](../README.md) · [ワークショップホーム](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->