# 第 6 個模組 - 部署至 Foundry Agent Service

⏱️ ~約 10 分鐘

在本模組中，你會將已在本機測試的多代理工作流程部署至 [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) 作為 <strong>託管代理程式</strong>. 部署程序會建置 Docker 容器映像，並將其推送至 [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)，並在 [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **與 Lab 01 的主要分別:** 部署程序完全相同。Foundry 會將你的多代理工作流程視為單一託管代理程式——複雜性位於容器內，但部署介面相同 `/responses` 端點。

### 部署管線

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## 先決條件檢查

部署前，請確認以下各項：

1. **代理程式通過本機冒煙測試:**
   - 你已完成 [第 5 個模組](05-test-locally.md) 中的兩項冒煙測試，而且工作流程已產生完整輸出，包括差距卡片和 Microsoft Learn 網址。

2. **你具有 [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) 角色** (要進行部署，你至少需要 **Foundry Project Manager** 專案範圍的角色):

   > **注意:** Foundry RBAC 角色最近已重新命名—— **Foundry User**, **Foundry Owner**, 和 **Foundry Project Manager** 先前分別稱為 Azure AI User、Azure AI Owner 和 Azure AI Project Manager。角色 ID 和權限並無更改。

   - 在 [Azure 入口網站](https://portal.azure.com) → 你的 Foundry <strong>專案</strong> 資源 → **存取控制 (IAM)** → <strong>角色指派</strong> → 確認 **Foundry User** (或更高權限的角色) 已列於你的帳戶中。

3. **你已在 VS Code 登入 Azure:**
   - 檢查 VS Code 左下角的帳戶圖示。你應該會看到自己的帳戶名稱。

4. **`agent.yaml` 具有正確值:**
   - 開啟 `PersonalCareerCopilot/agent.yaml` 並確認：
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` 是 <strong>並非</strong> 此處列出的項目——Foundry 會在執行階段注入此項目。只需宣告 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 即可。

5. **`requirements.txt` 具有正確版本:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## 步驟 1：開始部署

### 選項 A：從 Agent Inspector 部署 (建議)

如果代理程式正透過 F5 執行，且 Agent Inspector 已開啟：

1. 查看 <strong>右上角</strong> 的 Agent Inspector 面板。
2. 按一下 **Deploy** 按鈕 (帶有向上箭頭 ↑ 的雲端圖示).
3. 部署精靈會開啟。

![Agent Inspector 右上角顯示 Deploy 按鈕 (雲端圖示)](../../../../../translated_images/zh-HK/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### 選項 B：從命令選擇區部署

1. 按 `Ctrl+Shift+P` 以開啟 <strong>命令選擇區</strong>.
2. 輸入： **Foundry Toolkit: Deploy Hosted Agent** 並選取該項目。
3. 部署精靈會開啟。

---

## 步驟 2：設定部署

### 2.1 選取目標專案

1. 下拉式清單會顯示你的 Foundry 專案。
2. 選取你在整個工作坊中使用的專案 (例如， `workshop-agents`).

### 2.2 選取容器代理程式檔案

1. 系統會要求你選取代理程式進入點。
2. 瀏覽至 `workshop/lab02-multi-agent/PersonalCareerCopilot/` 並選取 **`main.py`**.

### 2.3 設定資源

| 設定 | 建議值 | 注意事項 |
|---------|------------------|-------|
| <strong>部署方法</strong> | **Container** (建議) 或 **Code** | Container 會建置 Docker 映像；Code 會將原始程式碼以 ZIP 檔上載 (預覽) |
| <strong>容器登錄</strong> | **預設 ACR** | Foundry 會為你建立並管理一個登錄 |
| **CPU** | `0.5` | 預設值。多代理工作流程不需要更多 CPU，因為模型呼叫是 I/O-bound |
| <strong>記憶體</strong> | `1.0Gi` | 預設值。如果你加入大型資料處理工具，請增加記憶體 |

---

## 步驟 3：確認並部署

1. 精靈會顯示部署摘要。
2. 檢查內容，然後按一下 **Confirm and Deploy**.
3. 在 VS Code 中查看進度。

### 部署期間會發生甚麼事

查看 VS Code 的 **Output** 面板 (選取「Microsoft Foundry」下拉式清單):

1. **Docker 建置** - 使用你的內容建置容器 `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker 推送** - 將映像推送至 ACR (首次部署需時 1 至 3 分鐘).

3. <strong>代理程式註冊</strong> - Foundry 會使用以下項目建立託管代理程式： `agent.yaml` 中繼資料。代理程式名稱為 `PersonalCareerCopilot`.

4. <strong>容器啟動</strong> - 容器會在 Foundry 受管理的基礎結構中，使用系統管理的身分識別啟動。

> <strong>首次部署需時較長</strong> (Docker 會推送所有層)。後續部署會重用快取層，因此速度較快。

### 多代理程式的特別注意事項

- **四個代理程式全部位於同一個容器內.** Foundry 會將其視為單一託管代理程式。WorkflowBuilder 圖表會在內部執行。
- **MCP 呼叫會連線至外部.** 容器需要互聯網存取權才能連線至 `https://learn.microsoft.com/api/mcp`。Foundry 受管理的基礎結構預設會提供此存取權。
- **[受管理的身分識別](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry 會自動建立 **專屬於每個代理程式的 Entra 身分識別** 並在部署時為每個託管代理程式建立。在託管環境中， `DefaultAzureCredential` 會自動對應至此代理程式身分識別——毋須手動設定受管理的身分識別。

---

## 步驟 4：確認部署狀態

1. 開啟 **Foundry Toolkit** 側邊欄 (按一下活動列中的 Foundry Toolkit 圖示).
2. 在你的專案下方，於 **My Resources**, 按一下 **Agents**, 然後選取 **Hosted Agent** 索引標籤。
3. 按一下 **PersonalCareerCopilot** (或你的代理程式名稱).
4. 隨即會開啟 **Hosted agent playground** 並顯示 **Details** 索引標籤。檢查 **Deployment Details** → <strong>狀態</strong>:

![已開啟 Hosted agent playground 的 Details 索引標籤，Deployment Details 顯示代理程式的狀態為 Running](../../../../../translated_images/zh-HK/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| 狀態 | 含意 |
|--------|---------|
| **active** | 代理程式正在執行，並已準備好接收要求 |
| **creating** | 容器正在啟動 (請等候 30 至 60 秒) |
| **failed** | 容器啟動失敗 (請查看記錄——見下文) |

> **注意:** 「 **Details** 」索引標籤可能會顯示「Running」或「Started」等標籤，而底層 API 狀態則使用 `active`/`creating`。兩種顯示方式都代表相同狀態。

> <strong>多代理程式的啟動時間較長</strong> 因為容器啟動時會建立 4 個代理程式執行個體，比單一代理程式所需時間長。 `creating` 等候最多 2 分鐘屬正常情況。

---

## 常見部署錯誤及修正方法

### 錯誤 1：權限遭拒 - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**修正方法:** 指派 **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** 角色 (（先前稱為） **Azure AI User**) 至 <strong>專案</strong> 層級。請參閱 [第 8 個模組 - 疑難排解](08-troubleshooting.md) 以查看逐步指示。

### 錯誤 2：Docker 未執行

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**修正方法:**
1. 啟動 Docker Desktop。
2. 等候直至顯示「Docker Desktop is running」。
3. 確認： `docker info`
4. **Windows:** 確保已在 Docker Desktop 設定中啟用 WSL 2 後端。
5. 重試。

### 錯誤 3：Docker 建置期間 pip install 失敗

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**修正方法:** 確認 `requirements.txt` 相符：
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

如果建置仍然失敗，你的 Docker 網絡可能封鎖了 PyPI。請檢查 `docker info` Proxy 設定。

### 錯誤 4：MCP 工具在託管代理程式中失敗

如果 Gap Analyzer 在部署後停止產生 Microsoft Learn 網址：

**根本原因:** 網絡政策可能會封鎖容器的 HTTPS 對外連線。

**修正方法:**
1. Foundry 的預設設定通常不會出現此問題。
2. 如果發生此問題，請檢查 Foundry 專案的虛擬網絡是否有 NSG 封鎖 HTTPS 對外連線。
3. MCP 工具有內置的後備網址，因此代理程式仍會產生輸出 (但不會有即時網址).

---

### 檢查點

- [ ] 部署命令已完成，VS Code 中沒有錯誤
- [ ] 按一下 Foundry Toolkit 側邊欄中專案下方的 **Hosted Agent** 索引標籤時，代理程式會顯示在其中 **Agents** 之下
- [ ] 代理程式名稱為 `PersonalCareerCopilot` (或你選擇的名稱)
- [ ] 容器狀態顯示 **Started** 或 **Running**
- [ ] (如有錯誤) 你已找出錯誤、套用修正方法，並成功重新部署

---

**上一頁:** [05 - 本機測試](05-test-locally.md) · **下一頁:** [07 - 在 Playground 中驗證 →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件由 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻譯而成。雖然我們致力於確保準確性，但請注意，機器自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議進行專業人工翻譯。我們不對因使用本翻譯而產生的任何誤解或誤釋承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->