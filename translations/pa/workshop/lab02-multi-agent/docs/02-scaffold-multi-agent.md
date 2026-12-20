# ਮੋਡੀਊਲ 2 - ਮਲਟੀ-ਏਜੰਟ ਪ੍ਰੋਜੈਕਟ ਦਾ ਢਾਂਚਾ ਤਿਆਰ ਕਰੋ

⏱️ ~5 ਮਿੰਟ

ਇਸ ਮੋਡੀਊਲ ਵਿੱਚ, ਤੁਸੀਂ ਵਰਤਦੇ ਹੋ [Foundry Toolkit for VS Code](https://aka.ms/foundrytk) ਲਈ **ਮਲਟੀ-ਏਜੰਟ ਪ੍ਰੋਜੈਕਟ ਦਾ ਢਾਂਚਾ ਤਿਆਰ ਕਰਨਾ**. ਵਿਜ਼ਾਰਡ ਤਿਆਰ ਕਰਦਾ ਹੈ `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`, ਅਤੇ VS Code ਡੀਬੱਗ ਕੌਂਫਿਗਰੇਸ਼ਨ — ਤਾਂ ਜੋ ਤੁਸੀਂ ਮੋਡੀਊਲ 3 ਵਿੱਚ 4-ਏਜੰਟ ਵਰਕਫਲੋ ਨੂੰ ਜੋੜਨ 'ਤੇ ਧਿਆਨ ਦੇ ਸਕੋ।

> **ਮੁੱਖ ਧਾਰਨਾ:** ਇਸ ਢਾਂਚੇ ਵਿੱਚ ਇੱਕ ਏਜੰਟ ਵਾਲਾ ਕਾਰਜਸ਼ੀਲ ਸਟੱਬ ਹੁੰਦਾ ਹੈ। ਤੁਸੀਂ ਪਲੇਸਹੋਲਡਰ ਲਾਜਿਕ ਦੀ ਥਾਂ `WorkflowBuilder` ਮੋਡੀਊਲ 3 ਵਾਲਾ ਗ੍ਰਾਫ ਰੱਖਦੇ ਹੋ। ਤੁਹਾਨੂੰ ਬੁਨਿਆਦੀ ਕੋਡ ਸ਼ੁਰੂ ਤੋਂ ਲਿਖਣ ਦੀ ਲੋੜ ਨਹੀਂ।

> **ਹਵਾਲਾ ਲਾਗੂਕਰਨ:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) ਇੱਕ ਪੂਰੀ ਤਰ੍ਹਾਂ ਕਾਰਜਸ਼ੀਲ ਉਦਾਹਰਨ ਹੈ। ਕੰਮ ਕਰਦੇ ਹੋਏ ਆਪਣੇ ਕੰਮ ਦੀ ਇਸ ਨਾਲ ਤੁਲਨਾ ਕਰੋ।

### ਢਾਂਚਾ-ਤਿਆਰ ਕਰਨ ਵਾਲੇ ਵਿਜ਼ਾਰਡ ਦਾ ਪ੍ਰਵਾਹ

```mermaid
flowchart LR
    A[Command Palette: Create New Hosted Agent] --> B[Language: Python]
    B --> C[API Type: Response API]
    C --> D[Template: Workflows]
    D --> E[Select Model]
    E --> F[Workspace Folder and Agent Name]
    F --> G[Generated Project]
```

---

## ਪੜਾਅ 1: Create Hosted Agent ਵਿਜ਼ਾਰਡ ਖੋਲ੍ਹੋ

1. ਦਬਾਓ `Ctrl+Shift+P` ਖੋਲ੍ਹਣ ਲਈ **ਕਮਾਂਡ ਪੈਲੇਟ**.
2. ਲਿਖੋ: **Foundry Toolkit: Create new Hosted Agent** ਅਤੇ ਇਸਨੂੰ ਚੁਣੋ।
3. ਵਿਜ਼ਾਰਡ ਇਸ ਟੈਬ 'ਤੇ ਖੁੱਲ੍ਹਦਾ ਹੈ **ਏਜੰਟ ਵੇਰਵੇ** ।

