# 模組 7 - 在 Playground 中驗證

⏱️ ~約 10 分鐘

在本模組中，你會在 VS Code 和 Foundry Portal 中測試已部署的多代理工作流程，確認代理的行為與本機測試時相同。

---

## 部署後為甚麼要再次測試？

託管環境在幾個重要方面與本機環境不同：

| | 本機 | 託管環境 |
|--|-------|--------|
| <strong>身分識別</strong> | 你的個人登入身分 (`DefaultAzureCredential`) | 每個代理專用的 Entra 身分 (在部署時自動佈建) |
| <strong>端點</strong> | `http://localhost:8088/responses` | 由 Foundry Agent Service 管理的 URL |
| <strong>網絡</strong> | 你的電腦 → Azure OpenAI + MCP | Azure 骨幹網絡 (較低延遲) |

環境變數設定錯誤、RBAC 問題或 MCP 對外連線遭封鎖，都會首先在這裡顯現。

---

## 選項 A：在 VS Code Playground 中測試 (建議先使用)

### 步驟 1：前往已託管的代理

1. 按一下 **Foundry Toolkit** 圖示。該圖示位於活動列。
2. 在 <strong>我的資源</strong>, 之下，按一下 **Agents** 在你的專案底下，選取 **Hosted Agent** 索引標籤，然後按一下你的代理。

