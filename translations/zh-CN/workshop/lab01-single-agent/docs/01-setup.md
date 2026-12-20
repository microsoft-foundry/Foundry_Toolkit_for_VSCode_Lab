# 设置：扩展、项目和模型

⏱️ ~约 15 分钟

在本模块中，你将安装并验证 Foundry Toolkit 扩展，创建 (或连接到) 一个 Foundry 项目，并部署代理将使用的模型。

## 步骤 1：安装 Foundry Toolkit

**适用于 VS Code 的 Foundry Toolkit** 是本研讨会的主要扩展。它提供项目创建、模型部署、代理脚手架、本地测试 (Agent Inspector)以及云部署功能，所有操作均可在 VS Code 中完成。

1. 打开 VS Code，然后按 `Ctrl+Shift+X` 打开 <strong>扩展</strong> 面板。
2. 搜索 **Foundry Toolkit**.
3. 安装 **适用于 VS Code 的 Foundry Toolkit** (发布者：Microsoft，ID： `ms-windows-ai-studio.windows-ai-studio`).
4. 安装后， **Foundry Toolkit** 图标会显示在活动栏 (左侧边栏).

> *注意：在较旧版本的扩展中，活动栏可能显示“AI TOOLKIT”。功能完全相同.*

![在 VS Code 活动栏中选中 Foundry Toolkit 图标，侧边栏显示“我的资源” (项目，其中包含 Models、Agents、Tools、Knowledge 和 Evaluations) 以及 Developer Tools](../../../../../translated_images/zh-CN/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## 步骤 2：根据你的访问权限进行设置

> **选择你的路径:** 展开下方与你的设置相符的部分。你只需完成 <strong>一条</strong> 路径。

<details>
<summary><strong>🅰️ 路径 A - Azure 云 (需要 Azure 订阅)</strong></summary>

### Azure CLI

1. 从以下位置安装： [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. 验证： `az --version` (预期版本为 2.80.0+).
3. 登录： `az login`

### 身份验证选项

此 [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) 使用 [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) ，它会依次尝试多种身份验证方法。请选择适合你环境的方式：

#### 选项 1：VS Code 帐户 (推荐用于研讨会)
1. 点击 VS Code 左下角的 <strong>帐户</strong> 图标 (人形轮廓) 。
2. 选择 **登录以使用 Microsoft Foundry** (或 **使用 Azure 登录**).
3. 浏览器会打开，请使用有权访问订阅的 Azure 帐户登录。
4. 返回 VS Code。你应该会在左下角看到你的帐户名称。

#### 选项 2：Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### 选项 3：服务主体 (企业/CI)
对于受限环境或 CI/CD 管道，请在你的 `.env` 文件中设置这些环境变量：
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **工作原理 `DefaultAzureCredential` 的方式:** 它会先尝试环境变量，然后是托管标识、VS Code 登录，最后是 Azure CLI，并使用第一个成功的方式。请参阅 [凭据链文档](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. 安装： `winget install microsoft.azd` (Windows) 或参阅 [安装文档](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. 验证： `azd version`
3. 登录： `azd auth login`

### Docker Desktop (可选)

只有想在本地构建容器时才需要 Docker。Foundry 扩展会在部署期间自动处理构建。

1. 从以下位置安装： [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. 验证： `docker info`

### Azure 订阅和 RBAC

1. 登录到 [portal.azure.com](https://portal.azure.com).
2. 导航到 <strong>订阅</strong> 并确认至少有一个订阅处于 <strong>活动</strong>.
3. 状态。记下你的 **订阅 ID** ——你将在模块 01 中用到它。

![Azure 门户“订阅”窗格，显示一个处于活动状态且含有订阅 ID 的订阅](../../../../../translated_images/zh-CN/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC 场景表

[托管代理](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) 部署需要 <strong>数据操作</strong> 权限，而标准 Azure `Owner` 和 `Contributor` 角色并 <strong>不</strong> 包含这些权限。请使用下表确定所需角色：

| 场景 | 所需角色 | 分配位置 |
|----------|---------------|----------------------|
| 创建新的 Foundry 项目 | **Azure AI Owner** 在 Foundry 资源上 | Azure 门户中的 Foundry 资源 |
| 部署到现有项目 (新资源) | **Azure AI Owner** + **Contributor** 在订阅上 | 订阅 + Foundry 资源 |
| 部署到已完全配置的项目 | **Reader** 在帐户上 + **Azure AI User** 在项目上 | Azure 门户中的帐户 + 项目 |
| 仅本地测试 (不部署) | **Azure AI User** 在项目上 | Azure 门户中的项目 |

> **要点:** Azure `Owner` 和 `Contributor` 角色仅涵盖 <em>管理</em> 权限 (ARM 操作)。你需要 [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (或更高权限) 才能执行 <em>数据操作</em> ，例如 `agents/write` 创建和部署代理所需的操作。

## 连接或创建 Foundry 项目

![VS Code 命令面板中的 Foundry Toolkit 命令](../../../../../translated_images/zh-CN/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. 按 `Ctrl+Shift+P` → 输入 **Foundry Toolkit: Create Project** → 选择该命令。
2. 从下拉列表中选择你的 **Azure 订阅** 。
3. 选择或创建一个 <strong>资源组</strong> (例如， `rg-hosted-agents-workshop`).
4. 选择一个 <strong>区域</strong> ，该区域需支持托管代理： `East US`, `West US 2`，或 `Sweden Central`。请参阅 [区域可用性](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. 输入项目名称 (例如， `workshop-agents`).
6. 等待 2–5 分钟完成预配。VS Code 中会显示进度通知。
7. 完成后，你的项目会显示在 **Foundry Toolkit** 侧边栏的 <strong>我的资源</strong>.

![Foundry Toolkit 侧边栏显示“我的资源”下的项目及其 Models 和 Agents 节点](../../../../../translated_images/zh-CN/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## 部署模型并分配 RBAC

你的托管代理需要 AI 模型来生成响应。

#### 模型选择矩阵
根据需求，你可以选择不同级别的模型：

| 模型 | 最适合 | 成本 | 备注 |
|-------|----------|------|-------|
| `gpt-4.1` | 高质量、细致入微的响应 | 较高 | 效果最佳，推荐用于最终测试 |
| `gpt-4.1-mini/gpt-5-mini` | 快速迭代，成本较低 | 较低 | 适合研讨会开发和快速测试 |
| `gpt-4.1-nano` | 轻量级任务 | 最低 | 最具成本效益，但响应较简单 |

1. 按 `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (或点击侧边栏中 <strong>模型目录</strong> 下的 **Developer Tools** → <strong>发现</strong>).
2. 搜索 **gpt-4.1** 。
3. 找到 **OpenAI GPT-4.1-mini** (或 `gpt-5-mini` 以获得更好的质量) 并点击 <strong>部署</strong>.

![模型目录显示可部署到 Microsoft Foundry 的 gpt-4.1 模型](../../../../../translated_images/zh-CN/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. 在部署配置中：
   - **部署名称:** 保留默认名称或输入自定义名称。 **请记住此名称.**
   - **目标:** 选择 **部署到 Foundry Toolkit** → 选择你的项目。
5. 点击 <strong>部署</strong> 并等待 1–3 分钟。

> **建议:** 研讨会中使用 `gpt-4.1-mini/gpt-5-mini` ——速度快、价格实惠，效果也不错。

### 记下你的值

部署后，记下以下两个值 (你将在模块 03 中用到它们):

| 值 | 查找位置 |
|-------|-----------------|
| <strong>项目终结点</strong> | 点击侧边栏中的项目 → 详细信息视图会显示 URL (例如， `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| <strong>模型部署名称</strong> | 展开项目 → **Models** → 已部署模型旁边的名称 (例如， `gpt-4.1-mini/gpt-5-mini`) |

### 分配 RBAC 角色

> ⚠️ **这是最常被遗漏的步骤.** 如果没有正确的角色，模块 05 中的部署将会失败。

#### 我需要哪个角色？
根据你的场景，你需要以下角色组合：

| 场景 | 所需角色 | 分配位置 |
|----------|---------------|----------------------|
| 创建新的 Foundry 项目 | **Azure AI Owner** 在 Foundry 资源上 | Azure 门户中的 Foundry 资源 |
| 部署到现有项目 (新资源) | **Azure AI Owner** + **Contributor** 在订阅上 | 订阅 + Foundry 资源 |
| 部署到已完全配置的项目 | **Reader** 在帐户上 + **Azure AI User** 在项目上 | Azure 门户中的帐户 + 项目 |

**要点:** Azure `Owner` 和 `Contributor` 角色仅涵盖 <em>管理</em> 权限。你需要 **Azure AI User** (或更高权限) 才能执行 <em>数据操作</em> ，例如 `agents/write` 创建和部署代理所需的操作。

1. 打开 [portal.azure.com](https://portal.azure.com).
2. 搜索你的 **Foundry 项目** 名称 → 点击类型为 **"Foundry Toolkit 项目"** (的结果，而不是父帐户).
3. 点击左侧导航中的 **访问控制 (IAM)** 。
4. 点击 **+ 添加** → <strong>添加角色分配</strong>.
5. **“角色”选项卡:** 搜索 **Azure AI User**, 选择它，然后点击 <strong>下一步</strong>.
6. **“成员”选项卡:** 选择 **用户、组或服务主体** → 点击 **+ 选择成员** → 找到并选择你自己 → 点击 <strong>选择</strong>.
7. 点击 **查看 + 分配** → **再次点击“查看 + 分配”** 。
8. **等待 1–2 分钟** 等待权限生效。

> **为何需要此角色?** Azure `Owner`/`Contributor` 仅授予管理权限。 **Azure AI User** 角色授予 `agents/write` 创建和部署代理所需的数据操作权限。请参阅 [Foundry RBAC 文档](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure 门户访问控制 IAM 页面，显示 Azure AI User 角色分配](../../../../../translated_images/zh-CN/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ 路径 B - 本地 / 免费层 (无需 Azure 订阅)</strong></summary>

### Foundry Local

Foundry Local 可让你在自己的计算机上运行 AI 模型，无需云帐户。你可以按照以下步骤，通过模型目录使用 Foundry Toolkit 访问 Foundry Local 模型：

1. 转到 Foundry Toolkit 扩展。
2. 在 Foundry Toolkit 导航中，转到 **Developer Tools** > 并选择 **Model Catalog**
3. 在新窗口中，从导航栏中选择 **local** 。 
4. 向下滚动到 **Phi 4 Mini,** 并点击 <strong>添加按钮</strong> 此时会弹出提示，表明模型正在下载。
5. 模型下载完成后，即可继续下一步。

</details>

### ✅ 检查点


- [ ] `Ctrl+Shift+P` → “Foundry Toolkit”显示可用命令
- [ ] Foundry Toolkit 扩展已安装，侧边栏加载时没有错误
- [ ] VS Code 可以正常打开并运行
- [ ] `python --version` 显示 3.12+
- [ ] VS Code 活动栏中可见 Foundry Toolkit 图标
- [ ] **路径 A:** `az login` 成功，订阅状态为“活动”
- [ ] **路径 B:** Foundry Local 正在运行 (`foundry local status`)
- [ ] **路径 A:** Foundry 项目显示在侧边栏中，模型已部署，并已分配 Azure AI User 角色
- [ ] **路径 B:** Foundry Local 正在运行且已加载模型
- [ ] 你已记下 <strong>终结点</strong> 和 <strong>模型部署名称</strong>



**上一页:** [00 - 先决条件](00-prerequisites.md) · **下一页:** [02 - 创建托管代理 →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免责声明**：
本文件由 AI 翻译服务 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻译完成。尽管我们力求准确，但请注意，自动翻译可能包含错误或不准确之处。原始语言版文件应视为权威来源。对于重要信息，建议使用专业人工翻译。我们对因使用本翻译而产生的任何误解或误释不承担责任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->