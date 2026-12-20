# 模块 6 - 部署到 Foundry Agent Service

⏱️ ~10 分钟

在本模块中，你将把经过本地测试的多智能体工作流部署到 [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) 作为一个 <strong>托管代理</strong>. 部署过程会构建 Docker 容器映像，并将其推送到 [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)，并在 [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **与实验 01 的关键区别:** 部署过程完全相同。Foundry 会将多智能体工作流视为单个托管代理——复杂性位于容器内部，但部署界面相同 `/responses` 终结点。

### 部署管道

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## 先决条件检查

部署前，请确认以下每一项：

1. **代理通过本地冒烟测试:**
   - 你已完成 [模块 5](05-test-locally.md) ，并且工作流生成了完整输出，其中包含差距卡片和 Microsoft Learn URL。

2. **你拥有 [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) 角色** (要进行部署，你至少需要 **Foundry Project Manager** 项目范围内):

   > **注意:** Foundry RBAC 角色最近已重命名—— **Foundry User**, **Foundry Owner**, 和 **Foundry Project Manager** 之前分别称为 Azure AI User、Azure AI Owner 和 Azure AI Project Manager。角色 ID 和权限保持不变。

   - 在以下位置确认： [Azure Portal](https://portal.azure.com) → 你的 Foundry <strong>项目</strong> 资源 → **访问控制 (IAM)** → <strong>角色分配</strong> → 确认 **Foundry User** (或更高权限的角色) 已分配给你的帐户。

3. **你已在 VS Code 中登录 Azure:**
   - 检查 VS Code 左下角的“帐户”图标。你应该能看到自己的帐户名。

4. **`agent.yaml` 的值正确:**
   - 打开 `PersonalCareerCopilot/agent.yaml` 并确认：
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` 是 <strong>未</strong> 在此处列出——Foundry 会在运行时注入它。只需声明 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 即可。

5. **`requirements.txt` 的版本正确:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## 第 1 步：开始部署

### 选项 A：从 Agent Inspector 部署 (推荐)

如果通过 F5 运行代理且 Agent Inspector 已打开：

1. 查看 Agent Inspector 面板的 <strong>右上角</strong> 。
2. 点击 <strong>部署</strong> 按钮 (带向上箭头 ↑ 的云图标).
3. 部署向导随即打开。

![Agent Inspector 右上角显示“部署”按钮 (云图标)](../../../../../translated_images/zh-CN/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### 选项 B：从命令面板部署

1. 按 `Ctrl+Shift+P` 打开 <strong>命令面板</strong>.
2. 输入： **Foundry Toolkit: Deploy Hosted Agent** 并选择它。
3. 部署向导随即打开。

---

## 第 2 步：配置部署

### 2.1 选择目标项目

1. 下拉菜单会显示你的 Foundry 项目。
2. 选择整个研讨过程中使用的项目 (例如， `workshop-agents`).

### 2.2 选择容器代理文件

1. 系统会要求你选择代理入口点。
2. 导航到 `workshop/lab02-multi-agent/PersonalCareerCopilot/` 并选择 **`main.py`**.

### 2.3 配置资源

| 设置 | 建议值 | 备注 |
|---------|------------------|-------|
| <strong>部署方法</strong> | <strong>容器</strong> (推荐) 或 <strong>代码</strong> | 容器会构建 Docker 映像；代码会将源代码作为 ZIP 文件上传 (预览版) |
| <strong>容器注册表</strong> | **默认 ACR** | Foundry 会为你创建并管理一个注册表 |
| **CPU** | `0.5` | 默认值。多智能体工作流无需更多 CPU，因为模型调用受 I/O 限制 |
| <strong>内存</strong> | `1.0Gi` | 默认值。如果添加大型数据处理工具，可增加内存 |

---

## 第 3 步：确认并部署

1. 向导会显示部署摘要。
2. 检查后点击 <strong>确认并部署</strong>.
3. 在 VS Code 中查看进度。

### 部署期间会发生什么

查看 VS Code 的 <strong>输出</strong> 面板 (选择“Microsoft Foundry”下拉菜单):

1. **Docker 构建** - 从你的 `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker 推送** - 将映像推送到 ACR (首次部署需 1–3 分钟).

3. <strong>代理注册</strong> - Foundry 使用以下内容创建托管代理： `agent.yaml` 元数据。代理名称为 `PersonalCareerCopilot`.

4. <strong>容器启动</strong> - 容器将在 Foundry 托管的基础设施中启动，并使用系统托管标识。

> <strong>首次部署耗时更长</strong> (Docker 会推送所有层)。后续部署会重用缓存层，因此速度更快。

### 多智能体专属说明

- **四个代理都在同一个容器内.** Foundry 看到的是单个托管代理。WorkflowBuilder 图在内部运行。
- **MCP 调用会向外发出.** 容器需要访问互联网才能连接到 `https://learn.microsoft.com/api/mcp`。Foundry 的托管基础设施默认提供此访问权限。
- **[托管标识](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry 会自动为每个托管代理创建一个 **专属的 Entra 代理标识** ，并在部署时创建。在托管环境中， `DefaultAzureCredential` 会自动解析为此代理标识——无需手动配置托管标识。

---

## 第 4 步：验证部署状态

1. 打开 **Foundry Toolkit** 侧边栏 (点击活动栏中的 Foundry Toolkit 图标).
2. 在你的项目下方的 <strong>我的资源</strong>, 中，点击 <strong>代理</strong>, 然后选择 <strong>托管代理</strong> 选项卡。
3. 点击 **PersonalCareerCopilot** (或你的代理名称).
4. 随即会打开 <strong>托管代理操场</strong> 并显示 <strong>详细信息</strong> 选项卡。检查 <strong>部署详细信息</strong> → <strong>状态</strong>:

![托管代理操场已打开，并显示“详细信息”选项卡；“部署详细信息”显示代理状态为“正在运行”](../../../../../translated_images/zh-CN/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| 状态 | 含义 |
|--------|---------|
| <strong>活动</strong> | 代理正在运行，可以接受请求 |
| <strong>正在创建</strong> | 容器正在启动 (请等待 30–60 秒) |
| <strong>失败</strong> | 容器启动失败 (检查日志——见下文) |

> **注意:** “ <strong>详细信息</strong> ”选项卡可能会显示“正在运行”或“已启动”等标签，而底层 API 状态使用 `active`/`creating`。这两种显示都表示相同的状态。

> <strong>多智能体启动所需时间更长</strong> 因为容器启动时会创建 4 个代理实例，比单代理启动更耗时。 `creating` 最长等待 2 分钟是正常的。

---

## 常见部署错误及解决方法

### 错误 1：权限被拒绝 - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**解决方法:** 分配 **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** 角色 (以前称为 **Azure AI User**) 的角色 <strong>项目</strong> 级别权限。请参阅 [模块 8 - 故障排除](08-troubleshooting.md) 了解逐步操作说明。

### 错误 2：Docker 未运行

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**解决方法:**
1. 启动 Docker Desktop。
2. 等待显示“Docker Desktop is running”。
3. 验证： `docker info`
4. **Windows:** 确保在 Docker Desktop 设置中启用了 WSL 2 后端。
5. 重试。

### 错误 3：Docker 构建期间 pip install 失败

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**解决方法:** 确认 `requirements.txt` 匹配：
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

如果构建仍然失败，Docker 网络可能阻止了对 PyPI 的访问。检查 `docker info` 代理设置。

### 错误 4：MCP 工具在托管代理中失败

如果部署后 Gap Analyzer 不再生成 Microsoft Learn URL：

**根本原因:** 网络策略可能会阻止容器发出的 HTTPS 出站流量。

**解决方法:**
1. 通常，Foundry 的默认配置不会出现此问题。
2. 如果发生此问题，请检查 Foundry 项目的虚拟网络中是否有 NSG 阻止 HTTPS 出站流量。
3. MCP 工具有内置的备用 URL，因此代理仍会生成输出 (但不含实时 URL).

---

### 检查点

- [ ] 部署命令已在 VS Code 中无错误地完成
- [ ] 点击 Foundry Toolkit 侧边栏中项目下方的 <strong>托管代理</strong> 选项卡时，代理会显示在其中 <strong>代理</strong> 下方
- [ ] 代理名称为 `PersonalCareerCopilot` (或你选择的名称)
- [ ] 容器状态显示 <strong>已启动</strong> 或 <strong>正在运行</strong>
- [ ] (如果出现错误) 你已找出错误、应用修复方法并成功重新部署

---

**上一部分:** [05 - 本地测试](05-test-locally.md) · **下一部分:** [07 - 在 Playground 中验证 →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免责声明**：
本文件由 AI 翻译服务 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻译完成。尽管我们力求准确，但请注意，自动翻译可能包含错误或不准确之处。原始语言版文件应视为权威来源。对于重要信息，建议使用专业人工翻译。我们对因使用本翻译而产生的任何误解或误释不承担责任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->