# 模块 5 - 部署到 Foundry Agent Service

⏱️ ~10 分钟

> ⚠️ **路径 B 用户:** 本模块需要 Foundry 订阅。如果你使用的是 Foundry Local，请跳至 [模块 07 - 总结](07-summary.md)。你已成功完成本地开发工作流!

在本模块中，你将把经过本地测试的代理部署到 Microsoft Foundry，作为 **Hosted Agent**. 部署过程会构建容器映像，将其推送到 Azure Container Registry，并在 Foundry 的托管基础设施中启动代理。

### 部署管道

```mermaid
flowchart LR
    A["Dockerfile
    main.py"] -->|docker build| B["Container
    Image"]
    B -->|docker push| C["Azure Container
    Registry (ACR)"]
    C -->|register agent| D["Foundry Agent
    Service"]
    D -->|start container| E["/responses
    endpoint ready"]

    style A fill:#9B59B6,color:#fff
    style B fill:#9B59B6,color:#fff
    style C fill:#E67E22,color:#fff
    style D fill:#3498DB,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## 先决条件检查

部署前，请确认：

- [ ] 代理通过了以下位置中的全部 3 个本地场景： [模块 04](04-test-locally.md)
- [ ] 你在项目级别拥有 **Azure AI User** 角色 ([模块 01，分配 RBAC](01-setup.md#deploy-a-model--assign-rbac))
- [ ] 你已在 VS Code 中登录 Azure (帐户图标显示你的姓名)

---

## 第 1 步：开始部署

### 选项 A：从 Agent Inspector 部署 (推荐)

如果 Agent Inspector 已打开 (在测试过程中):
1. 点击右上角的 **Deploy** 按钮 (云朵图标 ↑).

### 选项 B：从命令面板部署

1. 按 `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent**.

---

## 第 2 步：配置部署

向导会提示你填写：

![项目配置](../../../../../translated_images/zh-CN/05-foundry-project-setup.ca6ad16a6484e054.webp)

| 提示 | 选择 |
|--------|-----------|
| <strong>订阅</strong> | 你的 Azure 订阅 |
| <strong>目标项目</strong> | 你的 Foundry 项目 (例如， `workshop-agents`) |

点击 <strong>下一步</strong> 以配置代理。

![基本配置](../../../../../translated_images/zh-CN/05-configure-basics.4d5f3d6b0d96f033.webp)

| 提示 | 选择 |
|--------|-----------|
| <strong>部署方法</strong> | 容器 |
| <strong>容器注册表</strong> | **默认 ACR** (Microsoft Foundry 会为你创建并管理一个注册表) |
| <strong>部署到</strong> | 新建代理 (名称， `executive-summary-agent`) |

点击 <strong>下一步</strong> 以查看并部署代理。

![查看并部署](../../../../../translated_images/zh-CN/05-review-deploy.12b449d426bff886.webp)

| 提示 | 选择 |
|--------|-----------|
| **CPU 和内存** | **0.5 个 CPU 核心，1.0 Gi 内存** (默认值——足以满足本次研习需求) |

---

## 第 3 步：部署并监视

1. 点击 **Deploy**.
2. 查看 <strong>输出</strong> 面板 (选择 **Microsoft Foundry** 在下拉菜单中).
3. 部署将依次经历以下阶段：
   - **Docker 构建** - 从 Dockerfile 构建容器
   - **Docker 推送** - 将映像推送到 ACR (首次部署需 1–3 分钟)
   - <strong>代理注册</strong> - 在 Foundry 中创建托管代理
   - <strong>容器启动</strong> - 使用系统托管的标识启动

4. 完成后会显示通知：
   > **executive-summary-agent 已成功部署.** `View logs` `Run agent`

5. 点击 **Run agent** 以打开 Agent Playground。

![部署成功，显示 Agent Playground 和 Running 状态](../../../../../translated_images/zh-CN/05-deployed-asset.b59e6a5eef31c0b1.webp)

### 部署状态值

| 状态 | 含义 |
|--------|---------|
| **Running** | 容器已就绪，代理正在响应 |
| **Pending** | 容器正在启动——请等待 30–60 秒 |
| **Failed** | 检查日志 (请参阅下方的故障排除) |

---

## 常见部署错误

| 错误 | 根本原因 | 修复方法 |
|-------|-----------|-----|
| `agents/write` permission denied | 缺少 **Azure AI User** 项目级别的角色 | [模块 01，分配 RBAC](01-setup.md#deploy-a-model--assign-rbac) |
| Docker 未运行 | Docker Desktop 未启动 | 启动 Docker Desktop → 确认 `docker info` |
| ACR 授权 | 托管标识无法拉取映像 | 请参阅 [模块 08 - 故障排除](08-troubleshooting.md) |

---

### ✅ 检查点

- [ ] 部署已完成，未出现错误
- [ ] 点击 Foundry Toolkit 侧边栏中项目下的 **Hosted Agent** 选项卡时，代理会显示在 **Agents** 下方
- [ ] 容器状态显示为 **Running**
- [ ] Agent Playground 选项卡已打开，显示代理详细信息和终结点 URL

---

**上一项:** [04 - 本地测试](04-test-locally.md) · **下一项:** [06 - 在 Playground 中验证 →](06-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免责声明**：
本文件由 AI 翻译服务 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻译完成。尽管我们力求准确，但请注意，自动翻译可能包含错误或不准确之处。原始语言版文件应视为权威来源。对于重要信息，建议使用专业人工翻译。我们对因使用本翻译而产生的任何误解或误释不承担责任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->