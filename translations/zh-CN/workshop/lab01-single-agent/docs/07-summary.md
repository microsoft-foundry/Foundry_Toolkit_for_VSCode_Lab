# 模块 7 - 总结与后续步骤

⏱️ ~5 分钟

**恭喜!** 你已构建、测试并 (（如果选择路径 A）) 使用 Microsoft Foundry 和适用于 VS Code 的 Foundry Toolkit 部署了托管式 AI 代理。

---

## 你构建的内容

一个 **"像向高管解释一样"** 代理，它可以：
- 通过 HTTP 接收技术事件报告或运营更新 (`POST /responses`)
- 将其转换为通俗易懂的高管摘要
- 遵循结构化的输出格式 (发生了什么 / 业务影响 / 下一步)
- 拒绝偏离主题的请求和提示注入尝试
- 作为容器化托管代理在 Microsoft Foundry Agent Service 中运行

---

## 学到的关键概念

| 概念 | 实践内容 |
|---------|-------------------|
| **Agent Framework 架构** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` 管道 |
| <strong>托管代理生命周期</strong> | 搭建脚手架 → 配置 → 本地测试 → 部署 → 在云端验证 |
| <strong>系统提示工程</strong> | 角色、受众、输出格式、规则、安全限制和示例 |
| <strong>本地与托管环境的差异</strong> | 身份 (个人凭据与托管标识)、终结点和网络路径 |
| <strong>安全边界</strong> | 提示注入防护、遵循角色要求、妥善处理边缘情况 |
| **Foundry Toolkit 工作流** | 创建项目、部署模型、搭建代理脚手架、Agent Inspector、一键部署 |

---

## 你已完成的内容

### 路径 A (Foundry 订阅)

- [x] 设置 Foundry Toolkit，并创建了一个已部署模型的 Foundry 项目
- [x] 搭建了托管代理脚手架，并自动生成项目结构
- [x] 编写了包含安全规则的结构化代理指令
- [x] 使用 3 个功能场景进行了本地测试 (Agent Inspector)
- [x] 已部署到 Foundry Agent Service (容器化)
- [x] 在云端 Playground 中通过了 4 项边缘情况/安全测试

### 路径 B (Foundry Local)

- [x] 设置 Foundry Toolkit，并配置本地模型终结点
- [x] 搭建了托管代理项目脚手架
- [x] 编写了包含安全规则的结构化代理指令
- [x] 使用 3 个功能场景进行了本地测试
- [x] 无需云资源即可验证代理行为

---

## 后续步骤

### 继续学习

| 资源 | 说明 |
|----------|-------------|
| **[实验 02 - 多代理编排](../../lab02-multi-agent/docs/README.md)** | 构建一个包含 4 个代理的工作流 (简历 → 职位匹配评估器) 以及编排模式 |
| **[为代理添加工具](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | 通过 Tool Catalog 连接 API、数据库或自定义函数 |
| **[添加知识 (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | 利用文档、向量存储或 Bing 搜索为代理提供依据 |
| **[Microsoft Foundry 文档](https://learn.microsoft.com/azure/foundry/)** | 完整的平台参考文档 |
| **[Agent Framework SDK 参考](https://learn.microsoft.com/agent-framework/)** | API 文档，适用于 `agent-framework` 包 |
| **[Foundry Toolkit - 新增内容](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | 扩展的发布说明和变更日志 |

### 扩展代理的创意

- <strong>添加日期工具</strong> - 让代理在摘要中加入“截至今天”的背景信息
- <strong>连接事件数据库</strong> - 通过工具函数提取真实事件详情
- **添加 Bing 信息检索工具** - 让代理查找近期新闻，以补充背景信息
- <strong>尝试不同的模型</strong> - 比较 `gpt-4.1` 与 `gpt-4.1-mini` 输出质量
- **使用 Foundry 进行评估** - 使用“评估”功能大规模衡量代理质量

### 对于路径 B 用户：升级为云部署

准备好部署到云端时：
1. 获取 Azure 订阅 ([azure.microsoft.com/免费](https://azure.microsoft.com/free/))
2. 完成 [模块 01，设置](01-setup.md#step-2-set-up-based-on-your-access) (创建项目、部署模型、分配 RBAC)
3. 更新你的 `.env` 并填入 Foundry 项目终结点和模型部署名称
4. 从 [模块 05 - 部署到 Foundry](05-deploy-to-foundry.md)

---

## 清理资源 (可选)

如果你想删除本次研讨会期间创建的 Azure 资源：

### 选项 1：删除资源组 (将删除所有内容)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### 选项 2：仅删除托管代理

1. 打开 [ai.azure.com](https://ai.azure.com) → 你的项目 → <strong>生成</strong> → <strong>代理</strong>.
2. 单击你的代理 → 单击 <strong>删除</strong>.

### 选项 3：删除模型部署

1. 在 Foundry 侧边栏中展开你的项目 → <strong>模型</strong>.
2. 右键单击模型部署 → <strong>删除</strong>.

> **费用说明:** 托管代理仅在运行时产生费用。停止或删除代理后，不会继续产生费用。模型部署可能会因预留容量产生少量费用——如果不再需要，请将其删除。

---

**上一页:** [06 - 在 Playground 中验证](06-verify-in-playground.md) · **下一页:** [08 - 故障排除 (参考) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免责声明**：
本文件由 AI 翻译服务 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻译完成。尽管我们力求准确，但请注意，自动翻译可能包含错误或不准确之处。原始语言版文件应视为权威来源。对于重要信息，建议使用专业人工翻译。我们对因使用本翻译而产生的任何误解或误释不承担责任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->