# モジュール 7 - Playground で検証

⏱️ ~10 分

このモジュールでは、VS Code と Foundry Portal でデプロイ済みのマルチエージェント ワークフローをテストし、ローカルテスト時と同じようにエージェントが動作することを確認します。

---

## デプロイ後にもう一度テストする理由

ホスト環境は、いくつかの重要な点でローカル環境と異なります。

| | ローカル | ホスト |
|--|-------|--------|
| **ID** | 個人のサインイン (`DefaultAzureCredential`) | エージェントごとの専用 Entra ID (デプロイ時に自動プロビジョニング) |
| <strong>エンドポイント</strong> | `http://localhost:8088/responses` | Foundry Agent Service の管理 URL |
| <strong>ネットワーク</strong> | お使いのマシン → Azure OpenAI + MCP | Azure バックボーン (低レイテンシ) |

環境変数の設定ミス、RBAC の問題、または MCP の送信接続のブロックがある場合、最初にここで判明します。

---

## オプション A：VS Code Playground でテスト (まずはこちらがおすすめ)

### ステップ 1：ホストされたエージェントに移動する

1. アクティビティ バーの **Foundry Toolkit** アイコンをクリックします。
2. 「 **My Resources**, 」で **Agents** をクリックし、プロジェクトの下にある **Hosted Agent** タブを選択して、エージェントをクリックします。

