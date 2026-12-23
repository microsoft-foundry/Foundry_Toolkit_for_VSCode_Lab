# 模組 8－疑難排解

本模組是常見問題的參考指南。請將其加入書籤，遇到問題時可返回查閱。

---

## 1. 權限錯誤

### 1.1 `agents/write` 權限遭拒

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**根本原因:** 缺少 `Azure AI User` 在 <strong>專案</strong> 層級的角色。這是第 #個工作坊錯誤。

**修正方法:**
1. 開啟 [portal.azure.com](https://portal.azure.com).
2. 搜尋你的 Foundry <strong>專案</strong> 名稱 → 按一下類型為 **"Microsoft Foundry project"** (而非上層帳戶).
3. **存取控制 (IAM)** → **+ 新增** → <strong>新增角色指派</strong>.
4. 角色： **Azure AI User** → 下一步。
5. 成員：選取自己 → 檢閱並指派 → 檢閱並指派。
6. **等候 1–2 分鐘** → 重試。

> **為何 Owner/和 Contributor 並不足夠:** 這些角色只授予 <em>管理</em> 動作。代理程式操作需要 `agents/write` <em>資料動作</em>, 而這只包含在 `Azure AI User`, `Azure AI Developer`，或 `Azure AI Owner`。請參閱 [Foundry RBAC 文件](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry).

### 1.2 `AuthorizationFailed` 在佈建期間

**修正方法:** 請管理員指派 **Contributor** 給資源群組，或請管理員代你建立專案，並在該專案上授予你 **Azure AI User** 角色。

### 1.3 `SubscriptionNotRegistered`

```bash
az provider register --namespace Microsoft.CognitiveServices
az provider show --namespace Microsoft.CognitiveServices --query "registrationState"
# Wait until: "Registered"
```

---

## 2. Docker 錯誤

> Docker 屬於 <strong>可選項目</strong>. 只有在已安裝 Docker Desktop，且擴充功能嘗試進行本機建置時，這些內容才適用。

### 2.1 Docker daemon 未執行

**修正方法:** 啟動 Docker Desktop → 等候狀態顯示「running」→ 使用以下指令確認 `docker info` → 重試。

### 2.2 建置因相依性錯誤而失敗

**修正方法:** 確認 `requirements.txt` 拼寫正確，並先在本機測試： `pip install -r requirements.txt`.

### 2.3 平台不相符 (Apple Silicon)

```bash
docker build --platform linux/amd64 -t myagent:v1 .
```

---

## 3. 驗證錯誤

### 3.1 `DefaultAzureCredential` 失敗

**修正方法 (依序嘗試):**
1. `az login` (重新驗證)
2. `az account set --subscription "<id>"` (正確的訂用帳戶)
3. VS Code → 帳戶 → 登出 → 再次登入
4. 確認： `az account get-access-token --resource https://cognitiveservices.azure.com`

### 3.2 Token 在本機可用，但在託管環境不可用

**預期情況:** 託管代理程式使用系統管理的身分識別，而非你的認證資料。如果託管代理程式遇到驗證錯誤：
- 確認 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 中的 `agent.yaml` 解析為你的模型部署名稱 (`FOUNDRY_PROJECT_ENDPOINT` 由 Foundry 在執行階段注入－不要在 `agent.yaml`)
- 檢查專案的受控識別是否具有模型存取權

---

## 4. 模型錯誤

### 4.1 找不到模型部署

**修正方法:** 名稱會區分 <strong>大小寫</strong>. 將 `.env` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` 與 Foundry 側邊欄 → Models 中的確切名稱比較。

### 4.2 模型輸出與預期不同

**修正方法:** 檢查 `AGENT_INSTRUCTIONS` 中的 `main.py` (是否遭截斷？)。試用其他模型 (`gpt-4.1` 與 `gpt-4.1-mini`).

---

## 5. 部署錯誤

### 5.1 ACR 提取未獲授權

**修正方法:** Azure Portal → Container Registry → 存取控制 (IAM) → 新增 **AcrPull** 角色給 Foundry 專案的受控識別。

### 5.2 代理程式無法啟動 (維持「Pending」或「Failed」狀態)

在側邊欄中檢查容器記錄。常見原因：

| 記錄訊息 | 修正方法 |
|-------------|-----|
| `ModuleNotFoundError` | 將缺少的套件加入 `requirements.txt`，然後重新部署 |
| `ValueError: Missing required environment variables` | 確認 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 已在 `agent.yaml` 下方的 `environment_variables` 中宣告並已設定值，然後重新部署。 `FOUNDRY_PROJECT_ENDPOINT` 由 Foundry 在執行階段注入 |
| `Address already in use` | 確保只有一個程序繫結至連接埠 8088 |

### 5.3 部署逾時

**修正方法:** 檢查網際網絡連線。首次部署會推送 >100MB。是否位於 Proxy 之後？請設定 Docker Desktop Proxy 設定。

---

## 6. 路徑 B－Foundry Local

### 6.1 Foundry Local 無法啟動

| 問題 | 修正方法 |
|-------|-----|
| `foundry: command not found` | 重新安裝： `winget install Microsoft.FoundryLocal` |
| 資源不足 | Foundry Local 需要 ~4GB 可用 RAM。請關閉其他應用程式。 |
| 模型下載失敗 | 檢查磁碟空間 (模型大小為 2–8 GB)。重試： `foundry local models pull <name>` |

### 6.2 Foundry Local 模型錯誤

| 問題 | 修正方法 |
|-------|-----|
| 回應緩慢 | 屬預期情況－除非有 GPU，否則本機模型會在 CPU 上執行。請耐心等候。 |
| 輸出品質欠佳 | 如硬件條件允許，請嘗試較大型的模型。 `phi-4-mini` 是個不錯的平衡選擇。 |
| 連線遭拒 | 確認 Foundry Local 正在執行： `foundry local status`。如有需要，請重新啟動。 |

---

## 7. 快速參考：RBAC 角色

| 角色 | 範圍 | 授予權限 |
|------|-------|--------|
| **Azure AI User** | 專案 | 資料動作： `agents/write`, `agents/read` |
| **Azure AI Developer** | 專案/帳戶 | 資料動作 + 建立專案 |
| **Azure AI Owner** | 帳戶 | 完整存取權 + 角色管理 |
| **Contributor** | 訂用帳戶/資源群組 | 僅限管理動作 (<strong>不包括</strong> 資料動作) |
| **Owner** | 訂用帳戶/資源群組 | 管理 + 角色指派 (<strong>不包括</strong> 資料動作) |

---

## 8. 工作坊完成檢查清單

| # | 項目 | 模組 |
|---|------|--------|
| 1 | 已安裝並驗證先決條件 | [00](00-prerequisites.md) |
| 2 | 已安裝 Foundry Toolkit 擴充功能，並已連線至專案 (或已設定路徑 B) | [01](01-setup.md) |
| 3 | 已建立託管代理程式架構 | [02](02-create-hosted-agent.md) |
| 4 | `.env` 已設定、撰寫指示並安裝相依項目 | [03](03-configure-and-code.md) |
| 5 | 已在本機測試代理程式－3 個功能情境均通過 | [04](04-test-locally.md) |
| 6 | 已部署至 Foundry (僅適用於路徑 A) | [05](05-deploy-to-foundry.md) |
| 7 | 邊緣情況/安全測試已在雲端通過 (僅適用於路徑 A) | [06](06-verify-in-playground.md) |
| 8 | 已檢閱摘要並確定後續步驟 | [07](07-summary.md) |

---

**上一頁:** [07－摘要](07-summary.md) · **首頁:** [工作坊 README](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們力求準確，但請注意，自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議尋求專業人工翻譯。我們不對因使用本翻譯而引起的任何誤解或曲解承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->