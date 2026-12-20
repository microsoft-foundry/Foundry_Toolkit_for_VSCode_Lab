# 如何主持本課程

感謝您主持本課程!

主持工作坊前，請：

1. 完整閱讀本文件及所有隨附資源。
2. 觀看課程主持錄影及完整工作坊逐步示範。
3. 在自己的電腦上完整試做兩個實作實驗室 <strong>至少一次</strong> 然後才舉辦活動。
4. 驗證您的 Microsoft Foundry 專案、模型部署及配額。
5. 如有任何不清楚之處，請聯絡維護人員。

---

## 檔案摘要

| 資源                      | 連結                                                                             | 說明                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| 工作坊投影片           | [工作坊投影片](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | 本工作坊的演示投影片，附有演講者備註及嵌入式示範影片        |
| 課程主持錄影    | _由維護人員提供_                                               | 工作坊簡介及投影片講解錄影                                              |
| 工作坊完整流程錄影 | _由維護人員提供_                                               | 從學員角度錄製的兩個實驗室完整流程                              |
| 工作坊文件        | [存放庫](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | 原始碼存放庫、實驗室 README 及逐步模組                                       |
| 實驗室 01－單一代理程式         | [實驗室 01](../workshop/lab01-single-agent/README.md)                               | 實作實驗室：建置、測試及部署 <em>用主管聽得懂的方式解釋</em> 託管代理程式     |
| 實驗室 02－多代理程式工作流程 | [實驗室 02](../workshop/lab02-multi-agent/README.md)                                | 實作實驗室：建置四代理程式 <em>履歷與職位匹配評估器</em> 工作流程                     |
| 示範 1：主管代理程式             | [Lab01 代理程式](../../../workshop/lab01-single-agent/agent)                                              | 實驗室 01 示範：將技術術語轉換為主管摘要                          |
| 示範 2：履歷與職位匹配評估器 | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | 實驗室 02 示範：評估履歷與職位的匹配度並產生建議的四代理程式工作流程     |

> **講師備註:** 錄影發布後便會加入投影片及影片連結。在此之前，請聯絡維護人員 (查看 [聯絡方式](#contacts)) 以取得最新資源。

---

## 開始使用

本工作坊將教導開發人員如何建置、測試及部署 AI 代理程式至 **Microsoft Foundry Agent Service** 作為 <strong>託管代理程式</strong> 全程在 VS Code 中使用 **Microsoft Foundry Toolkit** 擴充功能。

工作坊分為多個部分，包括投影片、 <strong>兩個現場示範</strong>, 及 <strong>兩個實作實驗室</strong>.

### 時間安排

#### 完整課程 (約 2 小時)

| 時間            | 說明                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | 簡介：託管代理程式、Foundry Agent Service 及工具組         |
| 10:00 - 20:00   | 示範：主管代理程式完整流程                                     |
| 20:00 - 60:00   | 實驗室 01－單一代理程式 (建置、本機測試、部署、遊樂場)     |
| 60:00 - 110:00  | 實驗室 02－多代理程式工作流程 (履歷與職位匹配評估器)         |
| 110:00 - 120:00 | 總結、問答及持續學習資源                       |

#### 精簡課程 (約 75 分鐘)

| 時間          | 說明                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | 簡介及概覽                                           |
| 10:00 - 20:00 | 示範：主管代理程式                                        |
| 20:00 - 70:00 | 僅實驗室 01 (請學員自行安排時間完成實驗室 02)        |
| 70:00 - 75:00 | 總結及問答                                              |

### 準備工作

| 資源                       | 連結                                                                                          | 說明                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| 工作坊文件         | [存放庫](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | 工作坊文件及原始碼                 |
| 實驗室 01 指引            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | 單一託管代理程式實作實驗室                 |
| 實驗室 02 指引            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | 多代理程式工作流程實作實驗室                |
| 先決條件檢查清單        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | 所需工具、帳戶及 Azure 存取權        |
| 託管代理程式快速入門 (azd) | [了解](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | 部署託管代理程式的官方快速入門 `azd` |
| 託管代理程式的區域可用性 | [了解](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | 託管代理程式支援的區域 (預覽版)     |

### 講師先決條件

主持課程前，請確保您具備：

- 一個 **Azure 訂用帳戶** 並有權建立資源 (資源群組的擁有者或參與者角色).
- 可存取一個 **Microsoft Foundry 專案** 且位於 [支援託管代理程式的區域](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- 您的 Foundry 專案中有 **gpt-4.1** (或 **gpt-4.1-mini**) 的配額。
- 已安裝以下工具：
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Microsoft Foundry Toolkit 擴充功能](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (選用)
  - Python 3.12 或更新版本

請先執行一次 [託管代理程式快速入門 `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) 再主持課程，確保您已有可正常運作的 Foundry 專案、模型部署及 Azure Container Registry，並可在學員遇到問題時作為參考。

---

## 投影片講解

投影片內容依照實驗室的相同流程編排。各部分的建議講解重點：

| 部分                     | 核心訊息                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| 標題及議程            | 將工作坊定位為 *從 VS Code 到 Foundry* 無須切換入口網站。                                |
| 為何使用託管代理程式？          | 受管理的執行階段、以 ACR 為基礎的部署，以及與 OpenAI 相容的 `/responses` API，範圍限定於 Foundry 專案。        |
| 架構圖        | 講解 [README 架構](../README.md#architecture)：範本、Inspector、ACR、Agent Service。   |
| 託管代理程式剖析   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` －各檔案的用途。                              |
| 現場示範：主管代理程式  | 切換至 VS Code 並執行 [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) 完整示範流程 (請參閱 [示範 1](#demo-1-executive-agent)). |
| 現場示範：履歷與職位匹配評估器 | 切換至 VS Code 並執行 [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) 四代理程式示範 (請參閱 [示範 2](#demo-2-resume-to-job-fit-evaluator)). |
| 實驗室 01 簡介                | 交由學員操作。請參閱 [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| 多代理程式模式        | 循序、並行與交接－在實驗室 02 開始前先作預覽。                                           |
| 實驗室 02 簡介                | 交由學員操作。請參閱 [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| 總結及資源       | 持續學習連結位於 [其他資源](#additional-resources) 部分。                      |

---

## 示範

課程中包含兩個現場示範。每個示範預留 10 分鐘。

| 示範 | 實驗室 | 檔案 | 展示內容 |
|------|-----|-------|--------------|
| 主管代理程式 | 實驗室 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | 單一託管代理程式；將技術術語轉換為主管摘要 |
| 履歷與職位匹配評估器 | 實驗室 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | 四代理程式協調；評估履歷與職位的匹配度並產生建議 |

### 示範 1：主管代理程式

位於 [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent)的獨立代理程式。可在實驗室 01 前用作 10 分鐘示範。

1. 開啟 [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) 並講解代理程式定義 (系統提示、模型、架構).
2. 按 `F5` 以在本機啟動 **Agent Inspector** 。
3. 貼上 [README](../README.md#see-it-in-action) 中的範例提示，並展示主管摘要回應。
4. 展示 [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) 及 [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) 以說明部署成品。
5. 示範部署流程 (Docker 建置、ACR 推送、建立託管代理程式) 無須等待完成。

### 示範 2：履歷與職位匹配評估器

位於 [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)的四代理程式工作流程。可在實驗室 02 前用作 10 分鐘示範。

1. 開啟 [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) 並展示四個代理程式如何以循序協調方式串連。
2. 按 `F5` 以啟動多代理程式工作流程的 **Agent Inspector** 。
3. 在 Inspector 聊天中貼上一段簡短的職位描述及一份履歷範例。
4. 講解四代理程式流程：履歷剖析器、職位要求擷取器、匹配度評分器及建議撰寫器。
5. 指出每個子代理程式的輸出如何成為下一個代理程式的內容脈絡，並說明交接模式。
6. 展示 [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) 以便與示範 1 的單一代理程式版本比較。

---

## 主持技巧

- **及早說明預期.** 託管代理程式仍處於預覽版－請預先說明區域限制及配額，避免學員在實驗室進行期間才遇到意外。
- **先執行先決條件工作.** 兩個實驗室都附有一個 `Validate prerequisites` VS Code 工作－請學員在編寫任何程式碼前先執行。
- **保持 Agent Inspector 開啟.** 大部分「恍然大悟」的時刻，都是學員看到本機 `/responses` 往返流程運作時。
- **準備一個備用專案.** 如果學員的 Foundry 專案遇到配額限制，請提供預先佈建的專案供部署步驟使用，以免影響全班進度。
- **安排學員兩人一組.** 實驗室 02 (多代理程式) 若學員可與夥伴討論協調流程，完成難度會明顯降低。
- **將文件模組用作檢查點.** 每個實驗室的 `docs/` 資料夾都分為編號模組－可用作自然的停頓點。
- **預先下載 Docker 基礎映像** 至共用實驗室電腦，以避免遇到登錄檔速率限制。

---

## 課程進行期間的疑難排解

| 症狀                                      | 首先嘗試                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector 無法連線               | 確認連接埠 `8088` 可用，且 `Run Agent HTTP Server` 工作正在執行。               |
| 偵錯工具無法附加                     | 檢查連接埠 `5679` 是否可用；如果 `debugpy` 已被佔用，請重新啟動 VS Code。                           |
| `azd up` 發生驗證錯誤               | 執行 `az login` 及 `azd auth login`，並確保已選取正確的租用戶。                              |
| 部署停滯於 ACR 推送                 | 檢查 Docker Desktop 是否正在執行，以及使用者是否具有登錄檔的 `AcrPush` 權限。                              |
| 模型傳回 404 / deployment-not-found     | 中的模型部署名稱 `agent.yaml` 必須與 Foundry 專案中的部署名稱相符。              |
| 託管代理程式停滯於 `Provisioning`         | 確認專案區域 [支援託管代理程式](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) 且配額可用。 |
| 遊樂場傳回 401                       | 從 VS Code 活動列重新驗證 Foundry 擴充功能。                                     |

如需更深入的指引，每個實驗室都附有專屬的 `08-troubleshooting.md` 文件－請將學員引導至該處：

- 實驗室 01： [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- 實驗室 02： [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## 自訂本課程

歡迎按受眾需要調整工作坊。常見的變化包括：

- **後端開發人員受眾:** 多花時間講解 `agent.yaml`、Docker 及 ACR；縮短遊樂場示範。
- **公民開發人員受眾:** 使用 Foundry 擴充功能 UI 建立範本；減少 CLI 步驟。
- **單軌 60 分鐘時段:** 只進行簡介、示範及實驗室 01。
- **僅限工作坊 (沒有投影片) 形式:** 請開啟兩份實驗室 README，並以此作為主要講稿。

如要擴充實驗室內容，請透過 PR 回饋所作的修改，讓其他培訓人員也能受惠。

---

## 其他資源

- [Microsoft Foundry 文件](https://learn.microsoft.com/azure/ai-foundry/)
- [託管代理程式概覽](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [快速入門：部署你的第一個託管代理程式 (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [部署託管代理程式 (操作指南)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## 聯絡方式

如對舉辦本課程有任何疑問，請在 [工作坊儲存庫](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) 上開立 issue，並標記維護者。

| 角色                | 姓名           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| 維護者 / 聯絡方式| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們力求準確，但請注意，自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議尋求專業人工翻譯。我們不對因使用本翻譯而引起的任何誤解或曲解承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->