# モジュール 8 - トラブルシューティング

このモジュールでは、マルチエージェントのワークフローに固有の一般的なエラー、修正方法、デバッグ戦略について説明します。

## エージェント出力の問題

### GapAnalyzer が「一致するレポートがまだありません」と表示する

**症状:** GapAnalyzer の応答で、「Missing Skills」と「Certification Gaps」が含まれる一致レポートを貼り付けるよう求められます。履歴書と職務記述書の両方を送信した場合でも発生します。

**原因:** JD のテキストが JD Agent に渡されていません。 `context_mode="last_agent"`, `resume_executor` ユーザーの元のメッセージを受け取る実行エージェントは `RESUME_PARSER_INSTRUCTIONS` だけです。その出力に JD のテキストが含まれていないと、JD Agent は解析する JD を受け取れず、MatchingAgent は適合スコアを計算できず、GapAnalyzer には意味のない入力が渡されます。

**診断:**

サーバーログで MatchingAgent のスパンを探します。次の内容が含まれている場合:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
受け渡しが欠落しているか、正しく機能していません。

**修正方法:** 次のことを確認します: `RESUME_PARSER_INSTRUCTIONS` 内の `main.py` には `[JOB DESCRIPTION PASS-THROUGH]` セクションとルールが含まれていること:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
また、 `JOB_DESCRIPTION_INSTRUCTIONS` に `[PARSED RESUME PASS-THROUGH]` リレールールが含まれていることも確認します:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
どちらかの指示ブロックがスキャフォールドウィザードの仮の内容である場合は、 [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent が「適合スコアを計算できません - JD が指定されていません」と出力する

これは上記と同じ根本原因です。MatchingAgent は JD Agent の出力を受け取りましたが、 `[PARSED RESUME PASS-THROUGH]` セクションが欠落しているか空だったため、2 つのプロファイルを比較できませんでした。以下を確認します:
1. `JOB_DESCRIPTION_INSTRUCTIONS` にリレールールが含まれていること: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` エージェントに `[JD REQUIREMENTS]` および `[PARSED RESUME PASS-THROUGH]` のセクションを探すよう指示していること。

両方の指示ブロックを、 [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### 応答が 2 回表示される

**症状:** GapAnalyzer の出力 (またはパイプライン全体の出力が) Agent Inspector の応答に 2 回表示されます。

**原因:** `WorkflowBuilder` は入力エッジに OR セマンティクスを使用します。下流の実行エージェントは、 <strong>いずれかの</strong> 先行エージェントが完了すると直ちに起動します。 `matching_executor` に 2 つの入力エッジがある場合、 (からのエッジと `resume_executor` からのエッジがあるため、2 回起動します。1 回目は ResumeParser の完了時、もう 1 回は JD Agent の完了時です。その結果、GapAnalyzer も 2 回実行されます。 `jd_executor`)。

**修正方法:** 次のことを確認します: `WorkflowBuilder` グラフがファンインのない、厳密に逐次的なパイプラインになっていること:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

余分な `.add_edge(resume_executor, matching_executor)` 行があれば削除します。JD Agent の出力にある `[PARSED RESUME PASS-THROUGH]` リレーによって、MatchingAgent はすでに履歴書にアクセスできます。

---

## 環境と構成の問題

### 値の欠落または誤り `.env` の値

ファイルは `.env` ディレクトリに、 `PersonalCareerCopilot/` と同じ階層で配置する必要があります (。 `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

期待される `.env` 内容:

**パス A - Foundry クラウド:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**パス B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> どちらのパスでも `FOUNDRY_PROJECT_ENDPOINT`を使用します。値は異なり、クラウドでは `https://` Foundry エンドポイントを、ローカルでは `http://localhost:5273/v1`を使用します。 `foundry model list` を実行して、パス B の正確なモデルエイリアスを確認します。

> **の確認方法 `FOUNDRY_PROJECT_ENDPOINT`:** 
- VS Code で **Foundry Toolkit** サイドバーを開き、プロジェクトを右クリックして、 **Copy Project Endpoint**. 
- または [Azure Portal](https://portal.azure.com) で Foundry プロジェクトを開き、**Overview** → **Project endpoint** の順に選択します。

> **の確認方法 `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** Foundry Toolkit サイドバーでプロジェクトを展開し、 **Models** を開いて、デプロイ済みモデル名を確認します (（例: `gpt-4.1-mini`).

### 環境変数の優先順位

`main.py` は `load_dotenv(override=True)`を使用します。つまり、優先順位は次のとおりです:

| 優先度 | ソース | 両方が設定されている場合に優先されるもの |
|----------|--------|------------------------|
| 1 (最優先) | `.env` ファイル | はい |
| 2 | シェル / コンテナーの環境変数 | 同じキーが `.env` |

ローカルでの開発では、`.env` が設定の基準となり、`.env` を編集するとすぐに実行に反映されます。ホステッド環境では、Foundry がコンテナーに環境変数を設定します。このラボでデプロイするイメージに `.env` は含まれていないため、コンテナーに設定された値が使われます。

---

## バージョンの互換性

### パッケージのバージョン一覧

マルチエージェントのワークフローには、特定のパッケージバージョンが必要です。バージョンが一致しないと、実行時エラーが発生します。

| パッケージ | 必要なバージョン | 確認コマンド |
|---------|-----------------|---------------|
| `agent-framework-foundry` | 最新 | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | 最新 | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | 最新 | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### よくあるバージョンエラー

**`ImportError: cannot import name 'WorkflowBuilder' from 'agent_framework'`**

```powershell
# Fix: reinstall agent-framework-foundry
pip install agent-framework-foundry agent-framework-foundry-hosting
```

**`AttributeError: module 'mcp.client' has no attribute 'streamable_http'`**

```powershell
# Fix: upgrade mcp package
pip install mcp --upgrade
```

### すべてのバージョンを一度に確認する

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

期待される出力:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## デプロイの問題

### デプロイ後にコンテナーが起動しない

1. **コンテナーログを確認する:**
   - **Foundry Toolkit** サイドバーを開き、プロジェクトの **Agents** → **Hosted Agent** タブの順に選択して、対象のエージェントをクリックします。**Details** タブで **Status** を確認します。次に **Playground** タブを開き、**Session Details** パネルの **Logs** タブでコンテナーの出力を確認します。
   - Python のスタックトレースや、モジュールが見つからないエラーを探します。

2. **よくあるコンテナー起動エラー:**

   | ログのエラー | 原因 | 修正方法 |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` パッケージが不足しています | パッケージを追加して再デプロイします |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` または `.env` 環境変数が設定されていません | セクションを更新します `agent.yaml` → `environment_variables` セクション (ホステッド) または `.env` (ローカル) |
   | `azure.identity.CredentialUnavailableError` | Managed Identity が構成されていません | Foundry により自動的に設定されます。拡張機能経由でデプロイしていることを確認してください |
   | `OSError: port 8088 already in use` | Dockerfile で公開しているポートが誤っているか、ポートが競合しています | Dockerfile 内の `EXPOSE 8088` を確認します。また、 `CMD ["python", "main.py"]` |
   | コンテナーがコード 1 で終了します | 内で未処理の例外が発生しています `main()` | まずローカルでテストする ([モジュール 5](05-test-locally.md)) を参照して、デプロイ前にエラーを検出します |

3. **修正後に再デプロイする:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent** を選択し、同じエージェントを選んで、新しいバージョンをデプロイします。

### デプロイに時間がかかりすぎる

マルチエージェントのコンテナーは、起動時に 4 つのエージェントインスタンスを作成するため、起動に時間がかかります。通常の起動時間:

| ステージ | 予想所要時間 |
|-------|------------------|
| コンテナーイメージのビルド | 1～3 分 |
| イメージを ACR にプッシュ | 30～60 秒 |
| コンテナーの起動 (単一エージェント) | 15～30 秒 |
| コンテナーの起動 (マルチエージェント) | 30～120 秒 |
| Playground でエージェントが利用可能になるまで | 「Started」の表示後 1～2 分 |

> 「Pending」状態が 5 分以上続く場合は、コンテナーログでエラーを確認してください。

---

## RBAC とアクセス許可の問題

### `403 Forbidden` または `AuthorizationFailed`

Foundry プロジェクトで必要なロールは **[Foundry User](https://aka.ms/foundry-ext-project-role)** ロールです (以前の名称は **Azure AI User** で、ロール ID に変更はありません):

1. 次を開きます: [Azure Portal](https://portal.azure.com) で Foundry の <strong>プロジェクト</strong> リソースを開きます。
2. **Access control (IAM)** → **Role assignments** の順にクリックします。
3. 自分の名前を検索し、 **Foundry User** (または以前の名称である **Azure AI User**) が一覧にあることを確認します。
4. 見つからない場合: **次を選択します:** → **Add role assignment** をクリックし、 **Foundry User** を検索して、自分のアカウントに割り当てます。

詳細は [RBAC for Microsoft Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) のドキュメントを参照してください。

### モデルデプロイにアクセスできない

エージェントがモデル関連のエラーを返す場合:

1. モデルがデプロイ済みであることを確認します。Foundry サイドバーでプロジェクトを展開し、 **Models** を開いて、 `gpt-4.1-mini` (または使用するモデル) の状態が **Succeeded**.
2. デプロイ名が一致していることを確認します。 `AZURE_AI_MODEL_DEPLOYMENT_NAME` の `.env` (または `agent.yaml`) の値と、サイドバーに表示されている実際のデプロイ名を比較します。
3. デプロイの有効期限が切れている場合 (無料枠): 次から再デプロイします: [Model Catalog](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog**).

---

## Foundry Local の問題 (パス B)

### Foundry Local サービスが実行されていない

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| 症状 | 原因 | 修正方法 |
|---------|-------|-----|
| ヘルスチェックで `503` | サービスが起動していません | `foundry local start` または Foundry Toolkit サイドバーで **Start** をクリックします |
| ヘルスチェックがタイムアウトする | モデルの読み込み中 | 起動後 30～60 秒待ちます。大きなモデルはさらに時間がかかります |
| `StatusCode: 404` の `/v1/health` | ポートが誤っています | 既定値は `5273`です。実際のポートは `foundry local status` で確認してください |
| リソースが不足しています | Foundry Local には ~4 GB の空き RAM | が必要です。他のアプリケーションを終了してください |
| モデルのダウンロードに失敗する | ディスク容量が不足しています | モデルのサイズは 2～8 GB です。空き容量を確保してから、 `foundry model pull <name>` |

### モデル名が一致しない

```powershell
# List downloaded models and their exact aliases
foundry model list
```

次を設定します: `AZURE_AI_MODEL_DEPLOYMENT_NAME` 内の `.env` に、表示されているエイリアスを正確に指定します (（例: `phi-4-mini`。 `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` ではなく (パス B)

このラボの `main.py` は `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`を使用します。Foundry Local では、この変数をローカルサービスを指すように設定する必要があります。 <strong>ではありません</strong> `AZURE_AI_PROJECT_ENDPOINT`。 `.env` に次の内容が含まれていることを確認してください:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP ツールが外部への呼び出しを行う (パス B)

これは想定どおりです。 `search_microsoft_learn_for_plan` ツールは学習リソースを `https://learn.microsoft.com/api/mcp`. **取得します。ネットワーク経由で送信されるのはスキル名のクエリのみです** 。履歴書と JD のテキストはすべてデバイス上で処理され、送信されることはありません。完全なオフライン操作が必要な場合は、エンドポイントに到達できないときに静的な `try/except` URL を返すフォールバックを `learn.microsoft.com` ツールに追加してください。

---

## サポートを受ける

上記の修正を試しても解決しない場合:

1. <strong>サーバーログを確認する</strong> - ほとんどのエラーでは、ターミナルに Python のスタックトレースが表示されます。トレースバック全体を確認してください。
2. <strong>エラーメッセージを検索する</strong> - エラーのテキストをコピーし、 [Microsoft Q&A for Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. <strong>に関する問題を報告する</strong> - [ワークショップのリポジトリ](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) で問題を報告し、次の情報を添えてください:
   - エラーメッセージまたはスクリーンショット
   - パッケージのバージョン (`pip list | Select-String "agent-framework"`)
   - Python のバージョン (`python --version`)
   - 問題がローカルで発生するのか、デプロイ後に発生するのか

---

### チェックポイント

- [ ] 構成の問題を確認して修正する方法 `.env` を理解している
- [ ] パッケージのバージョンが必要な一覧と一致していることを確認できる
- [ ] デプロイ失敗時にコンテナーログを確認する方法を理解している
- [ ] Azure Portal で RBAC ロールを確認できる

---

**前へ:** [07 - Playground で確認](07-verify-in-playground.md) · **次へ:** [09 - まとめ →](09-summary.md) · **ホーム:** [ラボ 02 README](../README.md) · [ワークショップのホーム](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->