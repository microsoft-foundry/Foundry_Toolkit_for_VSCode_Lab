# 模組 0 - 簡介

⏱️ ~10 分鐘

> [!WARNING]
> **預覽及限制:** [Hosted Agents](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) 目前處於 <strong>公開預覽</strong> - 不建議用於正式工作負載。請注意以下事項：
> - <strong>支援的地區有限</strong> - 請先查看 [地區可用性](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) 再建立資源。如果選擇不支援的地區，部署將會失敗。
> - 這個 `agent-framework-foundry-hosting` 套件為預發佈版本 - API 可能會隨版本而變更。
> - 規模限制：Hosted Agents 支援 0–5 個複本 (包括縮減至零).
> - 隨着服務邁向正式推出（GA），本工作坊展示的部分功能可能會有所變更。

## 你將會建構甚麼

在本工作坊中，你將會建構一個 **"用高管聽得懂的方式解釋"** 代理程式 - 一個託管 AI 代理程式，會將複雜的技術更新改寫成淺白易明的高管摘要。

```mermaid
flowchart LR
    A["🧑‍💻 You send a\ntechnical update"] --> B["🤖 Executive Summary\nAgent"]
    B --> C["📝 Plain-English\nexecutive summary"]
```

**此代理程式使用:**
- **Microsoft Agent Framework** - 用於代理程式邏輯和架構
- **Foundry Toolkit for VS Code** - 用於建立樣板、在本機測試及部署
- **AI 模型** (例如 `gpt-4.1-mini/gpt-5-mini`) - 用於產生摘要

完成本實驗室後，你將會擁有一個可運作的代理程式，可以透過 Agent Inspector 在本機測試，亦可選擇部署到雲端。

---

## 甚麼是託管代理程式？

「 <strong>託管代理程式</strong> 」是在 Microsoft Foundry 中以受管理服務形式執行的 AI 代理程式。你無須管理自己的基礎結構，只需將代理程式程式碼封裝在容器中，Foundry 便會處理擴展、託管，以及透過標準 HTTP 端點公開代理程式。

| 概念 | 含義 |
|---------|--------------|
| <strong>代理程式</strong> | 你的 Python 程式碼，用於接收使用者訊息、呼叫 AI 模型並傳回結構化回應 |
| <strong>託管</strong> | Foundry 會代你執行容器 - 無須管理 VM、Kubernetes 或基礎結構 |
| **Responses 通訊協定** | 標準 HTTP API (`POST /responses`) 任何用戶端都可呼叫，以與代理程式互動 |
| **Agent Inspector** | 本機測試介面 (內置於 Foundry Toolkit) 讓你在部署前與代理程式對話 |

在本工作坊中，你將從零開始建立完整的託管代理程式；如果你願意，也可以只進行本機測試。

---

## 選擇你的路徑

> ⚠️ **繼續之前，請選擇一條路徑.** 你的選擇會決定要安裝哪些工具，以及哪些模組適用。如果之後取得訂用帳戶，你可以由路徑 B 切換至路徑 A。

<details open>
<summary><strong>🅰️ 路徑 A - Azure 雲端 (需要 Azure 訂用帳戶)</strong></summary>

| | 詳細資料 |
|---|---|
| **適合哪些人?** | 你有有效的 Azure 訂用帳戶，並可建立 Foundry 資源 |
| <strong>模型</strong> | 透過 Foundry 使用 Azure OpenAI (例如 `gpt-4.1-mini/gpt-5-mini`) |
| <strong>涵蓋的模組</strong> | 所有模組 (00–07) |
| **部署至雲端?** | ✅ 可以 - 完整端對端部署 |

</details>

<details open>
<summary><strong>🅱️ 路徑 B - 本機 / 免費層 (無須 Azure 訂用帳戶)</strong></summary>

| | 詳細資料 |
|---|---|
| **適合哪些人?** | MVP 團隊、學生，或任何無法使用 Azure 的人 |
| <strong>模型</strong> | **Foundry Local** (免費，在你的電腦上執行) |
| <strong>涵蓋的模組</strong> | 模組 00–04 (略過部署及雲端驗證) |
| **部署至雲端?** | ❌ 不可以 - 只可透過 Agent Inspector 進行本機測試 |

</details>

---

## 所有路徑：所需工具

安裝以下各項工具。安裝後，執行檢查命令以確認工具正常運作。

| # | 工具 | 版本 | 安裝 | 驗證 (預期輸出) |
|---|------|---------|---------|---------------------------|
| 1 | **Visual Studio Code** | 最新版本 | [code.visualstudio.com](https://code.visualstudio.com/) | 可正常開啟，沒有錯誤 |
| 2 | **Python** | 3.12 或以上| [python.org/下載](https://www.python.org/downloads/) | `python --version` $\rightarrow$ `Python 3.12.x` |
| 3 | **Foundry Toolkit for VS Code** | 最新版本 | 擴充功能 ID： `ms-windows-ai-studio.windows-ai-studio` | 活動列中顯示 Foundry 圖示 |
| 4 | **VS Code 的 Python 擴充功能** | 最新版本 | 擴充功能 ID： `ms-python.python` | 已安裝於「擴充功能」面板 |

> [!TIP]
> **安裝小貼士:**
> - **Python PATH (Windows):** 請務必勾選 **"將 Python 加入 PATH"** 在 Python 安裝程式的第一個畫面中顯示的選項。否則， `python` 在終端機中將無法識別。
> - **多個 Python 版本:** 如果你同時安裝了 Python 3.10 和 3.12，請使用 `python3.12 -m venv .venv` 以確保虛擬環境使用正確的版本。
> - **Docker WSL 2 (Windows):** 安裝 Docker Desktop 時，請確保已選取 **WSL 2 後端** 。使用 Hyper-V 的 Docker 速度較慢，亦可能會導致 Foundry 容器組建出現問題。
> - **Docker 無法啟動?** 啟動 Docker Desktop 後，請等候 30–60 秒。執行 `docker info` - 如果你看到「Cannot connect to the Docker daemon」，表示 Docker 仍在初始化。
> - **VS Code 擴充功能未載入?** 安裝擴充功能後，請重新載入視窗： `Ctrl+Shift+P` → `Developer: Reload Window`.

> **Windows 使用者:** 請在 Python 安裝期間確認 **"將 Python 加入 PATH"** 已選取。



**下一步:** [01 - 設定 →](01-setup.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件由 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻譯而成。雖然我們致力於確保準確性，但請注意，機器自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議進行專業人工翻譯。我們不對因使用本翻譯而產生的任何誤解或誤釋承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->