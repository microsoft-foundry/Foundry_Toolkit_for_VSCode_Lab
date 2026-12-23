# モジュール4 - オーケストレーションパターン

⏱️ 約10分

このモジュールでは、Resume Job Fit Evaluatorで使用されているオーケストレーションパターンを確認し、ワークフローグラフの読み方、変更方法、拡張方法を学びます。これらのパターンを理解することは、データフローの問題をデバッグし、独自の [マルチエージェントワークフローを構築するうえで不可欠です](https://learn.microsoft.com/agent-framework/workflows/).

---

## パターン1：逐次チェーン

このワークフローの基本パターンは <strong>逐次チェーン</strong> です。各エージェントの出力が次のエージェントに直接渡されます。

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

コードでは、それぞれの `add_edge()` 呼び出しがチェーンの1つのステップを作成します。

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **逐次処理を選ぶ理由：fan-outではなく/fan-in?** `WorkflowBuilder` では **ORセマンティクス** を使用するためです。下流の実行器は、 <strong>いずれかの</strong> 先行ノードが完了するとすぐに起動します。もし `matching_executor` に2つの入力エッジが (両方から `resume_executor` と `jd_executor`)存在すると、ResumeParserの完了時とJD Agentの完了時にそれぞれ起動し、GapAnalyzerも2回実行されて出力が2回表示されます。逐次パイプラインなら、これを完全に回避できます。

## パターン2：コンテンツの引き継ぎ

なぜなら `context_mode="last_agent"` では、各実行器が参照できるのはその <strong>直前のノードの出力だけ</strong>, だからです。逐次チェーン内のエージェントは、下流のエージェントが必要とするデータを明示的に引き継がなければなりません。

このワークフローでは、次のようにしています。
- **ResumeParser** JDをそのまま `[JOB DESCRIPTION PASS-THROUGH]` (にコピーし、JD Agentが見つけられるようにします).
- **JD Agent** は `[PARSED RESUME]` をそのまま `[PARSED RESUME PASS-THROUGH]` (にコピーし、MatchingAgentが両方のプロフィールを比較できるようにします).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

引き継ぎ部分はそれぞれ <strong>一字一句そのまま</strong> コピーする必要があります。要約や言い換えをすると、それに依存する下流エージェントが正しく動作しなくなります。

---

## グラフ全体

逐次チェーンとコンテンツの引き継ぎのパターンを組み合わせると、次の完全なワークフローになります。

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

エージェントをローカルで実行すると、Agent Inspectorにも同じグラフ構造が表示されます。 [モジュール5 - ローカルでのテスト](05-test-locally.md) スクリーンショットを参照してください。

---

## WorkflowBuilderコードを読む

ワークフローグラフは、 `main()` 関数内の [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py)3つの `add_edge()` 呼び出しによって逐次パイプラインが構築されます。

| # | エッジ | 効果 |
|---|------|--------|
| 1 | `resume_executor → jd_executor` | JD Agentが受け取る `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgentが受け取る `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzerが適合レポートとギャップ一覧を受け取る |

---

## グラフの変更

### 新しいエージェントの追加

5つ目のエージェント、 (たとえば **InterviewPrepAgent** をGapAnalyzerの後に追加するには):

1. 次の `INTERVIEW_PREP_INSTRUCTIONS` 定数を定義します。
2. 次の `Agent` + `AgentExecutor` オブジェクトを作成します (既存の4つと同じパターンで).
3. 次を追加します `.add_edge(gap_executor, interview_exec)` に `WorkflowBuilder`.
4. 次を更新します `output_executors=[interview_exec]`.

> **重要:** `start_executor` ユーザーからの生の入力を受け取るのはこれだけです。他のすべてのエージェントは、上流エッジから出力を受け取ります。

---

## よくあるグラフの間違い

| 間違い | 症状 | 修正方法 |
|---------|---------|-----|
| へのエッジがない `output_executors` | エージェントは実行されるが、出力が空 | から `start_executor` の各エージェントに至る経路があることを確認する `output_executors` |
| 循環依存 | 無限ループまたはタイムアウト | エージェントが上流のエージェントにフィードバックしていないことを確認する |
| 内のエージェント `output_executors` に入力エッジがない | 出力が空 | 少なくとも1つの `add_edge(source, that_agent)` |
| 複数の `output_executors` fan-inなし | 出力に1つのエージェントの応答しか含まれない | 集約する出力エージェントを1つ使うか、複数の出力を受け入れる |
| 指定漏れの `start_executor` | `ValueError` ビルド時に | 必ず指定する `start_executor` に `WorkflowBuilder()` |

---

## グラフのデバッグ

### Agent Inspectorを使う

1. F5キーでエージェントをローカル起動します。
2. Agent Inspectorを開きます (`Ctrl+Shift+P` → **Foundry Toolkit: Agent Inspectorを開く**).
3. テストメッセージを送信します。
4. Inspectorの応答パネルで、 <strong>ストリーミング出力</strong> を確認します。各エージェントの出力が順番に表示されます。


### ログを使う

データフローを追跡するために、 `main.py` にログを追加します。

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

サーバーログには、エージェントの実行順序とMCPツールの呼び出しが表示されます。

```
INFO:agent_framework:Executing agent: ResumeParser
INFO:agent_framework:Executing agent: JobDescriptionAgent
INFO:agent_framework:Executing agent: MatchingAgent
INFO:agent_framework:Executing agent: GapAnalyzer
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Kubernetes")
POST https://learn.microsoft.com/api/mcp → 200
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Terraform")
POST https://learn.microsoft.com/api/mcp → 200
```

---

### チェックポイント

- [ ] ワークフローにおける2つのオーケストレーションパターン、つまり逐次チェーンとコンテンツの引き継ぎを特定できる
- [ ] なぜ `context_mode="last_agent"` エージェント間で明示的なデータの引き継ぎが必要なのかを理解している
- [ ] の `WorkflowBuilder` コードを読み、各 `add_edge()` 呼び出しをビジュアルグラフに対応付けられる
- [ ] パイプラインの末尾に新しいエージェントを追加する方法を理解している
- [ ] よくあるグラフの間違いとその症状を特定できる

---

**前へ:** [03 - エージェントと環境の設定](03-configure-agents.md) · **次へ:** [05 - ローカルでのテスト →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->