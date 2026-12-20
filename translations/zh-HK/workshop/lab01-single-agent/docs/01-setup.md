# 設定：擴充功能、專案及模型

⏱️ ~15 分鐘

在本單元中，你會安裝並驗證 Foundry Toolkit 擴充功能、建立 (或連線至) Foundry 專案，並部署代理程式將會使用的模型。

## 步驟 1：安裝 Foundry Toolkit

**適用於 VS Code 的 Foundry Toolkit** 是本工作坊的主要擴充功能。它提供專案建立、模型部署、代理程式架構建立、本機測試 (Agent Inspector)及雲端部署功能，全部都可以在 VS Code 中使用。

1. 開啟 VS Code，然後按 `Ctrl+Shift+X` 以開啟 <strong>擴充功能</strong> 面板。
2. 搜尋 **Foundry Toolkit**.
3. 安裝 **適用於 VS Code 的 Foundry Toolkit** (發行者：Microsoft，ID： `ms-windows-ai-studio.windows-ai-studio`).
4. 安裝後， **Foundry Toolkit** 圖示會在活動列 (左側邊欄).

> *注意：在較舊版本的擴充功能中，活動列可能會顯示「AI TOOLKIT」。功能完全相同.*

![在 VS Code 活動列中選取了 Foundry Toolkit 圖示，側邊欄顯示「我的資源」 (專案，內有 Models、Agents、Tools、Knowledge 及 Evaluations) 和 Developer Tools](../../../../../translated_images/zh-HK/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## 步驟 2：根據你的存取權設定

> **選擇你的路徑:** 展開下方符合你設定的部分。你只需完成 <strong>一條</strong> 路徑。

<details>
<summary><strong>🅰️ 路徑 A - Azure 雲端 (需要 Azure 訂閱)</strong></summary>

### Azure CLI

1. 從以下位置安裝 [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. 驗證： `az --version` (預期為 2.80.0 或以上).
3. 登入： `az login`

### 驗證選項

此 [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) 會使用 [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) 並依次嘗試多種驗證方法。請選擇適合你環境的方法：

#### 選項 1：VS Code 帳戶 (建議用於工作坊)
1. 按一下左下角的 <strong>帳戶</strong> 圖示 (人像剪影) （VS Code 視窗左下角）。
2. 選取 **登入以使用 Microsoft Foundry** (或 **使用 Azure 登入**).
3. 瀏覽器會開啟，請使用具有訂閱存取權的 Azure 帳戶登入。
4. 返回 VS Code。你應該會在左下角看到自己的帳戶名稱。

#### 選項 2：Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### 選項 3：服務主體 (企業/CI)
若環境受限制，或用於 CI/CD 管道，請在你的 `.env` 檔案中設定以下環境變數：
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **運作 `DefaultAzureCredential` 方式:** 它會先嘗試環境變數，然後是受控識別、VS Code 登入，最後是 Azure CLI，並使用第一個成功的方法。請參閱 [認證鏈文件](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. 安裝： `winget install microsoft.azd` (Windows) 或參閱 [安裝文件](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. 驗證： `azd version`
3. 登入： `azd auth login`

### Docker Desktop (選用)

只有在你想在本機建置容器時才需要 Docker。Foundry 擴充功能會在部署期間自動處理建置。

1. 從以下位置安裝 [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. 驗證： `docker info`

### Azure 訂閱及 RBAC

1. 在以下位置登入 [portal.azure.com](https://portal.azure.com).
2. 前往 <strong>訂閱</strong> 並確認至少有一個訂閱處於 <strong>使用中</strong>.
3. 記下你的 **訂閱 ID** 你在模組 01 會用到。

![Azure 入口網站「訂閱」頁面，顯示一個使用中的訂閱及其訂閱 ID](../../../../../translated_images/zh-HK/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC 情境表

[託管代理程式](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) 部署需要 <strong>資料動作</strong> 權限，一般 Azure `Owner` 及 `Contributor` 角色並不包括這些權限。請使用下表判斷你需要哪些角色： <strong>不</strong> 包括。使用下表判斷你需要哪些角色：

| 情境 | 所需角色 | 指派位置 |
|----------|---------------|----------------------|
| 建立新的 Foundry 專案 | **Azure AI Owner** 在 Foundry 資源上 | Azure 入口網站中的 Foundry 資源 |
| 部署至現有專案 (新資源) | **Azure AI Owner** + **Contributor** 在訂閱上 | 訂閱 + Foundry 資源 |
| 部署至已完整設定的專案 | **Reader** 在帳戶上 + **Azure AI User** 在專案上 | Azure 入口網站中的帳戶 + 專案 |
| 僅限本機測試 (不部署) | **Azure AI User** 在專案上 | Azure 入口網站中的專案 |

> **重點:** Azure `Owner` 及 `Contributor` 角色只涵蓋 <em>管理</em> 權限 (ARM 作業)。你需要 [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (或更高權限) 才能執行 <em>資料動作</em> 例如 `agents/write` 建立及部署代理程式所需的動作。

## 連線至或建立 Foundry 專案

![VS Code 命令選擇區中的 Foundry Toolkit 命令](../../../../../translated_images/zh-HK/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. 按 `Ctrl+Shift+P` → 輸入 **Foundry Toolkit: Create Project** → 選取該項目。
2. 從下拉式選單中選取你的 **Azure 訂閱** 。
3. 選取或建立 <strong>資源群組</strong> (例如， `rg-hosted-agents-workshop`).
4. 選取 <strong>區域</strong> 支援託管代理程式的 `East US`, `West US 2`，或 `Sweden Central`。請參閱 [區域可用性](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. 輸入專案名稱 (例如， `workshop-agents`).
6. 等待 2–5 分鐘以完成佈建。VS Code 會顯示進度通知。
7. 完成後，你的專案會出現在 **Foundry Toolkit** 側邊欄的 <strong>我的資源</strong>.

![Foundry Toolkit 側邊欄顯示「我的資源」下的專案，以及其 Models 和 Agents 節點](../../../../../translated_images/zh-HK/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## 部署模型及指派 RBAC

你的託管代理程式需要 AI 模型來產生回應。

#### 模型選擇對照表
你可以根據需要，選擇不同級別的模型：

| 模型 | 最適合用途 | 成本 | 備註 |
|-------|----------|------|-------|
| `gpt-4.1` | 高品質、細膩的回應 | 較高 | 效果最佳，建議用於最後測試 |
| `gpt-4.1-mini/gpt-5-mini` | 快速反覆測試，成本較低 | 較低 | 適合工作坊開發及快速測試 |
| `gpt-4.1-nano` | 輕量工作 | 最低 | 最符合成本效益，但回應較簡單 |

1. 按 `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (或按一下側邊欄中的 **Model Catalog** （位於 **Developer Tools** → **下的）**).
2. 搜尋 **gpt-4.1** 型號錄。
3. 尋找 **OpenAI GPT-4.1-mini** (或 `gpt-5-mini` 以獲得更佳品質) 然後按一下 <strong>部署</strong>.

![模型目錄顯示可部署至 Microsoft Foundry 的 gpt-4.1 模型](../../../../../translated_images/zh-HK/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. 在部署設定中：
   - **部署名稱:** 保留預設名稱，或輸入自訂名稱。 **請記下此名稱.**
   - **目標:** 選取 **部署至 Foundry Toolkit** → 選擇你的專案。
5. 按一下 <strong>部署</strong> 並等待 1–3 分鐘。

> **建議:** 在工作坊中使用 `gpt-4.1-mini/gpt-5-mini` 速度快、價格相宜，而且效果良好。

### 記下你的值

部署後，記下以下兩個值 (你在模組 03 會用到):

| 值 | 查看位置 |
|-------|-----------------|
| <strong>專案端點</strong> | 在側邊欄中按一下你的專案 → 詳細資料檢視會顯示 URL (例如， `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| <strong>模型部署名稱</strong> | 展開專案 → **Models** → 你已部署模型旁邊的名稱 (例如， `gpt-4.1-mini/gpt-5-mini`) |

### 指派 RBAC 角色

> ⚠️ **這是最常遺漏的步驟.** 如果沒有正確的角色，模組 05 的部署就會失敗。

#### 我需要哪個角色？
根據你的情境，你需要以下角色組合：

| 情境 | 所需角色 | 指派位置 |
|----------|---------------|----------------------|
| 建立新的 Foundry 專案 | **Azure AI Owner** 在 Foundry 資源上 | Azure 入口網站中的 Foundry 資源 |
| 部署至現有專案 (新資源) | **Azure AI Owner** + **Contributor** 在訂閱上 | 訂閱 + Foundry 資源 |
| 部署至已完整設定的專案 | **Reader** 在帳戶上 + **Azure AI User** 在專案上 | Azure 入口網站中的帳戶 + 專案 |

**重點:** Azure `Owner` 及 `Contributor` 角色只涵蓋 <em>管理</em> 權限。你需要 **Azure AI User** (或更高權限) 才能執行 <em>資料動作</em> 例如 `agents/write` 建立及部署代理程式所需的動作。

1. 開啟 [portal.azure.com](https://portal.azure.com).
2. 搜尋你的 **Foundry 專案** 名稱 → 按一下類型為 **"Foundry Toolkit 專案"** (的結果，而不是上層帳戶).
3. 按一下左側導覽中的 **存取控制 (IAM)** 。
4. 按一下 **+ 新增** → <strong>新增角色指派</strong>.
5. **角色索引標籤:** 搜尋 **Azure AI User**, 選取它，然後按一下 <strong>下一步</strong>.
6. **成員索引標籤:** 選取 **使用者、群組或服務主體** → 按一下 **+ 選取成員** → 找到並選取你自己 → 按一下 <strong>選取</strong>.
7. 按一下 **檢閱 + 指派** → **再次按一下「檢閱 + 指派」** 。
8. **等待 1–2 分鐘** 以便變更傳播。

> **為何需要此角色?** Azure `Owner`/`Contributor` 只會授予管理權限。 **Azure AI User** 角色會授予 `agents/write` 建立及部署代理程式所需的資料動作權限。請參閱 [Foundry RBAC 文件](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure 入口網站「存取控制 IAM」頁面，顯示已指派 Azure AI User 角色](../../../../../translated_images/zh-HK/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ 路徑 B - 本機 / 免費層級 (不需要 Azure 訂閱)</strong></summary>

### Foundry Local

Foundry Local 讓你在自己的電腦上執行 AI 模型，無需雲端帳戶。你可以透過型號錄，使用 Foundry Toolkit 存取 Foundry Local 模型，步驟如下：

1. 前往 Foundry Toolkit 擴充功能。
2. 在 Foundry Toolkit 導覽中前往 **Developer Tools** > 並選取 **Model Catalog**
3. 在新視窗中，從導覽列選取 **local** 。 
4. 向下捲動至 **Phi 4 Mini,** 並按一下 <strong>新增按鈕</strong> 畫面會彈出提示，顯示模型正在下載。
5. 模型下載完成後，你可以繼續下一步。

</details>

### ✅ 檢查點


- [ ] `Ctrl+Shift+P` →「Foundry Toolkit」顯示可用命令
- [ ] 已安裝 Foundry Toolkit 擴充功能，且側邊欄載入時沒有錯誤
- [ ] VS Code 可正常開啟及執行
- [ ] `python --version` 顯示 3.12 或以上
- [ ] VS Code 活動列中可見 Foundry Toolkit 圖示
- [ ] **路徑 A:** `az login` 成功，且訂閱處於使用中
- [ ] **路徑 B:** Foundry Local 正在執行 (`foundry local status`)
- [ ] **路徑 A:** 側邊欄中可見 Foundry 專案、模型已部署，並已指派 Azure AI User 角色
- [ ] **路徑 B:** Foundry Local 正在執行，且已有模型
- [ ] 你已記下 <strong>端點</strong> 及 <strong>模型部署名稱</strong>



**上一頁:** [00 - 先決條件](00-prerequisites.md) · **下一頁:** [02 - 建立託管代理程式 →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件由 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻譯而成。雖然我們致力於確保準確性，但請注意，機器自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議進行專業人工翻譯。我們不對因使用本翻譯而產生的任何誤解或誤釋承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->