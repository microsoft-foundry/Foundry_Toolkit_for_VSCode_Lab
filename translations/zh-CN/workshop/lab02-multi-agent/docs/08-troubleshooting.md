# 模块 8 - 故障排除

本模块介绍多智能体工作流中特有的常见错误、修复方法和调试策略。

## 智能体输出问题

### GapAnalyzer 提示“我仍然没有收到匹配报告”

**症状:** GapAnalyzer 的回复要求你粘贴一份包含“Missing Skills”和“Certification Gaps”的匹配报告。即使你同时提交了简历和职位描述，也会出现这种情况。

**原因:** JD 文本没有传递给下游的 JD Agent。对于 `context_mode="last_agent"`, `resume_executor` 而言，它是唯一能看到用户原始消息的执行器。如果 `RESUME_PARSER_INSTRUCTIONS` 没有在其输出中包含 JD 文本，JD Agent 就没有 JD 可供解析，MatchingAgent 无法计算匹配分数，而 GapAnalyzer 收到的输入也毫无意义。

**诊断:**

在服务器日志中查找 MatchingAgent 的跟踪记录。如果其中包含：
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
说明传递内容缺失或传递过程出错。

**修复:** 确认 `RESUME_PARSER_INSTRUCTIONS` 中的 `main.py` 包含一个 `[JOB DESCRIPTION PASS-THROUGH]` 部分和以下规则：
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
还要确认 `JOB_DESCRIPTION_INSTRUCTIONS` 包含一条 `[PARSED RESUME PASS-THROUGH]` 中继规则：
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
如果任一指令块是脚手架向导生成的占位内容，请将其替换为 [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent 输出“无法计算匹配分数 - 未提供 JD”

这与上述问题的根本原因相同。MatchingAgent 收到了 JD Agent 的输出，但 `[PARSED RESUME PASS-THROUGH]` 部分缺失或为空，因此无法比较两个档案。请确认：
1. `JOB_DESCRIPTION_INSTRUCTIONS` 包含中继规则： `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` 要求智能体查找 `[JD REQUIREMENTS]` 和 `[PARSED RESUME PASS-THROUGH]` 部分。

将这两个指令块都替换为 [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### 回复出现两次

**症状:** GapAnalyzer 的输出 (或整个管线的输出) 在 Agent Inspector 的回复中出现了两次。

**原因:** `WorkflowBuilder` 对传入边采用 OR 语义——下游执行器会在 <strong>任一</strong> 前置节点完成后立即触发。如果 `matching_executor` 有两条传入边 (一条来自 `resume_executor` 另一条来自 `jd_executor`)，它就会触发两次：一次是在 ResumeParser 完成时，另一次是在 JD Agent 完成时。随后 GapAnalyzer 也会运行两次。

**修复:** 确保 `WorkflowBuilder` 图是严格顺序执行的管线，不存在扇入：

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

如果有多余的 `.add_edge(resume_executor, matching_executor)` 行，请将其删除。JD Agent 输出中的 `[PARSED RESUME PASS-THROUGH]` 中继内容已经让 MatchingAgent 能够访问简历。

---

## 环境和配置问题

### 缺少或错误的 `.env` 值

该 `.env` 文件必须位于 `PersonalCareerCopilot/` 目录中 (与……同一层级 `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

预期 `.env` 内容：

**路径 A - Foundry 云:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**路径 B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> 两种路径都使用 `FOUNDRY_PROJECT_ENDPOINT`。该值有所不同：云端使用 `https://` Foundry 端点；本地使用 `http://localhost:5273/v1`。运行 `foundry model list` 以确认路径 B 对应的确切模型别名。

> **查找你的 `FOUNDRY_PROJECT_ENDPOINT`:** 
- 在 VS Code 中打开 **Foundry Toolkit** 侧边栏 → 右键单击你的项目 → <strong>复制项目端点</strong>. 
- 或者前往 [Azure 门户](https://portal.azure.com) → 你的 Foundry 项目 → <strong>概述</strong> → <strong>项目端点</strong>.

> **查找你的 `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** 在 Foundry Toolkit 侧边栏中，展开你的项目 → <strong>模型</strong> → 找到已部署的模型名称 (例如， `gpt-4.1-mini`).

### 环境变量优先级

`main.py` 使用 `load_dotenv(override=True)`，这意味着：

| 优先级 | 来源 | 两者都设置时采用哪个值？ |
|----------|--------|------------------------|
| 1 (最高) | `.env` 文件 | 是 |
| 2 | Shell / 容器环境变量 | 当……中不存在相同的键时使用 `.env` |

在本地开发中，这使得 `.env` 成为唯一可信来源 (编辑 `.env` 会立即影响运行结果)。在托管部署中，Foundry 会在容器级别注入环境变量；由于此实验室设置的已部署映像不包含 `.env` ，因此会使用注入到容器中的值。

---

## 版本兼容性

### 软件包版本矩阵

多智能体工作流需要特定的软件包版本。版本不匹配会导致运行时错误。

| 软件包 | 所需版本 | 检查命令 |
|---------|-----------------|---------------|
| `agent-framework-foundry` | 最新 | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | 最新 | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | 最新 | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### 常见版本错误

**`ImportError: cannot import name 'WorkflowBuilder' from 'agent_framework'`**

```powershell
# Fix: reinstall agent-framework-foundry
pip install agent-framework-foundry agent-framework-foundry-hosting
```

**`AttributeError: module 'mcp.client' has no attribute 'streamable_http'`**

```powershell
# Fix: upgrade mcp package
pip install mcp --upgrade
```

### 一次性验证所有版本

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

预期输出：

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## 部署问题

### 部署后容器无法启动

1. **检查容器日志:**
   - 打开 **Foundry Toolkit** 侧边栏 → 在你的项目下，单击 <strong>智能体</strong> → <strong>托管智能体</strong> 选项卡 → 单击你的智能体。检查 <strong>状态</strong> 选项卡中的 <strong>详细信息</strong> 选项卡，然后打开 <strong>操场</strong> 选项卡，并使用 <strong>日志</strong> 选项卡，在 <strong>会话详细信息</strong> 面板中查看容器的输出。
   - 查找 Python 堆栈跟踪或缺少模块的错误。

2. **常见的容器启动失败问题:**

   | 日志中的错误 | 原因 | 修复 |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` 缺少某个软件包 | 添加该软件包，然后重新部署 |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` 或 `.env` 未设置环境变量 | 更新 `agent.yaml` → `environment_variables` 部分 (托管) 或 `.env` (本地) |
   | `azure.identity.CredentialUnavailableError` | 未配置托管标识 | Foundry 会自动设置此项——请确保通过扩展进行部署 |
   | `OSError: port 8088 already in use` | Dockerfile 暴露了错误的端口或发生端口冲突 | 在 Dockerfile 中验证 `EXPOSE 8088` 并确认 `CMD ["python", "main.py"]` |
   | 容器以代码 1 退出 | 中的未处理异常 `main()` | 先在本地测试 ([模块 5](05-test-locally.md)) 以便在部署前捕获错误 |

3. **修复后重新部署:**
   - `Ctrl+Shift+P` → **Foundry Toolkit：部署托管智能体** → 选择同一个智能体 → 部署新版本。

### 部署耗时过长

多智能体容器启动时间较长，因为它们会在启动时创建 4 个智能体实例。正常启动时间：

| 阶段 | 预计耗时 |
|-------|------------------|
| 容器映像构建 | 1-3 分钟 |
| 将映像推送到 ACR | 30-60 秒 |
| 容器启动 (单个智能体) | 15-30 秒 |
| 容器启动 (多智能体) | 30-120 秒 |
| 智能体在 Playground 中可用 | 显示“Started”后 1-2 分钟 |

> 如果“Pending”状态持续超过 5 分钟，请检查容器日志中是否有错误。

---

## RBAC 和权限问题

### `403 Forbidden` 或 `AuthorizationFailed`

你需要在 Foundry 项目中拥有 **[Foundry 用户](https://aka.ms/foundry-ext-project-role)** 角色 (此前名为 **Azure AI 用户** - 角色 ID 未变):

1. 前往 [Azure 门户](https://portal.azure.com) → 你的 Foundry <strong>项目</strong> 资源。
2. 单击 **访问控制 (IAM)** → <strong>角色分配</strong>.
3. 搜索你的姓名 → 确认 **Foundry 用户** (或旧标签 **Azure AI 用户**) 已列出。
4. 如果缺少： <strong>添加</strong> → <strong>添加角色分配</strong> → 搜索 **Foundry 用户** → 将其分配给你的帐户。

有关详细信息，请参阅 [Microsoft Foundry 的 RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) 文档。

### 无法访问模型部署

如果智能体返回与模型相关的错误：

1. 验证模型是否已部署：Foundry 侧边栏 → 展开项目 → <strong>模型</strong> → 检查是否有 `gpt-4.1-mini` (或你的模型) 且状态为 **Succeeded**.
2. 验证部署名称是否匹配：比较 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 在 `.env` (或 `agent.yaml`) 中的名称与侧边栏中的实际部署名称。
3. 如果部署已过期 (免费层)：从 [模型目录](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit：打开模型目录**).

---

## Foundry Local 问题 (路径 B)

### Foundry Local 服务未运行

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| 症状 | 原因 | 修复 |
|---------|-------|-----|
| 运行状况检查返回 `503` | 服务尚未启动 | `foundry local start` 或单击 <strong>启动</strong> 在 Foundry Toolkit 侧边栏中 |
| 运行状况检查超时 | 模型仍在加载 | 启动后等待 30–60 秒；较大的模型需要更长时间 |
| `StatusCode: 404` 上 `/v1/health` | 端口错误 | 默认值为 `5273`。检查 `foundry local status` 以确认实际端口 |
| 资源不足 | Foundry Local 需要 ~4 GB 可用 RAM | 关闭其他应用程序 |
| 模型下载失败 | 磁盘空间不足 | 模型大小为 2–8 GB。释放一些空间，然后 `foundry model pull <name>` |

### 模型名称不匹配

```powershell
# List downloaded models and their exact aliases
foundry model list
```

设置 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 在 `.env` 中，使用显示的确切别名 (例如， `phi-4-mini`，而不是 `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` 本地运行时 (路径 B)

实验室中的 `main.py` 使用 `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`。Foundry Local 要求此变量指向本地服务—— <strong>而不是</strong> `AZURE_AI_PROJECT_ENDPOINT`。确保你的 `.env` 包含：

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP 工具仍会发出外部请求 (路径 B)

这是预期行为。 `search_microsoft_learn_for_plan` 工具会从 `https://learn.microsoft.com/api/mcp`. **中获取学习资源。只有技能名称查询** 会通过网络传输——简历和 JD 文本完全在你的设备上处理，不会被传输。如果需要完全离线运行，请在工具中添加一个 `try/except` 回退方案，在端点不可访问时返回静态 `learn.microsoft.com` URL。

---

## 获取帮助

如果尝试上述修复后仍无法解决：

1. <strong>检查服务器日志</strong> - 大多数错误都会在终端中生成 Python 堆栈跟踪。请阅读完整的跟踪信息。
2. <strong>搜索错误消息</strong> - 复制错误文本并在以下位置搜索： [Microsoft Q&A 上的 Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. <strong>提交问题</strong> - 在 [研讨会存储库](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) 中提交问题，并附上：
   - 错误消息或屏幕截图
   - 你的软件包版本 (`pip list | Select-String "agent-framework"`)
   - 你的 Python 版本 (`python --version`)
   - 问题发生在本地还是部署后

---

### 检查点

- [ ] 你知道如何检查和修复 `.env` 配置问题
- [ ] 你可以验证软件包版本是否符合所需矩阵
- [ ] 你知道如何检查容器日志以排查部署失败
- [ ] 你可以在 Azure 门户中验证 RBAC 角色

---

**上一页:** [07 - 在 Playground 中验证](07-verify-in-playground.md) · **下一页:** [09 - 总结 →](09-summary.md) · **主页:** [实验室 02 README](../README.md) · [研讨会主页](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免责声明**：
本文件由 AI 翻译服务 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻译完成。尽管我们力求准确，但请注意，自动翻译可能包含错误或不准确之处。原始语言版文件应视为权威来源。对于重要信息，建议使用专业人工翻译。我们对因使用本翻译而产生的任何误解或误释不承担责任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->