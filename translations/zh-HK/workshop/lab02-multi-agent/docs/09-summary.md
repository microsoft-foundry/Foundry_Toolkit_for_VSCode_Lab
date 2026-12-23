# 模組 9－總結及下一步

⏱️ ~5 分鐘

**恭喜!** 你已建立、測試並 (如選擇路徑 A) 使用 Microsoft Foundry 和適用於 VS Code 的 Foundry Toolkit 部署多代理程式工作流程。

---

## 你建立的內容

這個 **Resume → Job Fit Evaluator** －一個多代理程式託管工作流程，可：
- 透過 HTTP 接收履歷及職位描述 (`POST /responses`)
- 以順序式流程執行四個專門代理程式－每個代理程式都會轉送其後續代理程式所需的資料
- 傳回匹配分數 (0–100 分及詳細分析)、技能及認證差距清單，以及針對每項差距提供 Microsoft Learn 真實連結的個人化學習路線圖
- 呼叫 Microsoft Learn MCP 伺服器 (`https://learn.microsoft.com/api/mcp`) 以擷取每項已識別技能差距的官方學習資源
- 在 Microsoft Foundry Agent Service 中以單一容器化託管代理程式執行

---

## 學到的主要概念

| 概念 | 實作內容 |
|---------|-------------------|
| <strong>多代理程式協調</strong> | `WorkflowBuilder` 構成順序式流程，並使用 `add_edge()` |
| <strong>代理程式專門化</strong> | 四個目標明確的代理程式比一個通用代理程式表現更佳 |
| **Content Router 模式** | ResumeParser 兼任路由器－它會在 `[JOB DESCRIPTION PASS-THROUGH]` 區段中保留 JD 文字，讓下游代理程式可以存取 (這是必需的，因為 `context_mode="last_agent"` 代表只有 `start_executor` 會看到原始使用者訊息) |
| **Content Relay 模式** | JD Agent 會向前轉送 `[PARSED RESUME PASS-THROUGH]` ，讓 MatchingAgent 同時取得兩份設定檔；避免扇入圖造成 OR 語義的重複觸發 |
| **MCP 工具整合** | `@tool` + `streamable_http_client` 呼叫外部 MCP 伺服器 |
| <strong>託管代理程式生命週期</strong> | 建立樣板 → 設定 → 本機測試 → 部署 → 在雲端驗證 |
| **`context_mode="last_agent"`** | 每個執行器只會看到其直接前置項目的輸出 |
| **Foundry Toolkit 工作流程** | 建立樣板精靈、Agent Inspector、Workflow Visualizer、一鍵部署 |

---

## 已完成的項目

<details open>
<summary><strong>🅰️ 路徑 A－Foundry 訂用帳戶</strong></summary>

- [x] 已確認 Lab 01 設定：專案、模型和 RBAC 仍然有效
- [x] 使用 Workflows 範本建立多代理程式專案
- [x] 撰寫四組代理程式指示 (ResumeParser、JD Agent、MatchingAgent、GapAnalyzer)
- [x] 整合 Microsoft Learn MCP 工具，並使用 `streamable_http_client`
- [x] 使用以下內容連接工作流程圖： `WorkflowBuilder` (順序式流程及內容轉送)
- [x] 使用 2 項冒煙測試進行本機測試 (Agent Inspector) －匹配分數、差距卡片及 MCP URL
- [x] 部署至 Foundry Agent Service (容器化、受控識別)
- [x] 在雲端遊樂場確認－與本機結果在結構上保持一致

</details>

<details open>
<summary><strong>🅱️ 路徑 B－Foundry Local</strong></summary>

- [x] 已確認 Lab 01 設定：Foundry Local 正在執行本機模型
- [x] 使用 Workflows 範本建立多代理程式專案
- [x] 撰寫四組代理程式指示並連接工作流程圖
- [x] 整合 Microsoft Learn MCP 工具
- [x] 使用 2 項冒煙測試進行本機測試
- [x] 在無需雲端資源的情況下驗證多代理程式行為

</details>

---

## 下一步

### 繼續學習

| 資源 | 說明 |
|----------|-------------|
| **[Agent Framework SDK 參考資料](https://learn.microsoft.com/agent-framework/)** | 以下項目的 API 文件： `agent-framework-foundry`, `WorkflowBuilder`, `AgentExecutor` |
| **[MCP 工具目錄](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)** | 將代理程式連接至其他 MCP 伺服器 (Bing、GitHub、自訂伺服器) |
| **[新增知識 (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | 使用文件、向量儲存區或 Bing 搜尋為代理程式提供內容依據 |
| **[Foundry 評估](https://learn.microsoft.com/azure/foundry/concepts/evaluation-overview)** | 使用自動評估器大規模量度代理程式品質 |
| **[Microsoft Foundry 文件](https://learn.microsoft.com/azure/foundry/)** | 完整平台參考資料 |
| **[Foundry Toolkit－最新消息](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | 擴充功能版本資訊及變更記錄 |

### 擴展此工作流程的構思

- **新增第 5 個代理程式** －根據差距報告提供可能的面試問題，擔任面試教練
- **新增 Bing grounding 工具** －讓 JD Agent 搜尋相似職位招聘資訊，以豐富要求內容
- <strong>連接至履歷資料庫</strong> －透過自訂的 `@tool`
- <strong>試用不同模型</strong> －比較 `gpt-4.1` 與 `gpt-4.1-mini` 的輸出品質及延遲時間
- **使用 Foundry 評估** －使用 Evaluations 功能，根據黃金資料集為匹配報告評分

### 路徑 B 使用者：升級至雲端部署

準備好部署至雲端時：
1. 取得 Azure 訂用帳戶 ([azure.microsoft.com/免費](https://azure.microsoft.com/free/))
2. 完成 [Lab 01，模組 01](../../lab01-single-agent/docs/01-setup.md) (建立專案、部署模型、指派 RBAC)
3. 更新你的 `.env` 並填入 Foundry 專案端點及模型部署名稱
4. 從以下模組繼續 [模組 06－部署至 Foundry](06-deploy-to-foundry.md)

---

## 清理資源 (可選)

如要移除在此工作坊期間建立的 Azure 資源：

### 選項 1：刪除資源群組 (會移除所有項目)

```powershell
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### 選項 2：只刪除託管代理程式

1. 開啟 [ai.azure.com](https://ai.azure.com) → 你的專案 → <strong>建置</strong> → <strong>代理程式</strong>.
2. 尋找 **PersonalCareerCopilot** → 按一下 <strong>刪除</strong>.

### 選項 3：刪除模型部署

1. 在 Foundry 側邊欄中展開你的專案 → <strong>模型</strong>.
2. 在模型部署上按右鍵 → <strong>刪除</strong>.

> **費用提示:** 託管代理程式只會在執行時產生費用。停止或刪除代理程式後，便不會再有持續費用。模型部署可能會因預留容量而產生少量費用；如已不再使用，請將其刪除。

---

**上一頁:** [08－疑難排解](08-troubleshooting.md) · **首頁:** [Lab 02 README](../README.md) · [工作坊首頁](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件由 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻譯而成。雖然我們致力於確保準確性，但請注意，機器自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議進行專業人工翻譯。我們不對因使用本翻譯而產生的任何誤解或誤釋承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->