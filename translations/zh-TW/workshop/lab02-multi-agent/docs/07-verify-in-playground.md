# 模組 7 - 在 Playground 中驗證

⏱️ ~10 分鐘

在本模組中，您會在 VS Code 和 Foundry 入口網站中測試已部署的多代理程式工作流程，確認代理程式的行為與本機測試時相同。

---

## 部署後為什麼還要再次測試？

託管環境與本機環境在幾個重要方面有所不同：

| | 本機 | 託管環境 |
|--|-------|--------|
| <strong>身分識別</strong> | 您的個人登入身分 (`DefaultAzureCredential`) | 每個代理程式專屬的 Entra 身分識別 (在部署時自動佈建) |
| <strong>端點</strong> | `http://localhost:8088/responses` | Foundry Agent Service 管理的 URL |
| <strong>網路</strong> | 您的電腦 → Azure OpenAI + MCP | Azure 骨幹網路 (較低的延遲) |

設定錯誤的環境變數、RBAC 問題或遭封鎖的 MCP 輸出呼叫，都會最先在這裡顯現。

---

## 選項 A：在 VS Code Playground 中測試 (建議先使用)

### 步驟 1：前往您的託管代理程式

1. 按一下 **Foundry Toolkit** Activity Bar 中的圖示。
2. 在 <strong>我的資源</strong>, 下方按一下 <strong>代理程式</strong> 在您的專案下方，選取 <strong>託管代理程式</strong> 索引標籤，然後按一下您的代理程式。