![已開啟 Hosted agent playground，並顯示 Details 索引標籤；Deployment Details 顯示代理狀態為 Running](../../../../../translated_images/zh-MO/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### 步驟 2：檢查狀態

1. 「 **Hosted agent playground** 」會在 **Details** 索引標籤中開啟。
2. 確認 **Deployment Details** → **中的 Status** 為 **active** (VS Code 可能會顯示「Running」或「Started」；兩者都表示已就緒。).

### 步驟 3：開啟 Playground

1. 按一下 **Playground** 索引標籤。
2. 聊天視窗會在 VS Code 索引標籤中開啟。

### 步驟 4：執行冒煙測試

執行以下三項冒煙測試——測試 1 會重用 [模組 5](05-test-locally.md)中的提示。請在 Playground 輸入框中輸入每則訊息，然後按 **Send** (或 **Enter**).

#### 測試 1 - 完整履歷 + JD (標準流程)

貼上模組 5、測試 1 中的完整履歷 + JD 提示 (Jane Doe + Contoso Ltd 的 Senior Cloud Engineer).

**預期結果:**
- 附有計算明細的匹配分數 (以 100 分為滿分)
- Matched Skills 區段
- Missing Skills 區段
- <strong>每項缺少的技能各有一張差距卡</strong> 並附有 Microsoft Learn URL
- 附有時間表的學習路線圖

#### 測試 2 - 快速簡短測試 (最少輸入)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**預期結果:**
- 較低的匹配分數 (< 40)
- 坦誠的評估及分階段學習路徑
- 多張差距卡 (AWS、Kubernetes、Terraform、CI/CD、經驗差距)

#### 測試 3 - 高匹配度候選人

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**預期結果:**
- 高匹配分數 (≥ 80)
- 著重面試準備及完善技能
- 很少或沒有差距卡
- 著重準備工作的短期時間表

### 步驟 5：與本機結果比較

開啟你在模組 5 中儲存本機回應的筆記或瀏覽器索引標籤。針對每項測試：

- 回應是否具有 <strong>相同結構</strong> (匹配分數、差距卡、路線圖)?
- 是否遵循 <strong>相同的評分準則</strong> (100 分制的分數明細)?
- 差距卡中是否仍有 **Microsoft Learn URL** ？
- 是否為 <strong>每項缺少的技能各提供一張差距卡</strong> (而且沒有遭截斷？)?

> <strong>措辭略有不同是正常的</strong> ——模型的輸出並非完全確定。請著重檢查結構、評分一致性及 MCP 工具的使用情況。

---

## 選項 B：在 Foundry Portal 中測試

「 [Foundry Portal](https://ai.azure.com) 」提供網頁版 Playground，方便與隊友或持份者分享。

### 步驟 1：開啟 Foundry Portal

1. 開啟瀏覽器並前往 [https://ai.azure.com](https://ai.azure.com).
2. 使用你在整個工作坊期間一直使用的同一個 Azure 帳戶登入。

### 步驟 2：前往你的專案

1. 在首頁尋找 <strong>最近的專案</strong> ，位置在左側邊欄。
2. 按一下你的專案名稱 (例如， `workshop-agents`).
3. 如果看不到，請按一下 <strong>所有專案</strong> 並搜尋該專案。

### 步驟 3：尋找已部署的代理

1. 在專案左側導覽中，按一下 **Build** → **Agents** (或尋找 **Agents** 區段).
2. 你應該會看到代理清單。找出已部署的代理 (例如， `PersonalCareerCopilot`).
3. 按一下代理名稱以開啟其詳細資料頁面。

### 步驟 4：開啟 Playground

1. 代理頁面會在 **Playground** 索引標籤中開啟。如果目前選取的是其他索引標籤，請按一下 **Playground**.
2. 確認右上方的 **Version** 選擇器顯示你剛部署的版本。
3. 聊天介面會隨即開啟。

### 步驟 5：執行相同的冒煙測試

重複執行上方 VS Code Playground 區段中的全部 3 項測試。將每項回應與本機結果（ (模組 5) ）及 VS Code Playground 結果（ (上方的選項 A).

---

## 多代理專屬驗證

除了基本正確性外，還要驗證以下多代理專屬行為：

### MCP 工具執行

| 檢查項目 | 驗證方法 | 通過條件 |
|-------|---------------|----------------|
| MCP 呼叫成功 | 差距卡包含 `learn.microsoft.com` URL | 實際 URL，而非後備訊息 |
| 多次 MCP 呼叫 | 每項高/或中等優先級差距均有資源 | 不只是第一張差距卡 |
| MCP 後備機制正常運作 | 如果缺少 URL，請檢查是否有後備文字 | 代理仍會產生差距卡 (無論有沒有 URL) |

### 代理協調

| 檢查項目 | 驗證方法 | 通過條件 |
|-------|---------------|----------------|
| 全部 4 個代理均已執行 | 輸出包含匹配分數及差距卡 | 分數由 MatchingAgent 提供，卡片由 GapAnalyzer 提供 |
| 循序執行 | 回應時間合理 (< 2 分鐘) | 如果超過 > 3 分鐘，請檢查終端機記錄中的錯誤 |
| 資料流程完整性 | 差距卡所列技能均可在匹配報告中找到 | 沒有 JD 中未提及的虛構技能 |

---

## 驗證準則

使用以下準則評估託管環境中的多代理工作流程：

| # | 評估準則 | 通過條件 | 是否通過？ |
|---|----------|---------------|-------|
| 1 | <strong>功能正確性</strong> | 代理會針對履歷 + JD 回應匹配分數及差距分析 | |
| 2 | <strong>評分一致性</strong> | 匹配分數採用 100 分制，並附有計算明細 | |
| 3 | <strong>差距卡完整性</strong> | 每項缺少的技能各有一張卡片 (沒有遭截斷或合併) | |
| 4 | **MCP 工具整合** | 差距卡包含有效的 Microsoft Learn URL | |
| 5 | <strong>結構一致性</strong> | 本機與託管環境執行的輸出結構相同 | |
| 6 | <strong>回應時間</strong> | 託管代理在完整評估時會於 2 分鐘內回應 | |
| 7 | <strong>沒有錯誤</strong> | 沒有 HTTP 500 錯誤、逾時或空白回應 | |

> 「通過」表示在至少一個 Playground 中，全部 3 項冒煙測試均符合全部 7 項準則 (VS Code 或 Portal).

---

## Playground 問題疑難排解

| 症狀 | 可能原因 | 解決方法 |
|---------|-------------|-----|
| Playground 無法載入 | 容器未處於 `active` 狀態 | 返回 [模組 6](06-deploy-to-foundry.md)，確認部署狀態。如果 `creating` |
| 代理傳回空白回應 | 模型部署名稱不符 | 檢查 `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` 是否與已部署的模型相符 |
| 代理傳回錯誤訊息 | [RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) 缺少權限 | 指派 **[Foundry User](https://aka.ms/foundry-ext-project-role)** (先前稱為 Azure AI User) 並將範圍設為專案 |
| 差距卡中沒有 Microsoft Learn URL | MCP 對外連線遭封鎖，或 MCP 伺服器無法使用 | 檢查容器是否能連線至 `learn.microsoft.com`。請參閱 [模組 8](08-troubleshooting.md) |
| 只有 1 張差距卡 (遭截斷) | GapAnalyzer 指示缺少「CRITICAL」區塊 | 請參閱 [模組 3，步驟 2.4](03-configure-agents.md) |
| 匹配分數與本機結果相差甚遠 | 部署的模型或指示不同 | 比較 `agent.yaml` 環境變數與本機設定 `.env`。如有需要，請重新部署 |
| Portal 中顯示「Agent not found」 | 部署仍在傳播中或已失敗 | 等候 2 分鐘，然後重新整理。如果仍然找不到，請從 [模組 6](06-deploy-to-foundry.md) |

---

### 檢查點

- [ ] 已在 VS Code Playground 中測試代理——全部 3 項冒煙測試均已通過
- [ ] 已在 [Foundry Portal](https://ai.azure.com) Playground 中測試代理——全部 3 項冒煙測試均已通過
- [ ] 回應的結構與本機測試結果一致 (匹配分數、差距卡、路線圖)
- [ ] 差距卡中有 Microsoft Learn URL (MCP 工具在託管環境中正常運作)
- [ ] 每項缺少的技能各有一張差距卡 (沒有遭截斷)
- [ ] 測試期間沒有錯誤或逾時
- [ ] 已完成驗證準則檢查 (全部 7 項準則均通過)

---

**上一頁:** [06 - 部署至 Foundry](06-deploy-to-foundry.md) · **下一頁:** [08 - 疑難排解 →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們力求準確，但請注意，自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議尋求專業人工翻譯。我們不對因使用本翻譯而引起的任何誤解或曲解承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->