# 第 5 模組－本機測試

⏱️ ~15 分鐘

在本模組中，你會在本機執行多代理程式工作流程，使用 Agent Inspector 進行測試，並在部署前確認四個代理程式及 MCP 工具均正常運作。

---

## 步驟 1：啟動代理程式伺服器

### 選項 A：使用 VS Code 工作 (建議)

1. 開啟 `workshop/lab02-multi-agent/PersonalCareerCopilot/` 作為你的 VS Code 資料夾。
2. 按 `Ctrl+Shift+P` → 輸入 **Tasks: Run Task** → 選擇 **Run Agent HTTP Server**.
3. 此工作會啟動伺服器，並在連接埠 `5679` 上透過 debugpy 進行偵錯，而代理程式則在連接埠 `8088`.
4. 上執行。 (等候輸出顯示啟動訊息，然後是伺服器本身的就緒訊息):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### 選項 B：使用 F5 (偵錯模式)

1. 按 `F5` → 選擇 **Debug Local Agent HTTP Server**.
2. 伺服器會以完整的中斷點支援啟動，方便檢查 MCP 回應或代理程式輸出。

---

## 步驟 2：開啟 Agent Inspector

1. 按 `Ctrl+Shift+P` → 輸入 **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector 會以 VS Code 面板開啟，並連線至 `http://localhost:8088`.
3. 你應會看到代理程式介面已就緒，可以接收訊息。

![Agent Inspector 已開啟並就緒－Playground 顯示歡迎提示](../../../../../translated_images/zh-MO/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **如果 Agent Inspector 沒有開啟:** 請確保伺服器已完全啟動 (（你會看到 `Running on http://0.0.0.0:8088` 記錄)）。如果連接埠 5679 正在使用中，請參閱 [第 8 模組－疑難排解](08-troubleshooting.md).

---

## 步驟 2b： (選用) 開啟工作流程視覺化工具

Foundry Toolkit 包含即時的 <strong>工作流程視覺化工具</strong> 可顯示圖表執行時代理程式之間的互動情況。這對多代理程式偵錯尤其有用。

1. 按 `Ctrl+Shift+P` → 輸入 **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. 新的 VS Code 索引標籤會開啟，並顯示即時執行圖表。
3. 當你在 Agent Inspector 傳送訊息時，視覺化工具會自動更新；綠色節點表示代理程式已完成，而動畫邊線則顯示資料在它們之間流動。

> **連接埠衝突:** 如果視覺化工具的連接埠已被使用，請在 VS Code 設定中更改： **Extensions** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## 步驟 3：執行冒煙測試

請依序執行以下兩項測試。每項測試都會逐步涵蓋更多工作流程。

### 測試 1：基本履歷＋職位描述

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

1. **Resume Parser 輸出** －兩個標示清楚的部分： `[PARSED RESUME]` (包含分類技能的求職者檔案) 以及 `[JOB DESCRIPTION PASS-THROUGH]` (供 JD Agent 使用的 JD 原文)
2. **JD Agent 輸出** －結構化要求，並區分必要技能與優先技能
3. **Matching Agent 輸出** －適配度分數 (0-100) 包括細項分析、符合的技能、欠缺的技能及差距
4. **Gap Analyzer 輸出** －每項欠缺技能各有一張差距卡片，並附上 Microsoft Learn 網址

![Agent Inspector 顯示完整回應，包含適配度分數、差距卡片及 Microsoft Learn 網址](../../../../../translated_images/zh-MO/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Agent Inspector 回應面板顯示學習資源及 Microsoft Learn 連結](../../../../../translated_images/zh-MO/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### 測試 1 的驗證項目

| 檢查項目 | 預期結果 | 是否通過？ |
|-------|----------|-------|
| 回應包含適配度分數 | 0 至 100 之間的數值，並附有細項分析 | |
| 列出符合的技能 | Python、CI/CD (部分符合)等。 | |
| 列出欠缺的技能 | Azure、Kubernetes、Terraform 等 | |
| 每項欠缺技能均有差距卡片 | 每項技能一張卡片 | |
| 包含 Microsoft Learn 網址 | 有效的 `learn.microsoft.com` 連結 | |
| 回應中沒有錯誤訊息 | 清晰的結構化輸出 | |

### 測試 2：邊界情況－高度匹配的求職者

貼上一份與 JD 高度匹配的履歷，確認 GapAnalyzer 能處理高度匹配的情況：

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
- 適配度分數應為 **80+** (大部分技能均符合)
- 差距卡片應着重於提升/面試準備度，而非基礎學習
- GapAnalyzer 的指示寫道：「如果適配度 >= 80，請着重提升/面試準備度」

---

## 步驟 4：使用自己的資料進行測試 (選用)

試着貼上自己的履歷及一份真實的職位描述。這有助於確認：

- 代理程式能處理不同的履歷格式 (按時間順序、功能式、混合式)
- JD Agent 能處理不同風格的 JD (項目符號、段落、結構化格式)
- MCP 工具會針對真實技能傳回相關資源
- 差距卡片會根據你的個人背景量身訂製

> **私隱－路徑 A (Foundry 雲端):** 履歷及 JD 文字會傳送至你的 Azure OpenAI 部署以進行推理。工作坊基礎架構不會記錄或儲存這些資料。你可以使用佔位姓名 (例如「Jane Doe」) 如有需要。
>
> **私隱－路徑 B (Foundry Local):** 四個代理程式的推理均完全在你的裝置上執行。你的履歷及職位描述文字 <strong>絕不會離開你的裝置</strong>. 唯一的對外連線是 MCP 工具從 `https://learn.microsoft.com/api/mcp`擷取資源；該查詢只包含技能名稱，不會包含你的個人資料。

---

### 檢查點

- [ ] 伺服器已在連接埠上成功啟動： `8088` (記錄顯示 `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector 已開啟並連線至代理程式
- [ ] 測試 1：完整回應，包含適配度分數、符合的/欠缺技能、差距卡片及 Microsoft Learn 網址
- [ ] 測試 2：高度匹配的求職者獲得 80 分以上，並收到着重提升的建議
- [ ] 所有差距卡片均已顯示 (每項欠缺技能一張，沒有遭截斷)
- [ ] 伺服器終端機中沒有錯誤或堆疊追蹤

---

**上一頁:** [04－協調模式](04-orchestration-patterns.md) · **下一頁:** [06－部署至 Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們力求準確，但請注意，自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議尋求專業人工翻譯。我們不對因使用本翻譯而引起的任何誤解或曲解承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->