![詳細タブを開いたホストエージェントの Playground。デプロイの詳細には、エージェントの状態が「実行中」と表示されています](../../../../../translated_images/ja/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### ステップ 2：状態を確認する

1. 「 **Hosted agent playground** 」が「 **Details** 」タブで開きます。
2. 「 **Deployment Details** → **」の「状態」が** 「 <strong>アクティブ</strong> (」であることを確認します（VS Code では「Running」または「Started」と表示されることがありますが、どちらも同じ準備完了状態を示します）。).

### ステップ 3：Playground を開く

1. 「 **Playground** 」タブをクリックします。
2. チャット ウィンドウが VS Code のタブで開きます。

### ステップ 4：スモークテストを実行する

以下の 3 つのスモークテストを実行します。テスト 1 では、次のプロンプトを再利用します： [モジュール 5](05-test-locally.md)。各メッセージを Playground の入力ボックスに入力して、 **Send** (または **Enter**).

#### テスト 1 - 履歴書 + 職務記述書の全文 (標準フロー)

モジュール 5、テスト 1 の履歴書 + 職務記述書プロンプトを貼り付けます (Jane Doe + Contoso Ltd のシニア クラウド エンジニア).

**期待される結果:**
- 内訳の計算を含む適合スコア (100 点満点)
- 一致するスキルのセクション
- 不足しているスキルのセクション
- **不足スキルごとに 1 枚のギャップ カード** Microsoft Learn の URL 付き
- タイムライン付きの学習ロードマップ

#### テスト 2 - 簡易テスト (最小限の入力)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**期待される結果:**
- 低めの適合スコア (< 40)
- 段階的な学習パスを含む率直な評価
- 複数のギャップ カード (AWS、Kubernetes、Terraform、CI/CD、経験不足)

#### テスト 3 - 適合度の高い候補者

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**期待される結果:**
- 高い適合スコア (≥ 80)
- 面接への準備と仕上げに重点を置く
- ギャップ カードが少ない、またはない
- 準備に重点を置いた短いタイムライン

### ステップ 5：ローカルの結果と比較する

ローカルの応答を保存した、モジュール 5 のメモまたはブラウザーのタブを開きます。各テストについて、次を確認します。

- 応答の <strong>構成は同じ</strong> (適合スコア、ギャップ カード、ロードマップ)?
- 同じ <strong>採点基準に従っている</strong> (100 点満点の内訳)?
- ギャップ カードに **Microsoft Learn の URL** が引き続き含まれているか？
- 不足スキルごとに **ギャップ カードが 1 枚ずつある** (省略されていないか？)?

> <strong>表現に多少の違いがあるのは正常です</strong> - モデルの出力は決定論的ではありません。構成、採点の一貫性、MCP ツールの使用に注目してください。

---

## オプション B：Foundry Portal でテスト

「 [Foundry Portal](https://ai.azure.com) 」には、チームメイトや関係者との共有に便利な Web ベースの Playground があります。

### ステップ 1：Foundry Portal を開く

1. ブラウザーを開き、次にアクセスします [https://ai.azure.com](https://ai.azure.com).
2. ワークショップを通じて使用してきたものと同じ Azure アカウントでサインインします。

### ステップ 2：プロジェクトに移動する

1. ホーム ページの左側のサイドバーで、 **Recent projects** を探します。
2. プロジェクト名をクリックします (例： `workshop-agents`).
3. 表示されない場合は、 **All projects** をクリックして検索します。

### ステップ 3：デプロイしたエージェントを探す

1. プロジェクトの左側のナビゲーションで、 **Build** → **Agents** (をクリックするか、「 **Agents** 」セクションを探します).
2. エージェントの一覧が表示されます。デプロイしたエージェントを探します (例： `PersonalCareerCopilot`).
3. エージェント名をクリックして詳細ページを開きます。

### ステップ 4：Playground を開く

1. エージェントのページは「 **Playground** 」タブで開きます。別のタブが選択されている場合は、「 **Playground**.
2. 」をクリックします。右上の **Version** セレクターに、今デプロイしたバージョンが表示されていることを確認します。
3. チャット インターフェイスが開きます。

### ステップ 5：同じスモークテストを実行する

上記の VS Code Playground セクションにある 3 つのテストをすべて繰り返します。各応答を、ローカルの結果である (モジュール 5) および VS Code Playground の結果である (上記のオプション A).

---

## マルチエージェント固有の検証

基本的な正しさに加えて、次のマルチエージェント固有の動作を確認します。

### MCP ツールの実行

| 確認項目 | 確認方法 | 合格条件 |
|-------|---------------|----------------|
| MCP 呼び出しが成功する | ギャップ カードに `learn.microsoft.com` URL が含まれる | フォールバック メッセージではなく、実際の URL が含まれる |
| 複数の MCP 呼び出し | 優先度が「High」または/「Medium」の各ギャップにリソースがある | 最初のギャップ カードだけではない |
| MCP のフォールバックが機能する | URL がない場合は、フォールバック テキストがあることを確認する | エージェントは引き続きギャップ カードを生成する (URL の有無にかかわらず) |

### エージェントの連携

| 確認項目 | 確認方法 | 合格条件 |
|-------|---------------|----------------|
| 4 つのエージェントすべてが実行された | 出力に適合スコアとギャップ カードが含まれる | スコアは MatchingAgent、カードは GapAnalyzer による |
| 逐次実行 | 応答時間が妥当である (< 2 分) | もし > 3 分を超える場合は、ターミナル ログでエラーを確認する |
| データ フローの整合性 | ギャップ カードがマッチング レポートのスキルを参照している | 職務記述書にないスキルを捏造していない |

---

## 検証基準

この基準を使って、ホスト環境でのマルチエージェント ワークフローの動作を評価します。

| # | 評価項目 | 合格条件 | 合否 |
|---|----------|---------------|-------|
| 1 | <strong>機能の正確性</strong> | エージェントが履歴書 + 職務記述書に対して、適合スコアとギャップ分析を返す | |
| 2 | <strong>採点の一貫性</strong> | 適合スコアが 100 点満点で、内訳の計算を含む | |
| 3 | **ギャップ カードの完全性** | 不足スキルごとにカードが 1 枚ある (省略または統合されていない) | |
| 4 | **MCP ツールの統合** | ギャップ カードに実際の Microsoft Learn URL が含まれる | |
| 5 | <strong>構造の一貫性</strong> | ローカル実行とホスト実行で出力構造が一致する | |
| 6 | <strong>応答時間</strong> | ホストされたエージェントが完全な評価を 2 分以内に返す | |
| 7 | <strong>エラーがない</strong> | HTTP 500 エラー、タイムアウト、空の応答がない | |

> 「合格」とは、少なくとも 1 つの Playground で、3 つすべてのスモークテストについて 7 項目すべてを満たすことを意味します (VS Code または Portal).

---

## Playground のトラブルシューティング

| 症状 | 考えられる原因 | 対処方法 |
|---------|-------------|-----|
| Playground が読み込まれない | コンテナーが `active` 状態ではない | 「 [モジュール 6](06-deploy-to-foundry.md)」に戻ってデプロイ状態を確認します。「 `creating` |
| エージェントが空の応答を返す | モデルのデプロイ名が一致しない | 「 `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` 」がデプロイしたモデルと一致していることを確認します |
| エージェントがエラー メッセージを返す | [RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) 権限が不足している | 「 **[Foundry User](https://aka.ms/foundry-ext-project-role)** (以前の Azure AI User) 」をプロジェクト スコープで割り当てます |
| ギャップ カードに Microsoft Learn の URL がない | MCP の送信接続がブロックされている、または MCP サーバーが利用できない | コンテナーからアクセスできるか確認します `learn.microsoft.com`。詳細は [モジュール 8](08-troubleshooting.md) |
| ギャップ カードが 1 枚だけ (省略されている) | GapAnalyzer の指示に「CRITICAL」ブロックがない | 「 [モジュール 3、ステップ 2.4](03-configure-agents.md) |
| 適合スコアがローカルと大きく異なる | デプロイしたモデルまたは指示が異なる | 「 `agent.yaml` 」の環境変数をローカルと比較します `.env`。必要に応じて再デプロイします |
| Portal で「Agent not found」と表示される | デプロイの反映中、または失敗している | 2 分待ってから更新します。それでも見つからない場合は、 [モジュール 6](06-deploy-to-foundry.md) |

---

### チェックポイント

- [ ] VS Code Playground でエージェントをテストし、3 つすべてのスモークテストに合格した
- [ ] 「 [Foundry Portal](https://ai.azure.com) Playground でエージェントをテストし、3 つすべてのスモークテストに合格した
- [ ] 応答の構造がローカルテストと一貫している (適合スコア、ギャップ カード、ロードマップ)
- [ ] ギャップ カードに Microsoft Learn の URL が含まれている (ホスト環境で MCP ツールが機能している)
- [ ] 不足スキルごとにギャップ カードが 1 枚ある (省略がない)
- [ ] テスト中にエラーやタイムアウトがない
- [ ] 検証基準を完了した (7 項目すべてに合格)

---

**前へ:** [06 - Foundry にデプロイ](06-deploy-to-foundry.md) · **次へ:** [08 - トラブルシューティング →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->