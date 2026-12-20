# 模組 4 - 本機測試

⏱️ ~10 分鐘

在本模組中，你會在本機執行代理程式，並使用 <strong>正常流程功能測試</strong>. 你可以使用 Agent Inspector (視覺化介面) 或直接發送 HTTP 請求，確認代理程式能產生結構化且準確的回應。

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

## 選項 1：按 F5 - 使用 Agent Inspector 除錯 (建議使用)

### 啟動除錯工具

1. 直接在 VS Code 中開啟 **executive-summary-agent/** 資料夾 (`File → Open Folder`).
2. 開啟 <strong>執行及除錯</strong> 面板 (`Ctrl+Shift+D`).
3. 從下拉選單中選擇 **Debug Local Agent HTTP Server** 。
4. 按 **F5** (或按一下 ▶ 開始除錯).

> ⚠️ **重要：選擇 Python 直譯器**
> 如果出現「ModuleNotFoundError」或除錯工具無法啟動，你必須設定 VS Code 使用你的虛擬環境：
  > 1. 按 `Ctrl+Shift+P` $\rightarrow$ 輸入 **Python: Select Interpreter**.
  > 2. 選擇位於專案 `.venv` 資料夾中的直譯器 (例如 `.\.venv\Scripts\python.exe` 在 Windows 上).
  > 3. 重新啟動除錯工作階段。
> 如果仍然出現錯誤，請按以下方式手動更新檔案 `tasks.json` ：
  > 1. 前往 `.vscode/tasks.json` 檔案
  > 2. 找到標示為以下名稱的工作： `Run Agent HTTP Server`
  > 3. 按以下方式更新命令值：
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### 執行後的情況

1. HTTP 伺服器會啟動，位址為 `http://localhost:8088/responses`.
2. 系統會自動開啟 **Agent Inspector** 面板，提供用於測試的視覺化聊天介面。
3. 以下檔案中的中斷點已啟用： `main.py`.

留意終端機中的以下內容：
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **如果 Agent Inspector 沒有開啟:** 按 `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector 已連接至 localhost:8088，並顯示 Executive Summary 回應](../../../../../translated_images/zh-HK/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *螢幕截圖可能顯示舊版擴充功能的「AI TOOLKIT」品牌名稱.*

---

## 選項 2：透過終端機測試 (替代方法)

在一個終端機中啟動代理程式，再從另一個終端機發送請求：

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

## 情境測試：正常流程功能驗證

執行以下 <strong>全部三個</strong> 情境，驗證代理程式能否根據實際情況的輸入產生正確、結構化的輸出。

![VS Code 的執行及除錯面板，顯示 Agent Inspector 正在執行並提供行政摘要回應](../../../../../translated_images/zh-HK/04-local-testing.0c9b1b37b14b0b25.webp)

### 情境 1：IT 事故 - API 延遲突然上升

**輸入:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**預期結果:**
- ✅ 遵循「行政摘要」結構 (發生了甚麼事 / 業務影響 / 下一步)
- ✅ 沒有技術術語 (沒有「thread pool」、「/orders」或「v3.2」)
- ✅ 清楚說明業務影響 (例如使用者遇到延誤)
- ✅ 包含下一步行動 (例如已部署修正並進行監察)

---

### 情境 2：數據管道 - ETL 失敗

**輸入:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**預期結果:**
- ✅ 以淺白語言概述數據更新失敗的情況
- ✅ 提及對 APAC 儀表板的影響
- ✅ 包含下一步補救措施
- ✅ 不提及「ETL」、「schema」或其他技術術語

---

### 情境 3：保安 - 憑證外洩

**輸入:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**預期結果:**
- ✅ 以適合行政人員理解的語言描述憑證/保安問題
- ✅ 指出潛在風險 (未經授權的存取)
- ✅ 說明補救措施 (輪替憑證、審計)
- ✅ 不包含「static analysis」、「commit history」或「hardcoded」等術語

---

## 驗證準則

針對每個情境，檢查以下項目：

| # | 準則 | 通過條件 |
|---|----------|---------------|
| 1 | <strong>結構</strong> | 回應採用「行政摘要」格式，並包含全部三個項目 |
| 2 | <strong>淺白語言</strong> | 沒有行政人員不會理解的技術術語 |
| 3 | <strong>準確性</strong> | 摘要反映輸入內容，沒有虛構細節 |
| 4 | <strong>簡潔</strong> | 回應少於 100 字 |
| 5 | <strong>下一步</strong> | 列出明確的行動或緩解措施 |

---

## 除錯提示

| 問題 | 解決方法 |
|-------|-----|
| 代理程式無法啟動 | 檢查 `.env` 的值，確認已啟用 venv，然後執行 `pip install -r requirements.txt` |
| 回應空白或過於籠統 | 檢查 `main.py` 中的指示，確保已指定輸出格式 |
| 回應包含技術術語 | 加強指示中「移除技術術語」的規則 |
| Agent Inspector 無法開啟 | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| 終端機出現模型錯誤 | 確認 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 完全相符 (區分大小寫) |

---

### ✅ 檢查點

- [ ] 代理程式在本機啟動，沒有出現錯誤
- [ ] Agent Inspector 開啟並顯示聊天介面 (如使用 F5)
- [ ] **情境 1** (IT 事故) - 結構化的行政摘要，沒有技術術語
- [ ] **情境 2** (數據管道) - 包含業務影響的相關摘要
- [ ] **情境 3** (保安警報) - 適當地傳達風險
- [ ] 所有回應均遵循已定義的輸出結構

> <strong>儲存你的回應</strong> (複製或擷取螢幕截圖) - 你會在模組 06 中將它們與雲端結果比較。

---

**上一頁:** [03 - 設定及編寫程式碼](03-configure-and-code.md) · **下一頁:** [05 - 部署至 Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件由 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻譯而成。雖然我們致力於確保準確性，但請注意，機器自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議進行專業人工翻譯。我們不對因使用本翻譯而產生的任何誤解或誤釋承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->