![託管代理程式 Playground 已在 Details 索引標籤中開啟，Deployment Details 顯示代理程式狀態為 Running](../../../../../translated_images/zh-TW/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### 步驟 2：檢查狀態

1. 「 **託管代理程式 Playground** 」會在「 **Details** 」索引標籤中開啟。
2. 確認 **Deployment Details** → **中的 Status** 為 <strong>使用中</strong> (VS Code 可能會顯示「Running」或「Started」- 兩者都代表相同的就緒狀態).

### 步驟 3：開啟 Playground

1. 按一下 **Playground** 索引標籤。
2. VS Code 索引標籤中會開啟聊天視窗。

### 步驟 4：執行冒煙測試

執行以下三項冒煙測試 - 測試 1 會重複使用 [模組 5](05-test-locally.md)中的提示。請在 Playground 輸入方塊中輸入每則訊息，然後按 <strong>傳送</strong> (或 **Enter**).

#### 測試 1 - 完整履歷 + 職缺說明 (標準流程)

貼上模組 5、測試 1 中的完整履歷 + 職缺說明提示 (Jane Doe + Contoso Ltd 的資深雲端工程師).

**預期結果:**
- 適配分數及計算明細 (以 100 分為滿分)
- 符合的技能區段
- 缺少的技能區段
- <strong>每項缺少的技能各有一張缺口卡片</strong> 並附上 Microsoft Learn URL
- 附有時間軸的學習路線圖

#### 測試 2 - 快速短測試 (最少輸入)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**預期結果:**
- 較低的適配分數 (< 40)
- 如實評估並提供分階段學習路徑
- 多張缺口卡片 (AWS、Kubernetes、Terraform、CI/CD、經驗落差)

#### 測試 3 - 高適配候選人

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**預期結果:**
- 高適配分數 (≥ 80)
- 著重於面試準備與完善技能
- 少量或沒有缺口卡片
- 著重於準備工作的短期時間軸

### 步驟 5：與本機結果比較

開啟您在模組 5 中儲存本機回應的筆記或瀏覽器索引標籤。針對每項測試，確認：

- 回應是否具有 <strong>相同的結構</strong> (適配分數、缺口卡片、路線圖)?
- 是否遵循 <strong>相同的評分準則</strong> (100 分制的明細)?
- 缺口卡片中是否仍有 **Microsoft Learn URL** ？
- 是否 <strong>每項缺少的技能各有一張缺口卡片</strong> (而且未遭截斷？)?

> <strong>措辭略有差異是正常的</strong> - 模型的輸出並非固定不變。請著重於結構、評分一致性及 MCP 工具的使用情形。

---

## 選項 B：在 Foundry 入口網站中測試

「 [Foundry 入口網站](https://ai.azure.com) 」提供網頁版 Playground，方便與團隊成員或利害關係人分享。

### 步驟 1：開啟 Foundry 入口網站

1. 開啟瀏覽器並前往 [https://ai.azure.com](https://ai.azure.com).
2. 使用您在整個工作坊中一直使用的相同 Azure 帳戶登入。

### 步驟 2：前往您的專案

1. 在首頁中，於左側邊欄尋找 <strong>最近的專案</strong> 。
2. 按一下您的專案名稱 (例如， `workshop-agents`).
3. 如果沒有看到專案，請按一下 <strong>所有專案</strong> 並搜尋專案。

### 步驟 3：尋找已部署的代理程式

1. 在專案左側導覽列中，按一下 <strong>建置</strong> → <strong>代理程式</strong> (或尋找 <strong>代理程式</strong> 區段).
2. 您應該會看到代理程式清單。請找出已部署的代理程式 (例如， `PersonalCareerCopilot`).
3. 按一下代理程式名稱以開啟其詳細資料頁面。

### 步驟 4：開啟 Playground

1. 代理程式頁面會在「 **Playground** 」索引標籤中開啟。若選取的是其他索引標籤，請按一下 **Playground**.
2. 確認右上方的 <strong>版本</strong> 選取器顯示您剛部署的版本。
3. 聊天介面隨即開啟。

### 步驟 5：執行相同的冒煙測試

重複上方 VS Code Playground 區段中的全部 3 項測試，並將每個回應與本機結果 (模組 5) 以及 VS Code Playground 結果比較 (上方選項 A).

---

## 多代理程式專屬驗證

除了基本正確性之外，也請驗證以下多代理程式專屬行為：

### MCP 工具執行

| 檢查項目 | 驗證方式 | 通過條件 |
|-------|---------------|----------------|
| MCP 呼叫成功 | 缺口卡片包含 `learn.microsoft.com` URL | 有效 URL，而非備援訊息 |
| 多次 MCP 呼叫 | 每個高/或中優先級缺口都有資源 | 不只是第一張缺口卡片 |
| MCP 備援機制正常運作 | 如果缺少 URL，請確認是否有備援文字 | 代理程式仍會產生缺口卡片 (無論是否有 URL) |

### 代理程式協調

| 檢查項目 | 驗證方式 | 通過條件 |
|-------|---------------|----------------|
| 全部 4 個代理程式都已執行 | 輸出包含適配分數及缺口卡片 | 分數來自 MatchingAgent，卡片來自 GapAnalyzer |
| 循序執行 | 回應時間合理 (< 2 分鐘) | 如果超過 > 3 分鐘，請檢查終端機記錄中的錯誤 |
| 資料流程完整性 | 缺口卡片所列技能來自比對報告 | 沒有職缺說明中未提及的虛構技能 |

---

## 驗證評分標準

使用此評分標準評估多代理程式工作流程在託管環境中的行為：

| # | 評估項目 | 通過條件 | 通過？ |
|---|----------|---------------|-------|
| 1 | <strong>功能正確性</strong> | 代理程式能根據履歷 + 職缺說明回覆適配分數和缺口分析 | |
| 2 | <strong>評分一致性</strong> | 適配分數採用 100 分制，並附有計算明細 | |
| 3 | <strong>缺口卡片完整性</strong> | 每項缺少的技能各有一張卡片 (未遭截斷或合併) | |
| 4 | **MCP 工具整合** | 缺口卡片包含有效的 Microsoft Learn URL | |
| 5 | <strong>結構一致性</strong> | 本機執行與託管環境執行的輸出結構相符 | |
| 6 | <strong>回應時間</strong> | 託管代理程式在 2 分鐘內回覆完整評估 | |
| 7 | <strong>沒有錯誤</strong> | 沒有 HTTP 500 錯誤、逾時或空白回應 | |

> 「通過」表示在至少一個 Playground 中，全部 3 項冒煙測試的 7 個評估項目均符合標準 (VS Code 或入口網站).

---

## Playground 問題疑難排解

| 徵狀 | 可能原因 | 修正方法 |
|---------|-------------|-----|
| Playground 無法載入 | 容器不在 `active` 狀態 | 返回 [模組 6](06-deploy-to-foundry.md)，確認部署狀態。如果 `creating` |
| 代理程式傳回空白回應 | 模型部署名稱不相符 | 檢查 `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` 是否與已部署的模型相符 |
| 代理程式傳回錯誤訊息 | [缺少 RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) 權限 | 指派 **[Foundry User](https://aka.ms/foundry-ext-project-role)** (先前稱為 Azure AI User) 專案範圍 |
| 缺口卡片中沒有 Microsoft Learn URL | MCP 輸出遭封鎖，或 MCP 伺服器無法使用 | 檢查容器是否能連線至 `learn.microsoft.com`。請參閱 [模組 8](08-troubleshooting.md) |
| 只有 1 張缺口卡片 (遭截斷) | GapAnalyzer 指示中缺少「CRITICAL」區塊 | 檢閱 [模組 3，步驟 2.4](03-configure-agents.md) |
| 適配分數與本機結果差異極大 | 部署的模型或指示不同 | 比較 `agent.yaml` 環境變數與本機設定 `.env`。如有需要，請重新部署 |
| 入口網站中顯示「找不到代理程式」 | 部署仍在傳播中或部署失敗 | 等候 2 分鐘後重新整理。如果仍未顯示，請從 [模組 6](06-deploy-to-foundry.md) |

---

### 檢查點

- [ ] 已在 VS Code Playground 中測試代理程式 - 3 項冒煙測試全數通過
- [ ] 已在 [Foundry 入口網站](https://ai.azure.com) Playground 中測試代理程式 - 3 項冒煙測試全數通過
- [ ] 回應結構與本機測試一致 (適配分數、缺口卡片、路線圖)
- [ ] 缺口卡片中包含 Microsoft Learn URL (MCP 工具在託管環境中正常運作)
- [ ] 每項缺少的技能各有一張缺口卡片 (未遭截斷)
- [ ] 測試期間沒有錯誤或逾時
- [ ] 已完成驗證評分標準 (7 個評估項目全數通過)

---

**上一頁:** [06 - 部署至 Foundry](06-deploy-to-foundry.md) · **下一頁:** [08 - 疑難排解 →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
此文件已使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們努力追求準確性，但請注意自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應視為權威來源。對於關鍵資訊，建議採用專業人工翻譯。我們不對因使用此翻譯所產生的任何誤解或誤譯承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->