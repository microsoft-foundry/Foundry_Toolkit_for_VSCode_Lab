# モジュール 5 - Foundry Agent Service へのデプロイ

⏱️ ~10分

> ⚠️ **パスBのユーザー:** このモジュールには Foundry サブスクリプションが必要です。Foundry Local を使用している場合は、 [モジュール 07 - まとめ](07-summary.md)に進んでください。ローカル開発ワークフローは正常に完了しています!

このモジュールでは、ローカルでテストしたエージェントを Microsoft Foundry に **ホステッド エージェント**. としてデプロイします。デプロイ時にコンテナー イメージをビルドして Azure Container Registry にプッシュし、Foundry のマネージド インフラストラクチャでエージェントを起動します。

### デプロイ パイプライン

```mermaid
flowchart LR
    A["Dockerfile
    main.py"] -->|docker build| B["Container
    Image"]
    B -->|docker push| C["Azure Container
    Registry (ACR)"]
    C -->|register agent| D["Foundry Agent
    Service"]
    D -->|start container| E["/responses
    endpoint ready"]

    style A fill:#9B59B6,color:#fff
    style B fill:#9B59B6,color:#fff
    style C fill:#E67E22,color:#fff
    style D fill:#3498DB,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## 前提条件の確認

デプロイする前に、次の項目を確認してください。

- [ ] エージェントが、次のすべてのローカル シナリオに合格している [モジュール 04](04-test-locally.md)
- [ ] プロジェクト レベルで **Azure AI User** ロールが割り当てられている ([モジュール 01、RBAC の割り当て](01-setup.md#deploy-a-model--assign-rbac))
- [ ] VS Code で Azure にサインインしている (アカウント アイコンに自分の名前が表示されている)

---

## 手順 1: デプロイを開始する

### オプション A: Agent Inspector からデプロイする (推奨)

Agent Inspector が開いている場合 (テスト中に):
1. 右上隅にある <strong>デプロイ</strong> ボタンをクリックします (クラウド アイコン ↑).

### オプション B: コマンド パレットからデプロイする

1. 次を押します: `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent**.

---

## 手順 2: デプロイを構成する

ウィザードで次の項目が表示されます。

![プロジェクト構成](../../../../../translated_images/ja/05-foundry-project-setup.ca6ad16a6484e054.webp)

| プロンプト | 選択 |
|--------|-----------|
| <strong>サブスクリプション</strong> | Azure サブスクリプション |
| <strong>対象プロジェクト</strong> | Foundry プロジェクト (例: `workshop-agents`) |

クリックして <strong>次へ</strong> エージェントを構成します。

![基本構成](../../../../../translated_images/ja/05-configure-basics.4d5f3d6b0d96f033.webp)

| プロンプト | 選択 |
|--------|-----------|
| <strong>デプロイ方法</strong> | コンテナー |
| **コンテナー レジストリ** | **既定の ACR** (Microsoft Foundry が作成して管理します) |
| <strong>デプロイ先</strong> | 新しいエージェント (名前、 `executive-summary-agent`) |

クリックして <strong>次へ</strong> エージェントを確認してデプロイします。

![確認とデプロイ](../../../../../translated_images/ja/05-review-deploy.12b449d426bff886.webp)

| プロンプト | 選択 |
|--------|-----------|
| **CPU とメモリ** | **0.5 CPU コア、1.0 Gi のメモリ** (既定値 - ワークショップには十分です) |

---

## 手順 3: デプロイと監視

1. クリックして <strong>デプロイ</strong>.
2. 次の <strong>出力</strong> ペインを確認します (選択して **Microsoft Foundry** ドロップダウンから).
3. デプロイは次の段階を経て進みます。
   - **Docker ビルド** - Dockerfile からコンテナーをビルド
   - **Docker プッシュ** - イメージを ACR にプッシュ (初回のデプロイでは1～3分)
   - <strong>エージェントの登録</strong> - Foundry にホステッド エージェントを作成
   - <strong>コンテナーの起動</strong> - システム管理 ID を使用して起動

4. 完了すると、通知が表示されます。
   > **executive-summary-agent は正常にデプロイされました.** `View logs` `Run agent`

5. クリックして <strong>エージェントを実行</strong> Agent Playground を開きます。

![デプロイ成功。実行中ステータスの Agent Playground が表示されています](../../../../../translated_images/ja/05-deployed-asset.b59e6a5eef31c0b1.webp)

### デプロイ状態の値

| 状態 | 意味 |
|--------|---------|
| <strong>実行中</strong> | コンテナーの準備が完了し、エージェントが応答しています |
| <strong>保留中</strong> | コンテナーを起動中 - 30～60秒待ちます |
| <strong>失敗</strong> | ログを確認してください (トラブルシューティングを以下で確認) |

---

## よくあるデプロイ エラー

| エラー | 根本原因 | 解決方法 |
|-------|-----------|-----|
| `agents/write` permission denied | 不足している **Azure AI User** プロジェクト レベルのロール | [モジュール 01、RBAC の割り当て](01-setup.md#deploy-a-model--assign-rbac) |
| Docker が実行されていない | Docker Desktop が起動していない | Docker Desktop を起動 → 状態を確認 `docker info` |
| ACR の承認 | マネージド ID でイメージをプルできない | 参照してください: [モジュール 08 - トラブルシューティング](08-troubleshooting.md) |

---

### ✅ チェックポイント

- [ ] デプロイがエラーなしで完了した
- [ ] Foundry Toolkit サイドバーでプロジェクトの下にある **ホステッド エージェント** タブに、クリックすると表示される <strong>エージェント</strong> エージェントが表示される
- [ ] コンテナーの状態が <strong>実行中</strong>
- [ ] エージェントの詳細とエンドポイント URL が表示された Agent Playground タブが開いている

---

**前へ:** [04 - ローカルでテスト](04-test-locally.md) · **次へ:** [06 - Playground で確認 →](06-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->