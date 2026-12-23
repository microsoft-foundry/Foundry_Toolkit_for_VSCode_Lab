# 模組 9－摘要與後續步驟

⏱️ ~5 分鐘

**恭喜!** 您已建置、測試並 (若使用路徑 A) 使用 Microsoft Foundry 和 VS Code 的 Foundry Toolkit 部署多代理程式工作流程。

---

## 您建置的內容

這個 **履歷 → 職缺適配度評估器** —多代理程式託管工作流程，可執行以下操作：
- 透過 HTTP 接收履歷和職缺說明 (`POST /responses`)
- 依序執行四個專用代理程式，每個代理程式都會轉送後續代理程式所需的資料
- 傳回適配度分數 (0–100 分，並附上分析)、技能與證照差距清單，以及針對每項差距提供實際 Microsoft Learn 連結的個人化學習路徑
- 呼叫 Microsoft Learn MCP 伺服器 (`https://learn.microsoft.com/api/mcp`) 擷取每個已識別技能差距的官方學習資源
- 在 Microsoft Foundry Agent Service 中以單一容器化託管代理程式的形式執行

---

## 學到的關鍵概念

| 概念 | 實作內容 |
|---------|-------------------|
| <strong>多代理程式協調</strong> | `WorkflowBuilder` 的依序管線，搭配 `add_edge()` |
| <strong>代理程式專業化</strong> | 四個專注特定任務的代理程式勝過一個通用代理程式 |
| <strong>內容路由器模式</strong> | ResumeParser 兼任路由器，會在 `[JOB DESCRIPTION PASS-THROUGH]` 區段中保留 JD 文字，供下游代理程式存取 (必須，因為 `context_mode="last_agent"` 表示只有 `start_executor` 會看到原始使用者訊息) |
| <strong>內容轉送模式</strong> | JD Agent 會向前轉送 `[PARSED RESUME PASS-THROUGH]` ，讓 MatchingAgent 同時取得兩份設定檔；並避免匯流圖造成的 OR 語意雙重觸發 |
| **MCP 工具整合** | `@tool` + `streamable_http_client` 呼叫外部 MCP 伺服器 |
| <strong>託管代理程式生命週期</strong> | 建置 → 設定 → 本機測試 → 部署 → 在雲端驗證 |
| **`context_mode="last_agent"`** | 每個執行器只會看到其直接前置項目的輸出 |
| **Foundry Toolkit 工作流程** | Scaffold 精靈、Agent Inspector、Workflow Visualizer、一鍵部署 |

---

## 您已完成的項目

<details open>
<summary><strong>🅰️ 路徑 A－Foundry 訂用帳戶</strong></summary>

- [x] 確認 Lab 01 設定：專案、模型和 RBAC 仍有效
- [x] 使用 Workflows 範本建立多代理程式專案
- [x] 撰寫四組代理程式指示 (ResumeParser、JD Agent、MatchingAgent、GapAnalyzer)
- [x] 整合 Microsoft Learn MCP 工具，並使用 `streamable_http_client`
- [x] 連接工作流程圖，並採用 `WorkflowBuilder` (依序管線搭配內容轉送)
- [x] 使用 2 項冒煙測試進行本機測試 (Agent Inspector) —適配度分數、差距卡片和 MCP URL
- [x] 部署至 Foundry Agent Service (容器化、受控識別)
- [x] 在雲端遊樂場中確認結果：與本機結果的結構一致

</details>

<details open>
<summary><strong>🅱️ 路徑 B－Foundry Local</strong></summary>

- [x] 確認 Lab 01 設定：Foundry Local 正在執行本機模型
- [x] 使用 Workflows 範本建立多代理程式專案
- [x] 撰寫四組代理程式指示並連接工作流程圖
- [x] 整合 Microsoft Learn MCP 工具
- [x] 使用 2 項冒煙測試進行本機測試
- [x] 無需雲端資源即可驗證多代理程式行為

</details>

---

## 後續步驟

### 繼續學習

| 資源 | 說明 |
|----------|-------------|
| **[Agent Framework SDK 參考資料](https://learn.microsoft.com/agent-framework/)** | API 文件，適用於 `agent-framework-foundry`, `WorkflowBuilder`, `AgentExecutor` |
| **[MCP 工具目錄](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)** | 將代理程式連線至其他 MCP 伺服器 (Bing、GitHub、自訂) |
| **[新增知識 (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | 透過文件、向量儲存區或 Bing 搜尋為代理程式提供依據 |
| **[Foundry 評估](https://learn.microsoft.com/azure/foundry/concepts/evaluation-overview)** | 使用自動化評估器大規模衡量代理程式品質 |
| **[Microsoft Foundry 文件](https://learn.microsoft.com/azure/foundry/)** | 完整平台參考資料 |
| **[Foundry Toolkit－最新消息](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | 擴充功能版本資訊和變更記錄 |

### 擴充此工作流程的構想

- **新增第 5 個代理程式** —面試教練會根據差距報告產生可能的面試問題
- **新增 Bing grounding 工具** —讓 JD Agent 搜尋類似職缺資訊，以豐富需求內容
- <strong>連線至履歷資料庫</strong> —透過自訂的 `@tool`
- <strong>嘗試不同模型</strong> —比較 `gpt-4.1` 與 `gpt-4.1-mini` 輸出品質和延遲
- **使用 Foundry 評估** —使用 Evaluations 功能，根據黃金資料集為適配度報告評分

### Path B 使用者：升級至雲端部署

準備好部署至雲端時：
1. 取得 Azure 訂用帳戶 ([azure.microsoft.com/免費](https://azure.microsoft.com/free/))
2. 完成 [Lab 01、Module 01](../../lab01-single-agent/docs/01-setup.md) (建立專案、部署模型、指派 RBAC)
3. 更新您的 `.env` 並填入 Foundry 專案端點和模型部署名稱
4. 從 [Module 06－部署至 Foundry](06-deploy-to-foundry.md)

---

## 清除資源 (選用)

如果您想移除本工作坊期間建立的 Azure 資源：

### 選項 1：刪除資源群組 (移除所有項目)

```powershell
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### 選項 2：只刪除託管代理程式

1. 開啟 [ai.azure.com](https://ai.azure.com) → 您的專案 → <strong>建置</strong> → <strong>代理程式</strong>.
2. 找到 **PersonalCareerCopilot** → 按一下 <strong>刪除</strong>.

### 選項 3：刪除模型部署

1. 在 Foundry 側邊欄中，展開您的專案 → <strong>模型</strong>.
2. 以滑鼠右鍵按一下模型部署 → <strong>刪除</strong>.

> **費用注意事項:** 託管代理程式只會在執行時產生費用。停止或刪除代理程式後，就不會持續收費。模型部署可能會因預留容量而產生少量費用；如果不再使用，請將其刪除。

---

**上一頁:** [08－疑難排解](08-troubleshooting.md) · **首頁:** [Lab 02 README](../README.md) · [工作坊首頁](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
此文件已使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們努力追求準確性，但請注意自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應視為權威來源。對於關鍵資訊，建議採用專業人工翻譯。我們不對因使用此翻譯所產生的任何誤解或誤譯承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->