> **ਵਿਕਲਪਕ ਤਰੀਕਾ:** ਕਲਿੱਕ ਕਰੋ **Foundry Toolkit** Activity Bar ਵਿੱਚ ਆਈਕਨ → ਇਸ ਆਈਕਨ 'ਤੇ ਕਲਿੱਕ ਕਰੋ, ਜੋ ਇਸ ਦੇ ਨਾਲ ਹੈ **+** ਆਈਕਨ **Hosted Agents** → **Create New Hosted Agent**.

---

## ਪੜਾਅ 2: ਸੈਟਿੰਗਾਂ ਚੁਣੋ

![ਨਮੂਨੇ ਤੋਂ Hosted Agent ਬਣਾਓ - Workflows ਟੈਮਪਲੇਟ ਚੁਣੀ ਹੋਈ ਵਾਲੀ Agent Details ਟੈਬ](../../../../../translated_images/pa/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. ਖੱਬੇ ਪਾਸੇ ਦੇ ਨੈਵੀਗੇਸ਼ਨ/ਵਿਕਲਪਾਂ ਵਾਲੇ ਭਾਗ ਵਿੱਚ ਹੇਠ ਲਿਖੀਆਂ ਚੀਜ਼ਾਂ ਚੁਣੋ:

| ਮੀਨੂ | ਚੋਣ | ਨੋਟਸ |
|--------|-----------|-------|
| **ਭਾਸ਼ਾ** | Python | C# (.NET) ਵੀ ਸਮਰਥਿਤ ਹੈ |
| **ਫਰੇਮਵਰਕ** | Agent Framework | ਮੁਹੱਈਆ ਕਰਦਾ ਹੈ `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **API ਕਿਸਮ** | Response API | `POST /responses` - ਪਲੇਟਫਾਰਮ ਦੁਆਰਾ ਪ੍ਰਬੰਧਿਤ ਇਤਿਹਾਸ, ਸਟ੍ਰੀਮਿੰਗ ਲਈ ਸਮਰਥਨ |
| **ਟੈਮਪਲੇਟ** | **Workflows** | ਬੇਨਤੀਆਂ ਨੂੰ ਕਈ ਏਜੰਟਾਂ ਰਾਹੀਂ ਲੜੀਵਾਰ ਤਰੀਕੇ ਨਾਲ ਪ੍ਰਕਿਰਿਆ ਕਰਦਾ ਹੈ |

2. ਚੁਣਨ ਤੋਂ ਬਾਅਦ, ਕਲਿੱਕ ਕਰੋ **ਅੱਗੇ**

![ਨਮੂਨੇ ਤੋਂ Hosted Agent ਬਣਾਓ - Create ਟੈਬ, ਜਿਸ ਵਿੱਚ PersonalCareerCopilot ਫੋਲਡਰ ਦੇ ਨਾਮ ਵਜੋਂ ਦਿਖਾਇਆ ਗਿਆ ਹੈ](../../../../../translated_images/pa/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. ਅਗਲੀ ਵਿੰਡੋ ਵਿੱਚ, ਹੇਠ ਲਿਖੀਆਂ ਚੀਜ਼ਾਂ ਚੁਣੋ:

| ਮੀਨੂ | ਚੋਣ | ਨੋਟਸ |
|--------|-----------|-------|
| **ਵਰਕਸਪੇਸ ਫੋਲਡਰ** | ਟੀਚਾ ਫੋਲਡਰ ਤੱਕ ਬ੍ਰਾਊਜ਼ ਕਰੋ | ਉਦਾਹਰਨ ਲਈ, `workshop/lab02-multi-agent/` ਇਸ ਰਿਪੋਜ਼ਟਰੀ ਵਿੱਚ |
| **ਏਜੰਟ ਦਾ ਨਾਮ** | `PersonalCareerCopilot` | ਇਹ ਪ੍ਰੋਜੈਕਟ ਡਾਇਰੈਕਟਰੀ ਦਾ ਨਾਮ ਬਣ ਜਾਂਦਾ ਹੈ |
| **ਮਾਡਲ ਡਿਪਲੌਇਮੈਂਟ** | ਆਪਣਾ ਡਿਪਲੌਇ ਕੀਤਾ ਮਾਡਲ ਚੁਣੋ | ਉਦਾਹਰਨ ਲਈ, `gpt-4.1-mini` Lab 01 ਤੋਂ |

4. ਕਲਿੱਕ ਕਰੋ **ਬਣਾਓ** ਪ੍ਰੋਜੈਕਟ ਦਾ ਢਾਂਚਾ ਤਿਆਰ ਕਰਨ ਲਈ। VS Code ਫ਼ਾਈਲਾਂ ਬਣਾਉਂਦਾ ਹੈ ਅਤੇ ਫੋਲਡਰ ਖੋਲ੍ਹਦਾ ਹੈ।

> **ਸੁਝਾਅ:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) ਮਲਟੀ-ਏਜੰਟ ਵਿਕਾਸ ਲਈ ਗਤੀ ਅਤੇ ਗੁਣਵੱਤਾ ਵਿਚਕਾਰ ਵਧੀਆ ਸੰਤੁਲਨ ਰੱਖਦਾ ਹੈ।

---

## ਪੜਾਅ 3: ਤਿਆਰ ਕੀਤੇ ਪ੍ਰੋਜੈਕਟ ਦੀ ਜਾਂਚ ਕਰੋ

ਢਾਂਚਾ ਤਿਆਰ ਹੋਣ ਤੋਂ ਬਾਅਦ, ਜਾਂਚੋ ਕਿ Explorer ਵਿੱਚ ਤੁਹਾਨੂੰ ਇਹ ਫ਼ਾਈਲਾਂ ਦਿਖਾਈ ਦੇ ਰਹੀਆਂ ਹਨ (`Ctrl+Shift+E`):

```
📂 <your-agent-name>/
├── .azdignore          ← Files excluded from Azure Developer CLI deployments
├── .dockerignore       ← Files excluded from Docker builds
├── .env                ← Environment variables (placeholders - fill in Module 3)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted, protocol: responses)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Stub agent entry point (replace with WorkflowBuilder in Module 3)
└── requirements.txt    ← Python dependencies
```

> **ਮਹੱਤਵਪੂਰਨ:** ਢਾਂਚਾ-ਤਿਆਰ ਕੀਤੇ ਇਸ ਫੋਲਡਰ ਨੂੰ ਸਿੱਧਾ VS Code ਵਿੱਚ ਖੋਲ੍ਹੋ ਤਾਂ ਜੋ `.vscode/launch.json` ਅਤੇ `tasks.json` F5 ਡੀਬੱਗਿੰਗ ਲਈ ਠੀਕ ਤਰ੍ਹਾਂ ਲਾਗੂ ਹੋਣ।

### ਮੁੱਖ ਫ਼ਾਈਲਾਂ ਬਾਰੇ ਜਾਣਕਾਰੀ

| ਫ਼ਾਈਲ | ਮਕਸਦ |
|------|---------|
| `agent.yaml` | ਘੋਸ਼ਿਤ ਕਰਦਾ ਹੈ `kind: hosted`, env vars ਦੀ ਮੈਪਿੰਗ ਕਰਦਾ ਹੈ, ਅਤੇ ਪਰਿਭਾਸ਼ਿਤ ਕਰਦਾ ਹੈ `/responses` ਪ੍ਰੋਟੋਕੋਲ |
| `main.py` | ਸਟੱਬ: ਇੱਕ `FoundryChatClient` → `Agent` → `ResponsesHostServer`। ਤੁਸੀਂ ਇਸ ਦੀ ਥਾਂ 4 ਏਜੰਟ ਅਤੇ `WorkflowBuilder` ਮੋਡੀਊਲ 3 ਵਿੱਚ ਰੱਖਦੇ ਹੋ |
| `Dockerfile` | `python:3.12-slim`, ਇੰਸਟਾਲ ਕਰਦਾ ਹੈ `requirements.txt`, ਪੋਰਟ 8088 ਉਪਲਬਧ ਕਰਵਾਉਂਦਾ ਹੈ, ਚਲਾਉਂਦਾ ਹੈ `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **ਹਵਾਲਾ:** ਵੇਖੋ [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) ਅਤੇ [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) ਤਿਆਰ ਕੀਤੀ ਪੂਰੀ ਸਮੱਗਰੀ ਲਈ।

