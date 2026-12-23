# 模組 5－在本機測試

⏱️ ~15 分鐘

在本模組中，您將在本機執行多代理程式工作流程，使用 Agent Inspector 測試，並確認全部四個代理程式和 MCP 工具在部署前都能正常運作。

---

## 步驟 1：啟動代理程式伺服器

### 選項 A：使用 VS Code 工作 (建議)

1. 開啟 `workshop/lab02-multi-agent/PersonalCareerCopilot/` 作為 VS Code 資料夾。
2. 按下 `Ctrl+Shift+P` → 輸入 **Tasks: Run Task** → 選取 **Run Agent HTTP Server**.
3. 此工作會在連接 debugpy 的情況下啟動伺服器，連接埠為 `5679` 代理程式則使用連接埠 `8088`.
4. 等待輸出顯示啟動訊息，接著會顯示伺服器本身的就緒訊息 (中間可能會出現其他記錄行):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### 選項 B：使用 F5 (偵錯模式)

1. 按下 `F5` → 選取 **Debug Local Agent HTTP Server**.
2. 伺服器會以完整的中斷點支援功能啟動，方便檢查 MCP 回應或代理程式輸出。

---

## 步驟 2：開啟 Agent Inspector

1. 按下 `Ctrl+Shift+P` → 輸入 **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector 會以 VS Code 面板開啟，並連線至 `http://localhost:8088`.
3. 您應該會看到代理程式介面已就緒，可接收訊息。

![Agent Inspector 已開啟並就緒－Playground 顯示歡迎提示](../../../../../translated_images/zh-TW/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **如果 Agent Inspector 沒有開啟:** 請確認伺服器已完全啟動 (您會看到 `Running on http://0.0.0.0:8088` 記錄)。如果連接埠 5679 忙碌中，請參閱 [模組 8－疑難排解](08-troubleshooting.md).

---

## 步驟 2b： (選用) 開啟工作流程視覺化工具

Foundry Toolkit 包含即時的 <strong>工作流程視覺化工具</strong> 可在圖形執行時顯示代理程式如何互動。這對多代理程式偵錯特別有幫助。

1. 按下 `Ctrl+Shift+P` → 輸入 **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. 新的 VS Code 索引標籤會開啟，並顯示即時執行圖形。
3. 當您在 Agent Inspector 中傳送訊息時，視覺化工具會自動更新－綠色節點表示已完成的代理程式，動畫邊線則會顯示資料在代理程式之間的流動。

> **連接埠衝突:** 如果視覺化工具的連接埠已在使用中，請在 VS Code 設定中變更： **Extensions** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## 步驟 3：執行冒煙測試

依序執行以下兩項測試。每項測試會逐步涵蓋更多工作流程。

### 測試 1：基本履歷＋職務說明

將以下內容貼到 Agent Inspector：

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**預期輸出結構:**

回應應依序包含全部四個代理程式的輸出：

1. <strong>履歷剖析器輸出</strong> －兩個有標示的區段： `[PARSED RESUME]` (包含分類技能的候選人檔案) 以及 `[JOB DESCRIPTION PASS-THROUGH]` (提供給 JD Agent 的 JD 原文)
2. **JD Agent 輸出** －結構化需求，並區分必要技能與偏好技能
3. <strong>比對代理程式輸出</strong> －適配度分數 (0-100) 包含細項、符合的技能、缺少的技能與差距
4. <strong>差距分析器輸出</strong> －每項缺少技能都有個別的差距卡片，每張卡片都包含 Microsoft Learn URL

![Agent Inspector 顯示完整回應，包含適配度分數、差距卡片和 Microsoft Learn URL](../../../../../translated_images/zh-TW/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Agent Inspector 回應面板顯示學習資源及 Microsoft Learn 連結](../../../../../translated_images/zh-TW/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### 測試 1 的驗證項目

| 檢查項目 | 預期結果 | 通過？ |
|-------|----------|-------|
| 回應包含適配度分數 | 0 到 100 之間的數字，並附有細項 | |
| 列出符合的技能 | Python、CI/CD (部分符合)等 | |
| 列出缺少的技能 | Azure、Kubernetes、Terraform 等 | |
| 每項缺少的技能都有差距卡片 | 每項技能一張卡片 | |
| 包含 Microsoft Learn URL | 有效的 `learn.microsoft.com` 連結 | |
| 回應中沒有錯誤訊息 | 輸出格式清晰且結構化 | |

### 測試 2：邊界案例－高度符合的候選人

貼上與 JD 非常符合的履歷，以確認 GapAnalyzer 能處理高度符合的情況：

```
Resume:
Alex Chen
Senior Cloud Engineer with 7 years of experience.
Skills: Python, Azure (AKS, Functions, DevOps), Kubernetes, Terraform, CI/CD (GitHub Actions, Azure Pipelines), Go, Prometheus, Grafana, cost optimization.
Certifications: Azure Solutions Architect Expert, Azure DevOps Engineer Expert.
Led infrastructure migration to Azure for 3 enterprise clients.
Education: M.S. Computer Science, Tech University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**預期行為:**
- 適配度分數應為 **80+** (大多數技能都符合)
- 差距卡片應著重於精進/以及面試準備，而非基礎學習
- GapAnalyzer 指示中寫道：「如果適配度 >= 80，請著重於精進/和面試準備」

---

## 步驟 4：使用自己的資料測試 (選用)

嘗試貼上自己的履歷和真實職務說明。這有助於確認：

- 代理程式能處理不同的履歷格式 (時間順序式、功能式、混合式)
- JD Agent 能處理不同風格的 JD (項目符號、段落、結構化格式)
- MCP 工具能針對實際技能傳回相關資源
- 差距卡片會根據您的個人背景量身打造

> **隱私－路徑 A (Foundry 雲端):** 履歷和 JD 文字會傳送至您的 Azure OpenAI 部署以進行推論。工作坊基礎架構不會記錄或儲存這些內容。您可以使用佔位名稱 (例如「Jane Doe」) 如果您希望如此。
>
> **隱私－路徑 B (Foundry Local):** 全部四個代理程式的推論都會完全在您的裝置上執行。您的履歷和職務說明文字 <strong>絕不會離開您的電腦</strong>. 唯一的對外呼叫是 MCP 工具，用來擷取以下位置的資源： `https://learn.microsoft.com/api/mcp`；該查詢只包含技能名稱，不含您的個人資料。

---

### 檢查點

- [ ] 伺服器已在連接埠成功啟動 `8088` (記錄顯示 `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector 已開啟並連線至代理程式
- [ ] 測試 1：完整回應，包含適配度分數、符合的技能/缺少的技能、差距卡片和 Microsoft Learn URL
- [ ] 測試 2：高度符合的候選人獲得 80 分以上，並收到著重精進的建議
- [ ] 所有差距卡片都已顯示 (每項缺少的技能各一張，沒有遭到截斷)
- [ ] 伺服器終端機中沒有錯誤或堆疊追蹤

---

**上一頁:** [04－協調模式](04-orchestration-patterns.md) · **下一頁:** [06－部署至 Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
此文件已使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們努力追求準確性，但請注意自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應視為權威來源。對於關鍵資訊，建議採用專業人工翻譯。我們不對因使用此翻譯所產生的任何誤解或誤譯承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->