# 模块 9 - 总结与后续步骤

⏱️ ~5 分钟

**恭喜!** 你已构建、测试并 (如果选择路径 A) 使用 Microsoft Foundry 和适用于 VS Code 的 Foundry Toolkit 部署了多智能体工作流。

---

## 你构建的内容

这个 **简历 → 职位匹配度评估器** ——一个多智能体托管工作流，可：
- 通过 HTTP 接收简历和职位描述 (`POST /responses`)
- 通过顺序管道运行四个专用智能体——每个智能体都会转发其后续智能体所需的数据
- 返回匹配度评分 (0–100 分，并附有明细)、技能和认证差距列表，以及为每项差距提供真实 Microsoft Learn 链接的个性化学习路线图
- 调用 Microsoft Learn MCP 服务器 (`https://learn.microsoft.com/api/mcp`) 以获取针对每项已识别技能差距的官方学习资源
- 作为单个容器化托管智能体在 Microsoft Foundry Agent Service 中运行

---

## 学到的关键概念

| 概念 | 实践内容 |
|---------|-------------------|
| <strong>多智能体编排</strong> | `WorkflowBuilder` 使用……的顺序管道 `add_edge()` |
| <strong>智能体专职化</strong> | 四个目标明确的智能体优于一个通用型智能体 |
| <strong>内容路由器模式</strong> | ResumeParser 兼作路由器——它会将 JD 文本保留在一个 `[JOB DESCRIPTION PASS-THROUGH]` 部分中，以便下游智能体访问它 (这是必需的，因为 `context_mode="last_agent"` 意味着只有 `start_executor` 能看到原始用户消息) |
| <strong>内容中继模式</strong> | JD Agent 会将……中继 `[PARSED RESUME PASS-THROUGH]` 向前传递，以便 MatchingAgent 同时获取两个档案；这样可避免汇聚图导致的 OR 语义双重触发 |
| **MCP 工具集成** | `@tool` + `streamable_http_client` 调用外部 MCP 服务器 |
| <strong>托管智能体生命周期</strong> | 搭建脚手架 → 配置 → 本地测试 → 部署 → 在云端验证 |
| **`context_mode="last_agent"`** | 每个执行器只能看到其直接前序节点的输出 |
| **Foundry Toolkit 工作流** | 脚手架向导、Agent Inspector、Workflow Visualizer、一键部署 |

---

## 你已完成的内容

<details open>
<summary><strong>🅰️ 路径 A - Foundry 订阅</strong></summary>

- [x] 已验证实验 01 设置：项目、模型和 RBAC 仍处于活动状态
- [x] 使用 Workflows 模板搭建了多智能体项目
- [x] 编写了四组智能体指令 (ResumeParser、JD Agent、MatchingAgent、GapAnalyzer)
- [x] 集成了 Microsoft Learn MCP 工具，并配置了 `streamable_http_client`
- [x] 连接了工作流图，并配置了 `WorkflowBuilder` (采用内容中继的顺序管道)
- [x] 使用 2 个冒烟测试进行了本地测试 (Agent Inspector) ——匹配度评分、差距卡片和 MCP URL
- [x] 已部署到 Foundry Agent Service (容器化、托管标识)
- [x] 已在云端 Playground 中验证——与本地结果在结构上保持一致

</details>

<details open>
<summary><strong>🅱️ 路径 B - Foundry Local</strong></summary>

- [x] 已验证实验 01 设置：Foundry Local 正在运行本地模型
- [x] 使用 Workflows 模板搭建了多智能体项目
- [x] 编写了四组智能体指令并连接了工作流图
- [x] 集成了 Microsoft Learn MCP 工具
- [x] 使用 2 个冒烟测试进行了本地测试
- [x] 无需云资源即可验证多智能体行为

</details>

---

## 后续步骤

### 继续学习

| 资源 | 说明 |
|----------|-------------|
| **[Agent Framework SDK 参考](https://learn.microsoft.com/agent-framework/)** | ……的 API 文档 `agent-framework-foundry`, `WorkflowBuilder`, `AgentExecutor` |
| **[MCP 工具目录](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)** | 将智能体连接到其他 MCP 服务器 (Bing、GitHub、自定义服务器) |
| **[添加知识 (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | 使用文档、向量存储或 Bing 搜索为智能体提供依据 |
| **[Foundry 评估](https://learn.microsoft.com/azure/foundry/concepts/evaluation-overview)** | 使用自动评估器大规模衡量智能体质量 |
| **[Microsoft Foundry 文档](https://learn.microsoft.com/azure/foundry/)** | 完整的平台参考 |
| **[Foundry Toolkit - 最新动态](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | 扩展程序发行说明和更新日志 |

### 扩展此工作流的想法

- **添加第 5 个智能体** - 面试辅导员：根据差距报告生成可能的面试问题
- **添加 Bing grounding 工具** - 让 JD Agent 搜索类似职位招聘信息，以丰富职位要求
- <strong>连接简历数据库</strong> - 通过自定义……从数据库中提取候选人档案 `@tool`
- <strong>尝试不同的模型</strong> - 比较 `gpt-4.1` 与 `gpt-4.1-mini` 输出质量和延迟
- **使用 Foundry 进行评估** - 使用 Evaluations 功能，根据黄金数据集为匹配度报告评分

### 路径 B 用户：升级到云部署

准备好部署到云端时：
1. 获取 Azure 订阅 ([azure.microsoft.com/免费](https://azure.microsoft.com/free/))
2. 完成 [实验 01，模块 01](../../lab01-single-agent/docs/01-setup.md) (创建项目、部署模型、分配 RBAC)
3. 更新你的 `.env` 并填写 Foundry 项目终结点和模型部署名称
4. 从……继续 [模块 06 - 部署到 Foundry](06-deploy-to-foundry.md)

---

## 清理资源 (可选)

如果要移除此研讨会期间创建的 Azure 资源：

### 选项 1：删除资源组 (这会移除所有内容)

```powershell
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### 选项 2：仅删除托管智能体

1. 打开 [ai.azure.com](https://ai.azure.com) → 你的项目 → <strong>生成</strong> → <strong>智能体</strong>.
2. 找到 **PersonalCareerCopilot** → 点击 <strong>删除</strong>.

### 选项 3：删除模型部署

1. 在 Foundry 侧边栏中，展开你的项目 → <strong>模型</strong>.
2. 右键单击模型部署 → <strong>删除</strong>.

> **费用说明:** 托管智能体仅在运行时产生费用。停止或删除智能体后，不会产生持续费用。模型部署可能会因预留容量产生少量费用；如果不再需要，请将其删除。

---

**上一页:** [08 - 故障排除](08-troubleshooting.md) · **主页:** [实验 02 README](../README.md) · [研讨会主页](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免责声明**：
本文件由 AI 翻译服务 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻译完成。尽管我们力求准确，但请注意，自动翻译可能包含错误或不准确之处。原始语言版文件应视为权威来源。对于重要信息，建议使用专业人工翻译。我们对因使用本翻译而产生的任何误解或误释不承担责任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->