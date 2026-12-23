# 模組 6 - 部署至 Foundry Agent Service

⏱️ ~約 10 分鐘

在此模組中，您會將經過本機測試的多代理程式工作流程部署至 [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) 作為 <strong>託管代理程式</strong>. 部署流程會建置 Docker 容器映像，並將其推送至 [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)，並在 [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **與實驗室 01 的主要差異:** 部署流程相同。Foundry 會將您的多代理程式工作流程視為單一託管代理程式——複雜度位於容器內，但部署介面相同 `/responses` 端點。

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

部署前，請確認以下每個項目：

1. **代理程式已通過本機冒煙測試:**
   - 您已完成 [模組 5](05-test-locally.md) 中的兩項冒煙測試，且工作流程產生了完整輸出，其中包含缺口卡片和 Microsoft Learn URL。

2. **您具有 [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) 角色** (若要部署，至少需要 **Foundry Project Manager** 專案範圍):

   > **注意:** Foundry RBAC 角色最近已重新命名—— **Foundry User**, **Foundry Owner**, 和 **Foundry Project Manager** 先前的名稱分別為 Azure AI User、Azure AI Owner 和 Azure AI Project Manager。角色 ID 和權限沒有變更。

   - 請在 [Azure Portal](https://portal.azure.com) → 您的 Foundry <strong>專案</strong> 資源 → **存取控制 (IAM)** → <strong>角色指派</strong> → 確認 **Foundry User** (或更高層級的角色) 已指派給您的帳戶。

3. **您已在 VS Code 中登入 Azure:**
   - 查看 VS Code 左下角的帳戶圖示。應該會顯示您的帳戶名稱。

4. **`agent.yaml` 的值正確:**
   - 開啟 `PersonalCareerCopilot/agent.yaml` 並確認：
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` 是 <strong>未</strong> 列於此處——Foundry 會在執行階段注入此項目。只有 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 需要宣告。

5. **`requirements.txt` 版本正確:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## 步驟 1：開始部署

### 選項 A：從 Agent Inspector 部署 (建議)

如果您透過 F5 執行代理程式，且已開啟 Agent Inspector：

1. 查看 Agent Inspector 面板的 <strong>右上角</strong> 。
2. 按一下 <strong>部署</strong> 按鈕 (雲朵圖示（含向上箭頭 ↑）).
3. 部署精靈隨即開啟。

![Agent Inspector 右上角顯示 Deploy 按鈕 (雲朵圖示)](../../../../../translated_images/zh-TW/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### 選項 B：從命令選擇區部署

1. 按下 `Ctrl+Shift+P` 以開啟 <strong>命令選擇區</strong>.
2. 輸入： **Foundry Toolkit: Deploy Hosted Agent** 並選取它。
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

| 設定 | 建議值 | 注意事項 |
|---------|------------------|-------|
| <strong>部署方法</strong> | <strong>容器</strong> (建議) 或 <strong>程式碼</strong> | 容器會建置 Docker 映像；程式碼會將原始程式碼以 ZIP 檔上傳 (預覽) |
| <strong>容器登錄</strong> | **預設 ACR** | Foundry 會為您建立並管理一個登錄 |
| **CPU** | `0.5` | 預設值。多代理程式工作流程不需要更多 CPU，因為模型呼叫受限於 I/O |
| <strong>記憶體</strong> | `1.0Gi` | 預設值。若新增大型資料處理工具，請提高此值 |

---

## 步驟 3：確認並部署

1. 精靈會顯示部署摘要。
2. 檢閱並按一下 <strong>確認並部署</strong>.
3. 在 VS Code 中查看進度。

### 部署期間會發生什麼事

查看 VS Code 的 <strong>輸出</strong> 面板 (選取「Microsoft Foundry」下拉式清單):

1. **Docker 建置** - 從您的內容建置容器 `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker 推送** - 將映像推送至 ACR (首次部署約需 1 到 3 分鐘).

3. <strong>代理程式註冊</strong> - Foundry 會使用以下項目建立託管代理程式： `agent.yaml` 中繼資料。代理程式名稱為 `PersonalCareerCopilot`.

4. <strong>容器啟動</strong> - 容器會在 Foundry 管理的基礎結構中，以系統管理的身分啟動。

> <strong>首次部署耗時較長</strong> (Docker 會推送所有層)。後續部署會重複使用快取層，因此速度較快。

### 多代理程式的特別注意事項

- **四個代理程式都位於同一個容器中.** Foundry 會看到單一託管代理程式。WorkflowBuilder 圖形會在內部執行。
- **MCP 呼叫會向外連線.** 容器需要網際網路存取權，才能連線至 `https://learn.microsoft.com/api/mcp`。Foundry 管理的基礎結構預設會提供此存取權。
- **[受控識別](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry 會在部署時，為每個託管代理程式自動建立 **專屬的代理程式 Entra 身分識別** 。在託管環境中， `DefaultAzureCredential` 會自動解析為此代理程式身分識別——不需要手動設定受控識別。

---

## 步驟 4：確認部署狀態

1. 開啟 **Foundry Toolkit** 側邊欄 (按一下活動列中的 Foundry Toolkit 圖示).
2. 在您專案的 <strong>我的資源</strong>, 下，按一下 <strong>代理程式</strong>, 然後選取 <strong>託管代理程式</strong> 索引標籤。
3. 按一下 **PersonalCareerCopilot** (或您的代理程式名稱).
4. 隨即會開啟 **託管代理程式 Playground** 中的 <strong>詳細資料</strong> 索引標籤。檢查 <strong>部署詳細資料</strong> → <strong>狀態</strong>:

![託管代理程式 Playground 已在「詳細資料」索引標籤中開啟，「部署詳細資料」顯示代理程式狀態為「執行中」](../../../../../translated_images/zh-TW/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| 狀態 | 意義 |
|--------|---------|
| <strong>作用中</strong> | 代理程式正在執行，已準備好接收要求 |
| <strong>建立中</strong> | 容器正在啟動 (請等候 30–60 秒) |
| <strong>失敗</strong> | 容器啟動失敗 (請檢查記錄——請參閱下方) |

> **注意:** 「 <strong>詳細資料</strong> 」索引標籤可能會顯示「Running」或「Started」等標籤，而底層 API 狀態則使用 `active`/`creating`。兩種顯示方式都表示相同狀態。

> <strong>多代理程式啟動所需時間較長</strong> 因為容器啟動時會建立 4 個代理程式執行個體，這比單一代理程式需要更久。 `creating` 最多等候 2 分鐘都屬正常。

---

## 常見部署錯誤與修正方式

### 錯誤 1：權限遭拒 - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**修正方式:** 指派 **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** 角色 (先前稱為 **Azure AI User**) ，範圍設為 <strong>專案</strong> 層級。請參閱 [模組 8 - 疑難排解](08-troubleshooting.md) ，瞭解逐步操作說明。

### 錯誤 2：Docker 未執行

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**修正方式:**
1. 啟動 Docker Desktop。
2. 等候「Docker Desktop is running」訊息。
3. 確認： `docker info`
4. **Windows:** 確認已在 Docker Desktop 設定中啟用 WSL 2 後端。
5. 重試。

### 錯誤 3：Docker 建置期間 pip install 失敗

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**修正方式:** 確認 `requirements.txt` 相符：
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

如果建置仍然失敗，Docker 網路可能封鎖了 PyPI。請檢查 `docker info` Proxy 設定。

### 錯誤 4：MCP 工具在託管代理程式中失敗

如果部署後 Gap Analyzer 不再產生 Microsoft Learn URL：

**根本原因:** 網路原則可能會封鎖容器向外傳送的 HTTPS 流量。

**修正方式:**
1. 通常這不是 Foundry 預設設定的問題。
2. 如果發生此情況，請檢查 Foundry 專案的虛擬網路是否有 NSG 封鎖向外傳送的 HTTPS 流量。
3. MCP 工具內建備用 URL，因此代理程式仍會產生輸出 (但不會有即時 URL).

---

### 檢查點

- [ ] 部署命令已在 VS Code 中完成，且未發生錯誤
- [ ] 按一下 Foundry Toolkit 側邊欄中專案下方的「 <strong>託管代理程式</strong> 」索引標籤時，會看到代理程式 <strong>代理程式</strong> 列於您的專案下方
- [ ] 代理程式名稱為 `PersonalCareerCopilot` (或您選擇的名稱)
- [ ] 容器狀態顯示為 <strong>已啟動</strong> 或 <strong>執行中</strong>
- [ ] (若發生錯誤) 您已找出錯誤、套用修正方式，並成功重新部署

---

**上一頁:** [05 - 本機測試](05-test-locally.md) · **下一頁:** [07 - 在 Playground 中驗證 →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
此文件已使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們努力追求準確性，但請注意自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應視為權威來源。對於關鍵資訊，建議採用專業人工翻譯。我們不對因使用此翻譯所產生的任何誤解或誤譯承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->