---

### ✅ ਜਾਂਚ-ਬਿੰਦੂ

- [ ] ਵਿਜ਼ਾਰਡ ਰਾਹੀਂ ਢਾਂਚਾ ਤਿਆਰ ਹੋ ਗਿਆ - ਨਵਾਂ ਪ੍ਰੋਜੈਕਟ ਫੋਲਡਰ Explorer ਵਿੱਚ ਦਿਖਾਈ ਦੇ ਰਿਹਾ ਹੈ
- [ ] ਸਾਰੀਆਂ ਉਮੀਦ ਕੀਤੀਆਂ ਫ਼ਾਈਲਾਂ ਮੌਜੂਦ ਹਨ: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` ਦਿਖਾਉਂਦਾ ਹੈ `kind: hosted` ਅਤੇ `protocol: responses`
- [ ] `main.py` ਇੰਪੋਰਟ ਕਰਦਾ ਹੈ `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] ਢਾਂਚਾ-ਤਿਆਰ ਕੀਤਾ ਫੋਲਡਰ VS Code ਵਰਕਸਪੇਸ ਦੇ ਰੂਟ ਵਜੋਂ ਖੁੱਲ੍ਹਾ ਹੈ
- [ ] ਤੁਸੀਂ ਸਮਝਦੇ ਹੋ ਕਿ `main.py` ਇੱਕ ਸਟੱਬ ਹੈ - `WorkflowBuilder` ਮੋਡੀਊਲ 3 ਵਿੱਚ ਜੋੜਿਆ ਜਾਂਦਾ ਹੈ

