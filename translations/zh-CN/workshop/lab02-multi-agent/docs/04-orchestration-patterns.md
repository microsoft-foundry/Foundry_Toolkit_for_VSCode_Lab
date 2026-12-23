# 模块 4 - 编排模式

⏱️ ~约 10 分钟

在本模块中，你将探索 Resume Job Fit Evaluator 中使用的编排模式，并学习如何读取、修改和扩展工作流图。理解这些模式对于调试数据流问题以及构建自己的 [多智能体工作流](https://learn.microsoft.com/agent-framework/workflows/).

---

## 模式 1：顺序链

工作流中的基础模式是 <strong>顺序链</strong> ——每个智能体的输出都会直接传递给下一个智能体。

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

在代码中，每个 `add_edge()` 调用都会在链中创建一个步骤：

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **为什么采用顺序执行，而不是扇出/扇入?** `WorkflowBuilder` 使用 <strong>或语义</strong> 处理入边：下游执行器会在 <strong>任意一个</strong> 前置节点完成后立即触发。如果 `matching_executor` 有两条入边 (分别来自 `resume_executor` 和 `jd_executor`)，它就会触发两次——一次是在 ResumeParser 完成时，另一次是在 JD Agent 完成时——导致 GapAnalyzer 也运行两次，输出也出现两次。顺序流水线完全避免了这种情况。

## 模式 2：内容传递

由于 `context_mode="last_agent"` 意味着每个执行器只能看到其 <strong>直接前置节点的输出</strong>, 因此，顺序链中的智能体必须明确传递下游智能体所需的任何数据。

在此工作流中：
- **ResumeParser** 会将 JD 原文复制到 `[JOB DESCRIPTION PASS-THROUGH]` (中，以便 JD Agent 找到它).
- **JD Agent** 会将 `[PARSED RESUME]` 原文复制到 `[PARSED RESUME PASS-THROUGH]` (中，以便 MatchingAgent 比较两份档案).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

每个传递部分都必须 <strong>原样复制</strong> ——概括或转述会导致依赖该内容的下游智能体无法正常工作。

---

## 完整图

结合顺序链和内容传递这两种模式，即可构成完整的工作流：

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

在本地运行智能体时，Agent Inspector 会显示相同的图结构。请参阅 [模块 5 - 本地测试](05-test-locally.md) 查看截图。

---

## 阅读 WorkflowBuilder 代码

工作流图是在 `main()` 函数中构建的，位于 [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py)中。这三个 `add_edge()` 调用构建了顺序流水线：

| # | 边 | 作用 |
|---|------|--------|
| 1 | `resume_executor → jd_executor` | JD Agent 接收 `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgent 接收 `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzer 接收适配度报告和差距列表 |

---

## 修改图

### 添加新智能体

要添加第五个智能体 (例如，在 GapAnalyzer 之后添加一个 **InterviewPrepAgent** 智能体):

1. 定义一个 `INTERVIEW_PREP_INSTRUCTIONS` 常量。
2. 创建 `Agent` + `AgentExecutor` 对象 (，采用与现有四个对象相同的模式).
3. 将 `.add_edge(gap_executor, interview_exec)` 添加到 `WorkflowBuilder`.
4. 更新 `output_executors=[interview_exec]`.

> **重要:** `start_executor` 是唯一接收原始用户输入的智能体。其他所有智能体都接收来自上游边的输出。

---

## 常见的图错误

| 错误 | 症状 | 修复方法 |
|---------|---------|-----|
| 缺少指向 `output_executors` | 智能体运行，但输出为空 | 确保从 `start_executor` 到中的每个智能体都有一条路径 `output_executors` |
| 循环依赖 | 无限循环或超时 | 检查是否有智能体向上游智能体反馈 |
| 位于 `output_executors` 中的智能体没有入边 | 输出为空 | 至少添加一个 `add_edge(source, that_agent)` |
| 多个 `output_executors` 但没有扇入 | 输出只包含一个智能体的响应 | 使用一个汇总结果的输出智能体，或接受多个输出 |
| 缺少 `start_executor` | `ValueError` 在构建时 | 始终指定 `start_executor` 在 `WorkflowBuilder()` |

---

## 调试图

### 使用 Agent Inspector

1. 按 F5 在本地启动智能体。
2. 打开 Agent Inspector (`Ctrl+Shift+P` → **Foundry Toolkit：打开 Agent Inspector**).
3. 发送测试消息。
4. 在 Inspector 的响应面板中，查找 <strong>流式输出</strong> ——它会依次显示每个智能体的贡献。


### 使用日志记录

在 `main.py` 中添加日志记录以跟踪数据流：

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

服务器日志会显示智能体执行顺序和 MCP 工具调用：

```
INFO:agent_framework:Executing agent: ResumeParser
INFO:agent_framework:Executing agent: JobDescriptionAgent
INFO:agent_framework:Executing agent: MatchingAgent
INFO:agent_framework:Executing agent: GapAnalyzer
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Kubernetes")
POST https://learn.microsoft.com/api/mcp → 200
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Terraform")
POST https://learn.microsoft.com/api/mcp → 200
```

---

### 检查点

- [ ] 你能够识别工作流中的两种编排模式：顺序链和内容传递
- [ ] 你理解为什么 `context_mode="last_agent"` 需要在智能体之间显式传递数据
- [ ] 你能够阅读 `WorkflowBuilder` 代码，并将每个 `add_edge()` 调用对应到可视化图中
- [ ] 你知道如何在流水线末尾添加新智能体
- [ ] 你能够识别常见的图错误及其症状

---

**上一节:** [03 - 配置智能体和环境](03-configure-agents.md) · **下一节:** [05 - 本地测试 →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免责声明**：
本文件由 AI 翻译服务 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻译完成。尽管我们力求准确，但请注意，自动翻译可能包含错误或不准确之处。原始语言版文件应视为权威来源。对于重要信息，建议使用专业人工翻译。我们对因使用本翻译而产生的任何误解或误释不承担责任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->