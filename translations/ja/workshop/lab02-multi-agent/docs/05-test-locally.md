# モジュール 5 - ローカルでのテスト

⏱️ ~15 分

このモジュールでは、マルチエージェントのワークフローをローカルで実行し、Agent Inspector でテストして、デプロイ前に 4 つすべてのエージェントと MCP ツールが正しく動作することを確認します。

---

## ステップ 1: エージェントサーバーを起動する

### オプション A: VS Code タスクを使用する (推奨)

1. 開き `workshop/lab02-multi-agent/PersonalCareerCopilot/` を VS Code のフォルダーとして。
2. 押して `Ctrl+Shift+P` → 入力し **Tasks: Run Task** → 選択 **Run Agent HTTP Server**.
3. このタスクは、debugpy をポート `5679` でアタッチし、エージェントをポート `8088`.
4. 出力に起動メッセージが表示され、その後サーバー独自の準備完了メッセージが表示されるまで待ちます (その間にほかのログ行も表示されます):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### オプション B: F5 を使用する (デバッグモード)

1. 押して `F5` → 選択 **Debug Local Agent HTTP Server**.
2. サーバーがブレークポイントを完全にサポートした状態で起動します。MCP の応答やエージェントの出力を調べるのに便利です。

---

## ステップ 2: Agent Inspector を開く

1. 押して `Ctrl+Shift+P` → 入力し **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector が VS Code パネルとして開き、 `http://localhost:8088`.
3. エージェントのインターフェイスが表示され、メッセージを受け付ける状態になっていることを確認します。

![Agent Inspector が開き、使用可能な状態 - Playground にウェルカム プロンプトが表示されている](../../../../../translated_images/ja/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Agent Inspector が開かない場合:** サーバーが完全に起動していることを確認します (「 `Running on http://0.0.0.0:8088` ログ)」が表示されます。ポート 5679 が使用中の場合は、 [モジュール 8 - トラブルシューティング](08-troubleshooting.md).

---

## ステップ 2b: (オプション) Workflow Visualizer を開く

Foundry Toolkit にはリアルタイムの **Workflow Visualizer** が含まれており、グラフの実行中にエージェントがどのようにやり取りするかを表示します。これはマルチエージェントのデバッグに特に便利です。

1. 押して `Ctrl+Shift+P` → 入力し **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. ライブ実行グラフを表示する新しい VS Code タブが開きます。
3. Agent Inspector でメッセージを送信すると、ビジュアライザーが自動的に更新されます。緑色のノードは完了したエージェントを示し、アニメーション付きのエッジはデータの流れを示します。

> **ポートの競合:** ビジュアライザーのポートがすでに使用されている場合は、VS Code の設定 → **Extensions** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## ステップ 3: スモークテストを実行する

次の 2 つのテストを順番に実行します。それぞれ、ワークフローを段階的に詳しくテストします。

### テスト 1: 基本的な履歴書 + 職務記述書

次の内容を Agent Inspector に貼り付けます:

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

**期待される出力の構成:**

応答には、次の 4 つのエージェントの出力が順番に含まれているはずです:

1. **Resume Parser の出力** - ラベル付きの 2 つのセクション: `[PARSED RESUME]` (スキルを分類してまとめた候補者プロフィール) および `[JOB DESCRIPTION PASS-THROUGH]` (JD Agent に渡される JD の原文)
2. **JD Agent の出力** - 必須スキルと優先スキルを分けた、構造化された要件
3. **Matching Agent の出力** - 適合スコア (0-100) 内訳、一致するスキル、不足しているスキル、ギャップ
4. **Gap Analyzer の出力** - 不足している各スキルについての個別のギャップカード。各カードに Microsoft Learn の URL が含まれる

![Agent Inspector に、適合スコア、ギャップカード、Microsoft Learn の URL を含む完全な応答が表示されている](../../../../../translated_images/ja/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Agent Inspector の応答パネルに、Microsoft Learn のリンクを含む学習リソースが表示されている](../../../../../translated_images/ja/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### テスト 1 で確認すること

| 確認項目 | 期待される結果 | 合格? |
|-------|----------|-------|
| 応答に適合スコアが含まれている | 内訳付きで 0～100 の数値 | |
| 一致するスキルが一覧表示されている | Python、CI/CD (一部一致)など | |
| 不足しているスキルが一覧表示されている | Azure、Kubernetes、Terraform など | |
| 不足している各スキルにギャップカードがある | スキルごとに 1 枚 | |
| Microsoft Learn の URL が含まれている | 実際の `learn.microsoft.com` リンク | |
| 応答にエラーメッセージがない | 構造化されたクリーンな出力 | |

### テスト 2: エッジケース - 適合度の高い候補者

JD によく合致する履歴書を貼り付けて、GapAnalyzer が適合度の高いケースを適切に処理することを確認します:

```
Resume:
Alex Chen
Senior Cloud Engineer with 7 years of experience.
Skills: Python, Azure (AKS, Functions, DevOps), Kubernetes, Terraform, CI/CD (GitHub Actions, Azure Pipelines), Go, Prometheus, Grafana, cost optimization.
Certifications: Azure Solutions Architect Expert, Azure DevOps Engineer Expert.
Led infrastructure migration to Azure for 3 enterprise clients.
Education: M.S. Computer Science, Tech University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**期待される動作:**
- 適合スコアは **80+** (ほとんどのスキルが一致している)
- ギャップカードは、仕上げや/面接への準備に焦点を当て、基礎学習を中心としない
- GapAnalyzer の指示には次のようにあります: 「適合度が >= 80 の場合は、仕上げや/面接への準備に焦点を当てる」

---

## ステップ 4: 独自のデータでテストする (任意)

自分の履歴書と実際の職務記述書を貼り付けてみてください。次の点を確認できます:

- エージェントがさまざまな履歴書形式に対応する (時系列型、機能別型、ハイブリッド型)
- JD Agent がさまざまな JD の形式に対応する (箇条書き、段落、構造化形式)
- MCP ツールが実際のスキルに関連するリソースを返す
- ギャップカードがあなたの経歴に合わせて作成される

> **プライバシー - パス A (Foundry クラウド):** 履歴書と JD のテキストは推論のために Azure OpenAI デプロイに送信されます。ワークショップのインフラストラクチャによってログに記録または保存されることはありません。仮名を使用してください (例: 「Jane Doe」) 必要に応じて。
>
> **プライバシー - パス B (Foundry Local):** 4 つすべてのエージェントによる推論が、すべてデバイス上で実行されます。履歴書と職務記述書のテキストが <strong>デバイスの外に出ることはありません</strong>. 外部への呼び出しは、MCP ツールがリソースを取得する場合のみです。 `https://learn.microsoft.com/api/mcp`このクエリに含まれるのはスキル名だけで、個人データは含まれません。

---

### チェックポイント

- [ ] サーバーがポート `8088` (で正常に起動し、ログに `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector が開き、エージェントに接続されている
- [ ] テスト 1: 適合スコア、一致するスキル、不足しているスキル、ギャップカード、/Microsoft Learn の URL を含む完全な応答
- [ ] テスト 2: 適合度の高い候補者のスコアが 80 以上で、仕上げに重点を置いた推奨事項が表示される
- [ ] すべてのギャップカードが表示されている (不足しているスキルごとに 1 枚。省略されていない)
- [ ] サーバーのターミナルにエラーやスタックトレースがない

---

**前へ:** [04 - オーケストレーションのパターン](04-orchestration-patterns.md) · **次へ:** [06 - Foundry へのデプロイ →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->