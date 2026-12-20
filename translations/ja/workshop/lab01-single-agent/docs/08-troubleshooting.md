# モジュール8 - トラブルシューティング

本モジュールは一般的な問題のリファレンスガイドです。ブックマークして、問題が起きたときに戻って確認してください。

---

## 1. 権限エラー

### 1.1 `agents/write` permission denied

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**根本原因:** 不足している `Azure AI User` ロールは <strong>プロジェクト</strong> レベルです。これは #ワークショップで最も多いエラーです。

**修正方法:**
1. 開く [portal.azure.com](https://portal.azure.com).
2. Foundryプロジェクトを検索 <strong>プロジェクト</strong> 名前 → 種類が **"Microsoft Foundry project"** (親アカウントではない).
3. **アクセス制御 (IAM)** → **+ 追加** → <strong>ロールの割り当てを追加</strong>.
4. ロール： **Azure AI User** → 次へ。
5. メンバー：自分を選択 → 確認と割り当て → 確認と割り当て。
6. **1～2分待つ** → 再試行。

> **Ownerや/Contributorだけでは不十分な理由:** これらのロールで許可されるのは <em>管理</em> 操作のみです。エージェント操作には `agents/write` <em>データ操作</em>, が必要で、これは `Azure AI User`, `Azure AI Developer`、または `Azure AI Owner`。 [Foundry RBACのドキュメント](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry).

### 1.2 `AuthorizationFailed` プロビジョニング中

**修正方法:** 管理者に依頼して **Contributor** をリソースグループに割り当ててもらうか、プロジェクトを作成してもらい、そこに **Azure AI User** を割り当ててもらいます。

### 1.3 `SubscriptionNotRegistered`

```bash
az provider register --namespace Microsoft.CognitiveServices
az provider show --namespace Microsoft.CognitiveServices --query "registrationState"
# Wait until: "Registered"
```

---

## 2. Dockerのエラー

> Dockerは <strong>任意です</strong>. これらは、Docker Desktopがインストールされていて、拡張機能がローカルビルドを試みる場合にのみ該当します。

### 2.1 Dockerデーモンが実行されていない

**修正方法:** Docker Desktopを起動 → 「running」状態になるまで待機 → 次のコマンドで確認 `docker info` → 再試行。

### 2.2 依存関係のエラーでビルドに失敗する

**修正方法:** スペルを確認し、まずローカルでテストします： `requirements.txt` 確認 `pip install -r requirements.txt`.

### 2.3 プラットフォームの不一致 (Apple Silicon)

```bash
docker build --platform linux/amd64 -t myagent:v1 .
```

---

## 3. 認証エラー

### 3.1 `DefaultAzureCredential` 失敗する

**修正方法 (順番に試す):**
1. `az login` (再認証する)
2. `az account set --subscription "<id>"` (正しいサブスクリプション)
3. VS Code → アカウント → サインアウト → 再度サインイン
4. 確認： `az account get-access-token --resource https://cognitiveservices.azure.com`

### 3.2 ローカルではトークンが機能するが、ホスト環境では機能しない

**想定される動作:** ホストされたエージェントは、ユーザーの認証情報ではなく、システム管理のIDを使用します。ホストされたエージェントで認証エラーが発生した場合：
- 確認 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 内の `agent.yaml` がモデルのデプロイ名に解決されること (`FOUNDRY_PROJECT_ENDPOINT` は実行時にFoundryによって注入されます。内で宣言しないでください `agent.yaml`)
- プロジェクトのマネージドIDにモデルへのアクセス権があることを確認する

---

## 4. モデルエラー

### 4.1 モデルのデプロイが見つからない

**修正方法:** 名前では大文字と小文字が <strong>区別されます</strong>. と `.env` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` Foundryのサイドバー → モデルに表示される正確な名前を比較します。

### 4.2 予期しないモデル出力

**修正方法:** 確認 `AGENT_INSTRUCTIONS` 内の `main.py` (切り詰められていないか？)。別のモデルを試してください (`gpt-4.1` と `gpt-4.1-mini`).

---

## 5. デプロイエラー

### 5.1 ACRのプルが未承認

**修正方法:** Azure Portal → Container Registry → アクセス制御 (IAM) → 追加 **AcrPull** ロールをFoundryプロジェクトのマネージドIDに割り当てます。

### 5.2 エージェントが起動しない (「Pending」または「Failed」のままになる)

サイドバーでコンテナーのログを確認します。一般的な原因：

| ログメッセージ | 修正方法 |
|-------------|-----|
| `ModuleNotFoundError` | 不足しているパッケージを `requirements.txt`に追加して再デプロイ |
| `ValueError: Missing required environment variables` | 確認 `AZURE_AI_MODEL_DEPLOYMENT_NAME` が `agent.yaml` の下で宣言されていること `environment_variables` および値が設定されていることを確認してから、再デプロイします。 `FOUNDRY_PROJECT_ENDPOINT` は実行時にFoundryによって注入されます |
| `Address already in use` | ポート8088にバインドするプロセスが1つだけであることを確認する |

### 5.3 デプロイがタイムアウトする

**修正方法:** インターネット接続を確認します。初回デプロイでは >100MBをプッシュします。プロキシ経由の場合は、Docker Desktopのプロキシ設定を構成してください。

---

## 6. パスB - Foundry Local

### 6.1 Foundry Localが起動しない

| 問題 | 修正方法 |
|-------|-----|
| `foundry: command not found` | 再インストール： `winget install Microsoft.FoundryLocal` |
| リソース不足 | Foundry Localの実行には ~4GBの空きRAMが必要です。他のアプリを閉じてください。 |
| モデルのダウンロードに失敗する | ディスクの空き容量を確認してください (モデルのサイズは2～8 GBです)。再試行： `foundry local models pull <name>` |

### 6.2 Foundry Localのモデルエラー

| 問題 | 修正方法 |
|-------|-----|
| 応答が遅い | 想定どおりです。ローカルモデルは、GPUがない場合、CPUで実行されます。しばらくお待ちください。 |
| 出力品質が低い | ハードウェアが対応していれば、より大きなモデルを試してください。 `phi-4-mini` はバランスの良い選択肢です。 |
| 接続が拒否される | Foundry Localが実行中であることを確認してください： `foundry local status`。必要に応じて再起動してください。 |

---

## 7. クイックリファレンス：RBACロール

| ロール | スコープ | 付与される権限 |
|------|-------|--------|
| **Azure AI User** | プロジェクト | データ操作： `agents/write`, `agents/read` |
| **Azure AI Developer** | プロジェクト/アカウント | データ操作 + プロジェクトの作成 |
| **Azure AI Owner** | アカウント | フルアクセス + ロール管理 |
| **Contributor** | サブスクリプション/RG | 管理操作のみ (<strong>データ操作は</strong> ありません) |
| **Owner** | サブスクリプション/RG | 管理 + ロールの割り当て (<strong>データ操作は</strong> ありません) |

---

## 8. ワークショップ完了チェックリスト

| # | 項目 | モジュール |
|---|------|--------|
| 1 | 前提条件をインストールして確認済み | [00](00-prerequisites.md) |
| 2 | Foundry Toolkit拡張機能をインストールし、プロジェクトに接続済み (またはパスBを構成済み) | [01](01-setup.md) |
| 3 | ホストされたエージェントのひな形を作成済み | [02](02-create-hosted-agent.md) |
| 4 | `.env` 構成済み、手順を記述済み、依存関係をインストール済み | [03](03-configure-and-code.md) |
| 5 | エージェントをローカルでテスト済み - 3つの機能シナリオに合格 | [04](04-test-locally.md) |
| 6 | Foundryにデプロイ済み (パスAのみ) | [05](05-deploy-to-foundry.md) |
| 7 | エッジケースと/安全性のテストにクラウドで合格 (パスAのみ) | [06](06-verify-in-playground.md) |
| 8 | 概要を確認し、次のステップを特定済み | [07](07-summary.md) |

---

**前へ:** [07 - まとめ](07-summary.md) · **ホーム:** [ワークショップのREADME](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->