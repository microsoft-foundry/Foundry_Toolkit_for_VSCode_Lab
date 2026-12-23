# ਮੋਡੀਊਲ 6 - Foundry Agent Service 'ਤੇ ਡਿਪਲੌਇ ਕਰੋ

⏱️ ~10 ਮਿੰਟ

ਇਸ ਮੋਡੀਊਲ ਵਿੱਚ, ਤੁਸੀਂ ਆਪਣੇ ਸਥਾਨਕ ਤੌਰ 'ਤੇ ਟੈਸਟ ਕੀਤੇ multi-agent workflow ਨੂੰ ਡਿਪਲੌਇ ਕਰਦੇ ਹੋ [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) ਵਜੋਂ ਇੱਕ **Hosted Agent**. ਡਿਪਲੌਇਮੈਂਟ ਪ੍ਰਕਿਰਿਆ ਇੱਕ Docker container image ਬਣਾਉਂਦੀ ਹੈ, ਇਸਨੂੰ [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)ਵਿੱਚ ਪੁਸ਼ ਕਰਦੀ ਹੈ, ਅਤੇ [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **ਲੈਬ 01 ਨਾਲ ਮੁੱਖ ਫ਼ਰਕ:** ਡਿਪਲੌਇਮੈਂਟ ਪ੍ਰਕਿਰਿਆ ਇੱਕੋ ਜਿਹੀ ਹੈ। Foundry ਤੁਹਾਡੇ multi-agent workflow ਨੂੰ ਇੱਕੋ hosted agent ਵਜੋਂ ਮੰਨਦਾ ਹੈ - ਜਟਿਲਤਾ container ਦੇ ਅੰਦਰ ਹੁੰਦੀ ਹੈ, ਪਰ deployment surface ਇੱਕੋ ਜਿਹਾ ਹੈ `/responses` endpoint।

### ਡਿਪਲੌਇਮੈਂਟ ਪਾਈਪਲਾਈਨ

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## ਲੋੜੀਂਦੀਆਂ ਚੀਜ਼ਾਂ ਦੀ ਜਾਂਚ

ਡਿਪਲੌਇ ਕਰਨ ਤੋਂ ਪਹਿਲਾਂ, ਹੇਠਾਂ ਦਿੱਤੀ ਹਰ ਚੀਜ਼ ਦੀ ਪੁਸ਼ਟੀ ਕਰੋ:

1. **Agent ਸਥਾਨਕ smoke tests ਪਾਸ ਕਰਦਾ ਹੈ:**
   - ਤੁਸੀਂ ਦੋਵੇਂ smoke tests ਪੂਰੇ ਕੀਤੇ ਹਨ [ਮੋਡੀਊਲ 5](05-test-locally.md) ਅਤੇ workflow ਨੇ gap cards ਅਤੇ Microsoft Learn URLs ਸਮੇਤ ਪੂਰਾ ਆਉਟਪੁੱਟ ਤਿਆਰ ਕੀਤਾ ਹੈ।

