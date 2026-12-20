# 模組 6 - 部署至 Foundry Agent Service

⏱️ ~約 10 分鐘

在本模組中，您會將已在本機測試的多代理程式工作流程部署至 [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) 作為一個 <strong>託管代理程式</strong>. 部署程序會建置 Docker 容器映像，並將其推送至 [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)，然後在 [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **與實驗 01 的主要分別:** 部署程序完全相同。Foundry 會將您的多代理程式工作流程視為單一託管代理程式；複雜性位於容器內，但部署介面相同 `/responses` 端點。

### 部署流程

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

部署前，請確認以下每個項目：

1. **代理程式已通過本機冒煙測試:**
   - 您已完成 [模組 5](05-test-locally.md) 中的兩項冒煙測試，而且工作流程已產生完整輸出，包含差距卡片和 Microsoft Learn URL。

2. **您具備 [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) 角色** (若要部署，您至少需要具備 **Foundry Project Manager** 專案範圍的角色):

   > **注意:** Foundry RBAC 角色最近已重新命名 - **Foundry User**, **Foundry Owner**, 和 **Foundry Project Manager** 先前分別稱為 Azure AI User、Azure AI Owner 和 Azure AI Project Manager。角色 ID 和權限維持不變。

   - 在 [Azure 入口網站](https://portal.azure.com) → 您的 Foundry <strong>專案</strong> 資源 → **存取控制 (IAM)** → <strong>角色指派</strong> → 確認 **Foundry User** (或更高權限) 已列於您的帳戶中。

3. **您已在 VS Code 中登入 Azure:**
   - 查看 VS Code 左下角的帳戶圖示。您應該會看到自己的帳戶名稱。

4. **`agent.yaml` 具有正確的值:**
   - 開啟 `PersonalCareerCopilot/agent.yaml` 並確認：
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` 是 <strong>未</strong> 列於此處 - Foundry 會在執行階段注入。只需宣告 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 即可。

5. **`requirements.txt` 具有正確的版本:**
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
2. 按一下 <strong>部署</strong> 按鈕 (帶有向上箭頭 ↑ 的雲端圖示).
3. 部署精靈隨即開啟。

![Agent Inspector 右上角顯示 Deploy 按鈕 (雲端圖示)](../../../../../translated_images/zh-MO/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### 選項 B：從命令選擇區部署

1. 按 `Ctrl+Shift+P` 以開啟 <strong>命令選擇區</strong>.
2. 輸入： **Foundry Toolkit: Deploy Hosted Agent** 並選取該項目。
3. 部署精靈隨即開啟。

---

## 步驟 2：設定部署

### 2.1 選取目標專案

1. 下拉式清單會顯示您的 Foundry 專案。
2. 選取您在整個工作坊中使用的專案 (例如， `workshop-agents`).

### 2.2 選取容器代理程式檔案

1. 系統會要求您選取代理程式進入點。
2. 瀏覽至 `workshop/lab02-multi-agent/PersonalCareerCopilot/` 並選擇 **`main.py`**.

### 2.3 設定資源

| 設定 | 建議值 | 備註 |
|---------|------------------|-------|
| <strong>部署方法</strong> | <strong>容器</strong> (建議) 或 <strong>程式碼</strong> | 容器會建置 Docker 映像；程式碼則會以 ZIP 檔案上載原始程式碼 (預覽) |
| <strong>容器登錄</strong> | **預設 ACR** | Foundry 會為您建立並管理一個登錄 |
| **CPU** | `0.5` | 預設值。多代理程式工作流程不需要更多 CPU，因為模型呼叫屬於 I/O 界限 |
| <strong>記憶體</strong> | `1.0Gi` | 預設值。若您加入大型資料處理工具，請提高此值 |

---

## 步驟 3：確認並部署

1. 精靈會顯示部署摘要。
2. 檢閱並按一下 <strong>確認並部署</strong>.
3. 在 VS Code 中查看進度。

### 部署期間會發生甚麼事

查看 VS Code 的 <strong>輸出</strong> 面板 (選取「Microsoft Foundry」下拉式選單):

1. **Docker 建置** - 從您的內容建置容器 `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker 推送** - 將映像推送至 ACR (首次部署需時 1 至 3 分鐘).

3. <strong>代理程式註冊</strong> - Foundry 會使用 `agent.yaml` 中繼資料建立託管代理程式。代理程式名稱為 `PersonalCareerCopilot`.

4. <strong>容器啟動</strong> - 容器會在 Foundry 的受管理基礎結構中啟動，並使用系統管理的身分識別。

> <strong>首次部署會較慢</strong> (Docker 會推送所有層)。後續部署會重用快取層，因此速度較快。

### 多代理程式專屬注意事項

- **四個代理程式都位於同一個容器內.** Foundry 會看到單一託管代理程式。WorkflowBuilder 圖表會在內部執行。
- **MCP 呼叫會向外連線.** 容器需要網際網路存取權，才能連線至 `https://learn.microsoft.com/api/mcp`。Foundry 的受管理基礎結構預設會提供此存取權。
- **[受管理的身分識別](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry 會在部署時自動為每個託管代理程式建立 **專屬的代理程式 Entra 身分識別** 。在託管環境中， `DefaultAzureCredential` 會自動解析為此代理程式身分識別 - 無需手動設定受管理的身分識別。

---

## 步驟 4：確認部署狀態

1. 開啟 **Foundry Toolkit** 側邊欄 (按一下活動列中的 Foundry Toolkit 圖示).
2. 在 <strong>我的資源</strong>, 下，按一下 <strong>代理程式</strong>, 然後選取 <strong>託管代理程式</strong> 索引標籤。
3. 按一下 **PersonalCareerCopilot** (或您的代理程式名稱).
4. 託管代理程式操場 <strong>會在</strong> 詳細資料 **索引標籤中開啟。查看** 部署詳細資料 <strong>狀態</strong> → **：**:

![託管代理程式操場在「詳細資料」索引標籤中開啟，「部署詳細資料」顯示代理程式狀態為「正在執行」](../../../../../translated_images/zh-MO/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| 狀態 | 含義 |
|--------|---------|
| **active** | 代理程式正在執行，已準備好接受要求 |
| **creating** | 容器正在啟動 (請等候 30 至 60 秒) |
| **failed** | 容器啟動失敗 (請查看記錄 - 見下文) |

> **注意:** 「 <strong>詳細資料</strong> 」索引標籤可能會顯示「正在執行」或「已啟動」等標籤，而底層 API 狀態則使用 `active`/`creating`。兩種顯示方式均代表相同狀態。

> <strong>多代理程式啟動所需時間較長</strong> 比單一代理程式更久，因為容器啟動時會建立 4 個代理程式執行個體。 `creating` 最多等候 2 分鐘屬正常情況。

---

## 常見部署錯誤及解決方法

### 錯誤 1：權限遭拒 - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**解決方法:** 指派 **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** 角色 (先前稱為 **Azure AI User**) ，範圍設為 <strong>專案</strong> 層級。請參閱 [模組 8 - 疑難排解](08-troubleshooting.md) 以查看逐步指示。

### 錯誤 2：Docker 未執行

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**解決方法:**
1. 啟動 Docker Desktop。
2. 等候「Docker Desktop 正在執行」。
3. 確認： `docker info`
4. **Windows:** 確保已在 Docker Desktop 設定中啟用 WSL 2 後端。
5. 重試。

### 錯誤 3：Docker 建置期間 pip install 失敗

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**解決方法:** 確認 `requirements.txt` 相符：
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

如果建置仍然失敗，您的 Docker 網絡可能封鎖了 PyPI。請查看 `docker info` 代理伺服器設定。

### 錯誤 4：MCP 工具在託管代理程式中失敗

如果 Gap Analyzer 在部署後停止產生 Microsoft Learn URL：

**根本原因:** 網絡政策可能會封鎖容器的 HTTPS 對外連線。

**解決方法:**
1. Foundry 的預設設定通常不會出現此問題。
2. 若問題出現，請檢查 Foundry 專案的虛擬網絡是否有 NSG 封鎖 HTTPS 對外連線。
3. MCP 工具內建備用 URL，因此代理程式仍會產生輸出 (但不會有即時 URL).

---

### 檢查點

- [ ] 部署命令已在 VS Code 中完成，且沒有錯誤
- [ ] 代理程式會顯示在 Foundry Toolkit 側邊欄中您專案下方的 <strong>託管代理程式</strong> 索引標籤，按一下 <strong>代理程式</strong> 即可查看
- [ ] 代理程式名稱為 `PersonalCareerCopilot` (或您選擇的名稱)
- [ ] 容器狀態顯示為 <strong>已啟動</strong> 或 <strong>正在執行</strong>
- [ ] (如有錯誤) 您已識別錯誤、套用修正方法，並成功重新部署

---

**上一個:** [05 - 在本機測試](05-test-locally.md) · **下一個:** [07 - 在操場中驗證 →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們力求準確，但請注意，自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議尋求專業人工翻譯。我們不對因使用本翻譯而引起的任何誤解或曲解承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->