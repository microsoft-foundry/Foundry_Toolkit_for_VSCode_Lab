# 如何交付本场课程

感谢您交付本场课程!

交付工作坊之前，请：

1. 完整阅读本文档及其中包含的所有资源。
2. 观看课程交付录制视频和工作坊端到端演练视频。
3. 在自己的计算机上完整完成两个动手实验 <strong>至少一次</strong> 然后再参加活动。
4. 验证您的 Microsoft Foundry 项目、模型部署和配额。
5. 如有任何不清楚之处，请联系维护者。

---

## 文件摘要

| 资源                      | 链接                                                                             | 说明                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| 工作坊幻灯片           | [工作坊幻灯片](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | 本工作坊的演示幻灯片，包含演讲者备注和嵌入式演示视频        |
| 课程交付录制视频    | _由维护者提供_                                               | 工作坊介绍和幻灯片讲解录制视频                                              |
| 工作坊端到端录制视频 | _由维护者提供_                                               | 从学习者视角录制的两个实验端到端演示                              |
| 工作坊文档        | [存储库](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | 源代码存储库、实验 README 和分步模块                                       |
| 实验 01 - 单智能体         | [实验 01](../workshop/lab01-single-agent/README.md)                               | 动手实验：构建、测试并部署 <em>像给高管解释一样说明</em> 托管智能体     |
| 实验 02 - 多智能体工作流 | [实验 02](../workshop/lab02-multi-agent/README.md)                                | 动手实验：构建由 4 个智能体组成的 <em>简历与职位匹配评估器</em> 工作流                     |
| 演示 1：高管智能体             | [Lab01 智能体](../../../workshop/lab01-single-agent/agent)                                              | 实验 01 演示：将技术术语转化为高管摘要                          |
| 演示 2：简历与职位匹配评估器 | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | 实验 02 演示：对简历与职位的匹配度评分并生成建议的 4 智能体工作流     |

> **培训师须知:** 录制视频发布后，我们会补充幻灯片和视频链接。在此之前，请联系维护者 (参见 [联系人](#contacts)) 获取最新资源。

---

## 开始

本工作坊将教开发者如何构建、测试并部署 AI 智能体到 **Microsoft Foundry Agent Service** 作为 <strong>托管智能体</strong> 完全通过 VS Code，使用 **Microsoft Foundry Toolkit** 扩展。

工作坊分为多个部分，包括幻灯片、 **2 个现场演示**, 以及 **2 个动手实验**.

### 时间安排

#### 完整课程 (约 2 小时)

| 时间            | 说明                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | 介绍：托管智能体、Foundry Agent Service 和工具包         |
| 10:00 - 20:00   | 演示：高管智能体端到端演示                                     |
| 20:00 - 60:00   | 实验 01 - 单智能体 (构建、本地测试、部署、游乐场)     |
| 60:00 - 110:00  | 实验 02 - 多智能体工作流 (简历与职位匹配评估器)         |
| 110:00 - 120:00 | 总结、问答和后续学习资源                       |

#### 精简课程 (约 75 分钟)

| 时间          | 说明                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | 介绍和概述                                           |
| 10:00 - 20:00 | 演示：高管智能体                                        |
| 20:00 - 70:00 | 仅实验 01 (引导参与者将实验 02 作为自定进度的学习内容)        |
| 70:00 - 75:00 | 总结和问答                                              |

### 准备

| 资源                       | 链接                                                                                          | 说明                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| 工作坊文档         | [存储库](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | 工作坊文档和源代码                 |
| 实验 01 说明            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | 动手实验：单个托管智能体                 |
| 实验 02 说明            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | 动手实验：多智能体工作流                |
| 先决条件清单        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | 所需工具、帐户和 Azure 访问权限        |
| 托管智能体快速入门 (azd) | [了解](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | 使用以下官方快速入门部署托管智能体 `azd` |
| 托管智能体区域可用性 | [了解](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | 托管智能体支持的区域 (预览版)     |

### 培训师先决条件

交付课程之前，请确保您已具备：

- 一个 **Azure 订阅** 并有权创建资源 (对某个资源组拥有所有者或参与者权限).
- 能够访问 **Microsoft Foundry 项目** 且该项目位于 [支持托管智能体的区域](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- 项目中有 **gpt-4.1** (或 **gpt-4.1-mini**) 的配额。
- 已安装以下工具：
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Microsoft Foundry Toolkit 扩展](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (可选)
  - Python 3.12 或更高版本

至少运行一次 [托管智能体快速入门 `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) 再交付课程，这样您就有一个可用作参考的正常 Foundry 项目、模型部署和 Azure Container Registry，以便在学习者遇到问题时提供帮助。

---

## 幻灯片讲解

幻灯片内容与实验流程一致。以下是各部分建议的讲解要点：

| 部分                     | 核心信息                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| 标题和议程            | 将工作坊定位为 *从 VS Code 到 Foundry* 无需在门户之间切换。                                |
| 为什么要使用托管智能体？          | 托管运行时、基于 ACR 的部署、兼容 OpenAI 的 `/responses` API，并限定在 Foundry 项目范围内。        |
| 架构图        | 介绍 [README 架构](../README.md#architecture)：脚手架、Inspector、ACR、Agent Service。   |
| 托管智能体剖析   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` ——各文件的作用。                              |
| 现场演示：高管智能体  | 切换到 VS Code 并运行 [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) 完整演示 (参见 [演示 1](#demo-1-executive-agent)). |
| 现场演示：简历与职位匹配评估器 | 切换到 VS Code 并运行 [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) 4 智能体演示 (参见 [演示 2](#demo-2-resume-to-job-fit-evaluator)). |
| 实验 01 简介                | 交由学习者操作。指向 [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| 多智能体模式        | 顺序、并发和交接——在实验 02 开始之前预先介绍。                                           |
| 实验 02 简介                | 交由学习者操作。指向 [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| 总结和资源       | 后续学习链接见 [其他资源](#additional-resources) 部分。                      |

---

## 演示

课程中包含两个现场演示。每个演示安排 10 分钟。

| 演示 | 实验 | 文件 | 演示内容 |
|------|-----|-------|--------------|
| 高管智能体 | 实验 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | 单个托管智能体；将技术术语转化为高管摘要 |
| 简历与职位匹配评估器 | 实验 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | 4 智能体编排；对简历与职位的匹配度评分并生成建议 |

### 演示 1：高管智能体

一个独立智能体，位于 [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent)。将此作为实验 01 之前的 10 分钟演示。

1. 打开 [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) 并讲解智能体定义 (系统提示、模型、框架).
2. 按 `F5` 以在本地启动 **Agent Inspector** 。
3. 粘贴来自 [README](../README.md#see-it-in-action) 的示例提示，并展示生成的高管摘要。
4. 展示 [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) 和 [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) 以说明部署工件。
5. 演示部署流程 (Docker 构建、推送到 ACR、创建托管智能体) 无需等待流程完成。

### 演示 2：简历与职位匹配评估器

一个 4 智能体工作流，位于 [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)。将此作为实验 02 之前的 10 分钟演示。

1. 打开 [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) 并展示四个智能体如何通过顺序编排连接在一起。
2. 按 `F5` 以启动多智能体工作流的 **Agent Inspector** 。
3. 在 Inspector 聊天中粘贴一段简短的职位描述和一份简历样例。
4. 讲解四智能体流水线：简历解析器、职位要求提取器、匹配度评分器和建议撰写器。
5. 指出每个子智能体的输出如何成为下一个智能体的上下文，并强调交接模式。
6. 展示 [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) 以便与演示 1 中的单智能体版本进行比较。

---

## 交付提示

- **尽早明确预期.** 托管智能体目前处于预览阶段——提前说明区域限制和配额，避免参与者在实验过程中措手不及。
- **先运行先决条件任务.** 两个实验都包含一个 `Validate prerequisites` VS Code 任务——让参与者在编写任何代码之前先运行它。
- **保持 Agent Inspector 界面可见.** 大多数“恍然大悟”的时刻都发生在学习者看到本地 `/responses` 往返过程清晰呈现时。
- **准备一个备用项目.** 如果学习者的 Foundry 项目遇到配额限制，请分享一个预先配置好的项目用于部署步骤，不要因此耽误所有人。
- **让参与者结对.** 实验 02 (多智能体) 让学习者与搭档一起讨论编排流程，能显著降低难度。
- **将文档模块用作检查点.** 每个实验的 `docs/` 文件夹都分成带编号的模块——可将其用作自然的暂停点。
- **预先拉取基础 Docker 映像** 到共享实验计算机上，以避免注册表速率限制。

---

## 交付过程中的故障排除

| 症状                                      | 首先尝试                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector 无法连接               | 确认端口 `8088` 未被占用，并且 `Run Agent HTTP Server` 任务正在运行。               |
| 调试器无法附加                     | 检查端口 `5679` 是否空闲；如果 `debugpy` 已被占用，请重启 VS Code。                           |
| `azd up` 因身份验证错误而失败               | 运行 `az login` 和 `azd auth login`，并确保选择了正确的租户。                              |
| 部署卡在推送到 ACR 阶段                 | 检查 Docker Desktop 是否正在运行，以及用户是否拥有注册表的 `AcrPush` 权限。                              |
| 模型返回 404 / 找不到部署     | 中指定的模型部署名称 `agent.yaml` 必须与 Foundry 项目中的部署名称一致。              |
| 托管智能体卡在 `Provisioning`         | 请确认项目所在区域 [支持托管智能体](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) 且有可用配额。 |
| 游乐场返回 401                       | 从 VS Code 活动栏重新验证 Foundry 扩展。                                     |

如需更深入的指导，每个实验都附有自己的 `08-troubleshooting.md` 文档——请将学习者引导至相应文档：

- 实验 01： [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- 实验 02： [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## 自定义本场课程

欢迎根据受众情况调整工作坊。常见变体包括：

- **面向后端开发者:** 多花些时间讲解 `agent.yaml`、Docker 和 ACR；缩短游乐场演示。
- **面向公民开发者:** 在 Foundry 扩展 UI 中完成脚手架创建；减少 CLI 操作步骤。
- **单场 60 分钟课程:** 仅交付介绍、演示和实验 01。
- **仅限工作坊 (无幻灯片) 形式:** 打开两个实验室 README，并将它们用作主要讲稿。

如果您扩展了实验内容，请通过 PR 回馈更改，以便其他培训师也能受益。

---

## 其他资源

- [Microsoft Foundry 文档](https://learn.microsoft.com/azure/ai-foundry/)
- [托管代理概述](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [快速入门：部署您的第一个托管代理 (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [部署托管代理 (操作指南)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [适用于 VS Code 的 Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## 联系方式

如果您对如何开展本次课程有疑问，请在 [工作坊代码库](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) 上提出问题并标记维护者。

| 角色                | 姓名           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| 维护者 / 联系方式| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免责声明**：
本文件由 AI 翻译服务 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻译完成。尽管我们力求准确，但请注意，自动翻译可能包含错误或不准确之处。原始语言版文件应视为权威来源。对于重要信息，建议使用专业人工翻译。我们对因使用本翻译而产生的任何误解或误释不承担责任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->