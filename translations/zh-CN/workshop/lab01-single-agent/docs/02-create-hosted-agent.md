# 模块 2 - 创建新的托管代理

⏱️ ~5 分钟

在本模块中，您将使用 Foundry Toolkit 来 <strong>搭建托管代理项目的脚手架</strong>. 脚手架会生成完整的项目结构—— `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`以及 VS Code 调试配置——让您可以专注于自定义代理的行为。

> **关键概念:** 本实验中的 `agent/` 文件夹是 Foundry Toolkit 生成内容的示例。您无需从头编写这些文件。

### 脚手架向导流程

```mermaid
flowchart LR
    A["Command Palette:
    Create new Hosted Agent"] --> B["Language:
    Python"]
    B --> C["Framework:
    Agent Framework"]
    C --> D["API type:
    Response API"]
    D --> E["Template:
    Basic"]
    E --> F["Workspace folder
    & agent name"]
    F --> G["Generated project"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#7B68EE,color:#fff
    style E fill:#7B68EE,color:#fff
    style F fill:#7B68EE,color:#fff
    style G fill:#27AE60,color:#fff
```

---

## 第 1 步：打开“创建托管代理”向导

1. 按 `Ctrl+Shift+P` 以打开 <strong>命令面板</strong>.
2. 输入： **Foundry Toolkit: Create new Hosted Agent** 并选择它。

> **替代方法：通过 Foundry Portal 创建**
> 如果您更喜欢使用浏览器，可以在 [https://ai.azure.com](https://ai.azure.com)。项目预配完成后，返回 VS Code，并使用 **Foundry Toolkit** 侧边栏连接到该项目。

> **替代方法:** 在 Foundry Toolkit 侧边栏中，将鼠标悬停在 <strong>代理</strong> （位于您的项目下），点击 **+** 图标，然后选择 <strong>使用模板在代码中创建</strong>.

## 第 2 步：选择设置

![从示例创建托管代理 -“代理详细信息”选项卡，显示语言、框架、协议和模板筛选器](../../../../../translated_images/zh-CN/02-hosted-agents-sample.0aabd1638936c591.webp)

1. 在左侧导航栏的/选项部分中，选择以下内容：

| 菜单 | 选择项 | 备注 |
|--------|-----------|-------|
| <strong>语言</strong> | Python | C# 也受支持 |
| <strong>框架</strong> | Agent Framework | 使用 Agent Framework SDK 的简单起点 |
| **API 类型** | Response API | `POST /responses` - 对话式，由平台管理历史记录 |
| <strong>模板</strong> | 基本 | 使用 Agent Framework SDK 的简单起点 |

2. 选择后，点击 <strong>下一步</strong>

![创建托管代理 -“创建”选项卡，显示工作区文件夹、文件夹名称和环境设置选项](../../../../../translated_images/zh-CN/02-create-hosted-agents.9f10b6a566df3053.webp)

3. 在下一个窗口中，选择以下内容：

| 菜单 | 选择项 | 备注 |
|--------|-----------|-------|
| <strong>工作区文件夹</strong> | 选择目标文件夹 | 例如， `/workspace/Foundry_Toolkit_for_VSCode_Lab/` 或此仓库中的子文件夹 |
| <strong>代理名称</strong> | 输入名称 | 例如， `executive-summary-agent` |
| <strong>环境设置</strong> | 暂时跳过设置 |  |

点击 <strong>创建</strong> 以创建代理。系统会创建一个以托管代理名称命名的新文件夹。

## 第 3 步：检查生成的项目

脚手架搭建完成后，请确认资源管理器中能看到以下文件 (`Ctrl+Shift+E`):

```
📂 executive-summary-agent/
├── .env                ← Environment variables (placeholders)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Agent entry point (your main code)
└── requirements.txt    ← Python dependencies
```

### 关键文件说明

| 文件 | 用途 |
|------|---------|
| `agent.yaml` | 将代理声明为 `kind: hosted`，映射环境变量，并定义 `/responses` 协议 |
| `main.py` | 创建一个 `FoundryChatClient` → 将其包装在一个 `Agent` 中，并添加指令 → 通过 `ResponsesHostServer` 在端口 8088 上提供服务 |
| `Dockerfile` | 使用 `python:3.12-slim`，安装依赖项，公开端口 8088，并运行 `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **重要:** 直接在 VS Code 中打开生成脚手架的代理文件夹 (（ `agent/` 文件夹本身）) 这样 `.vscode/launch.json` 和 `tasks.json` 才能正常用于 F5 调试。

---

### ✅ 检查点

- [ ] 已创建包含所有预期文件的脚手架项目
- [ ] `agent.yaml` 显示 `kind: hosted` 和 `protocol: responses`
- [ ] `main.py` 导入 `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] 代理文件夹已在 VS Code 中作为工作区根目录打开

---

**上一部分:** [01 - 设置](01-setup.md) · **下一部分:** [03 - 配置与编码 →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免责声明**：
本文件由 AI 翻译服务 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻译完成。尽管我们力求准确，但请注意，自动翻译可能包含错误或不准确之处。原始语言版文件应视为权威来源。对于重要信息，建议使用专业人工翻译。我们对因使用本翻译而产生的任何误解或误释不承担责任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->