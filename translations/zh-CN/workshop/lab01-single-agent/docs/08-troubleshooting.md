# 模块 8 - 故障排除

本模块是常见问题的参考指南。请收藏此页，遇到问题时可随时查看。

---

## 1. 权限错误

### 1.1 `agents/write` 权限被拒绝

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**根本原因:** 缺少 `Azure AI User` 在 <strong>项目</strong> 级别。这是 #个工作坊错误。

**修复方法:**
1. 打开 [portal.azure.com](https://portal.azure.com).
2. 搜索你的 Foundry <strong>项目</strong> 名称 → 点击类型为 **"Microsoft Foundry project"** (而不是父级帐户).
3. **访问控制 (IAM)** → **+ 添加** → <strong>添加角色分配</strong>.
4. 角色： **Azure AI User** → 下一步。
5. 成员：选择你自己 → 查看 + 分配 → 查看 + 分配。
6. **等待 1–2 分钟** → 重试。

> **为什么 Owner/和 Contributor 还不够:** 这些角色只授予 <em>管理</em> 操作。代理操作需要 `agents/write` <em>数据操作</em>, 而它仅包含在 `Azure AI User`, `Azure AI Developer`或 `Azure AI Owner`中。请参阅 [Foundry RBAC 文档](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry).

### 1.2 `AuthorizationFailed` 在预配期间

**修复方法:** 请管理员为你分配 **Contributor** 资源组上的角色，或者请管理员为你创建项目，并为你授予该项目上的 **Azure AI User** 角色。

### 1.3 `SubscriptionNotRegistered`

```bash
az provider register --namespace Microsoft.CognitiveServices
az provider show --namespace Microsoft.CognitiveServices --query "registrationState"
# Wait until: "Registered"
```

---

## 2. Docker 错误

> Docker 是 <strong>可选的</strong>. 仅当安装了 Docker Desktop 且扩展尝试进行本地构建时，这些内容才适用。

### 2.1 Docker 守护进程未运行

**修复方法:** 启动 Docker Desktop → 等待状态显示为“running” → 使用以下命令验证 `docker info` → 重试。

### 2.2 构建因依赖项错误而失败

**修复方法:** 验证 `requirements.txt` 拼写，先在本地测试： `pip install -r requirements.txt`.

### 2.3 平台不匹配 (Apple Silicon)

```bash
docker build --platform linux/amd64 -t myagent:v1 .
```

---

## 3. 身份验证错误

### 3.1 `DefaultAzureCredential` 失败

**修复方法 (按顺序尝试):**
1. `az login` (重新进行身份验证)
2. `az account set --subscription "<id>"` (正确的订阅)
3. VS Code → 帐户 → 登出 → 再次登录
4. 验证： `az account get-access-token --resource https://cognitiveservices.azure.com`

### 3.2 令牌在本地有效，但在托管环境中无效

**这是预期行为:** 托管代理使用系统管理的身份，而不是你的凭据。如果托管代理出现身份验证错误：
- 验证 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 中的 `agent.yaml` 是否解析为你的模型部署名称 (`FOUNDRY_PROJECT_ENDPOINT` 由 Foundry 在运行时注入 - 不要在 `agent.yaml`)
- 中声明它。检查项目的托管标识是否具有模型访问权限

---

## 4. 模型错误

### 4.1 找不到模型部署

**修复方法:** 名称区分 <strong>大小写</strong>. 将 `.env` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` 与 Foundry 侧边栏 → 模型中的确切名称进行比较。

### 4.2 模型输出意外

**修复方法:** 检查 `AGENT_INSTRUCTIONS` 中的 `main.py` (是否被截断？)。尝试其他模型 (`gpt-4.1` 而不是 `gpt-4.1-mini`).

---

## 5. 部署错误

### 5.1 ACR 拉取未授权

**修复方法:** Azure Portal → Container Registry → 访问控制 (IAM) → 添加 **AcrPull** 角色到 Foundry 项目的托管标识。

### 5.2 代理无法启动 (保持“Pending”或“Failed”状态)

在侧边栏中检查容器日志。常见原因：

| 日志消息 | 修复方法 |
|-------------|-----|
| `ModuleNotFoundError` | 将缺少的包添加到 `requirements.txt`中，然后重新部署 |
| `ValueError: Missing required environment variables` | 确认 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 已在 `agent.yaml` 下的 `environment_variables` 中声明且具有值，然后重新部署。 `FOUNDRY_PROJECT_ENDPOINT` 由 Foundry 在运行时注入 |
| `Address already in use` | 确保只有一个进程绑定到端口 8088 |

### 5.3 部署超时

**修复方法:** 检查互联网连接。首次部署会推送 >100MB。是否位于代理服务器后？请配置 Docker Desktop 代理设置。

---

## 6. 路径 B - Foundry Local

### 6.1 Foundry Local 无法启动

| 问题 | 修复方法 |
|-------|-----|
| `foundry: command not found` | 重新安装： `winget install Microsoft.FoundryLocal` |
| 资源不足 | Foundry Local 需要 ~4GB 可用 RAM。请关闭其他应用。 |
| 模型下载失败 | 检查磁盘空间 (模型大小为 2–8 GB)。重试： `foundry local models pull <name>` |

### 6.2 Foundry Local 模型错误

| 问题 | 修复方法 |
|-------|-----|
| 响应缓慢 | 这是正常现象 - 本地模型会在 CPU 上运行，除非你有 GPU。请耐心等待。 |
| 输出质量差 | 如果硬件允许，请尝试更大的模型。 `phi-4-mini` 是一个不错的平衡选择。 |
| 连接被拒绝 | 确认 Foundry Local 正在运行： `foundry local status`。如有需要，请重启。 |

---

## 7. 快速参考：RBAC 角色

| 角色 | 范围 | 授予的权限 |
|------|-------|--------|
| **Azure AI User** | 项目 | 数据操作： `agents/write`, `agents/read` |
| **Azure AI Developer** | 项目/帐户 | 数据操作 + 项目创建 |
| **Azure AI Owner** | 帐户 | 完全访问权限 + 角色管理 |
| **Contributor** | 订阅/资源组 | 仅管理操作 (<strong>不包含</strong> 数据操作) |
| **Owner** | 订阅/资源组 | 管理 + 角色分配 (<strong>不包含</strong> 数据操作) |

---

## 8. 工作坊完成清单

| # | 项目 | 模块 |
|---|------|--------|
| 1 | 已安装并验证先决条件 | [00](00-prerequisites.md) |
| 2 | 已安装 Foundry Toolkit 扩展，已连接项目 (或已配置路径 B) | [01](01-setup.md) |
| 3 | 已搭建托管代理框架 | [02](02-create-hosted-agent.md) |
| 4 | `.env` 已配置，已编写说明，已安装依赖项 | [03](03-configure-and-code.md) |
| 5 | 已在本地测试代理 - 3 个功能场景均通过 | [04](04-test-locally.md) |
| 6 | 已部署到 Foundry (仅限路径 A) | [05](05-deploy-to-foundry.md) |
| 7 | 边缘情况/安全测试已在云端通过 (仅限路径 A) | [06](06-verify-in-playground.md) |
| 8 | 已查看摘要，已确定后续步骤 | [07](07-summary.md) |

---

**上一页:** [07 - 摘要](07-summary.md) · **主页:** [工作坊 README](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免责声明**：
本文件由 AI 翻译服务 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻译完成。尽管我们力求准确，但请注意，自动翻译可能包含错误或不准确之处。原始语言版文件应视为权威来源。对于重要信息，建议使用专业人工翻译。我们对因使用本翻译而产生的任何误解或误释不承担责任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->