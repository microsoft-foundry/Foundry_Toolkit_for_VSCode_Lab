# モジュール 4 - ローカルでテストする

⏱️ 約10分

このモジュールでは、エージェントをローカルで実行し、正常に動作することを検証します。 <strong>正常系の機能テスト</strong>. Agent Inspectorを使用し、 (視覚的なUI) または直接HTTP呼び出しを行って、エージェントが構造化された正確な応答を生成することを確認します。

### ローカルテストの手順

```mermaid
flowchart TD
    A["Start agent server"] --> B["Open Agent Inspector"]
    B --> C["Send test input"]
    C --> D["Agent produces 
    structured output"]
    D --> E["Validate output 
    against expected behavior"]
    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## オプション1：F5キーを押す - Agent Inspectorでデバッグ (推奨)

### デバッガーを起動する

1. **executive-summary-agent/** フォルダーを VS Code で直接開きます (`File → Open Folder`).
2. <strong>実行とデバッグ</strong> パネルを開きます (`Ctrl+Shift+D`).
3. 選択 **ローカルエージェントHTTPサーバーをデバッグ** をドロップダウンから選択します。
4. 押す **F5** (または ▶ デバッグの開始をクリックします).

> ⚠️ **重要：Pythonインタープリターを選択する**
> 「ModuleNotFoundError」が発生する場合、またはデバッガーを起動できない場合は、VS Codeで仮想環境を使用するように設定してください。
  > 1. 押す `Ctrl+Shift+P` $\キー$ 入力する **Python: Select Interpreter**.
  > 2. プロジェクトの `.venv` フォルダーにあるインタープリターを選択します (例： `.\.venv\Scripts\python.exe` Windowsの場合).
  > 3. デバッグセッションを再起動します。
> それでもエラーが発生する場合は、ファイルを手動で更新します `tasks.json` 次のようにします。
  > 1. 次に移動します `.vscode/tasks.json` ファイル
  > 2. 次のラベルが付いたタスクに移動します： `Run Agent HTTP Server`
  > 3. コマンド値を次のように更新します：
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### 起動するとどうなるか

1. HTTPサーバーが次のポートで起動します： `http://localhost:8088/responses`.
2. Agent Inspector **Agent Inspector** パネルが自動的に開きます。テスト用の視覚的なチャットインターフェースです。
3. ブレークポイントは次の場所で有効になります： `main.py`.

ターミナルで次の内容を確認します：
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **Agent Inspectorが開かない場合:** 押す `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![localhost:8088に接続されたAgent Inspectorで、エグゼクティブサマリーの応答が表示されている画面](../../../../../translated_images/ja/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *スクリーンショットには、以前の拡張機能バージョンの古い「AI TOOLKIT」ブランディングが表示される場合があります.*

---

## オプション2：ターミナルでテストする (代替方法)

一方のターミナルでエージェントを起動し、もう一方からリクエストを送信します：

```bash
# Terminal 1: Start agent
cd executive-summary-agent/
source .venv/bin/activate
python main.py
```

```bash
# Terminal 2: Send test (curl)
curl -sS -X POST http://localhost:8088/responses \
  -H "Content-Type: application/json" \
  -d '{"input": "The API latency increased due to thread pool exhaustion caused by sync calls in v3.2.", "stream": false}'
```

---

## シナリオテスト：正常系の機能検証

実行する **3つすべての** 以下のシナリオを実行します。現実的な入力に対して、エージェントが正確で構造化された出力を生成することを検証します。

![Agent Inspectorが起動し、エグゼクティブサマリーの応答を表示している、VS Codeの「実行とデバッグ」パネル](../../../../../translated_images/ja/04-local-testing.0c9b1b37b14b0b25.webp)

### シナリオ1：ITインシデント - APIの遅延急増

**入力:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**期待される動作:**
- ✅「Executive Summary」の構成に従っている (発生したこと / ビジネスへの影響 / 次のステップ)
- ✅ 技術用語を使っていない (「thread pool」も「/orders」も「v3.2」も使っていない)
- ✅ ビジネスへの影響を明確に述べている (例：ユーザーに遅延が発生した)
- ✅ 次のステップを含んでいる (例：修正をデプロイし、監視中)

---

### シナリオ2：データパイプライン - ETLの失敗

**入力:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**期待される動作:**
- ✅ データ更新の失敗を平易な言葉で要約している
- ✅ APACダッシュボードへの影響に言及している
- ✅ 問題を解決するための次のステップを含んでいる
- ✅「ETL」「schema」などの技術用語に言及していない

---

### シナリオ3：セキュリティ - 認証情報の露出

**入力:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**期待される動作:**
- ✅ 認証情報に関する/セキュリティ問題を、経営層にも分かりやすい言葉で説明している
- ✅ 潜在的なリスクに触れている (不正アクセス)
- ✅ 対応策を明示している (認証情報のローテーション、監査)
- ✅「static analysis」「commit history」「hardcoded」などの用語を含んでいない

---

## 検証基準

各シナリオで、次の点を確認します：

| # | 基準 | 合格条件 |
|---|----------|---------------|
| 1 | <strong>構成</strong> | 応答が「Executive Summary」形式で、3つの箇条書きをすべて含んでいる |
| 2 | <strong>平易な表現</strong> | 経営層が理解できないような技術用語を使っていない |
| 3 | <strong>正確性</strong> | 要約が入力内容を反映しており、情報を捏造していない |
| 4 | <strong>簡潔さ</strong> | 応答が100語未満である |
| 5 | <strong>次のステップ</strong> | 明確な対応または緩和策が示されている |

---

## デバッグのヒント

| 問題 | 修正方法 |
|-------|-----|
| エージェントが起動しない | 次を確認します： `.env` の値、venvが有効になっていることを確認し、次を実行します： `pip install -r requirements.txt` |
| 空または一般的な応答 | 次の指示を確認します： `main.py` - 出力形式が指定されていることを確認します |
| 応答に専門用語が含まれている | 指示内の「技術用語を削除する」ルールを強化します |
| Agent Inspectorが開かない | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| ターミナルでモデルエラーが発生する | 次を確認します： `AZURE_AI_MODEL_DEPLOYMENT_NAME` 完全に一致していること (大文字と小文字を区別) |

---

### ✅ チェックポイント

- [ ] エージェントがエラーなくローカルで起動する
- [ ] Agent Inspectorが開き、チャットインターフェースが表示される (F5を使用する場合)
- [ ] **シナリオ1** (ITインシデント) - 構造化されたExecutive Summaryで、専門用語がない
- [ ] **シナリオ2** (データパイプライン) - ビジネスへの影響を含む適切な要約
- [ ] **シナリオ3** (セキュリティアラート) - 適切なリスクの伝達
- [ ] すべての応答が定義された出力構成に従っている

> <strong>応答を保存する</strong> (コピーまたはスクリーンショット) - モジュール06でクラウドの結果と比較します。

---

**前へ:** [03 - 構成とコード](03-configure-and-code.md) · **次へ:** [05 - Foundryにデプロイ →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->