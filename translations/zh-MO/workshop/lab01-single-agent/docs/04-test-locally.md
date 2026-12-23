# 第 4 模組－本機測試

⏱️ ~10 分鐘

在本模組中，你會在本機執行代理程式，並透過以下方式驗證其能否正常運作： <strong>順利流程功能測試</strong>. 你會使用 Agent Inspector (視覺化介面) 或直接發送 HTTP 呼叫，以確認代理程式會產生結構化且準確的回應。

### 本機測試流程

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

## 選項 1：按 F5－使用 Agent Inspector 偵錯 (建議)

### 啟動偵錯工具

1. 開啟 **executive-summary-agent/** 資料夾，直接在 VS Code 中開啟 (`File → Open Folder`).
2. 開啟 **Run and Debug** 面板 (`Ctrl+Shift+D`).
3. 從下拉式選單中選取 **Debug Local Agent HTTP Server** 。
4. 按 **F5** (或按一下 ▶ Start Debugging).

> ⚠️ **重要：選取你的 Python 解譯器**
> 如果出現「ModuleNotFoundError」或偵錯工具無法啟動，你必須告訴 VS Code 使用你的虛擬環境：
  > 1. 按 `Ctrl+Shift+P` $\rightarrow$ 輸入 **Python: Select Interpreter**.
  > 2. 選取位於專案 `.venv` 資料夾中的解譯器 (例如， `.\.venv\Scripts\python.exe` 在 Windows 上).
  > 3. 重新啟動偵錯工作階段。
> 如果仍然出現錯誤，請手動更新你的檔案 `tasks.json` ，方法如下：
  > 1. 前往 `.vscode/tasks.json` 檔案
  > 2. 前往標示為以下名稱的工作： `Run Agent HTTP Server`
  > 3. 按以下方式更新 command 值：
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### 執行時會發生甚麼情況

1. HTTP 伺服器會在以下位置啟動： `http://localhost:8088/responses`.
2. Agent Inspector **面板會自動開啟－這是一個用於測試的視覺化聊天介面。** 。
3. 以下位置已啟用中斷點： `main.py`.

查看終端機中的以下內容：
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **如果 Agent Inspector 沒有開啟:** 按 `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector 已連線至 localhost:8088，並顯示 Executive Summary 回應](../../../../../translated_images/zh-MO/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *螢幕截圖可能會顯示較早版本擴充功能使用的「AI TOOLKIT」舊品牌標誌.*

---

## 選項 2：透過終端機測試 (替代方案)

在一個終端機中啟動代理程式，並從另一個終端機傳送請求：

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

## 情境測試：順利流程功能驗證

執行 <strong>全部三個</strong> 以下情境。這些情境可驗證代理程式能否針對實際輸入產生正確且結構化的輸出。

![VS Code 的 Run and Debug 面板，顯示 Agent Inspector 正在執行並顯示 executive summary 回應](../../../../../translated_images/zh-MO/04-local-testing.0c9b1b37b14b0b25.webp)

### 情境 1：IT 事故－API 延遲飆升

**輸入:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**預期行為:**
- ✅ 遵循「Executive Summary」結構 (發生了甚麼事 / 業務影響 / 下一步)
- ✅ 不使用技術術語 (不提及「thread pool」、不提及「/orders」，也不提及「v3.2」)
- ✅ 清楚說明業務影響 (例如，使用者遇到延遲)
- ✅ 包含下一步 (例如，已部署修正並正在監察)

---

### 情境 2：資料管道－ETL 失敗

**輸入:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**預期行為:**
- ✅ 以淺白語言概述資料更新失敗
- ✅ 提及對 APAC 儀表板的影響
- ✅ 包含補救措施的下一步
- ✅ 不提及「ETL」、「schema」或其他技術術語

---

### 情境 3：安全性－憑證外洩

**輸入:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**預期行為:**
- ✅ 以高層主管容易理解的語言描述憑證/安全問題
- ✅ 指出潛在風險 (未經授權的存取)
- ✅ 說明補救措施 (輪換憑證、進行審計)
- ✅ 不包含「static analysis」、「commit history」或「hardcoded」等詞語

---

## 驗證準則

針對每個情境，檢查：

| # | 準則 | 通過條件 |
|---|----------|---------------|
| 1 | <strong>結構</strong> | 回應採用「Executive Summary」格式，並包含全部三個項目 |
| 2 | <strong>淺白語言</strong> | 沒有高層主管難以理解的技術術語 |
| 3 | <strong>準確性</strong> | 摘要準確反映輸入內容，沒有捏造細節 |
| 4 | <strong>簡潔度</strong> | 回應少於 100 個字 |
| 5 | <strong>下一步</strong> | 列明清晰的行動或緩解措施 |

---

## 偵錯提示

| 問題 | 修正方法 |
|-------|-----|
| 代理程式無法啟動 | 檢查 `.env` 值，確認 venv 已啟用，並執行 `pip install -r requirements.txt` |
| 回應空白或內容籠統 | 檢視以下位置的指示 `main.py` －確保已指定輸出格式 |
| 回應包含技術術語 | 在指示中加強「移除技術術語」規則 |
| Agent Inspector 沒有開啟 | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| 終端機中出現模型錯誤 | 確認 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 完全相符 (區分大小寫) |

---

### ✅ 檢查點

- [ ] 代理程式在本機啟動時沒有錯誤
- [ ] Agent Inspector 開啟並顯示聊天介面 (如果使用 F5)
- [ ] **情境 1** (IT 事故) －Executive Summary 結構清晰，沒有技術術語
- [ ] **情境 2** (資料管道) －摘要切合情況，並說明業務影響
- [ ] **情境 3** (安全警示) －以合適方式傳達風險
- [ ] 所有回應均遵循已定義的輸出結構

> <strong>儲存你的回應</strong> (複製或截圖) －你會在第 06 模組中將它們與雲端結果比較。

---

**上一頁:** [03－設定及編寫程式碼](03-configure-and-code.md) · **下一頁:** [05－部署至 Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們力求準確，但請注意，自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議尋求專業人工翻譯。我們不對因使用本翻譯而引起的任何誤解或曲解承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->