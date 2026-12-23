# 模組 7 - 摘要及後續步驟

⏱️ ~約 5 分鐘

**恭喜!** 你已建立、測試並 (如果採用路徑 A) 使用 Microsoft Foundry 和適用於 VS Code 的 Foundry Toolkit 部署了託管式 AI 代理程式。

---

## 你建立的內容

一個 **"像向高層解釋一樣"** 代理程式，能夠：
- 透過 HTTP 接收技術事故報告或營運更新 (`POST /responses`)
- 將其轉換為淺白易明的高層摘要
- 遵循結構化的輸出格式 (發生了甚麼事 / 業務影響 / 下一步)
- 拒絕離題要求和提示注入嘗試
- 在 Microsoft Foundry Agent Service 中以容器化託管式代理程式執行

---

## 學到的關鍵概念

| 概念 | 你實踐的內容 |
|---------|-------------------|
| **Agent Framework 架構** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` 管道 |
| <strong>託管式代理程式生命週期</strong> | 建立基架 → 設定 → 在本機測試 → 部署 → 在雲端驗證 |
| <strong>系統提示工程</strong> | 角色、對象、輸出格式、規則、安全限制及範例 |
| <strong>本機與託管式環境的差異</strong> | 身分 (個人憑證 vs. 受管理身分)、端點、網絡路徑 |
| <strong>安全界限</strong> | 提示注入防禦、遵守角色要求，以及妥善處理特殊情況 |
| **Foundry Toolkit 工作流程** | 建立專案、部署模型、建立代理程式基架、Agent Inspector、一鍵部署 |

---

## 你已完成的內容

### 路徑 A (Foundry 訂閱)

- [x] 設定 Foundry Toolkit，並建立已部署模型的 Foundry 專案
- [x] 建立託管式代理程式基架，並自動產生專案結構
- [x] 撰寫包含安全規則的結構化代理程式指示
- [x] 使用 3 個功能情境進行本機測試 (Agent Inspector)
- [x] 部署至 Foundry Agent Service (容器化)
- [x] 在雲端 Playground 中以 4 項邊界情況/安全測試進行驗證

### 路徑 B (Foundry Local)

- [x] 使用本機模型端點設定 Foundry Toolkit
- [x] 建立託管式代理程式專案基架
- [x] 撰寫包含安全規則的結構化代理程式指示
- [x] 使用 3 個功能情境進行本機測試
- [x] 無需雲端資源即可驗證代理程式行為

---

## 後續步驟

### 繼續學習

| 資源 | 說明 |
|----------|-------------|
| **[實驗 02 - 多代理程式協調](../../lab02-multi-agent/docs/README.md)** | 建立由 4 個代理程式組成的工作流程 (履歷 → 職位適配評估器) 並採用協調模式 |
| **[為代理程式新增工具](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | 透過 Tool Catalog 連接 API、資料庫或自訂函式 |
| **[新增知識 (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | 使用文件、向量儲存或 Bing 搜尋為代理程式提供依據 |
| **[Microsoft Foundry 文件](https://learn.microsoft.com/azure/foundry/)** | 完整平台參考資料 |
| **[Agent Framework SDK 參考資料](https://learn.microsoft.com/agent-framework/)** | 以下項目的 API 文件： `agent-framework` 套件 |
| **[Foundry Toolkit - 最新資訊](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | 擴充功能版本資訊及變更記錄 |

### 擴充代理程式的構想

- <strong>新增日期工具</strong> - 讓代理程式在摘要中加入「截至今日」的背景資訊
- <strong>連接事故資料庫</strong> - 透過工具函式擷取真實事故詳情
- **新增 Bing grounding 工具** - 讓代理程式查找近期新聞，以補充背景資訊
- <strong>嘗試使用不同模型</strong> - 比較 `gpt-4.1` 與 `gpt-4.1-mini` 的輸出質素
- **使用 Foundry 進行評估** - 使用 Evaluations 功能大規模評估代理程式的質素

### 適用於路徑 B 使用者：升級至雲端部署

準備好部署至雲端時：
1. 取得 Azure 訂閱 ([azure.microsoft.com/免費](https://azure.microsoft.com/free/))
2. 完成 [模組 01，設定](01-setup.md#step-2-set-up-based-on-your-access) (建立專案、部署模型、指派 RBAC)
3. 更新你的 `.env` 並填入 Foundry 專案端點及模型部署名稱
4. 繼續進行 [模組 05 - 部署至 Foundry](05-deploy-to-foundry.md)

---

## 清理資源 (可選)

如果你想移除本工作坊期間建立的 Azure 資源：

### 選項 1：刪除資源群組 (會移除所有內容)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### 選項 2：只刪除託管式代理程式

1. 開啟 [ai.azure.com](https://ai.azure.com) → 你的專案 → <strong>建置</strong> → <strong>代理程式</strong>.
2. 按一下你的代理程式 → 按一下 <strong>刪除</strong>.

### 選項 3：刪除模型部署

1. 在 Foundry 側邊欄中展開你的專案 → <strong>模型</strong>.
2. 在模型部署上按滑鼠右鍵 → <strong>刪除</strong>.

> **費用提示:** 託管式代理程式只會在執行時產生費用。停止或刪除代理程式後，便不會再有持續費用。模型部署可能會因預留容量而產生少量費用；如果不再使用，請將其刪除。

---

**上一頁:** [06 - 在 Playground 中驗證](06-verify-in-playground.md) · **下一頁:** [08 - 疑難排解 (參考資料) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們力求準確，但請注意，自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議尋求專業人工翻譯。我們不對因使用本翻譯而引起的任何誤解或曲解承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->