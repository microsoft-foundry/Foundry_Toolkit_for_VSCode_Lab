# モジュール 9 - まとめと次のステップ

⏱️ 約5分

**おめでとうございます!** 構築、テストし、 (Path Aの場合) Microsoft Foundry と Foundry Toolkit for VS Code を使用して、マルチエージェント ワークフローをデプロイしました。

---

## 構築したもの

これは **Resume → Job Fit Evaluator** という、ホスト型マルチエージェント ワークフローです。次の処理を行います。
- HTTP 経由で履歴書と求人情報を受け取る (`POST /responses`)
- 4つの専門エージェントを順次実行する。各エージェントは、後続のエージェントが必要とするデータを引き継ぐ
- 適合度スコアを返す (内訳付きの0～100のスコア)に加えて、スキルと資格のギャップ一覧、および各ギャップに対応する実際の Microsoft Learn リンク付きの個別学習ロードマップを返す
- Microsoft Learn MCP サーバーを呼び出す (`https://learn.microsoft.com/api/mcp`) 特定された各スキルギャップに対応する公式の学習リソースを取得する
- Microsoft Foundry Agent Service 内で、単一のコンテナー化されたホスト型エージェントとして実行する

---

## 学んだ主な概念

| 概念 | 実践した内容 |
|---------|-------------------|
| <strong>マルチエージェントのオーケストレーション</strong> | `WorkflowBuilder` を使用した順次パイプライン `add_edge()` |
| <strong>エージェントの専門化</strong> | 4つの目的に特化したエージェントは、汎用エージェント1つより優れた結果を出す |
| <strong>コンテンツルーターパターン</strong> | ResumeParser はルーターも兼ね、JD テキストを `[JOB DESCRIPTION PASS-THROUGH]` セクション内に保持して、後続エージェントがアクセスできるようにする (が必要なのは `context_mode="last_agent"` の場合、生のユーザーメッセージを見るのが `start_executor` だけだから) |
| <strong>コンテンツリレーパターン</strong> | JD Agent は `[PARSED RESUME PASS-THROUGH]` を転送し、MatchingAgent が両方のプロファイルを受け取れるようにする。ファンイン型グラフで発生する OR セマンティクスによる二重トリガーを回避する |
| **MCP ツールの統合** | `@tool` + `streamable_http_client` 外部 MCP サーバーを呼び出す |
| <strong>ホスト型エージェントのライフサイクル</strong> | スキャフォールド → 構成 → ローカルでテスト → デプロイ → クラウドで検証 |
| **`context_mode="last_agent"`** | 各実行エージェントが参照するのは、直前のエージェントの出力のみ |
| **Foundry Toolkit のワークフロー** | スキャフォールドウィザード、Agent Inspector、Workflow Visualizer、ワンクリックデプロイ |

---

## 完了した内容

<details open>
<summary><strong>🅰️ Path A - Foundry サブスクリプション</strong></summary>

- [x] Lab 01 のセットアップを確認：プロジェクト、モデル、RBAC が引き続き有効
- [x] Workflows テンプレートを使用してマルチエージェント プロジェクトをスキャフォールディング
- [x] 4つのエージェント指示セットを作成 (ResumeParser、JD Agent、MatchingAgent、GapAnalyzer)
- [x] Microsoft Learn MCP ツールを統合 `streamable_http_client`
- [x] ワークフローグラフを接続 `WorkflowBuilder` (コンテンツリレーを使った順次パイプライン)
- [x] 2つのスモークテストでローカルテストを実施 (Agent Inspector) を使用し、適合度スコア、ギャップカード、MCP URL を確認
- [x] Foundry Agent Service にデプロイ (コンテナー化、マネージド ID)
- [x] クラウドのプレイグラウンドで検証 - ローカルの結果と構造的に一貫していることを確認

</details>

<details open>
<summary><strong>🅱️ Path B - Foundry Local</strong></summary>

