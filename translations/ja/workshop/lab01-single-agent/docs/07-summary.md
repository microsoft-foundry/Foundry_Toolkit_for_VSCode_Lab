# モジュール 7 - まとめと次のステップ

⏱️ 約5分

**おめでとうございます!** 構築、テストし、 (パス A の場合) Microsoft Foundry と Foundry Toolkit for VS Code を使用して、ホスト型 AI エージェントをデプロイしました。

---

## 構築したもの

次のような **"経営幹部向けにわかりやすく説明する"** エージェントです。
- HTTP 経由で技術的なインシデント報告や運用状況の更新を受け取る (`POST /responses`)
- それらを平易な言葉による経営幹部向けの要約に変換する
- 構造化された出力形式に従う (何が起きたか / ビジネスへの影響 / 次のステップ)
- 無関係なリクエストやプロンプトインジェクションの試みを拒否する
- Microsoft Foundry Agent Service でコンテナー化されたホスト型エージェントとして実行する

---

## 学んだ主な概念

| 概念 | 実践したこと |
|---------|-------------------|
| **Agent Framework のアーキテクチャ** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` パイプライン |
| <strong>ホスト型エージェントのライフサイクル</strong> | スキャフォールド作成 → 構成 → ローカルでテスト → デプロイ → クラウドで検証 |
| <strong>システムプロンプトの設計</strong> | 役割、対象読者、出力形式、ルール、安全上の制約、例 |
| <strong>ローカルとホスト環境の違い</strong> | ID (個人の資格情報とマネージド ID)、エンドポイント、ネットワーク経路 |
| <strong>安全上の境界</strong> | プロンプトインジェクション対策、役割の遵守、エッジケースへの適切な対応 |
| **Foundry Toolkit のワークフロー** | プロジェクトの作成、モデルのデプロイ、エージェントのスキャフォールド作成、Agent Inspector、ワンクリックデプロイ |

---

## 完了した内容

### パス A (Foundry サブスクリプション)

- [x] Foundry Toolkit をセットアップし、デプロイ済みモデルを含む Foundry プロジェクトを作成
- [x] 自動生成されたプロジェクト構造でホスト型エージェントのスキャフォールドを作成
- [x] 安全ルールを含む構造化されたエージェント指示を作成
- [x] 3つの機能シナリオでローカルテストを実施 (Agent Inspector)
- [x] Foundry Agent Service にデプロイ (コンテナー化)
- [x] クラウドのプレイグラウンドで4つのエッジケースに関する/安全性テストを実施し、検証

### パス B (Foundry Local)

- [x] ローカルモデルのエンドポイントを使って Foundry Toolkit をセットアップ
- [x] ホスト型エージェントプロジェクトのスキャフォールドを作成
- [x] 安全ルールを含む構造化されたエージェント指示を作成
- [x] 3つの機能シナリオでローカルテストを実施
- [x] クラウドリソースを必要とせずにエージェントの動作を検証

---

## 次のステップ

### 学習を続ける

| リソース | 説明 |
|----------|-------------|
| **[ラボ 02 - マルチエージェントのオーケストレーション](../../lab02-multi-agent/docs/README.md)** | 4エージェントのワークフローを構築 (履歴書 → 求人適合度評価) オーケストレーションパターンを使用 |
| **[エージェントにツールを追加](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Tool Catalog 経由で API、データベース、またはカスタム関数に接続 |
| **[ナレッジを追加 (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | ドキュメント、ベクトルストア、または Bing 検索を使ってエージェントの回答を根拠付け |
| **[Microsoft Foundry のドキュメント](https://learn.microsoft.com/azure/foundry/)** | プラットフォームの完全なリファレンス |
| **[Agent Framework SDK リファレンス](https://learn.microsoft.com/agent-framework/)** | 次の API ドキュメント `agent-framework` パッケージ |
| **[Foundry Toolkit - 新着情報](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | 拡張機能のリリースノートと変更履歴 |

### エージェントを拡張するアイデア

- <strong>日付ツールを追加</strong> - 要約に「今日時点」の情報を含められるようにする
- <strong>インシデントデータベースに接続</strong> - ツール関数経由で実際のインシデント詳細を取得する
- **Bing のグラウンディングツールを追加** - 追加情報として、最近のニュースを検索できるようにする
- <strong>さまざまなモデルを試す</strong> - 出力品質を比較する `gpt-4.1` 対 `gpt-4.1-mini` 出力品質
- **Foundry で評価** - 評価機能を使って、大規模にエージェントの品質を測定する

### パス B のユーザー向け: クラウドデプロイにアップグレード

クラウドにデプロイする準備ができたら:
1. Azure サブスクリプションを取得 ([azure.microsoft.com/無料](https://azure.microsoft.com/free/))
2. 完了する [モジュール 01、セットアップ](01-setup.md#step-2-set-up-based-on-your-access) (プロジェクトの作成、モデルのデプロイ、RBAC の割り当て)
3. 次の設定を更新 `.env` Foundry プロジェクトのエンドポイントとモデルデプロイ名を指定
4. 次の内容から続行 [モジュール 05 - Foundry にデプロイ](05-deploy-to-foundry.md)

---

## リソースをクリーンアップ (任意)

このワークショップで作成した Azure リソースを削除する場合:

### オプション 1: リソース グループを削除 (すべてが削除されます)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### オプション 2: ホスト型エージェントのみを削除

1. 開く [ai.azure.com](https://ai.azure.com) → お使いのプロジェクト → <strong>ビルド</strong> → <strong>エージェント</strong>.
2. エージェントをクリック → 次にクリック <strong>削除</strong>.

### オプション 3: モデルデプロイを削除

1. Foundry のサイドバーでプロジェクトを展開 → <strong>モデル</strong>.
2. モデルデプロイを右クリック → <strong>削除</strong>.

> **コストに関する注意:** ホスト型エージェントにコストが発生するのは、実行中のみです。エージェントを停止または削除すれば、継続的な料金は発生しません。モデルデプロイには予約容量に対する少額の料金が発生する場合があります。使用を終えたら削除してください。

---

**前へ:** [06 - プレイグラウンドで検証](06-verify-in-playground.md) · **次へ:** [08 - トラブルシューティング (リファレンス) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->