# 模組 8 - 疑難排解

本模組涵蓋多代理工作流程的常見錯誤、修正方法及除錯策略。

## 代理程式輸出問題

### GapAnalyzer 顯示「我仍然沒有收到相符的報告」

**症狀:** GapAnalyzer 的回應要求你貼上包含「Missing Skills」和「Certification Gaps」的相符報告。即使你已提供履歷和職位描述，也會發生這種情況。

**原因:** JD 文字沒有傳遞至下游的 JD Agent。 `context_mode="last_agent"`, `resume_executor` 是唯一會看到使用者原始訊息的執行器。如果 `RESUME_PARSER_INSTRUCTIONS` 沒有在其輸出中包含 JD 文字，JD Agent 就沒有 JD 可供剖析，MatchingAgent 無法計算匹配分數，而 GapAnalyzer 收到的輸入也毫無意義。

**診斷:**

在伺服器記錄中，尋找 MatchingAgent 的追蹤區段。如果當中包含：
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
即表示轉送內容缺失或有問題。

**修正方法:** 確認 `RESUME_PARSER_INSTRUCTIONS` 中的 `main.py` 包含 `[JOB DESCRIPTION PASS-THROUGH]` 區段和以下規則：
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
亦請確認 `JOB_DESCRIPTION_INSTRUCTIONS` 包含 `[PARSED RESUME PASS-THROUGH]` 轉送規則：
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
如果任何一個指示區塊只是範本精靈產生的佔位內容，請以 [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent 顯示「無法計算匹配分數 - 未提供 JD」

這與上述原因相同。MatchingAgent 收到 JD Agent 的輸出，但 `[PARSED RESUME PASS-THROUGH]` 區段缺失或為空，因此無法比較兩份個人資料。請確認：
1. `JOB_DESCRIPTION_INSTRUCTIONS` 包含轉送規則： `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` 指示代理程式尋找 `[JD REQUIREMENTS]` 和 `[PARSED RESUME PASS-THROUGH]` 區段。

請以完整版本取代這兩個指示區塊，完整版本可從 [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### 回應出現兩次

**症狀:** GapAnalyzer 輸出 (或整個管道輸出) 在 Agent Inspector 回應中出現兩次。

**原因:** `WorkflowBuilder` 採用 OR 語義處理輸入邊：只要 <strong>任何一個</strong> 前置執行器完成，下游執行器就會立即執行。如果 `matching_executor` 有兩條輸入邊 (一條來自 `resume_executor` 另一條來自 `jd_executor`)，它便會執行兩次：一次在 ResumeParser 完成時，另一次在 JD Agent 完成時。GapAnalyzer 也會因此執行兩次。

**修正方法:** 確保 `WorkflowBuilder` 圖表是沒有匯入分支的嚴格循序管道：

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

如果有多餘的 `.add_edge(resume_executor, matching_executor)` 行，請將其移除。JD Agent 輸出中的 `[PARSED RESUME PASS-THROUGH]` 轉送內容已讓 MatchingAgent 能夠存取履歷。

---

## 環境與設定問題

### 缺少或錯誤的 `.env` 值

檔案必須位於 `.env` 目錄中 `PersonalCareerCopilot/` 與 (相同的層級 `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

預期的 `.env` 內容：

**路徑 A - Foundry 雲端:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**路徑 B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> 兩種路徑都使用 `FOUNDRY_PROJECT_ENDPOINT`。值有所不同：雲端使用 `https://` Foundry 端點；本機使用 `http://localhost:5273/v1`。執行 `foundry model list` 以確認路徑 B 的確切模型別名。

> **尋找你的 `FOUNDRY_PROJECT_ENDPOINT`:** 
- 在 VS Code 中開啟 **Foundry Toolkit** 側邊欄 → 在你的專案上按右鍵 → <strong>複製專案端點</strong>. 
- 或者前往 [Azure Portal](https://portal.azure.com) → 你的 Foundry 專案 → <strong>概觀</strong> → <strong>專案端點</strong>.

> **尋找你的 `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** 在 Foundry Toolkit 側邊欄中，展開你的專案 → <strong>模型</strong> → 找出已部署的模型名稱 (例如， `gpt-4.1-mini`).

### 環境變數優先次序

`main.py` 使用 `load_dotenv(override=True)`，這表示：

| 優先次序 | 來源 | 兩者均已設定時採用？ |
|----------|--------|------------------------|
| 1 (最高) | `.env` 檔案 | 是 |
| 2 | Shell / 容器環境變數 | 同一個鍵不存在於 `.env` |

在本機開發時，這令 `.env` 成為準則來源 (編輯 `.env` 會即時影響執行結果)。在託管部署中，Foundry 會在容器層級注入環境變數；由於此實驗室設定的已部署映像檔不包含 `.env` ，因此會使用注入容器的值。

---

## 版本相容性

### 套件版本對照表

多代理工作流程需要特定套件版本。版本不相符會導致執行階段錯誤。

| 套件 | 所需版本 | 檢查指令 |
|---------|-----------------|---------------|
| `agent-framework-foundry` | 最新 | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | 最新 | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | 最新 | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### 常見版本錯誤

**`ImportError: cannot import name 'WorkflowBuilder' from 'agent_framework'`**

```powershell
# Fix: reinstall agent-framework-foundry
pip install agent-framework-foundry agent-framework-foundry-hosting
```

**`AttributeError: module 'mcp.client' has no attribute 'streamable_http'`**

```powershell
# Fix: upgrade mcp package
pip install mcp --upgrade
```

### 一次驗證所有版本

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

預期輸出：

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## 部署問題

### 部署後容器無法啟動

1. **檢查容器記錄:**
   - 開啟 **Foundry Toolkit** 側邊欄 → 在你的專案下方，按一下 <strong>代理程式</strong> → <strong>託管代理程式</strong> 索引標籤 → 按一下你的代理程式。檢查 <strong>狀態</strong> 在 <strong>詳細資料</strong> 索引標籤上，然後開啟 **Playground** 索引標籤，並使用 <strong>記錄</strong> 索引標籤，查看 <strong>工作階段詳細資料</strong> 窗格中的容器輸出。
   - 尋找 Python 堆疊追蹤或模組遺漏錯誤。

2. **常見的容器啟動失敗:**

   | 記錄中的錯誤 | 原因 | 修正方法 |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` 缺少套件 | 新增套件，然後重新部署 |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` 或 `.env` 未設定環境變數 | 更新 `agent.yaml` → `environment_variables` 區段 (託管) 或 `.env` (本機) |
   | `azure.identity.CredentialUnavailableError` | 未設定受控識別 | Foundry 會自動設定此項目 - 請確保透過擴充功能進行部署 |
   | `OSError: port 8088 already in use` | Dockerfile 公開了錯誤的連接埠，或連接埠發生衝突 | 在 Dockerfile 中驗證 `EXPOSE 8088` 及 `CMD ["python", "main.py"]` |
   | 容器以代碼 1 結束 | 中的未處理例外 `main()` | 先在本機測試 ([模組 5](05-test-locally.md)) 以便在部署前找出錯誤 |

3. **修正後重新部署:**
   - `Ctrl+Shift+P` → **Foundry Toolkit：部署託管代理程式** → 選取相同的代理程式 → 部署新版本。

### 部署耗時過長

多代理容器啟動時需要較長時間，因為它們會在啟動時建立 4 個代理程式執行個體。正常啟動時間：

| 階段 | 預計時間 |
|-------|------------------|
| 容器映像檔建置 | 1-3 分鐘 |
| 將映像檔推送至 ACR | 30-60 秒 |
| 容器啟動 (單一代理程式) | 15-30 秒 |
| 容器啟動 (多代理程式) | 30-120 秒 |
| 代理程式可在 Playground 中使用 | 「Started」後 1-2 分鐘 |

> 如果「Pending」狀態持續超過 5 分鐘，請檢查容器記錄中是否有錯誤。

---

## RBAC 和權限問題

### `403 Forbidden` 或 `AuthorizationFailed`

你需要在 Foundry 專案中擁有 **[Foundry User](https://aka.ms/foundry-ext-project-role)** 角色 (先前名為 **Azure AI User** - 角色 ID 不變):

1. 前往 [Azure Portal](https://portal.azure.com) → 你的 Foundry <strong>專案</strong> 資源。
2. 按一下 **存取控制 (IAM)** → <strong>角色指派</strong>.
3. 搜尋你的名稱 → 確認 **Foundry User** (或舊有標籤 **Azure AI User**) 已列出。
4. 如果沒有： <strong>新增</strong> → <strong>新增角色指派</strong> → 搜尋 **Foundry User** → 指派給你的帳戶。

詳情請參閱 [Microsoft Foundry 的 RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) 文件。

### 無法存取模型部署

如果代理程式傳回與模型相關的錯誤：

1. 確認模型已部署：Foundry 側邊欄 → 展開專案 → <strong>模型</strong> → 檢查是否有 `gpt-4.1-mini` (或你的模型) 其狀態為 **Succeeded**.
2. 確認部署名稱相符：比較 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 在 `.env` (或 `agent.yaml`) 中的名稱，與側邊欄中的實際部署名稱是否一致。
3. 如果部署已到期 (免費層)：從 [模型目錄](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit：開啟模型目錄**).

---

## Foundry Local 問題 (路徑 B)

### Foundry Local 服務未執行

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| 症狀 | 原因 | 修正方法 |
|---------|-------|-----|
| 健康狀態檢查傳回 `503` | 服務未啟動 | `foundry local start` 或按一下 <strong>啟動</strong> Foundry Toolkit 側邊欄中的項目 |
| 健康狀態檢查逾時 | 模型仍在載入 | 啟動後等候 30–60 秒；較大的模型需要較長時間 |
| `StatusCode: 404` 於 `/v1/health` | 連接埠錯誤 | 預設值為 `5273`。請檢查 `foundry local status` 以取得實際連接埠 |
| 資源不足 | Foundry Local 需要 ~4 GB 可用 RAM | 關閉其他應用程式 |
| 模型下載失敗 | 磁碟空間不足 | 模型大小為 2–8 GB。釋放空間後，然後 `foundry model pull <name>` |

### 模型名稱不符

```powershell
# List downloaded models and their exact aliases
foundry model list
```

設定 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 於 `.env` 為畫面顯示的確切別名 (例如， `phi-4-mini`，而非 `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` 本機執行時的設定 (路徑 B)

實驗室的 `main.py` 使用 `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`。Foundry Local 需要此變數指向本機服務 - <strong>而非</strong> `AZURE_AI_PROJECT_ENDPOINT`。確保你的 `.env` 包含：

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP 工具仍會發出對外呼叫 (路徑 B)

這是預期行為。 `search_microsoft_learn_for_plan` 工具會從 `https://learn.microsoft.com/api/mcp`. <strong>只會將技能名稱查詢</strong> 傳送至網絡 - 履歷和 JD 文字完全在你的裝置上處理，絕不會傳送出去。如果需要完全離線運作，請在工具中新增 `try/except` 備用方案，於端點無法連線時傳回靜態 `learn.microsoft.com` URL。

---

## 取得協助

如果嘗試以上修正方法後仍遇到問題：

1. <strong>檢查伺服器記錄</strong> - 大部分錯誤都會在終端機中產生 Python 堆疊追蹤。請閱讀完整的追蹤內容。
2. <strong>搜尋錯誤訊息</strong> - 複製錯誤文字，然後在以下位置搜尋： [Microsoft Q&A 的 Foundry Agent Service 區域](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. <strong>提交問題</strong> - 在 [工作坊儲存庫](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) 中提交問題，並附上：
   - 錯誤訊息或螢幕截圖
   - 套件版本 (`pip list | Select-String "agent-framework"`)
   - Python 版本 (`python --version`)
   - 問題是在本機發生，還是在部署後發生

---

### 檢查點

- [ ] 你知道如何檢查及修正 `.env` 設定問題
- [ ] 你可以確認套件版本符合所需的對照表
- [ ] 你知道如何檢查容器記錄以找出部署失敗的原因
- [ ] 你可以在 Azure Portal 中驗證 RBAC 角色

---

**上一頁:** [07 - 在 Playground 中驗證](07-verify-in-playground.md) · **下一頁:** [09 - 摘要 →](09-summary.md) · **首頁:** [實驗室 02 README](../README.md) · [工作坊首頁](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件由 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻譯而成。雖然我們致力於確保準確性，但請注意，機器自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議進行專業人工翻譯。我們不對因使用本翻譯而產生的任何誤解或誤釋承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->