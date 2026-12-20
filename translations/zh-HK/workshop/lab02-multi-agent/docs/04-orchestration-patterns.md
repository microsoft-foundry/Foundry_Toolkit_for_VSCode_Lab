# 模組 4 - 協調模式

⏱️ ~10 分鐘

在本模組中，你會探索 Resume Job Fit Evaluator 使用的協調模式，並學習如何讀取、修改及擴展工作流程圖。了解這些模式對偵錯資料流程問題，以及建立自己的 [多代理程式工作流程](https://learn.microsoft.com/agent-framework/workflows/).

---

## 模式 1：循序鏈

工作流程中的基本模式是 <strong>循序鏈</strong> －每個代理程式的輸出會直接傳送至下一個代理程式。

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

在程式碼中，每個 `add_edge()` 呼叫都會建立鏈中的一個步驟：

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **為何使用循序模式，而非扇出/扇入?** `WorkflowBuilder` 採用 **OR 語義** 處理傳入邊：下游執行器只要在 <strong>任何一個</strong> 前置節點完成後便會執行。如果 `matching_executor` 有兩條傳入邊 (分別來自 `resume_executor` 和 `jd_executor`)，它就會觸發兩次－一次在 ResumeParser 完成時，另一次在 JD Agent 完成時，令 GapAnalyzer 也執行兩次，輸出亦會出現兩次。循序管道可完全避免這個問題。

## 模式 2：內容傳遞

由於 `context_mode="last_agent"` 表示每個執行器只會看到其 <strong>直接前置節點的輸出</strong>, 因此循序鏈中的代理程式必須明確傳遞下游代理程式所需的資料。

在此工作流程中：
- **ResumeParser** 會將 JD 原文複製到 `[JOB DESCRIPTION PASS-THROUGH]` (，讓 JD Agent 可以找到它).
- **JD Agent** 會將 `[PARSED RESUME]` 原文複製到 `[PARSED RESUME PASS-THROUGH]` (，讓 MatchingAgent 可以比較兩份個人檔案).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

每個傳遞區段都必須原樣複製 <strong>原文</strong> －摘要或改寫會令依賴該內容的下游代理程式無法正常運作。

---

## 完整圖表

將循序鏈和內容傳遞模式結合起來，即可形成完整的工作流程：

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

代理程式檢查器會在代理程式於本機執行時顯示相同的圖表結構。請參閱 [模組 5 - 在本機測試](05-test-locally.md) 中的螢幕截圖。

---

## 閱讀 WorkflowBuilder 程式碼

工作流程圖是在 `main()` 函式中，於 [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py)中建立。三個 `add_edge()` 呼叫會建立循序管道：

| # | 邊 | 效果 |
|---|------|--------|
| 1 | `resume_executor → jd_executor` | JD Agent 會收到 `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgent 會收到 `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzer 會收到配對報告和差距清單 |

---

## 修改圖表

### 新增代理程式

如要新增第五個代理程式 (例如，在 GapAnalyzer 之後新增 **InterviewPrepAgent** ：):

1. 定義 `INTERVIEW_PREP_INSTRUCTIONS` 常數。
2. 建立 `Agent` + `AgentExecutor` 物件 (，採用與現有四個代理程式相同的模式).
3. 在 `.add_edge(gap_executor, interview_exec)` 中新增 `WorkflowBuilder`.
4. 更新 `output_executors=[interview_exec]`.

> **重要:** `start_executor` 是唯一會接收原始使用者輸入的代理程式。所有其他代理程式都會接收來自其上游邊的輸出。

---

## 常見圖表錯誤

| 錯誤 | 徵狀 | 修正方法 |
|---------|---------|-----|
| 缺少連至 `output_executors` | 代理程式有執行，但輸出為空 | 確保從 `start_executor` 到「中」的每個代理程式都有路徑 `output_executors` |
| 循環相依 | 無限迴圈或逾時 | 檢查是否有代理程式連回上游代理程式 |
| 位於 `output_executors` 中，但沒有傳入邊的代理程式 | 輸出為空 | 至少新增一條 `add_edge(source, that_agent)` |
| 多個 `output_executors` 但沒有扇入 | 輸出只包含一個代理程式的回應 | 使用單一輸出代理程式進行彙總，或接受多個輸出 |
| 缺少 `start_executor` | `ValueError` 於建置時 | 務必指定 `start_executor` 於 `WorkflowBuilder()` |

---

## 偵錯圖表

### 使用代理程式檢查器

1. 按 F5 在本機啟動代理程式。
2. 開啟代理程式檢查器 (`Ctrl+Shift+P` → **Foundry Toolkit：開啟代理程式檢查器**).
3. 傳送測試訊息。
4. 在檢查器的回應窗格中，查看 <strong>串流輸出</strong> －它會依序顯示每個代理程式的貢獻。


### 使用記錄

在 `main.py` 中加入記錄，以追蹤資料流程：

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

伺服器記錄會顯示代理程式執行次序和 MCP 工具呼叫：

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

- [ ] 你能辨識工作流程中的兩種協調模式：循序鏈和內容傳遞
- [ ] 你了解為何 `context_mode="last_agent"` 需要在代理程式之間明確傳遞資料
- [ ] 你能閱讀 `WorkflowBuilder` 程式碼，並將每個 `add_edge()` 呼叫對應至視覺化圖表
- [ ] 你知道如何在管道末端新增代理程式
- [ ] 你能辨識常見的圖表錯誤及其徵狀

---

**上一節:** [03 - 設定代理程式及環境](03-configure-agents.md) · **下一節:** [05 - 在本機測試 →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件由 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻譯而成。雖然我們致力於確保準確性，但請注意，機器自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議進行專業人工翻譯。我們不對因使用本翻譯而產生的任何誤解或誤釋承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->