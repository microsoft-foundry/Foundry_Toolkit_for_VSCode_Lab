# 如何進行本場課程

感謝您主持本場課程!

在主持工作坊之前，請：

1. 完整閱讀本文及所有隨附資源。
2. 觀看課程主持錄影，以及完整的工作坊導覽。
3. 在自己的電腦上從頭到尾操作兩個實作實驗室 <strong>至少一次</strong> 再舉辦活動。
4. 確認 Microsoft Foundry 專案、模型部署及配額皆已就緒。
5. 如有任何不清楚之處，請聯絡維護者。

---

## 檔案摘要

| 資源                      | 連結                                                                             | 說明                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| 工作坊投影片           | [工作坊投影片](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | 本工作坊的簡報投影片，包含講者備註及內嵌示範影片        |
| 課程主持錄影    | _由維護者提供_                                               | 工作坊簡介與投影片導覽錄影                                              |
| 工作坊完整流程錄影 | _由維護者提供_                                               | 從學員的角度錄製的兩個實驗室完整操作影片                              |
| 工作坊文件        | [存放庫](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | 原始碼存放庫、實驗室 README 與逐步操作模組                                       |
| 實驗室 01－單一代理程式         | [實驗室 01](../workshop/lab01-single-agent/README.md)                               | 實作實驗室：建置、測試並部署 <em>用主管聽得懂的方式解釋</em> 託管代理程式     |
| 實驗室 02－多代理程式工作流程 | [實驗室 02](../workshop/lab02-multi-agent/README.md)                                | 實作實驗室：建置由 4 個代理程式組成的 <em>履歷與職缺適配度評估器</em> 工作流程                     |
| 示範 1：主管代理程式             | [Lab01 代理程式](../../../workshop/lab01-single-agent/agent)                                              | 實驗室 01 示範：將技術術語轉化為主管摘要                          |
| 示範 2：履歷與職缺適配度評估器 | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | 實驗室 02 示範：由 4 個代理程式組成的工作流程，評估履歷與職缺的適配度並提供建議     |

> **講師注意事項:** 投影片和影片連結會在錄影發布後補上。在此之前，請聯絡維護者 (查看 [聯絡方式](#contacts)) 以取得最新素材。

---

## 開始使用

本工作坊將教導開發人員如何建置、測試並部署 AI 代理程式至 **Microsoft Foundry Agent Service** 作為 <strong>託管代理程式</strong> 全程在 VS Code 中使用 **Microsoft Foundry Toolkit** 擴充功能。

工作坊分為多個部分，包括投影片、 **2 場現場示範**, 以及 **2 個實作實驗室**.

### 時間安排

#### 完整課程 (約 2 小時)

| 時間            | 說明                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | 簡介：託管代理程式、Foundry Agent Service 和工具組         |
| 10:00 - 20:00   | 示範：主管代理程式完整流程                                     |
| 20:00 - 60:00   | 實驗室 01－單一代理程式 (建置、在本機測試、部署、遊樂場)     |
| 60:00 - 110:00  | 實驗室 02－多代理程式工作流程 (履歷與職缺適配度評估器)         |
| 110:00 - 120:00 | 總結、問答及持續學習資源                       |

#### 精簡課程 (約 75 分鐘)

| 時間          | 說明                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | 簡介與概覽                                           |
| 10:00 - 20:00 | 示範：主管代理程式                                        |
| 20:00 - 70:00 | 僅進行實驗室 01 (請參加者自行安排時間完成實驗室 02)        |
| 70:00 - 75:00 | 總結與問答                                              |

### 準備工作

| 資源                       | 連結                                                                                          | 說明                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| 工作坊文件         | [存放庫](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | 工作坊文件與原始碼                 |
| 實驗室 01 操作說明            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | 實作實驗室：單一託管代理程式                 |
| 實驗室 02 操作說明            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | 實作實驗室：多代理程式工作流程                |
| 先決條件檢查清單        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | 所需工具、帳戶及 Azure 存取權        |
| 託管代理程式快速入門 (azd) | [了解](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | 部署託管代理程式的官方快速入門指南，使用 `azd` |
| 託管代理程式的區域可用性 | [了解](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | 託管代理程式支援的區域 (預覽)     |

### 講師先決條件

主持課程前，請確認您已具備：

- 一個 **Azure 訂用帳戶** 並具備建立資源的權限 (資源群組的擁有者或參與者角色).
- 可存取 **Microsoft Foundry 專案** 且位於 [支援託管代理程式的區域](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- 您的 Foundry 專案中有 **gpt-4.1** (或 **gpt-4.1-mini**) 的配額。
- 已安裝下列工具：
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Microsoft Foundry Toolkit 擴充功能](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (選用)
  - Python 3.12 或更新版本

至少執行一次 [託管代理程式快速入門 `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) 再主持課程，確保您有可正常運作的 Foundry 專案、模型部署和 Azure Container Registry，以便學員遇到問題時參考。

---

## 投影片導覽

投影片內容依照實驗室的相同流程編排。各部分建議講解重點如下：

| 章節                     | 核心訊息                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| 標題與議程            | 將工作坊定位為 *從 VS Code 到 Foundry* 無須切換入口網站。                                |
| 為什麼要使用託管代理程式？          | 受控執行階段、以 ACR 為基礎的部署，以及與 OpenAI 相容的 `/responses` API，並限定於 Foundry 專案範圍內。        |
| 架構圖        | 逐步說明 [README 架構](../README.md#architecture)：範本架構、Inspector、ACR、Agent Service。   |
| 託管代理程式的組成   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` －說明各檔案的用途。                              |
| 現場示範：主管代理程式  | 切換至 VS Code 並執行 [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) 完整示範流程 (請參閱 [示範 1](#demo-1-executive-agent)). |
| 現場示範：履歷與職缺適配度評估器 | 切換至 VS Code 並執行 [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) 4 個代理程式的示範 (請參閱 [示範 2](#demo-2-resume-to-job-fit-evaluator)). |
| 實驗室 01 簡介                | 交由學員操作。請參閱 [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| 多代理程式模式        | 循序、並行與交接－在實驗室 02 開始前先行介紹。                                           |
| 實驗室 02 簡介                | 交由學員操作。請參閱 [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| 總結與資源       | 持續學習連結請參閱 [其他資源](#additional-resources) 章節。                      |

---

## 示範

課程中包含兩場現場示範。每場安排 10 分鐘。

| 示範 | 實驗室 | 檔案 | 展示內容 |
|------|-----|-------|--------------|
| 主管代理程式 | 實驗室 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | 單一託管代理程式；將技術術語轉化為主管摘要 |
| 履歷與職缺適配度評估器 | 實驗室 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | 4 個代理程式協同運作；評估履歷與職缺的適配度並提供建議 |

### 示範 1：主管代理程式

位於 [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent)中的獨立代理程式。可在實驗室 01 前將此作為 10 分鐘示範。

1. 開啟 [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) 並逐步介紹代理程式定義 (系統提示、模型、架構).
2. 按下 `F5` 以在本機啟動 **Agent Inspector** 。
3. 貼上 [README](../README.md#see-it-in-action) 中的範例提示，並展示產生的主管摘要。
4. 展示 [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) 和 [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) 以說明部署成品。
5. 示範部署流程 (Docker 建置、推送至 ACR、建立託管代理程式) 無須等待流程完成。

### 示範 2：履歷與職缺適配度評估器

位於 [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)中的 4 個代理程式工作流程。可在實驗室 02 前將此作為 10 分鐘示範。

1. 開啟 [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) 並展示四個代理程式如何以循序協同運作方式串接。
2. 按下 `F5` 以啟動多代理程式工作流程的 **Agent Inspector** 。
3. 在 Inspector 聊天中貼上簡短的職缺說明和範例履歷。
4. 逐步介紹四個代理程式的流程：履歷剖析器、職缺需求擷取器、適配度評分器和建議撰寫器。
5. 指出每個子代理程式的輸出如何成為下一個代理程式的上下文，並強調交接模式。
6. 展示 [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) 以便與示範 1 中的單一代理程式版本比較。

---

## 主持技巧

- **及早說明預期狀況.** 託管代理程式目前為預覽版－請事先說明區域限制和配額，避免參加者在實驗室進行到一半時措手不及。
- **先執行先決條件工作.** 兩個實驗室都附有 `Validate prerequisites` VS Code 工作，請學員在撰寫程式碼前先執行。
- **讓 Agent Inspector 保持顯示.** 學員看到本機 `/responses` 往返流程開始運作時，往往最能豁然開朗。
- **準備備用專案.** 如果學員的 Foundry 專案遇到配額限制，請提供預先佈建的專案供部署步驟使用，避免整場課程受阻。
- **安排學員兩人一組.** 實驗室 02 (多代理程式) 若學員能與夥伴討論協同運作方式，完成起來會容易許多。
- **將文件模組作為檢查點.** 每個實驗室的 `docs/` 資料夾都分成編號模組－請將這些模組作為自然的暫停點。
- **預先下載基礎 Docker 映像** 至共用實驗室電腦，以避免遇到登錄檔速率限制。

---

## 課程進行期間的疑難排解

| 症狀                                      | 首先嘗試                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector 無法連線               | 確認連接埠 `8088` 未被占用，且 `Run Agent HTTP Server` 工作正在執行。               |
| 偵錯工具無法附加                     | 確認連接埠 `5679` 未被占用；若 `debugpy` 已遭占用，請重新啟動 VS Code。                           |
| `azd up` 發生驗證錯誤               | 執行 `az login` 並 `azd auth login`，確認已選取正確的租用戶。                              |
| 部署卡在推送至 ACR                 | 確認 Docker Desktop 正在執行，且使用者在登錄檔上具有 `AcrPush` 權限。                              |
| 模型傳回 404 / 找不到部署     | 中設定的模型部署名稱 `agent.yaml` 必須與 Foundry 專案中的部署名稱相符。              |
| 託管代理程式停滯於 `Provisioning`         | 確認專案所在區域 [支援託管代理程式](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) 且有可用配額。 |
| 遊樂場傳回 401                       | 在 VS Code 活動列中重新驗證 Foundry 擴充功能。                                     |

如需更詳細的指引，每個實驗室都附有專屬的 `08-troubleshooting.md` 文件，請將學員引導至該文件：

- 實驗室 01： [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- 實驗室 02： [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## 自訂本場課程

歡迎依據聽眾需求調整工作坊。常見的調整方式：

- **後端開發人員:** 多花一些時間介紹 `agent.yaml`、Docker 和 ACR；縮短遊樂場示範。
- **公民開發人員:** 留在 Foundry 擴充功能 UI 中進行範本架構；減少 CLI 操作步驟。
- **60 分鐘單一時段:** 僅進行簡介、示範和實驗室 01。
- **僅限工作坊 (無投影片) 形式:** 開啟兩個實驗室的 README，並以其作為主要講稿。

如果您擴充實驗室內容，請透過 PR 回饋變更，讓其他講師也能受益。

---

## 其他資源

- [Microsoft Foundry 文件](https://learn.microsoft.com/azure/ai-foundry/)
- [託管代理程式概觀](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [快速入門：部署您的第一個託管代理程式 (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [部署託管代理程式 (操作指南)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## 聯絡方式

如果您對於如何舉辦本課程有任何疑問，請在 [工作坊存放庫](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) 並標記維護者。

| 角色                | 姓名           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| 維護者 / 聯絡人| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
此文件已使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們努力追求準確性，但請注意自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應視為權威來源。對於關鍵資訊，建議採用專業人工翻譯。我們不對因使用此翻譯所產生的任何誤解或誤譯承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->