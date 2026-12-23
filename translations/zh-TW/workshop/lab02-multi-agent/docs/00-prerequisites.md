# 模組 0 - 簡介

⏱️ ~10 分鐘

> [!WARNING]
> **預覽與限制:** [Hosted Agents](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) 目前處於 <strong>公開預覽</strong> - 不建議用於正式環境工作負載。此工作坊展示的部分功能可能會隨著服務邁向正式上市（GA）而有所變更。

## 您將建置的內容

在此實驗室中，您將延伸實驗室 01 的單一代理程式技能，建置 <strong>多代理程式工作流程</strong> - 履歷 → 職缺適配度評估器。

您貼上 <strong>履歷</strong> 和 <strong>職缺說明</strong>. 四個專責代理程式會依序處理輸入，然後回傳：
- 適配度分數 (0–100，並附上評分明細)
- 技能與證照落差清單
- 個人化學習路線圖，並為每項落差提供 Microsoft Learn 的實際連結

**此工作流程使用:**
- **Microsoft Agent Framework** - `WorkflowBuilder` 進行循序管線協調
- **Foundry Toolkit for VS Code** - 建立樣板、在本機測試、部署
- **AI 模型** (例如， `gpt-4.1-mini`) - 由全部四個代理程式使用
- **Microsoft Learn MCP server** - 為每項技能落差提供實際的學習資源連結

---

## 選擇您的路徑

> ⚠️ **使用您在實驗室 01 採用的相同路徑繼續.**

<details open>
<summary><strong>🅰️ 路徑 A - Azure 雲端 (需要 Azure 訂用帳戶)</strong></summary>

| | 詳細資料 |
|---|---|
| **適用對象?** | 您使用 Azure 訂用帳戶完成了實驗室 01 |
| <strong>模型</strong> | 透過 Foundry 的 Azure OpenAI (例如， `gpt-4.1-mini`) |
| <strong>涵蓋的模組</strong> | 所有模組 (00–09) |
| **部署至雲端?** | ✅ 是 - 完整的端對端部署 |

</details>

<details open>
<summary><strong>🅱️ 路徑 B - Foundry Local (不需要 Azure 訂用帳戶)</strong></summary>

| | 詳細資料 |
|---|---|
| **適用對象?** | 您使用 Foundry Local 完成了實驗室 01 |
| <strong>模型</strong> | Foundry Local (免費，可在您的電腦上執行) |
| <strong>涵蓋的模組</strong> | 模組 00–05 (跳過 06–07 - 部署與雲端驗證) |
| **部署至雲端?** | ❌ 否 - 僅透過 Agent Inspector 進行本機測試 |

</details>

---

## 實驗室 01 檢查

實驗室 02 直接延續實驗室 01。請先完成實驗室 01，再從這裡開始。

還沒做實驗室 01？從這裡開始： [實驗室 01 - 簡介](../../lab01-single-agent/docs/00-prerequisites.md)

<details open>
<summary><strong>🅰️ 路徑 A - Azure 雲端</strong></summary>

```powershell
az account show --query "{name:name, id:id}" --output table
```

如果失敗，請執行 `az login`。接著在 VS Code 中確認：

1. `Ctrl+Shift+P` → 輸入 **Foundry Toolkit** → 確認指令有出現。
2. 按一下 **Foundry Toolkit** 圖示 → 您的專案和已部署模型會顯示 <strong>成功</strong>.

![Foundry Toolkit 側邊欄顯示「我的資源」中的專案，並開啟「切換專案」 / 「建立專案」選擇器已開啟](../../../../../translated_images/zh-TW/00-foundry-sidebar-project-model.51036e8b9386e1f4.webp)

> **RBAC:** 您在實驗室 01 指派了 **Foundry User** 。如果您需要重新指派，請參閱 [實驗室 01，模組 1](../../lab01-single-agent/docs/01-setup.md#deploy-a-model--assign-rbac)。此角色先前名為 **Azure AI User** - 權限相同。

</details>

<details open>
<summary><strong>🅱️ 路徑 B - Foundry Local</strong></summary>

```powershell
Invoke-WebRequest -Uri "http://localhost:5273/v1/health" -UseBasicParsing | Select-Object StatusCode
```

預期結果： `StatusCode: 200`。若沒有，請從 Foundry Toolkit 側邊欄重新啟動 Foundry Local。

> 所有推論都在您的電腦上執行。唯一的對外呼叫是 MCP 工具，用於 `https://learn.microsoft.com/api/mcp`.

</details>

---

## 實驗室 02 的新內容

| | 實驗室 01 | 實驗室 02 |
|--|--------|--------|
| 代理程式 | 1 | 4 (與 WorkflowBuilder 串接) |
| 樣板 | 基本 - Agent Framework | 工作流程 - Agent Framework |
| 新增套件 | - | `mcp` |
| 協調方式 | 單一對話式代理程式 | 循序管線 (WorkflowBuilder) |
| 新增工具 | - | `search_microsoft_learn_for_plan` (MCP) |

---

**下一步:** [01 - 了解架構 →](01-understand-multi-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
此文件已使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們努力追求準確性，但請注意自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應視為權威來源。對於關鍵資訊，建議採用專業人工翻譯。我們不對因使用此翻譯所產生的任何誤解或誤譯承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->