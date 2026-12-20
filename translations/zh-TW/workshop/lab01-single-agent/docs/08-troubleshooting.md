# 模組 8－疑難排解

本模組是常見問題的參考指南。請加入書籤，遇到問題時再回來查閱。

---

## 1. 權限錯誤

### 1.1 `agents/write` 權限遭拒

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**根本原因:** 缺少 `Azure AI User` 位於 <strong>專案</strong> 層級。這是第 #1 個工作坊常見錯誤。

**解決方法:**
1. 開啟 [portal.azure.com](https://portal.azure.com).
2. 搜尋您的 Foundry <strong>專案</strong> 名稱 → 點選類型為 **"Microsoft Foundry project"** (而非上層帳戶).
3. **存取控制 (IAM)** → **+ 新增** → <strong>新增角色指派</strong>.
4. 角色： **Azure AI User** → 下一步。
5. 成員：選取您自己 → 檢閱並指派 → 檢閱並指派。
6. **等候 1–2 分鐘** → 再試一次。

> **為什麼 Owner/和 Contributor 還不夠:** 這些角色只授予 <em>管理</em> 動作。Agent 作業需要 `agents/write` <em>資料動作</em>, 只有 `Azure AI User`, `Azure AI Developer`或 `Azure AI Owner`中才有。請參閱 [Foundry RBAC 文件](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry).

### 1.2 `AuthorizationFailed` 佈建期間

**解決方法:** 請管理員指派 **Contributor** 給資源群組，或請管理員為您建立專案，並指派 **Azure AI User** 給您。

### 1.3 `SubscriptionNotRegistered`

```bash
az provider register --namespace Microsoft.CognitiveServices
az provider show --namespace Microsoft.CognitiveServices --query "registrationState"
# Wait until: "Registered"
```

---

## 2. Docker 錯誤

> Docker 是 <strong>選用的</strong>. 只有在安裝了 Docker Desktop，且擴充功能嘗試進行本機建置時，才會遇到這些問題。

### 2.1 Docker daemon 未執行

**解決方法:** 啟動 Docker Desktop → 等候狀態顯示「running」→ 使用 `docker info` 驗證 → 再試一次。

### 2.2 建置因相依性錯誤而失敗

**解決方法:** 確認 `requirements.txt` 拼字正確，並先在本機測試： `pip install -r requirements.txt`.

### 2.3 平台不相符 (Apple Silicon)

```bash
docker build --platform linux/amd64 -t myagent:v1 .
```

---

## 3. 驗證錯誤

### 3.1 `DefaultAzureCredential` 失敗

**解決方法 (依序嘗試):**
1. `az login` (重新驗證)
2. `az account set --subscription "<id>"` (正確的訂用帳戶)
3. VS Code → 帳戶 → 登出 → 再次登入
4. 確認： `az account get-access-token --resource https://cognitiveservices.azure.com`

### 3.2 權杖在本機可用，但在託管環境中無法使用

**預期情況:** 託管代理程式使用系統管理的身分識別，而非您的認證。如果託管代理程式發生驗證錯誤：
- 確認 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 中的 `agent.yaml` 會解析為您的模型部署名稱 (`FOUNDRY_PROJECT_ENDPOINT` 由 Foundry 在執行階段注入 - 請勿在 `agent.yaml`)
- 中宣告。確認專案的受控身分識別具備模型存取權

---

## 4. 模型錯誤

### 4.1 找不到模型部署

**解決方法:** 名稱有 <strong>大小寫之分</strong>. 將 `.env` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` 與 Foundry 側邊欄 → 模型中的確切名稱比較。

### 4.2 模型輸出異常

**解決方法:** 檢查 `AGENT_INSTRUCTIONS` 中的 `main.py` (是否遭到截斷？)。試試其他模型 (`gpt-4.1` 而非 `gpt-4.1-mini`).

---

## 5. 部署錯誤

### 5.1 ACR 提取未獲授權

**解決方法:** Azure 入口網站 → Container Registry → 存取控制 (IAM) → 新增 **AcrPull** 角色給 Foundry 專案的受控身分識別。

### 5.2 Agent 無法啟動 (停留在「Pending」或「Failed」)

在側邊欄查看容器記錄。常見原因：

| 記錄訊息 | 解決方法 |
|-------------|-----|
| `ModuleNotFoundError` | 將缺少的套件新增至 `requirements.txt`，然後重新部署 |
| `ValueError: Missing required environment variables` | 確認 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 已在 `agent.yaml` 下的 `environment_variables` 中宣告且有設定值，然後重新部署。 `FOUNDRY_PROJECT_ENDPOINT` 由 Foundry 在執行階段注入 |
| `Address already in use` | 確保只有一個程序繫結至連接埠 8088 |

### 5.3 部署逾時

**解決方法:** 檢查網際網路連線。首次部署會推送 >100MB。使用 Proxy？請設定 Docker Desktop 的 Proxy 設定。

---

## 6. 路徑 B－Foundry Local

### 6.1 Foundry Local 無法啟動

| 問題 | 解決方法 |
|-------|-----|
| `foundry: command not found` | 重新安裝： `winget install Microsoft.FoundryLocal` |
| 資源不足 | Foundry Local 需要 ~4GB 可用 RAM。請關閉其他應用程式。 |
| 模型下載失敗 | 檢查磁碟空間 (模型大小為 2–8 GB)。請重試： `foundry local models pull <name>` |

### 6.2 Foundry Local 模型錯誤

| 問題 | 解決方法 |
|-------|-----|
| 回應緩慢 | 這是預期情況－除非您有 GPU，否則本機模型會在 CPU 上執行。請耐心等候。 |
| 輸出品質不佳 | 如果硬體允許，請試試較大的模型。 `phi-4-mini` 是個不錯的折衷選擇。 |
| 連線遭拒 | 確認 Foundry Local 正在執行： `foundry local status`。如有需要，請重新啟動。 |

---

## 7. 快速參考：RBAC 角色

| 角色 | 範圍 | 授予權限 |
|------|-------|--------|
| **Azure AI User** | 專案 | 資料動作： `agents/write`, `agents/read` |
| **Azure AI Developer** | 專案/帳戶 | 資料動作 + 專案建立 |
| **Azure AI Owner** | 帳戶 | 完整存取權 + 角色管理 |
| **Contributor** | 訂用帳戶/資源群組 | 僅限管理動作 (<strong>沒有</strong> 資料動作) |
| **Owner** | 訂用帳戶/資源群組 | 管理 + 角色指派 (<strong>沒有</strong> 資料動作) |

---

## 8. 工作坊完成檢查清單

| # | 項目 | 模組 |
|---|------|--------|
| 1 | 已安裝並驗證先決條件 | [00](00-prerequisites.md) |
| 2 | 已安裝 Foundry Toolkit 擴充功能，並連線至專案 (或已設定路徑 B) | [01](01-setup.md) |
| 3 | 已建立託管代理程式的基架 | [02](02-create-hosted-agent.md) |
| 4 | `.env` 已設定、撰寫指示並安裝相依項目 | [03](03-configure-and-code.md) |
| 5 | 已在本機測試 Agent－3 個功能情境均通過 | [04](04-test-locally.md) |
| 6 | 已部署至 Foundry (僅限路徑 A) | [05](05-deploy-to-foundry.md) |
| 7 | 邊界情況/安全性測試在雲端通過 (僅限路徑 A) | [06](06-verify-in-playground.md) |
| 8 | 已檢閱摘要並確認後續步驟 | [07](07-summary.md) |

---

**上一頁:** [07－摘要](07-summary.md) · **首頁:** [工作坊 README](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
此文件已使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們努力追求準確性，但請注意自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應視為權威來源。對於關鍵資訊，建議採用專業人工翻譯。我們不對因使用此翻譯所產生的任何誤解或誤譯承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->