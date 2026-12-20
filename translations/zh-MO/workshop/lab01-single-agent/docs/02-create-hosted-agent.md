# 模組 2 - 建立新的託管代理程式

⏱️ ~5 分鐘

在本模組中，您會使用 Foundry Toolkit <strong>建立託管代理程式專案的基本架構</strong>. 產生完整的專案結構 - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`，以及 VS Code 偵錯設定 - 讓您可以專注於自訂代理程式的行為。

> **重要概念:** 本實驗中的 `agent/` 資料夾是 Foundry Toolkit 產生內容的範例。您不需要從頭建立這些檔案。

### 基本架構精靈流程

```mermaid
flowchart LR
    A["Command Palette:
    Create new Hosted Agent"] --> B["Language:
    Python"]
    B --> C["Framework:
    Agent Framework"]
    C --> D["API type:
    Response API"]
    D --> E["Template:
    Basic"]
    E --> F["Workspace folder
    & agent name"]
    F --> G["Generated project"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#7B68EE,color:#fff
    style E fill:#7B68EE,color:#fff
    style F fill:#7B68EE,color:#fff
    style G fill:#27AE60,color:#fff
```

---

## 步驟 1：開啟「建立託管代理程式」精靈

1. 按下 `Ctrl+Shift+P` 以開啟 <strong>命令選擇區</strong>.
2. 輸入： **Foundry Toolkit: Create new Hosted Agent** 然後選取它。

> **替代方法：透過 Foundry Portal 建立**
> 如果您偏好使用瀏覽器，可以在此建立專案 [https://ai.azure.com](https://ai.azure.com)。佈建專案後，返回 VS Code 並使用 **Foundry Toolkit** 側邊欄連線至專案。

> **替代方法:** 在 Foundry Toolkit 側邊欄中，將滑鼠游標移至專案下的 <strong>代理程式</strong> 上，按一下 **+** 圖示，然後選取 **Create in Code With Template**.

## 步驟 2：選擇設定

![從範例建立託管代理程式 -「代理程式詳細資料」索引標籤，顯示「語言」、「架構」、「通訊協定」和「範本」篩選條件](../../../../../translated_images/zh-MO/02-hosted-agents-sample.0aabd1638936c591.webp)

1. 在左側導覽的/選項區段中，選取以下項目：

| 選單 | 選取項目 | 備註 |
|--------|-----------|-------|
| <strong>語言</strong> | Python | C# # 亦受支援 |
| <strong>架構</strong> | Agent Framework | 使用 Agent Framework SDK 的簡易起步範例 |
| **API 類型** | Response API | `POST /responses` - 對話式，並由平台管理歷程記錄 |
| <strong>範本</strong> | Basic | 使用 Agent Framework SDK 的簡易起步範例 |

2. 選取後，按一下 <strong>下一步</strong>

![建立託管代理程式 -「建立」索引標籤，顯示「工作區資料夾」、「資料夾名稱」和「環境設定」選項](../../../../../translated_images/zh-MO/02-create-hosted-agents.9f10b6a566df3053.webp)

3. 在下一個視窗中，選取以下項目：

| 選單 | 選取項目 | 備註 |
|--------|-----------|-------|
| <strong>工作區資料夾</strong> | 選擇目標資料夾 | 例如， `/workspace/Foundry_Toolkit_for_VSCode_Lab/` 或此存放庫中的子資料夾 |
| <strong>代理程式名稱</strong> | 輸入名稱 | 例如， `executive-summary-agent` |
| <strong>環境設定</strong> | 目前略過設定 |  |

按一下 <strong>建立</strong> 以建立代理程式。系統會建立一個以託管代理程式名稱命名的新資料夾。

## 步驟 3：檢查產生的專案

基本架構建立完成後，請確認您在 Explorer 中看到以下檔案 (`Ctrl+Shift+E`):

```
📂 executive-summary-agent/
├── .env                ← Environment variables (placeholders)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Agent entry point (your main code)
└── requirements.txt    ← Python dependencies
```

### 重要檔案說明

| 檔案 | 用途 |
|------|---------|
| `agent.yaml` | 將代理程式宣告為 `kind: hosted`，對應環境變數，並定義 `/responses` 通訊協定 |
| `main.py` | 建立 `FoundryChatClient` → 將其包裝在 `Agent` 中，並附上指示 → 透過 `ResponsesHostServer` 在連接埠 8088 上提供服務 |
| `Dockerfile` | 使用 `python:3.12-slim`，安裝相依項目、公開連接埠 8088，並執行 `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **重要:** 直接在 VS Code 中開啟已建立基本架構的代理程式資料夾 (即 `agent/` 資料夾本身) 以便 `.vscode/launch.json` 和 `tasks.json` 在按 F5 偵錯時正常運作。

---

### ✅ 檢查點

- [ ] 已建立基本架構專案，並包含所有預期檔案
- [ ] `agent.yaml` 顯示 `kind: hosted` 和 `protocol: responses`
- [ ] `main.py` 匯入 `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] 代理程式資料夾已在 VS Code 中以工作區根目錄開啟

---

**上一頁:** [01 - 設定](01-setup.md) · **下一頁:** [03 - 設定與編碼 →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們力求準確，但請注意，自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議尋求專業人工翻譯。我們不對因使用本翻譯而引起的任何誤解或曲解承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->