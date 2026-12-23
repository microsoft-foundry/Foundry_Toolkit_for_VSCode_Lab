# 如何帶領本節課程

感謝你帶領本節課程!

帶領工作坊之前，請：

1. 完整閱讀本文件及所有隨附資源。
2. 觀看課程帶領錄影及工作坊端到端操作示範。
3. 在自己的電腦上完整操作兩個實作實驗室 <strong>至少一次</strong> 再出席活動。
4. 確認你的 Microsoft Foundry 專案、模型部署及配額。
5. 如有任何不清楚之處，請聯絡維護人員。

---

## 檔案摘要

| 資源                      | 連結                                                                             | 描述                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| 工作坊投影片           | [工作坊投影片](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | 本工作坊的演示投影片，附有講者備註及內嵌示範影片        |
| 課程帶領錄影    | _由維護人員提供_                                               | 工作坊簡介及投影片講解錄影                                              |
| 工作坊端到端錄影 | _由維護人員提供_                                               | 從學員角度拍攝的兩個實驗室端到端錄影                              |
| 工作坊文件        | [存放庫](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | 原始碼存放庫、實驗室 README 及逐步模組                                       |
| 實驗室 01 - 單一代理程式         | [實驗室 01](../workshop/lab01-single-agent/README.md)                               | 實作實驗室：建置、測試及部署 <em>像向行政主管解釋一樣</em> 託管代理程式     |
| 實驗室 02 - 多代理程式工作流程 | [實驗室 02](../workshop/lab02-multi-agent/README.md)                                | 實作實驗室：建置 4 個代理程式的 <em>履歷與職位匹配評估器</em> 工作流程                     |
| 示範 1：行政主管代理程式             | [Lab01 代理程式](../../../workshop/lab01-single-agent/agent)                                              | 實驗室 01 示範：將技術術語轉化為行政摘要                          |
| 示範 2：履歷與職位匹配評估器 | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | 實驗室 02 示範：評分履歷與職位的匹配度並產生建議的 4 代理程式工作流程     |

> **講師備註:** 錄影發布後，便會加入投影片及影片連結。在此之前，請聯絡維護人員 (請參閱 [聯絡方式](#contacts)) 以取得最新資源。

---

## 開始使用

本工作坊會教開發人員如何建置、測試及部署 AI 代理程式至 **Microsoft Foundry Agent Service** 作為 <strong>託管代理程式</strong> 完全透過 VS Code，並使用 **Microsoft Foundry Toolkit** 擴充功能。

工作坊分為多個部分，包括投影片、 **2 個現場示範**, 及 **2 個實作實驗室**.

### 時間安排

#### 完整課程 (約 2 小時)

| 時間            | 描述                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | 簡介：託管代理程式、Foundry Agent Service 及工具組         |
| 10:00 - 20:00   | 示範：行政主管代理程式端到端操作                                     |
| 20:00 - 60:00   | 實驗室 01 - 單一代理程式 (建置、本機測試、部署、Playground)     |
| 60:00 - 110:00  | 實驗室 02 - 多代理程式工作流程 (履歷與職位匹配評估器)         |
| 110:00 - 120:00 | 總結、問答及持續學習資源                       |

#### 精簡課程 (約 75 分鐘)

| 時間          | 描述                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | 簡介及概覽                                           |
| 10:00 - 20:00 | 示範：行政主管代理程式                                        |
| 20:00 - 70:00 | 只進行實驗室 01 (請參加者自行完成實驗室 02)        |
| 70:00 - 75:00 | 總結及問答                                              |

### 準備工作

| 資源                       | 連結                                                                                          | 描述                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| 工作坊文件         | [存放庫](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | 工作坊文件及原始碼                 |
| 實驗室 01 指引            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | 實作實驗室：單一託管代理程式                 |
| 實驗室 02 指引            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | 實作實驗室：多代理程式工作流程                |
| 先決條件檢查清單        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | 所需工具、帳戶及 Azure 存取權        |
| 託管代理程式快速入門 (azd) | [了解](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | 使用以下官方快速入門，部署託管代理程式： `azd` |
| 託管代理程式的地區供應情況 | [了解](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | 託管代理程式支援的地區 (預覽)     |

### 講師先決條件

帶領課程之前，請確保你已具備：

- 一個 **Azure 訂用帳戶** 並有權限建立資源 (對某個資源群組具備擁有者或參與者權限).
- 可存取 **Microsoft Foundry 專案** 而且位於 [支援託管代理程式的地區](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- 配額足以使用 **gpt-4.1** (或 **gpt-4.1-mini**) 於你的 Foundry 專案中。
- 已安裝以下工具：
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Microsoft Foundry Toolkit 擴充功能](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (可選)
  - Python 3.12 或更新版本

至少一次執行 [託管代理程式快速入門 `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) 再帶領課程，確保你有可正常使用的 Foundry 專案、模型部署及 Azure Container Registry，以便學員遇到問題時作參考。

---

## 投影片講解

投影片內容與實驗室流程相同。各部分建議講解重點如下：

| 部分                     | 重點訊息                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| 標題及議程            | 將工作坊定位為 *由 VS Code 到 Foundry* 無須切換入口網站。                                |
| 為何使用託管代理程式？          | 受管理的執行階段、以 ACR 為基礎的部署，以及與 OpenAI 相容的 `/responses` API，範圍限定於 Foundry 專案。        |
| 架構圖        | 講解 [README 架構](../README.md#architecture)：基架、Inspector、ACR、Agent Service。   |
| 託管代理程式的組成   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` — 說明每個檔案的用途。                              |
| 現場示範：行政主管代理程式  | 切換至 VS Code，並執行 [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) 完整示範 (請參閱 [示範 1](#demo-1-executive-agent)). |
| 現場示範：履歷與職位匹配評估器 | 切換至 VS Code，並執行 [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) 4 代理程式示範 (請參閱 [示範 2](#demo-2-resume-to-job-fit-evaluator)). |
| 實驗室 01 簡介                | 交由學員操作。請參閱 [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| 多代理程式模式        | 循序、並行與交接 — 在實驗室 02 開始前先作預覽。                                           |
| 實驗室 02 簡介                | 交由學員操作。請參閱 [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| 總結及資源       | 持續學習連結位於 [其他資源](#additional-resources) 部分。                      |

---

## 示範

課程包含兩個現場示範。每個示範預留 10 分鐘。

| 示範 | 實驗室 | 檔案 | 示範內容 |
|------|-----|-------|--------------|
| 行政主管代理程式 | 實驗室 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | 單一託管代理程式；將技術術語轉化為行政摘要 |
| 履歷與職位匹配評估器 | 實驗室 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | 4 代理程式協調；評分履歷與職位的匹配度並產生建議 |

### 示範 1：行政主管代理程式

位於 [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent)中的獨立代理程式。可在實驗室 01 前用作 10 分鐘示範。

1. 開啟 [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) 並講解代理程式定義 (系統提示、模型、架構).
2. 按 `F5` 以在本機啟動 **Agent Inspector** 。
3. 貼上 [README](../README.md#see-it-in-action) 中的範例提示，並展示行政摘要回應。
4. 展示 [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) 及 [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) 以解釋部署產物。
5. 示範部署流程 (Docker 建置、推送至 ACR、建立託管代理程式) 無須等待完成。

### 示範 2：履歷與職位匹配評估器

位於 [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)中的 4 代理程式工作流程。可在實驗室 02 前用作 10 分鐘示範。

1. 開啟 [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) 並展示四個代理程式如何以循序協調方式連接。
2. 按 `F5` 以啟動 **Agent Inspector** 來展示多代理程式工作流程。
3. 在 Inspector 聊天中貼上一段簡短的職位描述及一份範例履歷。
4. 講解四代理程式管道：履歷剖析器、職位要求擷取器、匹配度評分器及建議撰寫器。
5. 指出每個子代理程式的輸出如何成為下一個代理程式的上下文，並著重說明交接模式。
6. 展示 [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) 以便與示範 1 的單一代理程式版本作比較。

---

## 帶領課程的提示

- **及早說明預期情況.** 託管代理程式仍處於預覽階段 — 請一開始便指出地區限制及配額，以免參加者在實驗室中途遇到意外。
- **先執行先決條件工作.** 兩個實驗室均附有 `Validate prerequisites` VS Code 工作；請學員在編寫任何程式碼前先執行。
- **保持 Agent Inspector 開啟.** 大部分「恍然大悟」的時刻，都發生在學員看到本機 `/responses` 往返流程開始運作時。
- **準備一個備用專案.** 如果學員的 Foundry 專案遇到配額限制，請提供預先佈建的專案供部署步驟使用，避免全班進度受阻。
- **安排參加者兩人一組.** 實驗室 02 (多代理程式) 如果學員可以與同伴討論協調流程，完成起來會容易得多。
- **以文件模組作為檢查點.** 每個實驗室的 `docs/` 資料夾都分成編號模組 — 可將這些模組用作自然的暫停點。
- **預先拉取基礎 Docker 映像** 至共用實驗室電腦，以避免登錄檔速率限制。

---

## 課程期間疑難排解

| 症狀                                      | 首先嘗試                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector 無法連線               | 確認連接埠 `8088` 可用，而且 `Run Agent HTTP Server` 工作正在執行。               |
| 偵錯工具無法附加                     | 檢查連接埠 `5679` 可用；如果 `debugpy` 已被佔用，請重新啟動 VS Code。                           |
| `azd up` 發生驗證錯誤               | 執行 `az login` 及 `azd auth login`，並確保已選取正確的租用戶。                              |
| 部署在推送至 ACR 時停滯                 | 檢查 Docker Desktop 是否正在執行，以及使用者是否在登錄檔上具備 `AcrPush` 權限。                              |
| 模型傳回 404 / 找不到部署     | 中的模型部署名稱 `agent.yaml` 必須與 Foundry 專案中的部署名稱相同。              |
| 託管代理程式停留在 `Provisioning`         | 確認專案地區 [支援託管代理程式](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) 而且有可用配額。 |
| Playground 傳回 401                       | 從 VS Code 活動列重新驗證 Foundry 擴充功能。                                     |

如需更深入的指引，每個實驗室都附有專屬的 `08-troubleshooting.md` 文件 — 請引導學員前往：

- 實驗室 01： [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- 實驗室 02： [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## 自訂本節課程

歡迎因應你的對象調整工作坊。常見變化包括：

- **後端開發對象:** 多花時間講解 `agent.yaml`、Docker 及 ACR；縮短 Playground 示範。
- **公民開發者對象:** 使用 Foundry 擴充功能 UI 進行基架建立；減少 CLI 步驟。
- **60 分鐘單節課程:** 只進行簡介、示範及實驗室 01。
- **僅限工作坊 (不設投影片) 形式:** 開啟兩份實驗室 README，並以此作為主要講稿。

如果你擴充實驗室內容，請透過 PR 提交改動，讓其他培訓人員也能受惠。

---

## 其他資源

- [Microsoft Foundry 文件](https://learn.microsoft.com/azure/ai-foundry/)
- [託管代理程式概覽](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [快速入門：部署你的第一個託管代理程式 (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [部署託管代理程式 (操作指南)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [適用於 VS Code 的 Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## 聯絡人

如果你對舉辦本課程有任何疑問，請在 [工作坊存放庫](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) 開啟問題，並標記維護者。

| 角色                | 姓名           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| 維護者 / 聯絡| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件由 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻譯而成。雖然我們致力於確保準確性，但請注意，機器自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議進行專業人工翻譯。我們不對因使用本翻譯而產生的任何誤解或誤釋承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->