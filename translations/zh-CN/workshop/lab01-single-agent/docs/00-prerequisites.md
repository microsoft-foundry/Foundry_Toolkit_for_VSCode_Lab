# 模块 0 - 简介

⏱️ ~10 分钟

> [!WARNING]
> **预览版与限制:** [托管代理](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) 目前处于 <strong>公开预览阶段</strong> - 不建议用于生产工作负载。请注意以下事项：
> - <strong>支持的区域有限</strong> - 请在创建资源前查看 [区域可用性](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) 。如果选择了不受支持的区域，部署将失败。
> - 该 `agent-framework-foundry-hosting` 包为预发行版 - 不同版本之间的 API 可能会发生变化。
> - 规模限制：托管代理支持 0–5 个副本 (包括缩容到零).
> - 随着服务逐步迈向正式发布 (GA)，本研讨会中介绍的某些功能可能会发生变化。

## 你将构建的内容

在本研讨会中，你将构建一个 **"像向高管解释一样"** 代理——一个托管 AI 代理，可将复杂的技术更新改写成通俗易懂的高管摘要。

```mermaid
flowchart LR
    A["🧑‍💻 You send a\ntechnical update"] --> B["🤖 Executive Summary\nAgent"]
    B --> C["📝 Plain-English\nexecutive summary"]
```

**该代理使用:**
- **Microsoft Agent Framework** - 实现代理逻辑和结构
- **适用于 VS Code 的 Foundry Toolkit** - 用于搭建脚手架、在本地测试并进行部署
- **一个 AI 模型** (例如， `gpt-4.1-mini/gpt-5-mini`) - 用于生成摘要

完成本实验后，你将拥有一个可运行的代理，可以通过 Agent Inspector 在本地进行测试，也可以选择将其部署到云端。

---

## 什么是托管代理？

一个 <strong>托管代理</strong> 是在 Microsoft Foundry 中作为托管服务运行的 AI 代理。你无需管理自己的基础设施，只需将代理代码打包到容器中，Foundry 就会负责扩缩、托管，并通过标准 HTTP 终结点提供服务。

| 概念 | 含义 |
|---------|--------------|
| <strong>代理</strong> | 你的 Python 代码，用于接收用户消息、调用 AI 模型并返回结构化响应 |
| <strong>托管</strong> | Foundry 会为你运行容器——无需 VM、无需 Kubernetes，也无需管理基础设施 |
| **Responses 协议** | 标准 HTTP API (`POST /responses`) 任何客户端都可以调用它与代理交互 |
| **Agent Inspector** | 本地测试 UI (内置于 Foundry Toolkit 中) 可让你在部署前与代理聊天 |

在本研讨会中，你将从零开始构建一个完全托管的代理；如果愿意，也可以只进行本地测试。

---

## 选择你的路径

> ⚠️ **继续之前选择一条路径.** 你的选择决定要安装哪些工具以及适用哪些模块。如果之后获得了订阅，你可以从路径 B 切换到路径 A。

<details open>
<summary><strong>🅰️ 路径 A - Azure 云 (需要 Azure 订阅)</strong></summary>

| | 详情 |
|---|---|
| **适用对象?** | 你拥有有效的 Azure 订阅，并且可以创建 Foundry 资源 |
| <strong>模型</strong> | 通过 Foundry 使用 Azure OpenAI (例如， `gpt-4.1-mini/gpt-5-mini`) |
| <strong>涵盖的模块</strong> | 所有模块 (00–07) |
| **部署到云端?** | ✅ 是 - 完整的端到端部署 |

</details>

<details open>
<summary><strong>🅱️ 路径 B - 本地 / 免费层 (无需 Azure 订阅)</strong></summary>

| | 详情 |
|---|---|
| **适用对象?** | MVP、学生或任何无法访问 Azure 的人 |
| <strong>模型</strong> | **Foundry Local** (免费，可在你的计算机上运行) |
| <strong>涵盖的模块</strong> | 模块 00–04 (跳过部署和云端验证) |
| **部署到云端?** | ❌ 否 - 仅通过 Agent Inspector 进行本地测试 |

</details>

---

## 所有路径：所需工具

安装以下每个工具。安装后，运行检查命令以验证工具是否正常工作。

| # | 工具 | 版本 | 安装 | 验证 (预期输出) |
|---|------|---------|---------|---------------------------|
| 1 | **Visual Studio Code** | 最新 | [code.visualstudio.com](https://code.visualstudio.com/) | 打开时没有错误 |
| 2 | **Python** | 3.12 或更高版本| [python.org/下载](https://www.python.org/downloads/) | `python --version` $\rightarrow$ `Python 3.12.x` |
| 3 | **适用于 VS Code 的 Foundry Toolkit** | 最新 | 扩展 ID： `ms-windows-ai-studio.windows-ai-studio` | 活动栏中显示 Foundry 图标 |
| 4 | **适用于 VS Code 的 Python 扩展** | 最新 | 扩展 ID： `ms-python.python` | 已安装，显示在“扩展”面板中 |

> [!TIP]
> **安装专业提示:**
> - **Python PATH (Windows):** 务必选择 **"Add Python to PATH"** 此选项位于 Python 安装程序的第一个屏幕中。否则， `python` 将无法在终端中识别。
> - **多个 Python 版本:** 如果同时安装了 Python 3.10 和 3.12，请使用 `python3.12 -m venv .venv` 以确保虚拟环境使用正确的版本。
> - **Docker WSL 2 (Windows):** 安装 Docker Desktop 时，请确保选择了 **WSL 2 后端** 。使用 Hyper-V 的 Docker 速度较慢，并且可能会导致 Foundry 容器构建出现问题。
> - **Docker 无法启动?** 启动 Docker Desktop 后等待 30–60 秒。运行 `docker info` - 如果看到“无法连接到 Docker 守护进程”，说明 Docker 仍在初始化。
> - **VS Code 扩展未加载?** 安装扩展后，重新加载窗口： `Ctrl+Shift+P` → `Developer: Reload Window`.

> **Windows 用户:** 请在安装 Python 时 **"Add Python to PATH"** 。



**下一步:** [01 - 设置 →](01-setup.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免责声明**：
本文件由 AI 翻译服务 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻译完成。尽管我们力求准确，但请注意，自动翻译可能包含错误或不准确之处。原始语言版文件应视为权威来源。对于重要信息，建议使用专业人工翻译。我们对因使用本翻译而产生的任何误解或误释不承担责任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->