2. **ਤੁਹਾਡੇ ਕੋਲ [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) ਭੂਮਿਕਾ ਹੈ** (ਡਿਪਲੌਇ ਕਰਨ ਲਈ, ਘੱਟੋ-ਘੱਟ ਤੁਹਾਨੂੰ **Foundry Project Manager** ਪ੍ਰੋਜੈਕਟ ਦੇ ਦਾਇਰੇ 'ਤੇ):

   > **ਨੋਟ:** Foundry RBAC ਭੂਮਿਕਾਵਾਂ ਦੇ ਨਾਮ ਹਾਲ ਹੀ ਵਿੱਚ ਬਦਲੇ ਗਏ ਹਨ - **Foundry User**, **Foundry Owner**, ਅਤੇ **Foundry Project Manager** ਦੇ ਪੁਰਾਣੇ ਨਾਮ ਕ੍ਰਮਵਾਰ Azure AI User, Azure AI Owner, ਅਤੇ Azure AI Project Manager ਸਨ। ਭੂਮਿਕਾ IDs ਅਤੇ ਇਜਾਜ਼ਤਾਂ ਵਿੱਚ ਕੋਈ ਬਦਲਾਅ ਨਹੀਂ ਹੋਇਆ।

   - ਇਸ ਦੀ ਪੁਸ਼ਟੀ ਕਰੋ [Azure Portal](https://portal.azure.com) → ਆਪਣੇ Foundry **ਪ੍ਰੋਜੈਕਟ** ਸਰੋਤ → **ਪਹੁੰਚ ਨਿਯੰਤਰਣ (IAM)** → **ਭੂਮਿਕਾ ਅਸਾਈਨਮੈਂਟਾਂ** → ਪੁਸ਼ਟੀ ਕਰੋ ਕਿ **Foundry User** (ਜਾਂ ਇਸ ਤੋਂ ਉੱਚੀ ਭੂਮਿਕਾ) ਤੁਹਾਡੇ ਖਾਤੇ ਲਈ ਸੂਚੀਬੱਧ ਹੈ।

3. **ਤੁਸੀਂ VS Code ਵਿੱਚ Azure ਵਿੱਚ ਸਾਈਨ ਇਨ ਕੀਤਾ ਹੋਇਆ ਹੈ:**
   - VS Code ਦੇ ਹੇਠਲੇ-ਖੱਬੇ ਕੋਨੇ ਵਿੱਚ Accounts ਆਈਕਨ ਵੇਖੋ। ਤੁਹਾਡੇ ਖਾਤੇ ਦਾ ਨਾਮ ਦਿਖਾਈ ਦੇਣਾ ਚਾਹੀਦਾ ਹੈ।

4. **`agent.yaml` ਦੇ ਸਹੀ ਮੁੱਲ ਹਨ:**
   - ਖੋਲ੍ਹੋ `PersonalCareerCopilot/agent.yaml` ਅਤੇ ਜਾਂਚੋ:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` ਹੈ **ਨਹੀਂ** ਇੱਥੇ ਸੂਚੀਬੱਧ ਹੈ - Foundry ਇਸਨੂੰ ਰਨਟਾਈਮ 'ਤੇ ਜੋੜਦਾ ਹੈ। ਸਿਰਫ਼ `AZURE_AI_MODEL_DEPLOYMENT_NAME` ਨੂੰ ਘੋਸ਼ਿਤ ਕਰਨ ਦੀ ਲੋੜ ਹੈ।

5. **`requirements.txt` ਦੇ ਸਹੀ ਵਰਜਨ ਹਨ:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## ਕਦਮ 1: ਡਿਪਲੌਇਮੈਂਟ ਸ਼ੁਰੂ ਕਰੋ

### ਵਿਕਲਪ A: Agent Inspector ਤੋਂ ਡਿਪਲੌਇ ਕਰੋ (ਸਿਫ਼ਾਰਸ਼ੀ)

ਜੇ Agent Inspector ਖੁੱਲ੍ਹਾ ਰੱਖ ਕੇ F5 ਰਾਹੀਂ agent ਚੱਲ ਰਿਹਾ ਹੈ:

1. Agent Inspector ਪੈਨਲ ਦੇ **ਉੱਪਰਲੇ-ਸੱਜੇ ਕੋਨੇ** ਵੱਲ ਵੇਖੋ।
2. ਬਟਨ 'ਤੇ **ਡਿਪਲੌਇ** ਕਲਿੱਕ ਕਰੋ (ਉੱਪਰ ਵੱਲ ਤੀਰ ↑ ਵਾਲਾ ਬੱਦਲ ਆਈਕਨ).
3. ਡਿਪਲੌਇਮੈਂਟ ਵਿਜ਼ਾਰਡ ਖੁੱਲ੍ਹ ਜਾਵੇਗਾ।

![Agent Inspector ਦੇ ਉੱਪਰਲੇ-ਸੱਜੇ ਕੋਨੇ ਵਿੱਚ Deploy ਬਟਨ ਦਿਖ ਰਿਹਾ ਹੈ (ਬੱਦਲ ਆਈਕਨ)](../../../../../translated_images/pa/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### ਵਿਕਲਪ B: Command Palette ਤੋਂ ਡਿਪਲੌਇ ਕਰੋ

1. ਦਬਾਓ `Ctrl+Shift+P` ਖੋਲ੍ਹਣ ਲਈ **Command Palette**.
2. ਟਾਈਪ ਕਰੋ: **Foundry Toolkit: Deploy Hosted Agent** ਅਤੇ ਇਸਨੂੰ ਚੁਣੋ।
3. ਡਿਪਲੌਇਮੈਂਟ ਵਿਜ਼ਾਰਡ ਖੁੱਲ੍ਹ ਜਾਵੇਗਾ।

---

## ਕਦਮ 2: ਡਿਪਲੌਇਮੈਂਟ ਕੌਂਫਿਗਰ ਕਰੋ

### 2.1 ਟਾਰਗੇਟ ਪ੍ਰੋਜੈਕਟ ਚੁਣੋ

1. ਇੱਕ ਡ੍ਰੌਪਡਾਊਨ ਤੁਹਾਡੇ Foundry ਪ੍ਰੋਜੈਕਟ ਦਿਖਾਉਂਦਾ ਹੈ।
2. ਉਹ ਪ੍ਰੋਜੈਕਟ ਚੁਣੋ ਜੋ ਤੁਸੀਂ ਵਰਕਸ਼ਾਪ ਦੌਰਾਨ ਵਰਤਿਆ ਸੀ (ਉਦਾਹਰਨ ਲਈ, `workshop-agents`).

### 2.2 container agent ਫ਼ਾਈਲ ਚੁਣੋ

1. ਤੁਹਾਨੂੰ agent ਦਾ entry point ਚੁਣਨ ਲਈ ਕਿਹਾ ਜਾਵੇਗਾ।
2. ਇੱਥੇ ਜਾਓ `workshop/lab02-multi-agent/PersonalCareerCopilot/` ਅਤੇ ਚੁਣੋ **`main.py`**.

### 2.3 ਸਰੋਤ ਕੌਂਫਿਗਰ ਕਰੋ

| ਸੈਟਿੰਗ | ਸਿਫ਼ਾਰਸ਼ੀ ਮੁੱਲ | ਨੋਟਸ |
|---------|------------------|-------|
| **ਡਿਪਲੌਇਮੈਂਟ ਵਿਧੀ** | **Container** (ਸਿਫ਼ਾਰਸ਼ੀ) ਜਾਂ **Code** | Container ਇੱਕ Docker image ਬਣਾਉਂਦਾ ਹੈ; Code ਸਰੋਤ ਨੂੰ ZIP ਵਜੋਂ ਅੱਪਲੋਡ ਕਰਦਾ ਹੈ (ਪ੍ਰੀਵਿਊ) |
| **Container Registry** | **ਡਿਫ਼ਾਲਟ ACR** | Foundry ਤੁਹਾਡੇ ਲਈ ਇੱਕ ਬਣਾਉਂਦਾ ਅਤੇ ਪ੍ਰਬੰਧਿਤ ਕਰਦਾ ਹੈ |
| **CPU** | `0.5` | ਡਿਫ਼ਾਲਟ। Multi-agent workflows ਨੂੰ ਵੱਧ CPU ਦੀ ਲੋੜ ਨਹੀਂ ਹੁੰਦੀ ਕਿਉਂਕਿ model calls I/O-ਬਾਊਂਡ ਹੁੰਦੀਆਂ ਹਨ |
| **ਮੈਮੋਰੀ** | `1.0Gi` | ਡਿਫ਼ਾਲਟ। ਜੇ ਤੁਸੀਂ ਵੱਡੇ ਡਾਟਾ ਪ੍ਰੋਸੈਸਿੰਗ ਟੂਲ ਜੋੜਦੇ ਹੋ ਤਾਂ ਵਧਾਓ |

---

## ਕਦਮ 3: ਪੁਸ਼ਟੀ ਕਰੋ ਅਤੇ ਡਿਪਲੌਇ ਕਰੋ

1. ਵਿਜ਼ਾਰਡ ਡਿਪਲੌਇਮੈਂਟ ਦਾ ਸਾਰ ਦਿਖਾਉਂਦਾ ਹੈ।
2. ਜਾਂਚੋ ਅਤੇ ਕਲਿੱਕ ਕਰੋ **ਪੁਸ਼ਟੀ ਕਰੋ ਅਤੇ ਡਿਪਲੌਇ ਕਰੋ**.
3. VS Code ਵਿੱਚ ਪ੍ਰਗਤੀ ਵੇਖੋ।

### ਡਿਪਲੌਇਮੈਂਟ ਦੌਰਾਨ ਕੀ ਹੁੰਦਾ ਹੈ

VS Code ਦਾ **ਆਉਟਪੁੱਟ** ਪੈਨਲ ਵੇਖੋ ("Microsoft Foundry" ਡ੍ਰੌਪਡਾਊਨ ਚੁਣੋ):

1. **Docker build** - ਤੁਹਾਡੇ `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker push** - image ਨੂੰ ACR 'ਤੇ ਪੁਸ਼ ਕਰਦਾ ਹੈ (ਪਹਿਲੀ ਵਾਰ ਡਿਪਲੌਇ ਕਰਨ 'ਤੇ 1-3 ਮਿੰਟ).

3. **Agent ਰਜਿਸਟ੍ਰੇਸ਼ਨ** - Foundry ਇਸਦੀ ਵਰਤੋਂ ਕਰਕੇ hosted agent ਬਣਾਉਂਦਾ ਹੈ `agent.yaml` metadata। Agent ਦਾ ਨਾਮ ਹੈ `PersonalCareerCopilot`.

4. **Container ਸ਼ੁਰੂ ਹੋਣਾ** - Container Foundry ਦੇ ਪ੍ਰਬੰਧਿਤ ਬੁਨਿਆਦੀ ਢਾਂਚੇ ਵਿੱਚ ਸਿਸਟਮ-ਪ੍ਰਬੰਧਿਤ ਪਛਾਣ ਨਾਲ ਸ਼ੁਰੂ ਹੁੰਦਾ ਹੈ।

> **ਪਹਿਲੀ ਡਿਪਲੌਇਮੈਂਟ ਵਿੱਚ ਵੱਧ ਸਮਾਂ ਲੱਗਦਾ ਹੈ** (Docker ਸਾਰੀਆਂ layers ਪੁਸ਼ ਕਰਦਾ ਹੈ)। ਬਾਅਦ ਦੀਆਂ ਡਿਪਲੌਇਮੈਂਟਾਂ ਵਿੱਚ ਕੈਸ਼ ਕੀਤੀਆਂ layers ਮੁੜ ਵਰਤੀਆਂ ਜਾਂਦੀਆਂ ਹਨ ਅਤੇ ਉਹ ਤੇਜ਼ ਹੁੰਦੀਆਂ ਹਨ।

### Multi-agent ਲਈ ਖ਼ਾਸ ਨੋਟਸ

- **ਸਾਰੇ ਚਾਰ agents ਇੱਕੋ container ਦੇ ਅੰਦਰ ਹਨ.** Foundry ਨੂੰ ਇੱਕੋ hosted agent ਦਿਖਾਈ ਦਿੰਦਾ ਹੈ। WorkflowBuilder graph ਅੰਦਰੂਨੀ ਤੌਰ 'ਤੇ ਚੱਲਦਾ ਹੈ।
- **MCP calls ਬਾਹਰ ਵੱਲ ਜਾਂਦੀਆਂ ਹਨ.** Container ਨੂੰ ਪਹੁੰਚਣ ਲਈ ਇੰਟਰਨੈੱਟ ਦੀ ਲੋੜ ਹੈ `https://learn.microsoft.com/api/mcp`। Foundry ਦਾ ਪ੍ਰਬੰਧਿਤ ਬੁਨਿਆਦੀ ਢਾਂਚਾ ਇਹ ਸਹੂਲਤ ਮੂਲ ਰੂਪ ਵਿੱਚ ਦਿੰਦਾ ਹੈ।
- **[Managed Identity](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry ਆਪਣੇ ਆਪ ਇੱਕ **ਹਰ agent ਲਈ ਸਮਰਪਿਤ Entra ਪਛਾਣ** ਹਰ Hosted agent ਲਈ ਡਿਪਲੌਇਮੈਂਟ ਸਮੇਂ ਬਣਾਉਂਦਾ ਹੈ। hosted ਵਾਤਾਵਰਨ ਵਿੱਚ, `DefaultAzureCredential` ਆਪਣੇ ਆਪ ਇਸ agent ਪਛਾਣ 'ਤੇ ਹੱਲ ਹੁੰਦਾ ਹੈ - managed identity ਦੀ ਕੋਈ ਹੱਥੀਂ ਕੌਂਫਿਗਰੇਸ਼ਨ ਲੋੜੀਂਦੀ ਨਹੀਂ ਹੈ।

---

## ਕਦਮ 4: ਡਿਪਲੌਇਮੈਂਟ ਸਥਿਤੀ ਦੀ ਪੁਸ਼ਟੀ ਕਰੋ

1. ਖੋਲ੍ਹੋ **Foundry Toolkit** ਸਾਈਡਬਾਰ (Activity Bar ਵਿੱਚ Foundry Toolkit ਆਈਕਨ 'ਤੇ ਕਲਿੱਕ ਕਰੋ).
2. ਵਿੱਚ ਆਪਣੇ ਪ੍ਰੋਜੈਕਟ ਹੇਠਾਂ **My Resources**, 'ਤੇ ਕਲਿੱਕ ਕਰੋ **Agents**, ਫਿਰ **Hosted Agent** ਟੈਬ ਚੁਣੋ।
3. ਕਲਿੱਕ ਕਰੋ **PersonalCareerCopilot** (ਜਾਂ ਆਪਣੇ agent ਦਾ ਨਾਮ).
4. Hosted agent playground **ਖੁੱਲ੍ਹਦਾ ਹੈ** ਟੈਬ 'ਤੇ **Details** ਟੈਬ। ਜਾਂਚੋ **Deployment Details** → **ਸਥਿਤੀ**:

![Hosted agent playground, Details ਟੈਬ ਵਿੱਚ ਖੁੱਲ੍ਹਾ ਹੈ ਅਤੇ Deployment Details ਵਿੱਚ agent ਦੀ ਸਥਿਤੀ Running ਦਿਖਾਈ ਗਈ ਹੈ](../../../../../translated_images/pa/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| ਸਥਿਤੀ | ਅਰਥ |
|--------|---------|
| **ਸਰਗਰਮ** | Agent ਚੱਲ ਰਿਹਾ ਹੈ ਅਤੇ ਬੇਨਤੀਆਂ ਸਵੀਕਾਰ ਕਰਨ ਲਈ ਤਿਆਰ ਹੈ |
| **ਬਣ ਰਿਹਾ ਹੈ** | Container ਸ਼ੁਰੂ ਹੋ ਰਿਹਾ ਹੈ (30–60 ਸਕਿੰਟ ਉਡੀਕੋ) |
| **ਅਸਫਲ** | Container ਸ਼ੁਰੂ ਹੋਣ ਵਿੱਚ ਅਸਫਲ ਰਿਹਾ (ਲੌਗ ਜਾਂਚੋ - ਹੇਠਾਂ ਵੇਖੋ) |

> **ਨੋਟ:** Details **ਟੈਬ ਵਿੱਚ** "Running" ਜਾਂ "Started" ਵਰਗੇ ਲੇਬਲ ਦਿਖ ਸਕਦੇ ਹਨ, ਜਦੋਂ ਕਿ ਅੰਦਰੂਨੀ API ਸਥਿਤੀ `active`/`creating`ਦੀ ਵਰਤੋਂ ਕਰਦੀ ਹੈ। ਦੋਵੇਂ ਡਿਸਪਲੇ ਇੱਕੋ ਸਥਿਤੀ ਦਰਸਾਉਂਦੇ ਹਨ।

> **Multi-agent ਸ਼ੁਰੂ ਹੋਣ ਵਿੱਚ ਵੱਧ ਸਮਾਂ ਲੱਗਦਾ ਹੈ** single-agent ਨਾਲੋਂ, ਕਿਉਂਕਿ ਸ਼ੁਰੂਆਤ ਵੇਲੇ container 4 agent instances ਬਣਾਉਂਦਾ ਹੈ। `creating` 2 ਮਿੰਟ ਤੱਕ

---

## ਆਮ ਡਿਪਲੌਇਮੈਂਟ ਗਲਤੀਆਂ ਅਤੇ ਹੱਲ

### ਗਲਤੀ 1: ਇਜਾਜ਼ਤ ਅਸਵੀਕਾਰ - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**ਹੱਲ:** ਅਸਾਈਨ ਕਰੋ **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** ਭੂਮਿਕਾ (ਪਹਿਲਾਂ **Azure AI User**) ਨੂੰ **ਪ੍ਰੋਜੈਕਟ** ਪੱਧਰ 'ਤੇ। ਵੇਖੋ [ਮੋਡੀਊਲ 8 - ਸਮੱਸਿਆ-ਨਿਵਾਰਣ](08-troubleshooting.md) ਕਦਮ-ਦਰ-ਕਦਮ ਹਦਾਇਤਾਂ ਲਈ।

### ਗਲਤੀ 2: Docker ਚੱਲ ਨਹੀਂ ਰਿਹਾ

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**ਹੱਲ:**
1. Docker Desktop ਸ਼ੁਰੂ ਕਰੋ।
2. "Docker Desktop is running" ਸੁਨੇਹੇ ਦੀ ਉਡੀਕ ਕਰੋ।
3. ਪੁਸ਼ਟੀ ਕਰੋ: `docker info`
4. **Windows:** ਯਕੀਨੀ ਬਣਾਓ ਕਿ Docker Desktop ਸੈਟਿੰਗਾਂ ਵਿੱਚ WSL 2 backend ਸਮਰੱਥ ਹੈ।
5. ਮੁੜ ਕੋਸ਼ਿਸ਼ ਕਰੋ।

### ਗਲਤੀ 3: Docker build ਦੌਰਾਨ pip install ਅਸਫਲ ਹੁੰਦਾ ਹੈ

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**ਹੱਲ:** ਪੁਸ਼ਟੀ ਕਰੋ ਕਿ `requirements.txt` ਮੇਲ ਖਾਂਦਾ ਹੈ:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

ਜੇ build ਫਿਰ ਵੀ ਅਸਫਲ ਹੁੰਦਾ ਹੈ, ਤਾਂ ਤੁਹਾਡਾ Docker network PyPI ਨੂੰ ਰੋਕ ਰਿਹਾ ਹੋ ਸਕਦਾ ਹੈ। ਜਾਂਚੋ `docker info` proxy ਸੈਟਿੰਗਾਂ ਲਈ।

### ਗਲਤੀ 4: hosted agent ਵਿੱਚ MCP tool ਅਸਫਲ ਹੁੰਦਾ ਹੈ

ਜੇ ਡਿਪਲੌਇਮੈਂਟ ਤੋਂ ਬਾਅਦ Gap Analyzer Microsoft Learn URLs ਬਣਾਉਣਾ ਬੰਦ ਕਰ ਦੇਵੇ:

**ਮੂਲ ਕਾਰਨ:** Network policy container ਤੋਂ ਬਾਹਰ ਜਾਣ ਵਾਲੇ HTTPS ਨੂੰ ਰੋਕ ਸਕਦੀ ਹੈ।

**ਹੱਲ:**
1. ਆਮ ਤੌਰ 'ਤੇ Foundry ਦੀ ਡਿਫ਼ਾਲਟ ਕੌਂਫਿਗਰੇਸ਼ਨ ਵਿੱਚ ਇਹ ਸਮੱਸਿਆ ਨਹੀਂ ਹੁੰਦੀ।
2. ਜੇ ਇਹ ਵਾਪਰੇ, ਤਾਂ ਜਾਂਚੋ ਕਿ Foundry ਪ੍ਰੋਜੈਕਟ ਦਾ virtual network ਬਾਹਰ ਜਾਣ ਵਾਲੇ HTTPS ਨੂੰ ਰੋਕਣ ਵਾਲਾ NSG ਤਾਂ ਨਹੀਂ ਵਰਤ ਰਿਹਾ।
3. MCP tool ਵਿੱਚ fallback URLs ਬਣੇ ਹੋਏ ਹਨ, ਇਸ ਲਈ agent ਫਿਰ ਵੀ ਆਉਟਪੁੱਟ ਦੇਵੇਗਾ (ਲਾਈਵ URLs ਤੋਂ ਬਿਨਾਂ).

---

### ਜਾਂਚ-ਬਿੰਦੂ

- [ ] ਡਿਪਲੌਇਮੈਂਟ ਕਮਾਂਡ VS Code ਵਿੱਚ ਬਿਨਾਂ ਗਲਤੀਆਂ ਦੇ ਪੂਰੀ ਹੋਈ
- [ ] Agent ਦਿਖਾਈ ਦਿੰਦਾ ਹੈ **Hosted Agent** ਟੈਬ ਵਿੱਚ, ਜਦੋਂ ਤੁਸੀਂ ਕਲਿੱਕ ਕਰਦੇ ਹੋ **Agents** Foundry Toolkit ਸਾਈਡਬਾਰ ਵਿੱਚ ਆਪਣੇ ਪ੍ਰੋਜੈਕਟ ਹੇਠਾਂ
- [ ] Agent ਦਾ ਨਾਮ ਹੈ `PersonalCareerCopilot` (ਜਾਂ ਤੁਹਾਡਾ ਚੁਣਿਆ ਹੋਇਆ ਨਾਮ)
- [ ] Container ਦੀ ਸਥਿਤੀ ਦਿਖਾਉਂਦੀ ਹੈ **Started** ਜਾਂ **Running**
- [ ] (ਜੇ ਗਲਤੀਆਂ ਹੋਣ) ਤੁਸੀਂ ਗਲਤੀ ਪਛਾਣੀ, ਹੱਲ ਲਾਗੂ ਕੀਤਾ ਅਤੇ ਸਫਲਤਾਪੂਰਵਕ ਮੁੜ ਡਿਪਲੌਇ ਕੀਤਾ

---

**ਪਿਛਲਾ:** [05 - ਸਥਾਨਕ ਤੌਰ 'ਤੇ ਟੈਸਟ ਕਰੋ](05-test-locally.md) · **ਅਗਲਾ:** [07 - Playground ਵਿੱਚ ਪੁਸ਼ਟੀ ਕਰੋ →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ਅਸਵੀਕਾਰੋਪਣ**:
ਇਸ ਦਸਤਾਵੇਜ਼ ਦਾ ਅਨੁਵਾਦ ਏਆਈ ਅਨੁਵਾਦ ਸੇਵਾ [Co-op Translator](https://github.com/Azure/co-op-translator) ਦੀ ਵਰਤੋਂ ਕਰਕੇ ਕੀਤਾ ਗਿਆ ਹੈ। ਜਦੋਂ ਕਿ ਅਸੀਂ ਸਹੀਤਾਵਾਂ ਲਈ ਯਤਨਸ਼ੀਲ ਹਾਂ, ਕਿਰਪਾ ਕਰਕੇ ਧਿਆਨ ਰੱਖੋ ਕਿ ਸਵੈਚਾਲਿਤ ਅਨੁਵਾਦਾਂ ਵਿੱਚ ਗਲਤੀਆਂ ਜਾਂ ਅਸਮੱਤਿਆਵਾਂ ਹੋ ਸਕਦੀਆਂ ਹਨ। ਮੂਲ ਦਸਤਾਵੇਜ਼ ਆਪਣੀ ਮੂਲ ਭਾਸ਼ਾ ਵਿੱਚ ਅਧਿਕਾਰਕ ਸਰੋਤ ਮੰਨਿਆ ਜਾਣਾ ਚਾਹੀਦਾ ਹੈ। ਜਰੂਰੀ ਜਾਣਕਾਰੀ ਲਈ, ਪੇਸ਼ੇਵਰ ਮਨੁੱਖੀ ਅਨੁਵਾਦ ਦੀ ਸਿਫ਼ਾਰਸ਼ ਕੀਤੀ ਜਾਂਦੀ ਹੈ। ਅਸੀਂ ਇਸ ਅਨੁਵਾਦ ਦੇ ਉਪਯੋਗ ਤੋਂ ਪੈਦਾ ਹੋਣ ਵਾਲੀਆਂ ਕਿਸੇ ਵੀ ਗਲਤਫਹਿਮੀਆਂ ਜਾਂ ਗਲਤ ਵਿਆਖਿਆਵਾਂ ਲਈ ਜਵਾਬਦੇਹ ਨਹੀਂ ਹਾਂ।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->