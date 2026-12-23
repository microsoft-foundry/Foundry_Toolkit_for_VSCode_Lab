# 模块 0 - 简介

⏱️ ~10 分钟

> [!WARNING]
> **预览版与限制:** [托管代理](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) 目前处于 <strong>公开预览</strong> 状态，不建议用于生产工作负载。本研讨会中展示的某些功能可能会随着服务逐步正式发布而发生变化。

## 你将构建的内容

在本实验中，你将扩展实验 01 中的单代理技能，构建一个 <strong>多代理工作流</strong> ——简历 → 岗位匹配度评估器。

你输入一份 <strong>简历</strong> 和一份 <strong>职位描述</strong>. 四个专用代理依次处理输入，然后返回：
- 匹配度评分 (0–100 分，并附评分明细)
- 技能和认证差距列表
- 个性化学习路线图，为每项差距提供真实的 Microsoft Learn 链接

**此工作流使用:**
- **Microsoft Agent Framework** - `WorkflowBuilder` 进行顺序管道编排
- **适用于 VS Code 的 Foundry Toolkit** ——搭建脚手架、本地测试、部署
- **一个 AI 模型** (例如 `gpt-4.1-mini`) ——供全部四个代理使用
- **Microsoft Learn MCP 服务器** ——为每项技能差距提供真实的学习资源链接

---

## 选择你的路径

> ⚠️ **继续使用你在实验 01 中选择的同一路径.**

<details open>
<summary><strong>🅰️ 路径 A - Azure 云 (需要 Azure 订阅)</strong></summary>

| | 详情 |
|---|---|
| **适合哪些人?** | 你使用 Azure 订阅完成了实验 01 |
| <strong>模型</strong> | 通过 Foundry 使用 Azure OpenAI (例如 `gpt-4.1-mini`) |
| <strong>涵盖的模块</strong> | 所有模块 (00–09) |
| **部署到云端?** | ✅ 是 - 完整的端到端部署 |

</details>

<details open>
<summary><strong>🅱️ 路径 B - Foundry Local (无需 Azure 订阅)</strong></summary>

| | 详情 |
|---|---|
| **适合哪些人?** | 你使用 Foundry Local 完成了实验 01 |
| <strong>模型</strong> | Foundry Local (免费，可在你的计算机上运行) |
| <strong>涵盖的模块</strong> | 模块 00–05 (跳过 06–07 - 部署和云端验证) |
| **部署到云端?** | ❌ 否 - 仅通过 Agent Inspector 进行本地测试 |

</details>

---

## 实验 01 检查

实验 02 直接基于实验 01 构建。请先完成实验 01，再开始本实验。

还没完成实验 01？从这里开始： [实验 01 - 简介](../../lab01-single-agent/docs/00-prerequisites.md)

<details open>
<summary><strong>🅰️ 路径 A - Azure 云</strong></summary>

```powershell
az account show --query "{name:name, id:id}" --output table
```

如果此操作失败，请运行 `az login`。然后在 VS Code 中验证：

1. `Ctrl+Shift+P` → 输入 **Foundry Toolkit** → 确认命令已显示。
2. 点击 **Foundry Toolkit** 图标 → 你的项目和已部署模型会显示 **Succeeded**.

![Foundry Toolkit 侧边栏显示 My Resources 下的项目，并打开了 Switch project / Create project 选择器](../../../../../translated_images/zh-CN/00-foundry-sidebar-project-model.51036e8b9386e1f4.webp)

> **RBAC:** 你在实验 01 中分配了 **Foundry User** 角色。如需重新分配，请参阅 [实验 01，模块 1](../../lab01-single-agent/docs/01-setup.md#deploy-a-model--assign-rbac)。该角色以前名为 **Azure AI User** ——权限相同。

</details>

<details open>
<summary><strong>🅱️ 路径 B - Foundry Local</strong></summary>

```powershell
Invoke-WebRequest -Uri "http://localhost:5273/v1/health" -UseBasicParsing | Select-Object StatusCode
```

预期结果： `StatusCode: 200`。如果没有，请从 Foundry Toolkit 侧边栏重启 Foundry Local。

> 所有推理都在你的计算机上运行。唯一的出站调用是用于 MCP 工具的调用，它会连接到 `https://learn.microsoft.com/api/mcp`.

</details>

---

## 实验 02 的新增内容

| | 实验 01 | 实验 02 |
|--|--------|--------|
| 代理 | 1 | 4 (通过 WorkflowBuilder 链式连接) |
| 脚手架模板 | Basic - Agent Framework | Workflows - Agent Framework |
| 新软件包 | - | `mcp` |
| 编排 | 单个对话代理 | 顺序管道 (WorkflowBuilder) |
| 新工具 | - | `search_microsoft_learn_for_plan` (MCP) |

---

**下一步:** [01 - 了解架构 →](01-understand-multi-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免责声明**：
本文件由 AI 翻译服务 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻译完成。尽管我们力求准确，但请注意，自动翻译可能包含错误或不准确之处。原始语言版文件应视为权威来源。对于重要信息，建议使用专业人工翻译。我们对因使用本翻译而产生的任何误解或误释不承担责任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->