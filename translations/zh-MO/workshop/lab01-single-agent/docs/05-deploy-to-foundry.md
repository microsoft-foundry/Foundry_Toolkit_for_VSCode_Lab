# 第 5 模組－部署至 Foundry Agent Service

⏱️ ~約 10 分鐘

> ⚠️ **Path B 使用者:** 本模組需要 Foundry 訂閱。如果您使用 Foundry Local，請跳至 [Module 07 - Summary](07-summary.md)。您已成功完成本機開發工作流程!

在本模組中，您會將本機測試過的代理程式部署至 Microsoft Foundry，作為 **Hosted Agent**. 部署會建置容器映像、將其推送至 Azure Container Registry，並在 Foundry 的受管理基礎結構中啟動代理程式。

### 部署管線

```mermaid
flowchart LR
    A["Dockerfile
    main.py"] -->|docker build| B["Container
    Image"]
    B -->|docker push| C["Azure Container
    Registry (ACR)"]
    C -->|register agent| D["Foundry Agent
    Service"]
    D -->|start container| E["/responses
    endpoint ready"]

    style A fill:#9B59B6,color:#fff
    style B fill:#9B59B6,color:#fff
    style C fill:#E67E22,color:#fff
    style D fill:#3498DB,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## 先決條件檢查

部署前，請確認：

- [ ] 代理程式已通過 [Module 04](04-test-locally.md)
- [ ] 您具有 **Azure AI User** 專案層級的角色 ([Module 01, Assign RBAC](01-setup.md#deploy-a-model--assign-rbac))
- [ ] 您已在 VS Code 中登入 Azure (帳戶圖示會顯示您的名稱)

---

## 步驟 1：開始部署

### 選項 A：從 Agent Inspector 部署 (建議)

如果 Agent Inspector 是 (在測試期間開啟):
1. 按一下 **Deploy** 按鈕（位於右上角） (雲端圖示 ↑).

### 選項 B：從命令選擇區部署

1. 按下 `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent**.

---

## 步驟 2：設定部署

精靈會提示您輸入：

![專案設定](../../../../../translated_images/zh-MO/05-foundry-project-setup.ca6ad16a6484e054.webp)

| 提示 | 選取項目 |
|--------|-----------|
| <strong>訂閱</strong> | 您的 Azure 訂閱 |
| <strong>目標專案</strong> | 您的 Foundry 專案 (例如， `workshop-agents`) |

按一下 <strong>下一步</strong> 以設定您的代理程式。

![基本設定](../../../../../translated_images/zh-MO/05-configure-basics.4d5f3d6b0d96f033.webp)

| 提示 | 選取項目 |
|--------|-----------|
| <strong>部署方法</strong> | 容器 |
| <strong>容器登錄</strong> | **預設 ACR** (Microsoft Foundry 會為您建立並管理一個) |
| <strong>部署至</strong> | 新代理程式 (名稱、 `executive-summary-agent`) |

按一下 <strong>下一步</strong> 以檢閱並部署您的代理程式。

![檢閱並部署](../../../../../translated_images/zh-MO/05-review-deploy.12b449d426bff886.webp)

| 提示 | 選取項目 |
|--------|-----------|
| **CPU 和記憶體** | **0.5 個 CPU 核心、1.0 Gi 記憶體** (預設值－足以應付工作坊需求) |

---

## 步驟 3：部署及監視

1. 按一下 **Deploy**.
2. 監看 **Output** 窗格 (選取 **Microsoft Foundry** 下拉式清單中的).
3. 部署會依序經過以下階段：
   - **Docker 建置** - 從您的 Dockerfile 建置容器
   - **Docker 推送** - 將映像推送至 ACR (首次部署需時 1–3 分鐘)
   - <strong>代理程式註冊</strong> - 在 Foundry 中建立託管代理程式
   - <strong>容器啟動</strong> - 使用系統管理的身分識別啟動

4. 完成後，會顯示通知：
   > **executive-summary-agent 已成功部署.** `View logs` `Run agent`

5. 按一下 **Run agent** 以開啟 Agent Playground。

![部署成功畫面，顯示 Agent Playground 及 Running 狀態](../../../../../translated_images/zh-MO/05-deployed-asset.b59e6a5eef31c0b1.webp)

### 部署狀態值

| 狀態 | 意義 |
|--------|---------|
| **Running** | 容器已就緒，代理程式正在回應 |
| **Pending** | 容器正在啟動－請等候 30–60 秒 |
| **Failed** | 檢查記錄 (請參閱下方的疑難排解) |

---

## 常見部署錯誤

| 錯誤 | 根本原因 | 修正方法 |
|-------|-----------|-----|
| `agents/write` permission denied | 缺少 **Azure AI User** 專案層級的角色 | [Module 01, Assign RBAC](01-setup.md#deploy-a-model--assign-rbac) |
| Docker 未執行 | Docker Desktop 未啟動 | 啟動 Docker Desktop → 確認 `docker info` |
| ACR 授權 | 受控識別無法提取映像 | 請參閱 [Module 08 - Troubleshooting](08-troubleshooting.md) |

---

### ✅ 檢查點

- [ ] 部署已順利完成，沒有錯誤
- [ ] 代理程式會顯示在 **Hosted Agent** 索引標籤；按一下 **Agents** （位於 Foundry Toolkit 側邊欄的專案下方）
- [ ] 容器狀態顯示 **Running**
- [ ] 已開啟 Agent Playground 索引標籤，顯示代理程式詳細資料及端點 URL

---

**上一頁:** [04 - Test Locally](04-test-locally.md) · **下一步:** [06 - Verify in Playground →](06-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們力求準確，但請注意，自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議尋求專業人工翻譯。我們不對因使用本翻譯而引起的任何誤解或曲解承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->