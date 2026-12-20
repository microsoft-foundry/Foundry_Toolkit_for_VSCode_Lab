# 模組 4－編排模式

⏱️ ~約 10 分鐘

在本模組中，您將探索 Resume Job Fit Evaluator 使用的編排模式，並了解如何讀取、修改及擴充工作流程圖。了解這些模式對於偵錯資料流問題及建置自己的 [多代理程式工作流程](https://learn.microsoft.com/agent-framework/workflows/).

---

## 模式 1：循序鏈結

工作流程中的基本模式是 <strong>循序鏈結</strong> ——每個代理程式的輸出都會直接傳送至下一個代理程式。

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

在程式碼中，每個 `add_edge()` 呼叫會建立鏈結中的一個步驟：

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **為什麼使用循序，而非扇出/扇入?** `WorkflowBuilder` 採用 **OR 語意** 作為傳入邊的判斷方式：下游執行器只要在 <strong>任一</strong> 前置節點完成時就會觸發。如果 `matching_executor` 有兩條傳入邊 (分別來自 `resume_executor` 和 `jd_executor`)，它就會觸發兩次——ResumeParser 完成時一次，JD Agent 完成時又一次——導致 GapAnalyzer 也執行兩次，輸出也出現兩次。循序管線可完全避免這種情況。

## 模式 2：內容轉送

因為 `context_mode="last_agent"` 表示每個執行器只會看到其 <strong>直接前置節點的輸出</strong>, ，循序鏈結中的代理程式必須明確傳遞下游代理程式所需的任何資料。

在此工作流程中：
- **ResumeParser** 會將 JD 原文複製到 `[JOB DESCRIPTION PASS-THROUGH]` (，讓 JD Agent 能找到它).
- **JD Agent** 會將 `[PARSED RESUME]` 原文複製到 `[PARSED RESUME PASS-THROUGH]` (，讓 MatchingAgent 能比較兩份個人資料).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

每個轉送區段都必須複製 <strong>原文</strong> ——摘要或改寫會使依賴該內容的下游代理程式無法正常運作。

---

## 完整圖表

結合循序鏈結與內容轉送模式，即可形成完整工作流程：

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

Agent Inspector 會在代理程式於本機執行時顯示相同的圖表結構。請參閱 [模組 5－本機測試](05-test-locally.md) 以查看螢幕擷取畫面。

---

## 閱讀 WorkflowBuilder 程式碼

工作流程圖建立於 `main()` 函式中，位於 [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py)。這三個 `add_edge()` 呼叫會建立循序管線：

| # | 邊 | 效果 |
|---|------|--------|
| 1 | `resume_executor → jd_executor` | JD Agent 會收到 `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgent 會收到 `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzer 會收到適配度報告和差距清單 |

---

## 修改圖表

### 新增代理程式

若要新增第五個代理程式 (例如，在 **InterviewPrepAgent** 之後加入 GapAnalyzer):

1. 定義 `INTERVIEW_PREP_INSTRUCTIONS` 常數。
2. 建立 `Agent` + `AgentExecutor` 物件 (，模式與現有四個相同).
3. 新增 `.add_edge(gap_executor, interview_exec)` 至 `WorkflowBuilder`.
4. 更新 `output_executors=[interview_exec]`.

> **重要:** `start_executor` 是唯一會接收原始使用者輸入的代理程式。所有其他代理程式都會接收來自上游邊的輸出。

---

## 常見圖表錯誤

| 錯誤 | 徵狀 | 修正方式 |
|---------|---------|-----|
| 缺少連至 `output_executors` | 代理程式有執行，但輸出為空 | 確認有一條路徑從 `start_executor` 通往 `output_executors` |
| 循環相依性 | 無限迴圈或逾時 | 確認沒有代理程式回饋至上游代理程式 |
| 位於 `output_executors` 中的代理程式沒有傳入邊 | 輸出為空 | 至少新增一個 `add_edge(source, that_agent)` |
| 多個 `output_executors` 未使用扇入 | 輸出只包含一個代理程式的回應 | 使用單一輸出代理程式進行彙總，或接受多個輸出 |
| 缺少 `start_executor` | `ValueError` 在建置時 | 一律指定 `start_executor` 於 `WorkflowBuilder()` |

---

## 偵錯圖表

### 使用 Agent Inspector

1. 按 F5 在本機啟動代理程式。
2. 開啟 Agent Inspector (`Ctrl+Shift+P` → **Foundry Toolkit：開啟 Agent Inspector**).
3. 傳送測試訊息。
4. 在 Inspector 的回應窗格中，尋找 <strong>串流輸出</strong> ——其中會依序顯示每個代理程式的貢獻。


### 使用記錄

將記錄功能新增至 `main.py` ，以追蹤資料流：

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

伺服器記錄會顯示代理程式執行順序和 MCP 工具呼叫：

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

### 檢查點

- [ ] 您可以識別工作流程中的兩種編排模式：循序鏈結和內容轉送
- [ ] 您了解為什麼 `context_mode="last_agent"` 需要在代理程式之間明確轉送資料
- [ ] 您可以讀取 `WorkflowBuilder` 程式碼，並將每個 `add_edge()` 呼叫對應至視覺化圖表
- [ ] 您知道如何在管線末端新增代理程式
- [ ] 您可以識別常見圖表錯誤及其徵狀

---

**上一頁:** [03－設定代理程式與環境](03-configure-agents.md) · **下一頁:** [05－本機測試 →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
此文件已使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們努力追求準確性，但請注意自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應視為權威來源。對於關鍵資訊，建議採用專業人工翻譯。我們不對因使用此翻譯所產生的任何誤解或誤譯承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->