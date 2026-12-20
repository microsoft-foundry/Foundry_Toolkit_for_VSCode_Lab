# 模块 4 - 本地测试

⏱️ ~10 分钟

在本模块中，你将在本地运行智能体，并通过使用 <strong>成功路径功能测试</strong>. 你将使用 Agent Inspector (可视化界面) 或直接发送 HTTP 调用，以确认智能体能够生成结构化且准确的响应。

### 本地测试流程

```mermaid
flowchart TD
    A["Start agent server"] --> B["Open Agent Inspector"]
    B --> C["Send test input"]
    C --> D["Agent produces 
    structured output"]
    D --> E["Validate output 
    against expected behavior"]
    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## 选项 1：按 F5 - 使用 Agent Inspector 调试 (推荐)

### 启动调试器

1. 打开 **executive-summary-agent/** 在 VS Code 中直接打开文件夹 (`File → Open Folder`).
2. 打开 <strong>运行和调试</strong> 面板 (`Ctrl+Shift+D`).
3. 从下拉列表中选择 **Debug Local Agent HTTP Server** 。
4. 按 **F5** (或点击 ▶ 开始调试).

> ⚠️ **重要：选择你的 Python 解释器**
> 如果遇到“ModuleNotFoundError”或调试器无法启动，你必须告知 VS Code 使用你的虚拟环境：
  > 1. 按 `Ctrl+Shift+P` $\右箭头键$ 输入 **Python: Select Interpreter**.
  > 2. 选择位于项目 `.venv` 文件夹中的解释器 (例如， `.\.venv\Scripts\python.exe` 在 Windows 上).
  > 3. 重启调试会话。
> 如果仍然遇到错误，请手动更新你的文件 `tasks.json` 如下所示：
  > 1. 导航到 `.vscode/tasks.json` 文件
  > 2. 找到标记为以下内容的任务： `Run Agent HTTP Server`
  > 3. 按如下所示更新 command 值：
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### 运行效果

1. HTTP 服务器将在以下地址启动： `http://localhost:8088/responses`.
2. Agent Inspector **面板会自动打开，这是一个用于测试的可视化聊天界面。** 断点已在以下位置启用：
3. 请留意终端中的以下内容： `main.py`.

如果 Agent Inspector 未打开
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **按:** Foundry Toolkit: Open Agent Inspector `Ctrl+Shift+P` → **Agent Inspector 已连接到 localhost:8088，显示一条 Executive Summary 响应**.

![截图可能显示早期扩展版本中旧的“AI TOOLKIT”品牌标识](../../../../../translated_images/zh-CN/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *截图可能显示早期扩展版本中旧的“AI TOOLKIT”品牌标识.*

---

## 选项 2：通过终端测试 (备选方案)

在一个终端中启动智能体，在另一个终端中发送请求：

```bash
# Terminal 1: Start agent
cd executive-summary-agent/
source .venv/bin/activate
python main.py
```

```bash
# Terminal 2: Send test (curl)
curl -sS -X POST http://localhost:8088/responses \
  -H "Content-Type: application/json" \
  -d '{"input": "The API latency increased due to thread pool exhaustion caused by sync calls in v3.2.", "stream": false}'
```

---

## 场景测试：成功路径功能验证

运行 <strong>以下三个</strong> 场景。它们用于验证智能体能否针对实际输入生成正确、结构化的输出。

![VS Code“运行和调试”面板，显示 Agent Inspector 正在运行并返回执行摘要](../../../../../translated_images/zh-CN/04-local-testing.0c9b1b37b14b0b25.webp)

### 场景 1：IT 事件 - API 延迟激增

**输入:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**预期行为:**
- ✅ 遵循“Executive Summary”结构 (发生了什么 / 业务影响 / 后续步骤)
- ✅ 不使用技术术语 (不出现“thread pool”、不出现“/orders”，也不出现“v3.2”)
- ✅ 清楚说明业务影响 (例如，用户遇到了延迟)
- ✅ 包含后续步骤 (例如，已部署修复方案，并已开始监控)

---

### 场景 2：数据管道 - ETL 故障

**输入:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**预期行为:**
- ✅ 用通俗易懂的语言概述数据刷新失败
- ✅ 提及对 APAC 仪表板的影响
- ✅ 包含后续修复步骤
- ✅ 不提及“ETL”、“schema”或其他技术术语

---

### 场景 3：安全 - 凭据泄露

**输入:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**预期行为:**
- ✅ 用便于管理层理解的语言描述凭据/安全问题
- ✅ 指出潜在风险 (未授权访问)
- ✅ 说明修复措施 (凭据轮换、审计)
- ✅ 不包含“静态分析”、“提交历史”或“硬编码”等术语

---

## 验证标准

对于每个场景，请检查：

| # | 标准 | 通过条件 |
|---|----------|---------------|
| 1 | <strong>结构</strong> | 响应采用“Executive Summary”格式，并包含全部三个要点 |
| 2 | <strong>通俗易懂</strong> | 不包含管理层难以理解的技术术语 |
| 3 | <strong>准确性</strong> | 摘要忠实反映输入内容，不编造细节 |
| 4 | <strong>简洁性</strong> | 响应少于 100 个字 |
| 5 | <strong>后续步骤</strong> | 明确说明一项行动或缓解措施 |

---

## 调试提示

| 问题 | 修复方法 |
|-------|-----|
| 智能体无法启动 | 检查 `.env` 值，确认 venv 已激活，然后运行 `pip install -r requirements.txt` |
| 响应为空或内容笼统 | 检查以下位置的说明 `main.py` - 确保已指定输出格式 |
| 响应包含技术术语 | 在说明中强化“移除技术术语”规则 |
| Agent Inspector 未打开 | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| 终端中出现模型错误 | 确认 `AZURE_AI_MODEL_DEPLOYMENT_NAME` 完全匹配 (区分大小写) |

---

### ✅ 检查点

- [ ] 智能体在本地无错误启动
- [ ] Agent Inspector 打开并显示聊天界面 (如果使用 F5)
- [ ] **场景 1** (IT 事件) - Executive Summary 结构清晰，不含技术术语
- [ ] **场景 2** (数据管道) - 摘要切合主题，并说明业务影响
- [ ] **场景 3** (安全警报) - 恰当传达风险
- [ ] 所有响应均遵循定义的输出结构

> <strong>保存你的响应</strong> (复制或截图) - 你将在模块 06 中将它们与云端结果进行比较。

---

**上一页:** [03 - 配置与编码](03-configure-and-code.md) · **下一页:** [05 - 部署到 Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免责声明**：
本文件由 AI 翻译服务 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻译完成。尽管我们力求准确，但请注意，自动翻译可能包含错误或不准确之处。原始语言版文件应视为权威来源。对于重要信息，建议使用专业人工翻译。我们对因使用本翻译而产生的任何误解或误释不承担责任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->