---

**ਪਿਛਲਾ:** [01 - ਮਲਟੀ-ਏਜੰਟ ਆਰਕੀਟੈਕਚਰ ਨੂੰ ਸਮਝੋ](01-understand-multi-agent.md) · **ਅਗਲਾ:** [03 - ਏਜੰਟ ਅਤੇ ਵਾਤਾਵਰਣ ਕੌਂਫਿਗਰ ਕਰੋ →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ਅਸਵੀਕਾਰੋਪਣ**:
ਇਸ ਦਸਤਾਵੇਜ਼ ਦਾ ਅਨੁਵਾਦ ਏਆਈ ਅਨੁਵਾਦ ਸੇਵਾ [Co-op Translator](https://github.com/Azure/co-op-translator) ਦੀ ਵਰਤੋਂ ਕਰਕੇ ਕੀਤਾ ਗਿਆ ਹੈ। ਜਦੋਂ ਕਿ ਅਸੀਂ ਸਹੀਤਾਵਾਂ ਲਈ ਯਤਨਸ਼ੀਲ ਹਾਂ, ਕਿਰਪਾ ਕਰਕੇ ਧਿਆਨ ਰੱਖੋ ਕਿ ਸਵੈਚਾਲਿਤ ਅਨੁਵਾਦਾਂ ਵਿੱਚ ਗਲਤੀਆਂ ਜਾਂ ਅਸਮੱਤਿਆਵਾਂ ਹੋ ਸਕਦੀਆਂ ਹਨ। ਮੂਲ ਦਸਤਾਵੇਜ਼ ਆਪਣੀ ਮੂਲ ਭਾਸ਼ਾ ਵਿੱਚ ਅਧਿਕਾਰਕ ਸਰੋਤ ਮੰਨਿਆ ਜਾਣਾ ਚਾਹੀਦਾ ਹੈ। ਜਰੂਰੀ ਜਾਣਕਾਰੀ ਲਈ, ਪੇਸ਼ੇਵਰ ਮਨੁੱਖੀ ਅਨੁਵਾਦ ਦੀ ਸਿਫ਼ਾਰਸ਼ ਕੀਤੀ ਜਾਂਦੀ ਹੈ। ਅਸੀਂ ਇਸ ਅਨੁਵਾਦ ਦੇ ਉਪਯੋਗ ਤੋਂ ਪੈਦਾ ਹੋਣ ਵਾਲੀਆਂ ਕਿਸੇ ਵੀ ਗਲਤਫਹਿਮੀਆਂ ਜਾਂ ਗਲਤ ਵਿਆਖਿਆਵਾਂ ਲਈ ਜਵਾਬਦੇਹ ਨਹੀਂ ਹਾਂ।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->