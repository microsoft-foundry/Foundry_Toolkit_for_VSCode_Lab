# 模組 5 - 部署至 Foundry Agent Service

⏱️ ~約 10 分鐘

> ⚠️ **路徑 B 使用者:** 此模組需要 Foundry 訂閱。如果您使用 Foundry Local，請跳至 [模組 07 - 摘要](07-summary.md)。您已成功完成本機開發工作流程!

在此模組中，您會將本機測試過的代理程式部署至 Microsoft Foundry，做為 <strong>託管代理程式</strong>. 部署程序會建置容器映像、將其推送至 Azure Container Registry，並在 Foundry 的受控基礎結構中啟動代理程式。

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

- [ ] 代理程式通過了 [模組 04](04-test-locally.md)
- [ ] 您具有專案層級的 **Azure AI 使用者** 角色 ([模組 01，指派 RBAC](01-setup.md#deploy-a-model--assign-rbac))
- [ ] 您已在 VS Code 中登入 Azure (帳戶圖示會顯示您的名稱)

---

## 步驟 1：開始部署

### 選項 A：從 Agent Inspector 部署 (建議)

如果 Agent Inspector 是從測試開啟的 (測試):
1. 按一下右上角的 <strong>部署</strong> 按鈕 (雲朵圖示 ↑).

### 選項 B：從命令選擇區部署

1. 按下 `Ctrl+Shift+P` → **Foundry Toolkit：部署託管代理程式**.

---

## 步驟 2：設定部署

精靈會提示您輸入：

![專案設定](../../../../../translated_images/zh-TW/05-foundry-project-setup.ca6ad16a6484e054.webp)

| 提示 | 選取項目 |
|--------|-----------|
| <strong>訂用帳戶</strong> | 您的 Azure 訂用帳戶 |
| <strong>目標專案</strong> | 您的 Foundry 專案 (例如， `workshop-agents`) |

按一下 <strong>下一步</strong> 以設定您的代理程式。

![基本設定](../../../../../translated_images/zh-TW/05-configure-basics.4d5f3d6b0d96f033.webp)

| 提示 | 選取項目 |
|--------|-----------|
| <strong>部署方法</strong> | 容器 |
| <strong>容器登錄</strong> | **預設 ACR** (Microsoft Foundry 會為您建立並管理一個) |
| <strong>部署至</strong> | 新的代理程式 (名稱， `executive-summary-agent`) |

按一下 <strong>下一步</strong> 以檢閱並部署您的代理程式。

![檢閱並部署](../../../../../translated_images/zh-TW/05-review-deploy.12b449d426bff886.webp)

| 提示 | 選取項目 |
|--------|-----------|
| **CPU 和記憶體** | **0.5 個 CPU 核心、1.0 Gi 記憶體** (預設值 - 足以供工作坊使用) |

---

## 步驟 3：部署與監視

1. 按一下 <strong>部署</strong>.
2. 查看 <strong>輸出</strong> 窗格 (選取 **Microsoft Foundry** 下拉式清單中的項目).
3. 部署會依序執行以下階段：
   - **Docker 建置** - 從您的 Dockerfile 建置容器
   - **Docker 推送** - 將映像推送至 ACR (首次部署需 1–3 分鐘)
   - <strong>代理程式註冊</strong> - 在 Foundry 中建立託管代理程式
   - <strong>容器啟動</strong> - 使用系統管理的身分識別啟動

4. 完成後會出現通知：
   > **executive-summary-agent 已成功部署.** `View logs` `Run agent`

5. 按一下 <strong>執行代理程式</strong> 以開啟 Agent Playground。

![部署成功，顯示 Agent Playground，狀態為 Running](../../../../../translated_images/zh-TW/05-deployed-asset.b59e6a5eef31c0b1.webp)

### 部署狀態值

| 狀態 | 意義 |
|--------|---------|
| **Running** | 容器已就緒，代理程式正在回應 |
| **Pending** | 容器正在啟動 - 請等候 30–60 秒 |
| **Failed** | 檢查記錄 (請參閱下方的疑難排解) |

---

## 常見部署錯誤

| 錯誤 | 根本原因 | 修正方式 |
|-------|-----------|-----|
| `agents/write` 權限遭拒 | 缺少 **Azure AI 使用者** 專案層級的角色 | [模組 01，指派 RBAC](01-setup.md#deploy-a-model--assign-rbac) |
| Docker 未執行 | Docker Desktop 未啟動 | 啟動 Docker Desktop → 確認 `docker info` |
| ACR 授權 | 受控身分識別無法提取映像 | 請參閱 [模組 08 - 疑難排解](08-troubleshooting.md) |

---

### ✅ 檢查點

- [ ] 部署完成，沒有錯誤
- [ ] 按一下 Foundry Toolkit 側邊欄中專案底下的 <strong>託管代理程式</strong> 索引標籤時，代理程式會顯示在 <strong>代理程式</strong> 之下
- [ ] 容器狀態顯示為 **Running**
- [ ] Agent Playground 索引標籤已開啟，顯示代理程式詳細資料和端點 URL

---

**上一頁:** [04 - 本機測試](04-test-locally.md) · **下一頁:** [06 - 在 Playground 中驗證 →](06-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
此文件已使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們努力追求準確性，但請注意自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應視為權威來源。對於關鍵資訊，建議採用專業人工翻譯。我們不對因使用此翻譯所產生的任何誤解或誤譯承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->