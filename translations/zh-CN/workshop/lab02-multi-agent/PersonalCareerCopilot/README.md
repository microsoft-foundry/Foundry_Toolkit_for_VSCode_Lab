# PersonalCareerCopilot - 简历 → 职位匹配评估器

一款以工作流为先的多智能体应用，可评估简历与职位描述的匹配程度，并生成个性化学习路线图以弥补差距。

---

## 智能体

| 智能体 | 职责 | 工具 |
|-------|------|-------|
| **ResumeParser** | 从简历文本中提取结构化的技能、经验和认证信息 | - |
| **JobDescriptionAgent** | 提取必需的/优先考虑的技能、经验和认证信息 | - |
| **MatchingAgent** | 比较个人资料与要求 → 匹配度评分 (0-100) 匹配的/缺失的技能 | - |
| **GapAnalyzer** | 使用 Microsoft Learn 资源构建个性化学习路线图 | `search_microsoft_learn_for_plan` (MCP) |

## 工作流

```mermaid
flowchart LR
    UserInput["User Input: Resume + Job Description"] --> ResumeParser
    ResumeParser -- "parsed resume + JD relay" --> JobDescriptionAgent
    JobDescriptionAgent -- "JD requirements + resume relay" --> MatchingAgent
    MatchingAgent -- "fit report + gaps" --> GapAnalyzerMCP["Gap Analyzer +\nMicrosoft Learn MCP"]
    GapAnalyzerMCP --> FinalOutput["Final Output:\nFit Score + Roadmap"]
```

---

## 快速入门

### 1. 设置环境

此文件夹是基于工作流的 Lab 02 脚手架的参考实现。它的 `main.py` 使用现有的提示块以及 `WorkflowBuilder` 来连接这四个智能体。

```powershell
cd workshop\lab02-multi-agent\PersonalCareerCopilot
python -m venv .venv
.\.venv\Scripts\Activate.ps1          # Windows PowerShell
# source .venv/bin/activate            # macOS / Linux
pip install -r requirements.txt
```

### 2. 配置凭据

在此文件夹中创建一个 `.env` 文件：

```powershell
copy .env .env.bak 2>$null; echo $null > .env
```

编辑 `.env`:

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

| 值 | 查找位置 |
|-------|------------------|
| `FOUNDRY_PROJECT_ENDPOINT` | Foundry Toolkit 侧边栏 → 右键单击你的项目 → <strong>复制项目终结点</strong> |
| `AZURE_AI_MODEL_DEPLOYMENT_NAME` | Foundry 侧边栏 → 展开项目 → **模型 + 终结点** → 部署名称 |

### 3. 在本地运行

```powershell
python -m debugpy --listen 127.0.0.1:5679 main.py --port 8088
```

或者使用 VS Code 任务： `Ctrl+Shift+P` → **任务：运行任务** → **运行 Agent HTTP Server**.

如需使用 F5 进行调试，请使用 **调试本地 Agent HTTP Server**.

### 4. 使用 Agent Inspector 测试

打开 Agent Inspector： `Ctrl+Shift+P` → **Foundry Toolkit：打开 Agent Inspector**.

粘贴此测试提示：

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

**预期结果:** 匹配度评分 (0-100)，匹配的/缺失技能，以及包含 Microsoft Learn URL 的个性化学习路线图。

### 5. 部署到 Foundry

`Ctrl+Shift+P` → **Foundry Toolkit：部署托管智能体** → 选择你的项目 → 确认。

---

## 项目结构

```
PersonalCareerCopilot/
├── .env                ← Your credentials (git-ignored)
├── agent.yaml          ← Hosted agent definition (name, resources, env vars)
├── Dockerfile          ← Container image for Foundry deployment
├── main.py             ← 4-agent workflow (instructions, MCP tool, WorkflowBuilder)
└── requirements.txt    ← Python dependencies
```

## 关键文件

### `agent.yaml`

为 Foundry Agent Service 定义托管智能体：
- `kind: hosted` - 作为托管容器运行
- `protocols` - `responses` 协议与 `version: 2.0.0`，并公开 `/responses` HTTP 终结点
- `environment_variables` - `AZURE_AI_MODEL_DEPLOYMENT_NAME` 在此声明； `FOUNDRY_PROJECT_ENDPOINT` 在部署时自动注入

### `main.py`

包含：
- <strong>智能体指令</strong> - 四个 `*_INSTRUCTIONS` 常量，每个智能体各一个
- **MCP 工具** - `search_microsoft_learn_for_plan()` 调用 `https://learn.microsoft.com/api/mcp` 通过 Streamable HTTP
- <strong>智能体创建</strong> - 四个 `Agent()` + `AgentExecutor()` 实例共享一个 `FoundryChatClient`
- <strong>工作流图</strong> - `WorkflowBuilder` 将智能体连接为顺序流水线：ResumeParser → JD Agent → MatchingAgent → GapAnalyzer
- <strong>服务器启动</strong> - `ResponsesHostServer` 在端口 8088 上运行

### `requirements.txt`

| 包 | 用途 |
|---------|----------|
| `agent-framework-foundry` | 核心运行时： `Agent`, `AgentExecutor`, `WorkflowBuilder`, `@tool`, `FoundryChatClient` |
| `agent-framework-foundry-hosting` | `ResponsesHostServer` + Foundry 托管集成 |
| `mcp<2,>=1.24.0` | GapAnalyzer 的 MCP 客户端 (`streamable_http_client`) |
| `debugpy` | Python 调试 (在 VS Code 中按 F5) |

---

## 故障排除

| 问题 | 解决方法 |
|-------|-----|
| `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` 或 `KeyError: 'AZURE_AI_MODEL_DEPLOYMENT_NAME'` | 创建 `.env` 并同时包含 `FOUNDRY_PROJECT_ENDPOINT` 和 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 设置 |
| `ModuleNotFoundError: No module named 'agent_framework'` | 激活 venv 并运行 `pip install -r requirements.txt` |
| 输出中没有 Microsoft Learn URL | 检查到以下地址的网络连接： `https://learn.microsoft.com/api/mcp` |
| 只有 1 张差距卡片 (已截断) | 确认 `GAP_ANALYZER_INSTRUCTIONS` 包含 `CRITICAL:` 块 |
| 端口 8088 已被占用 | 停止其他服务器： `netstat -ano \| findstr :8088` |

有关详细的故障排除信息，请参阅 [模块 8 - 故障排除](../docs/08-troubleshooting.md).

---

**完整操作指南:** [Lab 02 文档](../docs/README.md) · **返回:** [Lab 02 README](../README.md) · [研讨会主页](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免责声明**：
本文件由 AI 翻译服务 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻译完成。尽管我们力求准确，但请注意，自动翻译可能包含错误或不准确之处。原始语言版文件应视为权威来源。对于重要信息，建议使用专业人工翻译。我们对因使用本翻译而产生的任何误解或误释不承担责任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->