- [x] Lab 01 のセットアップを確認：Foundry Local がローカルモデルで実行中
- [x] Workflows テンプレートを使用してマルチエージェント プロジェクトをスキャフォールディング
- [x] 4つのエージェント指示セットを作成し、ワークフローグラフを接続
- [x] Microsoft Learn MCP ツールを統合
- [x] 2つのスモークテストでローカルテストを実施
- [x] クラウドリソースを必要とせずにマルチエージェントの動作を検証

</details>

---

## 次のステップ

### 学習を続ける

| リソース | 説明 |
|----------|-------------|
| **[Agent Framework SDK リファレンス](https://learn.microsoft.com/agent-framework/)** | の API ドキュメント `agent-framework-foundry`, `WorkflowBuilder`, `AgentExecutor` |
| **[MCP ツールカタログ](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)** | エージェントを他の MCP サーバーに接続 (Bing、GitHub、カスタム) |
| **[ナレッジを追加 (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | ドキュメント、ベクトルストア、Bing 検索を使ってエージェントに根拠を提供 |
| **[Foundry Evaluations](https://learn.microsoft.com/azure/foundry/concepts/evaluation-overview)** | 自動評価ツールを使って、大規模にエージェントの品質を測定 |
| **[Microsoft Foundry ドキュメント](https://learn.microsoft.com/azure/foundry/)** | プラットフォームの完全なリファレンス |
| **[Foundry Toolkit - 新機能](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | 拡張機能のリリースノートと変更履歴 |

### このワークフローを拡張するアイデア

- **5つ目のエージェントを追加** - ギャップレポートに基づいて、想定される面接の質問を作成する面接コーチ
- **Bing グラウンディング ツールを追加** - JD Agent が類似の求人情報を検索し、要件を充実できるようにする
- <strong>履歴書データベースに接続</strong> - カスタムの `@tool`
- <strong>別のモデルを試す</strong> - 比較する `gpt-4.1` との `gpt-4.1-mini` 出力品質とレイテンシ
- **Foundry で評価** - Evaluations 機能を使用して、適合度レポートをゴールデンデータセットと照合して評価する

### Path B のユーザー向け：クラウドデプロイにアップグレード

クラウドにデプロイする準備ができたら、次の手順を実行します。
1. Azure サブスクリプションを取得 ([azure.microsoft.com/無料](https://azure.microsoft.com/free/))
2. 完了する [Lab 01, Module 01](../../lab01-single-agent/docs/01-setup.md) (プロジェクトを作成し、モデルをデプロイして、RBAC を割り当てる)
3. `.env` に Foundry プロジェクトのエンドポイントとモデルのデプロイ名を設定します。
4. 次のモジュールから続ける [Module 06 - Foundry へのデプロイ](06-deploy-to-foundry.md)

---

## リソースをクリーンアップ (省略可)

このワークショップで作成した Azure リソースを削除する場合：

### オプション 1：リソースグループを削除 (すべて削除されます)

```powershell
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### オプション 2：ホスト型エージェントのみを削除

1. [ai.azure.com](https://ai.azure.com) でプロジェクトを開き、<strong>ビルド</strong> → <strong>エージェント</strong> の順に選択します。
2. **PersonalCareerCopilot** を見つけて <strong>削除</strong> をクリックします。

### オプション 3：モデルのデプロイを削除

1. Foundry のサイドバーでプロジェクトを展開 → <strong>モデル</strong>.
2. モデルのデプロイを右クリック → <strong>削除</strong>.

> **コストに関する注意:** ホスト型エージェントの料金が発生するのは、実行中のみです。エージェントを停止または削除すれば、継続的な料金はかかりません。モデルのデプロイでは予約容量に少額の料金が発生する場合があります。使用を終えたら削除してください。

---

**前へ:** [08 - トラブルシューティング](08-troubleshooting.md) · **ホーム:** [Lab 02 README](../README.md) · [ワークショップのホーム](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->