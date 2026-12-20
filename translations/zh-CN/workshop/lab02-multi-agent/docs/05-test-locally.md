# 模块 5 - 本地测试

⏱️ ~15 分钟

在本模块中，你将在本地运行多智能体工作流，使用 Agent Inspector 对其进行测试，并在部署前验证所有四个智能体和 MCP 工具均能正常工作。

---

## 步骤 1：启动智能体服务器

### 选项 A：使用 VS Code 任务 (推荐)

1. 打开 `workshop/lab02-multi-agent/PersonalCareerCopilot/` 作为 VS Code 文件夹。
2. 按 `Ctrl+Shift+P` → 输入 **Tasks: Run Task** → 选择 **Run Agent HTTP Server**.
3. 此任务会启动服务器，并在端口 `5679` 上通过 debugpy 附加调试器，智能体则运行在端口 `8088`.
4. 等待输出显示启动消息，随后是服务器自身的就绪消息 (中间可能会出现其他日志行):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### 选项 B：使用 F5 (调试模式)

1. 按 `F5` → 选择 **Debug Local Agent HTTP Server**.
2. 服务器启动后将支持完整的断点调试，便于检查 MCP 响应或智能体输出。

---

## 步骤 2：打开 Agent Inspector

1. 按 `Ctrl+Shift+P` → 输入 **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector 将作为 VS Code 面板打开，并连接到 `http://localhost:8088`.
3. 你应该会看到智能体界面已就绪，可以接收消息。

![Agent Inspector 已打开并就绪 - Playground 显示欢迎提示](../../../../../translated_images/zh-CN/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **如果 Agent Inspector 未打开:** 请确保服务器已完全启动 (你会看到 `Running on http://0.0.0.0:8088` 日志)。如果端口 5679 正被占用，请参阅 [模块 8 - 故障排除](08-troubleshooting.md).

---

## 步骤 2b： (可选) 打开 Workflow Visualizer

Foundry Toolkit 包含一个实时 **Workflow Visualizer** 它会在图执行时显示智能体之间的交互。这对于多智能体调试尤其有用。

1. 按 `Ctrl+Shift+P` → 输入 **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. 此时会打开一个新的 VS Code 选项卡，显示实时执行图。
3. 当你在 Agent Inspector 中发送消息时，可视化工具会自动更新 - 绿色节点表示已完成的智能体，动态边则显示数据在它们之间的流动。

> **端口冲突:** 如果可视化工具的端口已被占用，请在 VS Code 设置 → <strong>扩展</strong> → **Microsoft Foundry 配置** → **托管智能体：Visualizer 端口**.

---

## 步骤 3：运行冒烟测试

按顺序运行以下两项测试。每项测试会逐步覆盖更多工作流。

### 测试 1：基本简历 + 职位描述

将以下内容粘贴到 Agent Inspector 中：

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

**预期输出结构:**

响应应按顺序包含所有四个智能体的输出：

1. **Resume Parser 输出** - 两个带标签的部分： `[PARSED RESUME]` (包含分组技能的候选人档案) 以及 `[JOB DESCRIPTION PASS-THROUGH]` (供 JD Agent 使用的 JD 原文)
2. **JD Agent 输出** - 结构化要求，并区分必需技能与优先技能
3. **Matching Agent 输出** - 匹配度分数 (0-100) 包含明细、匹配技能、缺失技能和差距
4. **Gap Analyzer 输出** - 为每项缺失技能单独生成差距卡片，每张卡片都包含 Microsoft Learn URL

![Agent Inspector 显示完整响应，其中包含匹配度分数、差距卡片和 Microsoft Learn URL](../../../../../translated_images/zh-CN/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Agent Inspector 响应面板显示学习资源及其 Microsoft Learn 链接](../../../../../translated_images/zh-CN/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### 测试 1 的验证项目

| 检查项 | 预期结果 | 通过？ |
|-------|----------|-------|
| 响应中包含匹配度分数 | 0-100 之间的数字，并附有明细 | |
| 列出了匹配的技能 | Python、CI/CD (部分匹配)等。 | |
| 列出了缺失的技能 | Azure、Kubernetes、Terraform 等 | |
| 每项缺失技能都有对应的差距卡片 | 每项技能一张卡片 | |
| 包含 Microsoft Learn URL | 真实的 `learn.microsoft.com` 链接 | |
| 响应中没有错误消息 | 输出结构清晰 | |

### 测试 2：边缘情况 - 高匹配度候选人

粘贴一份与 JD 高度匹配的简历，以验证 GapAnalyzer 对高匹配度情况的处理：

```
Resume:
Alex Chen
Senior Cloud Engineer with 7 years of experience.
Skills: Python, Azure (AKS, Functions, DevOps), Kubernetes, Terraform, CI/CD (GitHub Actions, Azure Pipelines), Go, Prometheus, Grafana, cost optimization.
Certifications: Azure Solutions Architect Expert, Azure DevOps Engineer Expert.
Led infrastructure migration to Azure for 3 enterprise clients.
Education: M.S. Computer Science, Tech University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**预期行为:**
- 匹配度分数应为 **80+** (大多数技能都匹配)
- 差距卡片应侧重于优化提升/面试准备，而非基础学习
- GapAnalyzer 指令中写道：“如果匹配度 >= 80，则应侧重于优化提升/和面试准备”

---

## 步骤 4：使用你自己的数据进行测试 (可选)

尝试粘贴你自己的简历和一份真实的职位描述。这有助于验证：

- 智能体能处理不同格式的简历 (时间顺序型、功能型、混合型)
- JD Agent 能处理不同风格的 JD (项目符号、段落、结构化格式)
- MCP 工具能为真实技能返回相关资源
- 差距卡片会根据你的具体背景进行个性化定制

> **隐私 - 路径 A (Foundry 云端):** 简历和 JD 文本会发送到你的 Azure OpenAI 部署进行推理。工作坊基础设施不会记录或存储这些内容。如果你愿意，可以使用占位姓名 (例如，“Jane Doe”) 。
>
> **隐私 - 路径 B (Foundry Local):** 所有四个智能体的推理都完全在你的设备上运行。你的简历和职位描述文本 <strong>绝不会离开你的设备</strong>. 唯一的外发调用是 MCP 工具从以下位置获取资源 `https://learn.microsoft.com/api/mcp`；该查询仅包含技能名称，不包含你的个人数据。

---

### 检查点

- [ ] 服务器已在端口上成功启动 `8088` (日志显示 `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector 已打开并连接到智能体
- [ ] 测试 1：完整响应包含匹配度分数、匹配的/缺失技能、差距卡片和 Microsoft Learn URL
- [ ] 测试 2：高匹配度候选人的分数达到 80+，并获得侧重优化提升的建议
- [ ] 所有差距卡片均已显示 (每项缺失技能各一张，没有截断)
- [ ] 服务器终端中没有错误或堆栈跟踪

---

**上一页:** [04 - 编排模式](04-orchestration-patterns.md) · **下一页:** [06 - 部署到 Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免责声明**：
本文件由 AI 翻译服务 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻译完成。尽管我们力求准确，但请注意，自动翻译可能包含错误或不准确之处。原始语言版文件应视为权威来源。对于重要信息，建议使用专业人工翻译。我们对因使用本翻译而产生的任何误解或误释不承担责任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->