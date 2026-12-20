# 模块 7 - 在 Playground 中验证

⏱️ ~10 分钟

在本模块中，你将在 VS Code 和 Foundry 门户中测试已部署的多代理工作流，确认代理的行为与本地测试时一致。

---

## 部署后为什么还要再次测试？

托管环境在几个重要方面与本地环境不同：

| | 本地 | 托管 |
|--|-------|--------|
| <strong>身份</strong> | 你的个人登录身份 (`DefaultAzureCredential`) | 每个代理专用的 Entra 身份 (在部署时自动预配) |
| <strong>终结点</strong> | `http://localhost:8088/responses` | Foundry Agent Service 管理的 URL |
| <strong>网络</strong> | 你的计算机 → Azure OpenAI + MCP | Azure 骨干网 (延迟更低) |

配置错误的环境变量、RBAC 问题或被阻止的 MCP 出站调用，会首先在这里显现。

---

## 选项 A：在 VS Code Playground 中测试 (建议首先尝试)

### 步骤 1：导航到托管代理

1. 单击活动栏中的 **Foundry Toolkit** 图标。
2. 在 <strong>我的资源</strong>, 下，单击 <strong>代理</strong> 在你的项目下，选择 <strong>托管代理</strong> 选项卡，然后单击你的代理。

