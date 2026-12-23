# ラボ 02 - マルチエージェント ワークフロー: 履歴書 → 求人適合度評価ツール

## 概要

この実践ラボでは、 **ワークフロー優先のマルチエージェント アプリ** を Foundry Toolkit in VS Code を使用して構築し、Microsoft Foundry Agent Service にデプロイします。

**作成するもの:** 履歴書と求人票を解析し、適合度を採点して、Microsoft Learn のリソースを活用した個別学習ロードマップを作成する、履歴書 → 求人適合度評価ツール。

---

## アーキテクチャ

```mermaid
flowchart TD
    A["User Input"] --> B["Resume Parser"]
    B -->|"[PARSED RESUME] + [JOB DESCRIPTION PASS-THROUGH]"| C["Job Description Agent"]
    C -->|"[JD REQUIREMENTS] + [PARSED RESUME PASS-THROUGH]"| D["Matching Agent"]
    D -->|fit report + gaps| E["Gap Analyzer + Microsoft Learn MCP"]
    E -->|fit score + roadmap| F["Output"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
    style F fill:#4A90D9,color:#fff
```

**動作の仕組み:**
1. ユーザーが履歴書と求人票を貼り付けます。
2. **ResumeParser** 履歴書を解析し、JDをそのまま `[JOB DESCRIPTION PASS-THROUGH]` セクションにコピーします。
3. **JD Agent** パススルーから構造化された要件を抽出し、 `[PARSED RESUME]` を次の名前で転送し、 `[PARSED RESUME PASS-THROUGH]`.
4. **MatchingAgent** を比較し、 `[PARSED RESUME PASS-THROUGH]` 対 `[JD REQUIREMENTS]` 適合度スコアを算出します。
5. **GapAnalyzer** ギャップを実践的なロードマップにまとめ、MCP を通じて実際の Microsoft Learn リンクを取得します。

---

## 前提条件

まずラボ 01 を完了してください:

- [ラボ 01 - シングルエージェント](../lab01-single-agent/README.md)

---

## パート 1: モジュールを順番に読む

学習パスの全容はこちらをご覧ください:

- [ラボ 2 ドキュメント - 前提条件](docs/00-prerequisites.md)
- [ラボ 2 ドキュメント - 学習パスの全容](docs/README.md)
- [PersonalCareerCopilot の実行ガイド](PersonalCareerCopilot/README.md)

---

## パート 2: ワークフローを構築してテストする

1. Foundry Toolkit ウィザードを使って、ワークフローベースのプロジェクトのひな形を作成します。
2. プロンプトブロックとワークフローグラフを次からコピーして `PersonalCareerCopilot/main.py` ワークスペースに配置します。
3. Agent Inspector を使ってローカルで実行し、4 つすべてのエージェントと MCP ツールが動作することを確認します。
4. ローカルテストに合格したら、ホスト型エージェントを Foundry にデプロイします。

---

## オーケストレーション パターン

ラボ 02 では、 <strong>逐次パイプライン</strong>: を使用します。各エージェントの出力が次のエージェントに渡され、ワークフローは最後のエージェントの応答を返します。これを実現する 2 つのパターンがあります:

- <strong>逐次チェーン</strong> - `WorkflowBuilder` ResumeParser → JD Agent → MatchingAgent → GapAnalyzer を、各ステップで 1 回の `add_edge()` 呼び出しで接続します
- <strong>コンテンツの中継</strong> - 各エージェントが直接の前段エージェントの出力しか見られないため、ResumeParser と JD Agent は、後続のエージェントが必要とするデータを、ラベル付きのパススルーセクションにコピーします

ドキュメントでは、このラボで fan-out を使用しない理由も説明しています/fan-in の仕組みや、別のエージェントを追加してグラフを拡張する方法についても説明しています。

詳細は [ドキュメント/04-orchestration-patterns.md](docs/04-orchestration-patterns.md).

---

**前へ:** [ラボ 01 - シングルエージェント](../lab01-single-agent/README.md) · **戻る::** [ワークショップ ホーム](../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->