![托管代理 Playground 在“详细信息”选项卡中打开，“部署详细信息”显示代理状态为“正在运行”](../../../../../translated_images/zh-CN/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### 步骤 2：检查状态

1. “ **托管代理 Playground** ”会在 <strong>详细信息</strong> 选项卡中打开。
2. 确认 **“部署详细信息”中的** → **“状态”** 为 **“活动”** (VS Code 可能会显示“正在运行”或“已启动”——两者都表示已就绪).

### 步骤 3：打开 Playground

1. 单击 **Playground** 选项卡。
2. 聊天窗口会在 VS Code 选项卡中打开。

### 步骤 4：运行冒烟测试

运行下面的三项冒烟测试——测试 1 会重用 [模块 5](05-test-locally.md)中的提示。在 Playground 输入框中逐条输入消息，然后按 <strong>发送</strong> (或 **Enter**).

#### 测试 1 - 完整简历 + 职位描述 (标准流程)

粘贴模块 5 测试 1 中的完整简历 + 职位描述提示 (Jane Doe + Contoso Ltd 的高级云工程师).

**预期结果:**
- 包含明细计算的匹配度评分 (满分 100 分)
- 匹配技能部分
- 缺失技能部分
- <strong>每项缺失技能对应一张差距卡片</strong> 并附有 Microsoft Learn URL
- 带时间线的学习路线图

#### 测试 2 - 快速简短测试 (最少输入)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**预期结果:**
- 较低的匹配度评分 (< 40)
- 诚实的评估，并提供分阶段学习路径
- 多张差距卡片 (AWS、Kubernetes、Terraform、CI/CD、经验差距)

#### 测试 3 - 高匹配度候选人

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**预期结果:**
- 较高的匹配度评分 (≥ 80)
- 重点关注面试准备和完善
- 差距卡片很少或没有
- 重点关注准备工作的简短时间线

### 步骤 5：与本地结果比较

打开你在模块 5 中保存本地响应的笔记或浏览器选项卡。针对每项测试：

- 响应是否具有 <strong>相同的结构</strong> (匹配度评分、差距卡片、路线图)?
- 是否遵循 <strong>相同的评分标准</strong> (满分 100 分的评分明细)?
- 差距卡片中是否仍包含 **Microsoft Learn URL** ？
- 是否有 <strong>每项缺失技能对应一张差距卡片</strong> (而且没有被截断？)?

> <strong>措辞略有不同是正常的</strong> ——模型具有非确定性。请重点关注结构、评分一致性和 MCP 工具的使用情况。

---

## 选项 B：在 Foundry 门户中测试

“ [Foundry 门户](https://ai.azure.com) ”提供基于 Web 的 Playground，便于与队友或利益相关者分享。

### 步骤 1：打开 Foundry 门户

1. 打开浏览器并导航到 [https://ai.azure.com](https://ai.azure.com).
2. 使用你在整个研讨会期间一直使用的同一个 Azure 帐户登录。

### 步骤 2：导航到你的项目

1. 在主页上，找到左侧边栏中的 <strong>最近的项目</strong> 。
2. 单击你的项目名称 (例如， `workshop-agents`).
3. 如果找不到，请单击 <strong>所有项目</strong> 并搜索项目。

### 步骤 3：找到已部署的代理

1. 在项目的左侧导航栏中，单击 <strong>生成</strong> → <strong>代理</strong> (或查找 <strong>代理</strong> 部分).
2. 你应该会看到代理列表。找到已部署的代理 (例如， `PersonalCareerCopilot`).
3. 单击代理名称以打开其详细信息页面。

### 步骤 4：打开 Playground

1. 代理页面会在 **Playground** 选项卡中打开。如果当前选中的是其他选项卡，请单击 **Playground**.
2. 检查右上角的 <strong>版本</strong> 选择器是否显示你刚刚部署的版本。
3. 聊天界面随即打开。

### 步骤 5：运行相同的冒烟测试

重复上方 VS Code Playground 部分中的全部 3 项测试。将每项响应与本地测试结果（ (模块 5) ）以及 VS Code Playground 的结果进行比较 (（上方选项 A）).

---

## 多代理专项验证

除了基本正确性之外，还要验证以下多代理专项行为：

### MCP 工具执行

| 检查项 | 验证方法 | 通过条件 |
|-------|---------------|----------------|
| MCP 调用成功 | 差距卡片包含 `learn.microsoft.com` URL | 真实 URL，而非回退消息 |
| 多次 MCP 调用 | 每个高/优先级和中优先级的差距都有资源 | 而不仅仅是第一张差距卡片 |
| MCP 回退正常工作 | 如果缺少 URL，请检查是否有回退文本 | 代理仍会生成差距卡片 (无论是否带有 URL) |

### 代理协调

| 检查项 | 验证方法 | 通过条件 |
|-------|---------------|----------------|
| 4 个代理均已运行 | 输出包含匹配度评分和差距卡片 | 评分来自 MatchingAgent，卡片来自 GapAnalyzer |
| 顺序执行 | 响应时间合理 (< 2 分钟) | 如果超过 > 3 分钟，请检查终端日志中的错误 |
| 数据流完整性 | 差距卡片引用匹配报告中的技能 | 没有 JD 中不存在的幻觉技能 |

---

## 验证评分标准

使用以下评分标准评估托管环境中的多代理工作流行为：

| # | 评估标准 | 通过条件 | 是否通过？ |
|---|----------|---------------|-------|
| 1 | <strong>功能正确性</strong> | 代理能够根据简历 + 职位描述返回匹配度评分和差距分析 | |
| 2 | <strong>评分一致性</strong> | 匹配度评分采用满分 100 分制，并包含明细计算 | |
| 3 | <strong>差距卡片完整性</strong> | 每项缺失技能对应一张卡片 (未被截断或合并) | |
| 4 | **MCP 工具集成** | 差距卡片包含真实的 Microsoft Learn URL | |
| 5 | <strong>结构一致性</strong> | 本地运行与托管运行的输出结构一致 | |
| 6 | <strong>响应时间</strong> | 托管代理在 2 分钟内返回完整评估结果 | |
| 7 | <strong>无错误</strong> | 没有 HTTP 500 错误、超时或空响应 | |

> “通过”表示在至少一个 Playground 中，全部 3 项冒烟测试均满足全部 7 项标准 (VS Code 或门户).

---

## Playground 问题排查

| 症状 | 可能原因 | 解决方法 |
|---------|-------------|-----|
| Playground 无法加载 | 容器不处于 `active` 状态 | 返回 [模块 6](06-deploy-to-foundry.md)，确认部署状态。如果 `creating` |
| 代理返回空响应 | 模型部署名称不匹配 | 检查 `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` 是否与已部署的模型匹配 |
| 代理返回错误消息 | [RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) 缺少权限 | 分配 **[Foundry User](https://aka.ms/foundry-ext-project-role)** (以前称为 Azure AI User) 在项目范围内 |
| 差距卡片中没有 Microsoft Learn URL | MCP 出站连接被阻止或 MCP 服务器不可用 | 检查容器是否可以访问 `learn.microsoft.com`。请参阅 [模块 8](08-troubleshooting.md) |
| 只有 1 张差距卡片 (被截断) | GapAnalyzer 指令中缺少“CRITICAL”部分 | 请查看 [模块 3，步骤 2.4](03-configure-agents.md) |
| 匹配度评分与本地结果相差很大 | 部署了不同的模型或指令 | 将 `agent.yaml` 环境变量与本地设置进行比较 `.env`。必要时重新部署 |
| 门户中显示“找不到代理” | 部署仍在传播中或已失败 | 等待 2 分钟，然后刷新。如果仍未显示，请从 [模块 6](06-deploy-to-foundry.md) |

---

### 检查点

- [ ] 已在 VS Code Playground 中测试代理——3 项冒烟测试全部通过
- [ ] 已在 [Foundry 门户](https://ai.azure.com) Playground 中测试代理——3 项冒烟测试全部通过
- [ ] 响应结构与本地测试结果一致 (匹配度评分、差距卡片、路线图)
- [ ] 差距卡片中包含 Microsoft Learn URL (MCP 工具在托管环境中正常工作)
- [ ] 每项缺失技能对应一张差距卡片 (未被截断)
- [ ] 测试期间没有错误或超时
- [ ] 已完成验证评分标准 (7 项标准全部通过)

---

**上一节:** [06 - 部署到 Foundry](06-deploy-to-foundry.md) · **下一节:** [08 - 故障排查 →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免责声明**：
本文件由 AI 翻译服务 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻译完成。尽管我们力求准确，但请注意，自动翻译可能包含错误或不准确之处。原始语言版文件应视为权威来源。对于重要信息，建议使用专业人工翻译。我们对因使用本翻译而产生的任何误解或误释不承担责任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->