# ਸੈੱਟਅੱਪ: ਐਕਸਟੈਂਸ਼ਨ, ਪ੍ਰੋਜੈਕਟ ਅਤੇ ਮਾਡਲ

⏱️ ~15 ਮਿੰਟ

ਇਸ ਮੋਡੀਊਲ ਵਿੱਚ, ਤੁਸੀਂ Foundry Toolkit ਐਕਸਟੈਂਸ਼ਨ ਇੰਸਟਾਲ ਅਤੇ ਤਸਦੀਕ ਕਰਦੇ ਹੋ, ਬਣਾਉਂਦੇ ਹੋ (ਜਾਂ ਕਨੈਕਟ ਕਰਦੇ ਹੋ) ਇੱਕ Foundry ਪ੍ਰੋਜੈਕਟ ਨਾਲ, ਅਤੇ ਉਹ ਮਾਡਲ ਡਿਪਲੌਇ ਕਰਦੇ ਹੋ ਜਿਸਦੀ ਤੁਹਾਡਾ ਏਜੰਟ ਵਰਤੋਂ ਕਰੇਗਾ।

## ਕਦਮ 1: Foundry Toolkit ਇੰਸਟਾਲ ਕਰੋ

**VS Code ਲਈ Foundry Toolkit** ਇਸ ਵਰਕਸ਼ਾਪ ਲਈ ਮੁੱਖ ਐਕਸਟੈਂਸ਼ਨ ਹੈ। ਇਹ ਪ੍ਰੋਜੈਕਟ ਬਣਾਉਣ, ਮਾਡਲ ਡਿਪਲੌਇ ਕਰਨ, ਏਜੰਟ ਸਕੈਫੋਲਡਿੰਗ, ਸਥਾਨਕ ਟੈਸਟਿੰਗ (Agent Inspector), ਅਤੇ ਕਲਾਉਡ ਡਿਪਲੌਇਮੈਂਟ—ਸਭ ਕੁਝ VS Code ਤੋਂ—ਮੁਹੱਈਆ ਕਰਦਾ ਹੈ।

1. VS Code ਖੋਲ੍ਹੋ, ਫਿਰ ਦਬਾਓ `Ctrl+Shift+X` ਖੋਲ੍ਹਣ ਲਈ **ਐਕਸਟੈਂਸ਼ਨ** ਪੈਨਲ।
2. ਖੋਜੋ **Foundry Toolkit**.
3. ਇੰਸਟਾਲ ਕਰੋ **VS Code ਲਈ Foundry Toolkit** (ਪਬਲਿਸ਼ਰ: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. ਇੰਸਟਾਲੇਸ਼ਨ ਤੋਂ ਬਾਅਦ, **Foundry Toolkit** ਆਈਕਨ Activity Bar ਵਿੱਚ ਦਿਖਾਈ ਦਿੰਦਾ ਹੈ (ਖੱਬੇ ਪਾਸੇ ਦੇ ਸਾਈਡਬਾਰ ਵਿੱਚ).

> *ਨੋਟ: ਪੁਰਾਣੇ ਐਕਸਟੈਂਸ਼ਨ ਸੰਸਕਰਣਾਂ ਵਿੱਚ Activity Bar ਉੱਤੇ "AI TOOLKIT" ਦਿਖਾਈ ਦੇ ਸਕਦਾ ਹੈ। ਕਾਰਜਕੁਸ਼ਲਤਾ ਇੱਕੋ ਜਿਹੀ ਹੈ.*

![VS Code Activity Bar ਵਿੱਚ Foundry Toolkit ਆਈਕਨ ਚੁਣਿਆ ਹੋਇਆ ਹੈ, ਅਤੇ ਸਾਈਡਬਾਰ ਵਿੱਚ My Resources ਦਿਖਾਈ ਦੇ ਰਿਹਾ ਹੈ (Models, Agents, Tools, Knowledge ਅਤੇ Evaluations ਵਾਲਾ ਪ੍ਰੋਜੈਕਟ) ਅਤੇ Developer Tools](../../../../../translated_images/pa/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## ਕਦਮ 2: ਆਪਣੀ ਪਹੁੰਚ ਦੇ ਆਧਾਰ 'ਤੇ ਸੈੱਟਅੱਪ ਕਰੋ

> **ਆਪਣਾ ਰਸਤਾ ਚੁਣੋ:** ਹੇਠਾਂ ਉਹ ਭਾਗ ਖੋਲ੍ਹੋ ਜੋ ਤੁਹਾਡੇ ਸੈੱਟਅੱਪ ਨਾਲ ਮੇਲ ਖਾਂਦਾ ਹੈ। ਤੁਹਾਨੂੰ ਸਿਰਫ਼ **ਇੱਕ** ਰਸਤਾ ਪੂਰਾ ਕਰਨ ਦੀ ਲੋੜ ਹੈ।

<details>
<summary><strong>🅰️ ਰਸਤਾ A - Azure ਕਲਾਉਡ (Azure ਸਬਸਕ੍ਰਿਪਸ਼ਨ ਦੀ ਲੋੜ ਹੈ)</strong></summary>

### Azure CLI

1. ਇੱਥੋਂ ਇੰਸਟਾਲ ਕਰੋ [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. ਤਸਦੀਕ ਕਰੋ: `az --version` (2.80.0+ ਦੀ ਉਮੀਦ ਕਰੋ).
3. ਸਾਈਨ ਇਨ ਕਰੋ: `az login`

### ਪ੍ਰਮਾਣੀਕਰਨ ਵਿਕਲਪ

The [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) ਵਰਤਦਾ ਹੈ [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) ਜੋ ਕਈ ਪ੍ਰਮਾਣੀਕਰਨ ਤਰੀਕਿਆਂ ਨੂੰ ਤਰਤੀਬਵਾਰ ਅਜ਼ਮਾਉਂਦਾ ਹੈ। ਆਪਣੇ ਵਾਤਾਵਰਨ ਅਨੁਸਾਰ ਤਰੀਕਾ ਚੁਣੋ:

#### ਵਿਕਲਪ 1: VS Code ਖਾਤੇ (ਵਰਕਸ਼ਾਪਾਂ ਲਈ ਸਿਫ਼ਾਰਸ਼ੀ)
1. ਕਲਿੱਕ ਕਰੋ **ਖਾਤੇ** ਆਈਕਨ (ਵਿਅਕਤੀ ਦੀ ਛਾਇਆ) VS Code ਦੇ ਹੇਠਲੇ-ਖੱਬੇ ਕੋਨੇ ਵਿੱਚ।
2. ਚੁਣੋ **Microsoft Foundry ਵਰਤਣ ਲਈ ਸਾਈਨ ਇਨ ਕਰੋ** (ਜਾਂ **Azure ਨਾਲ ਸਾਈਨ ਇਨ ਕਰੋ**).
3. ਇੱਕ ਬ੍ਰਾਊਜ਼ਰ ਖੁੱਲ੍ਹੇਗਾ—ਉਸ Azure ਖਾਤੇ ਨਾਲ ਸਾਈਨ ਇਨ ਕਰੋ ਜਿਸਨੂੰ ਤੁਹਾਡੀ ਸਬਸਕ੍ਰਿਪਸ਼ਨ ਤੱਕ ਪਹੁੰਚ ਹੈ।
4. VS Code 'ਤੇ ਵਾਪਸ ਆਓ। ਹੇਠਲੇ-ਖੱਬੇ ਕੋਨੇ ਵਿੱਚ ਤੁਹਾਨੂੰ ਆਪਣੇ ਖਾਤੇ ਦਾ ਨਾਮ ਦਿਖਾਈ ਦੇਣਾ ਚਾਹੀਦਾ ਹੈ।

#### ਵਿਕਲਪ 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### ਵਿਕਲਪ 3: ਸਰਵਿਸ ਪ੍ਰਿੰਸੀਪਲ (ਐਂਟਰਪ੍ਰਾਈਜ਼/CI)
ਸੀਮਿਤ ਪਹੁੰਚ ਵਾਲੇ ਵਾਤਾਵਰਨਾਂ ਜਾਂ CI/CD ਪਾਈਪਲਾਈਨਾਂ ਲਈ, ਇਹ ਵਾਤਾਵਰਨ ਵੇਰੀਏਬਲ ਆਪਣੇ `.env` ਫ਼ਾਈਲ ਵਿੱਚ ਸੈੱਟ ਕਰੋ:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **ਕਿਵੇਂ `DefaultAzureCredential` ਕੰਮ ਕਰਦਾ ਹੈ:** ਇਹ ਪਹਿਲਾਂ ਵਾਤਾਵਰਨ ਵੇਰੀਏਬਲ, ਫਿਰ ਮੈਨੇਜਡ ਆਈਡੈਂਟਿਟੀ, ਫਿਰ VS Code ਸਾਈਨ-ਇਨ, ਅਤੇ ਫਿਰ Azure CLI ਅਜ਼ਮਾਉਂਦਾ ਹੈ—ਅਤੇ ਜੋ ਪਹਿਲਾਂ ਸਫਲ ਹੋਵੇ, ਉਸਦੀ ਵਰਤੋਂ ਕਰਦਾ ਹੈ। ਵੇਖੋ [ਕ੍ਰੈਡੈਂਸ਼ਲ ਚੇਨ ਦਸਤਾਵੇਜ਼](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. ਇੰਸਟਾਲ ਕਰੋ: `winget install microsoft.azd` (Windows) ਜਾਂ ਵੇਖੋ [ਇੰਸਟਾਲੇਸ਼ਨ ਦਸਤਾਵੇਜ਼](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. ਤਸਦੀਕ ਕਰੋ: `azd version`
3. ਸਾਈਨ ਇਨ ਕਰੋ: `azd auth login`

### Docker Desktop (ਵਿਕਲਪਿਕ)

Docker ਸਿਰਫ਼ ਉਦੋਂ ਲੋੜੀਂਦਾ ਹੈ ਜਦੋਂ ਤੁਸੀਂ ਸਥਾਨਕ ਤੌਰ 'ਤੇ ਕੰਟੇਨਰ ਬਣਾਉਣਾ ਚਾਹੁੰਦੇ ਹੋ। ਡਿਪਲੌਇਮੈਂਟ ਦੌਰਾਨ Foundry ਐਕਸਟੈਂਸ਼ਨ ਆਪਣੇ ਆਪ ਬਿਲਡ ਕਰਦੀ ਹੈ।

1. ਇੱਥੋਂ ਇੰਸਟਾਲ ਕਰੋ [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. ਤਸਦੀਕ ਕਰੋ: `docker info`

### Azure ਸਬਸਕ੍ਰਿਪਸ਼ਨ ਅਤੇ RBAC

1. ਇੱਥੇ ਸਾਈਨ ਇਨ ਕਰੋ [portal.azure.com](https://portal.azure.com).
2. ਇੱਥੇ ਜਾਓ **ਸਬਸਕ੍ਰਿਪਸ਼ਨਾਂ** ਅਤੇ ਪੁਸ਼ਟੀ ਕਰੋ ਕਿ ਘੱਟੋ-ਘੱਟ ਇੱਕ **ਸਰਗਰਮ**.
3. ਆਪਣੀ **ਸਬਸਕ੍ਰਿਪਸ਼ਨ ID** ਨੋਟ ਕਰੋ—ਤੁਹਾਨੂੰ ਇਹ ਮੋਡੀਊਲ 01 ਵਿੱਚ ਚਾਹੀਦੀ ਹੋਵੇਗੀ।

![Azure Portal ਦਾ Subscriptions ਪੈਨਲ, ਜਿਸ ਵਿੱਚ Subscription ID ਸਮੇਤ ਇੱਕ ਸਰਗਰਮ ਸਬਸਕ੍ਰਿਪਸ਼ਨ ਦਿਖਾਈ ਗਈ ਹੈ](../../../../../translated_images/pa/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC ਦ੍ਰਿਸ਼-ਸਾਰਣੀ

[ਹੋਸਟ ਕੀਤੇ ਏਜੰਟ](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) ਡਿਪਲੌਇਮੈਂਟ ਲਈ **ਡਾਟਾ ਕਾਰਵਾਈ** ਅਨੁਮਤੀਆਂ ਦੀ ਲੋੜ ਹੁੰਦੀ ਹੈ, ਜੋ ਮਿਆਰੀ Azure `Owner` ਅਤੇ `Contributor` ਭੂਮਿਕਾਵਾਂ ਵਿੱਚ **ਸ਼ਾਮਲ** ਨਹੀਂ ਹੁੰਦੀਆਂ। ਤੁਹਾਨੂੰ ਕਿਹੜੀਆਂ ਭੂਮਿਕਾਵਾਂ ਦੀ ਲੋੜ ਹੈ, ਇਹ ਨਿਰਧਾਰਤ ਕਰਨ ਲਈ ਹੇਠਾਂ ਦਿੱਤੀ ਸਾਰਣੀ ਵਰਤੋ:

| ਦ੍ਰਿਸ਼ | ਲੋੜੀਂਦੀਆਂ ਭੂਮਿਕਾਵਾਂ | ਉਹਨਾਂ ਨੂੰ ਕਿੱਥੇ ਨਿਰਧਾਰਤ ਕਰਨਾ ਹੈ |
|----------|---------------|----------------------|
| ਨਵਾਂ Foundry ਪ੍ਰੋਜੈਕਟ ਬਣਾਓ | **Azure AI Owner** Foundry ਸਰੋਤ ਉੱਤੇ | Azure Portal ਵਿੱਚ Foundry ਸਰੋਤ |
| ਮੌਜੂਦਾ ਪ੍ਰੋਜੈਕਟ ਵਿੱਚ ਡਿਪਲੌਇ ਕਰੋ (ਨਵੇਂ ਸਰੋਤ) | **Azure AI Owner** + **Contributor** ਸਬਸਕ੍ਰਿਪਸ਼ਨ ਉੱਤੇ | ਸਬਸਕ੍ਰਿਪਸ਼ਨ + Foundry ਸਰੋਤ |
| ਪੂਰੀ ਤਰ੍ਹਾਂ ਕੌਂਫਿਗਰ ਕੀਤੇ ਪ੍ਰੋਜੈਕਟ ਵਿੱਚ ਡਿਪਲੌਇ ਕਰੋ | **Reader** ਖਾਤੇ ਉੱਤੇ + **Azure AI User** ਪ੍ਰੋਜੈਕਟ ਉੱਤੇ | Azure Portal ਵਿੱਚ ਖਾਤਾ + ਪ੍ਰੋਜੈਕਟ |
| ਸਿਰਫ਼ ਸਥਾਨਕ ਟੈਸਟਿੰਗ (ਕੋਈ ਡਿਪਲੌਇਮੈਂਟ ਨਹੀਂ) | **Azure AI User** ਪ੍ਰੋਜੈਕਟ ਉੱਤੇ | Azure Portal ਵਿੱਚ ਪ੍ਰੋਜੈਕਟ |

> **ਮੁੱਖ ਗੱਲ:** Azure `Owner` ਅਤੇ `Contributor` ਭੂਮਿਕਾਵਾਂ ਸਿਰਫ਼ *ਪ੍ਰਬੰਧਨ* ਅਨੁਮਤੀਆਂ ਨੂੰ ਕਵਰ ਕਰਦੀਆਂ ਹਨ (ARM ਕਾਰਵਾਈਆਂ). ਤੁਹਾਨੂੰ ਲੋੜ ਹੈ [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (ਜਾਂ ਇਸ ਤੋਂ ਉੱਚੀ ਭੂਮਿਕਾ ਦੀ) ਲਈ *ਡਾਟਾ ਕਾਰਵਾਈਆਂ* ਜਿਵੇਂ ਕਿ `agents/write` ਜੋ ਏਜੰਟ ਬਣਾਉਣ ਅਤੇ ਡਿਪਲੌਇ ਕਰਨ ਲਈ ਲੋੜੀਂਦੀ ਹੈ।

## Foundry ਪ੍ਰੋਜੈਕਟ ਨਾਲ ਕਨੈਕਟ ਕਰੋ ਜਾਂ ਬਣਾਓ

![VS Code ਕਮਾਂਡ ਪੈਲੇਟ ਵਿੱਚ Foundry Toolkit ਕਮਾਂਡਾਂ](../../../../../translated_images/pa/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. ਦਬਾਓ `Ctrl+Shift+P` → ਟਾਈਪ ਕਰੋ **Foundry Toolkit: Create Project** → ਇਸਨੂੰ ਚੁਣੋ।
2. ਆਪਣੀ ਚੁਣੋ **Azure ਸਬਸਕ੍ਰਿਪਸ਼ਨ** ਡ੍ਰੌਪਡਾਊਨ ਵਿੱਚੋਂ।
3. ਚੁਣੋ ਜਾਂ ਬਣਾਓ **ਸਰੋਤ ਸਮੂਹ** (ਉਦਾਹਰਨ ਲਈ, `rg-hosted-agents-workshop`).
4. ਚੁਣੋ **ਖੇਤਰ** ਜੋ ਹੋਸਟ ਕੀਤੇ ਏਜੰਟਾਂ ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੋਵੇ: `East US`, `West US 2`, ਜਾਂ `Sweden Central`. ਵੇਖੋ [ਖੇਤਰ ਦੀ ਉਪਲਬਧਤਾ](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. ਪ੍ਰੋਜੈਕਟ ਦਾ ਨਾਮ ਦਰਜ ਕਰੋ (ਉਦਾਹਰਨ ਲਈ, `workshop-agents`).
6. ਪ੍ਰੋਵੀਜ਼ਨਿੰਗ ਲਈ 2–5 ਮਿੰਟ ਉਡੀਕੋ। VS Code ਵਿੱਚ ਪ੍ਰਗਤੀ ਦੀ ਸੂਚਨਾ ਦਿਖਾਈ ਦੇਵੇਗੀ।
7. ਪੂਰਾ ਹੋਣ 'ਤੇ, ਤੁਹਾਡਾ ਪ੍ਰੋਜੈਕਟ ਦਿਖਾਈ ਦੇਵੇਗਾ **Foundry Toolkit** ਸਾਈਡਬਾਰ ਵਿੱਚ, **My Resources**.

![Foundry Toolkit ਸਾਈਡਬਾਰ, ਜਿਸ ਵਿੱਚ My Resources ਹੇਠਾਂ ਪ੍ਰੋਜੈਕਟ ਅਤੇ ਇਸਦੇ Models ਅਤੇ Agents ਨੋਡ ਦਿਖਾਏ ਗਏ ਹਨ](../../../../../translated_images/pa/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## ਮਾਡਲ ਡਿਪਲੌਇ ਕਰੋ ਅਤੇ RBAC ਨਿਰਧਾਰਤ ਕਰੋ

ਤੁਹਾਡੇ ਹੋਸਟ ਕੀਤੇ ਏਜੰਟ ਨੂੰ ਜਵਾਬ ਬਣਾਉਣ ਲਈ ਇੱਕ AI ਮਾਡਲ ਦੀ ਲੋੜ ਹੈ।

#### ਮਾਡਲ ਚੋਣ ਮੈਟ੍ਰਿਕਸ
ਆਪਣੀਆਂ ਲੋੜਾਂ ਅਨੁਸਾਰ, ਤੁਸੀਂ ਵੱਖ-ਵੱਖ ਮਾਡਲ ਪੱਧਰਾਂ ਵਿੱਚੋਂ ਚੁਣ ਸਕਦੇ ਹੋ:

| ਮਾਡਲ | ਇਸ ਲਈ ਸਭ ਤੋਂ ਵਧੀਆ | ਲਾਗਤ | ਨੋਟਸ |
|-------|----------|------|-------|
| `gpt-4.1` | ਉੱਚ-ਗੁਣਵੱਤਾ ਵਾਲੇ, ਬਾਰੀਕ ਅਰਥਾਂ ਵਾਲੇ ਜਵਾਬ | ਵੱਧ | ਸਭ ਤੋਂ ਵਧੀਆ ਨਤੀਜੇ, ਅੰਤਿਮ ਟੈਸਟਿੰਗ ਲਈ ਸਿਫ਼ਾਰਸ਼ੀ |
| `gpt-4.1-mini/gpt-5-mini` | ਤੇਜ਼ ਦੁਹਰਾਈ, ਘੱਟ ਲਾਗਤ | ਘੱਟ | ਵਰਕਸ਼ਾਪ ਵਿਕਾਸ ਅਤੇ ਤੇਜ਼ ਟੈਸਟਿੰਗ ਲਈ ਵਧੀਆ |
| `gpt-4.1-nano` | ਹਲਕੇ ਕੰਮ | ਸਭ ਤੋਂ ਘੱਟ | ਸਭ ਤੋਂ ਲਾਗਤ-ਪ੍ਰਭਾਵਸ਼ਾਲੀ, ਪਰ ਜਵਾਬ ਸਧਾਰਨ |

1. ਦਬਾਓ `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (ਜਾਂ ਕਲਿੱਕ ਕਰੋ **Model Catalog** ਸਾਈਡਬਾਰ ਵਿੱਚ, **Developer Tools** → **ਖੋਜੋ**).
2. ਖੋਜੋ **gpt-4.1** ਕੈਟਾਲੌਗ ਵਿੱਚ।
3. ਲੱਭੋ **OpenAI GPT-4.1-mini** (ਜਾਂ `gpt-5-mini` ਬਿਹਤਰ ਗੁਣਵੱਤਾ ਲਈ) ਅਤੇ ਕਲਿੱਕ ਕਰੋ **ਡਿਪਲੌਇ ਕਰੋ**.

![Model Catalog ਵਿੱਚ Microsoft Foundry ਉੱਤੇ ਡਿਪਲੌਇਮੈਂਟ ਲਈ ਉਪਲਬਧ gpt-4.1 ਮਾਡਲ ਦਿਖਾਏ ਗਏ ਹਨ](../../../../../translated_images/pa/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. ਡਿਪਲੌਇਮੈਂਟ ਕੌਂਫਿਗਰੇਸ਼ਨ ਵਿੱਚ:
   - **ਡਿਪਲੌਇਮੈਂਟ ਦਾ ਨਾਮ:** ਡਿਫ਼ਾਲਟ ਨਾਮ ਰਹਿਣ ਦਿਓ ਜਾਂ ਆਪਣਾ ਨਾਮ ਦਰਜ ਕਰੋ। **ਇਹ ਨਾਮ ਯਾਦ ਰੱਖੋ.**
   - **ਟੀਚਾ:** ਚੁਣੋ **Foundry Toolkit ਵਿੱਚ ਡਿਪਲੌਇ ਕਰੋ** → ਆਪਣਾ ਪ੍ਰੋਜੈਕਟ ਚੁਣੋ।
5. ਕਲਿੱਕ ਕਰੋ **ਡਿਪਲੌਇ ਕਰੋ** ਅਤੇ 1–3 ਮਿੰਟ ਉਡੀਕੋ।

> **ਸਿਫ਼ਾਰਸ਼:** ਵਰਤੋ `gpt-4.1-mini/gpt-5-mini` ਵਰਕਸ਼ਾਪ ਲਈ—ਤੇਜ਼, ਕਿਫ਼ਾਇਤੀ ਅਤੇ ਚੰਗੇ ਨਤੀਜੇ ਦਿੰਦਾ ਹੈ।

### ਆਪਣੀਆਂ ਵੈਲਿਊਜ਼ ਨੋਟ ਕਰੋ

ਡਿਪਲੌਇਮੈਂਟ ਤੋਂ ਬਾਅਦ, ਇਹ ਦੋ ਵੈਲਿਊਜ਼ ਨੋਟ ਕਰੋ (ਤੁਹਾਨੂੰ ਇਹ ਮੋਡੀਊਲ 03 ਵਿੱਚ ਚਾਹੀਦੀਆਂ ਹੋਣਗੀਆਂ):

| ਵੈਲਿਊ | ਇਹ ਕਿੱਥੇ ਮਿਲੇਗੀ |
|-------|-----------------|
| **ਪ੍ਰੋਜੈਕਟ ਐਂਡਪੌਇੰਟ** | ਸਾਈਡਬਾਰ ਵਿੱਚ ਆਪਣੇ ਪ੍ਰੋਜੈਕਟ 'ਤੇ ਕਲਿੱਕ ਕਰੋ → ਵੇਰਵੇ ਵਾਲਾ ਦ੍ਰਿਸ਼ URL ਦਿਖਾਉਂਦਾ ਹੈ (ਉਦਾਹਰਨ ਲਈ, `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **ਮਾਡਲ ਡਿਪਲੌਇਮੈਂਟ ਦਾ ਨਾਮ** | ਪ੍ਰੋਜੈਕਟ ਫੈਲਾਓ → **Models** → ਤੁਹਾਡੇ ਡਿਪਲੌਇ ਕੀਤੇ ਮਾਡਲ ਦੇ ਨਾਲ ਵਾਲਾ ਨਾਮ (ਉਦਾਹਰਨ ਲਈ, `gpt-4.1-mini/gpt-5-mini`) |

### RBAC ਭੂਮਿਕਾ ਨਿਰਧਾਰਤ ਕਰੋ

> ⚠️ **ਇਹ ਉਹ ਕਦਮ ਹੈ ਜੋ ਸਭ ਤੋਂ ਵੱਧ ਅਕਸਰ ਛੁੱਟ ਜਾਂਦਾ ਹੈ.** ਸਹੀ ਭੂਮਿਕਾ ਤੋਂ ਬਿਨਾਂ, ਮੋਡੀਊਲ 05 ਵਿੱਚ ਡਿਪਲੌਇਮੈਂਟ ਅਸਫਲ ਹੋ ਜਾਵੇਗੀ।

#### ਮੈਨੂੰ ਕਿਹੜੀ ਭੂਮਿਕਾ ਦੀ ਲੋੜ ਹੈ?
ਤੁਹਾਡੇ ਦ੍ਰਿਸ਼ ਅਨੁਸਾਰ, ਤੁਹਾਨੂੰ ਹੇਠਾਂ ਦਿੱਤੇ ਭੂਮਿਕਾ-ਸੰਯੋਜਨਾਂ ਦੀ ਲੋੜ ਹੈ:

| ਦ੍ਰਿਸ਼ | ਲੋੜੀਂਦੀਆਂ ਭੂਮਿਕਾਵਾਂ | ਉਹਨਾਂ ਨੂੰ ਕਿੱਥੇ ਨਿਰਧਾਰਤ ਕਰਨਾ ਹੈ |
|----------|---------------|----------------------|
| ਨਵਾਂ Foundry ਪ੍ਰੋਜੈਕਟ ਬਣਾਓ | **Azure AI Owner** Foundry ਸਰੋਤ ਉੱਤੇ | Azure Portal ਵਿੱਚ Foundry ਸਰੋਤ |
| ਮੌਜੂਦਾ ਪ੍ਰੋਜੈਕਟ ਵਿੱਚ ਡਿਪਲੌਇ ਕਰੋ (ਨਵੇਂ ਸਰੋਤ) | **Azure AI Owner** + **Contributor** ਸਬਸਕ੍ਰਿਪਸ਼ਨ ਉੱਤੇ | ਸਬਸਕ੍ਰਿਪਸ਼ਨ + Foundry ਸਰੋਤ |
| ਪੂਰੀ ਤਰ੍ਹਾਂ ਕੌਂਫਿਗਰ ਕੀਤੇ ਪ੍ਰੋਜੈਕਟ ਵਿੱਚ ਡਿਪਲੌਇ ਕਰੋ | **Reader** ਖਾਤੇ ਉੱਤੇ + **Azure AI User** ਪ੍ਰੋਜੈਕਟ ਉੱਤੇ | Azure Portal ਵਿੱਚ ਖਾਤਾ + ਪ੍ਰੋਜੈਕਟ |

**ਮੁੱਖ ਗੱਲ:** Azure `Owner` ਅਤੇ `Contributor` ਭੂਮਿਕਾਵਾਂ ਸਿਰਫ਼ *ਪ੍ਰਬੰਧਨ* ਅਨੁਮਤੀਆਂ ਨੂੰ ਕਵਰ ਕਰਦੀਆਂ ਹਨ। ਤੁਹਾਨੂੰ ਲੋੜ ਹੈ **Azure AI User** (ਜਾਂ ਇਸ ਤੋਂ ਉੱਚੀ ਭੂਮਿਕਾ ਦੀ) ਲਈ *ਡਾਟਾ ਕਾਰਵਾਈਆਂ* ਜਿਵੇਂ ਕਿ `agents/write` ਏਜੰਟ ਬਣਾਉਣ ਅਤੇ ਡਿਪਲੌਇ ਕਰਨ ਲਈ ਲੋੜੀਂਦੀ।

1. ਖੋਲ੍ਹੋ [portal.azure.com](https://portal.azure.com).
2. ਆਪਣੇ **Foundry ਪ੍ਰੋਜੈਕਟ** ਦਾ ਨਾਮ ਖੋਜੋ → ਨਤੀਜੇ ਵਿੱਚ ਇਸ ਕਿਸਮ ਵਾਲੇ 'ਤੇ ਕਲਿੱਕ ਕਰੋ **"Foundry Toolkit ਪ੍ਰੋਜੈਕਟ"** (ਮੂਲ ਖਾਤਾ ਨਹੀਂ).
3. ਕਲਿੱਕ ਕਰੋ **ਪਹੁੰਚ ਨਿਯੰਤਰਣ (IAM)** ਖੱਬੇ ਪਾਸੇ ਦੇ ਨੈਵੀਗੇਸ਼ਨ ਵਿੱਚ।
4. ਕਲਿੱਕ ਕਰੋ **+ ਸ਼ਾਮਲ ਕਰੋ** → **ਭੂਮਿਕਾ ਨਿਰਧਾਰਨ ਸ਼ਾਮਲ ਕਰੋ**.
5. **Role ਟੈਬ:** ਖੋਜੋ **Azure AI User**, ਇਸਨੂੰ ਚੁਣੋ, ਕਲਿੱਕ ਕਰੋ **ਅੱਗੇ**.
6. **Members ਟੈਬ:** ਚੁਣੋ **ਯੂਜ਼ਰ, ਗਰੁੱਪ ਜਾਂ ਸਰਵਿਸ ਪ੍ਰਿੰਸੀਪਲ** → ਕਲਿੱਕ ਕਰੋ **+ ਮੈਂਬਰ ਚੁਣੋ** → ਆਪਣੇ ਆਪ ਨੂੰ ਲੱਭੋ ਅਤੇ ਚੁਣੋ → ਕਲਿੱਕ ਕਰੋ **ਚੁਣੋ**.
7. ਕਲਿੱਕ ਕਰੋ **ਸਮੀਖਿਆ ਕਰੋ + ਨਿਰਧਾਰਤ ਕਰੋ** → **ਸਮੀਖਿਆ ਕਰੋ + ਨਿਰਧਾਰਤ ਕਰੋ** ਦੁਬਾਰਾ।
8. **1–2 ਮਿੰਟ ਉਡੀਕੋ** ਲਾਗੂ ਹੋਣ ਲਈ।

> **ਇਹ ਭੂਮਿਕਾ ਕਿਉਂ?** Azure `Owner`/`Contributor` ਸਿਰਫ਼ ਪ੍ਰਬੰਧਨ ਅਨੁਮਤੀਆਂ ਦਿੰਦਾ ਹੈ। **Azure AI User** ਭੂਮਿਕਾ `agents/write` ਏਜੰਟ ਬਣਾਉਣ ਅਤੇ ਡਿਪਲੌਇ ਕਰਨ ਲਈ ਲੋੜੀਂਦੀ ਡਾਟਾ ਕਾਰਵਾਈ ਦਿੰਦੀ ਹੈ। ਵੇਖੋ [Foundry RBAC ਦਸਤਾਵੇਜ਼](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure Portal ਦਾ Access Control IAM ਪੰਨਾ, ਜਿਸ ਵਿੱਚ Azure AI User ਭੂਮਿਕਾ ਨਿਰਧਾਰਨ ਦਿਖਾਇਆ ਗਿਆ ਹੈ](../../../../../translated_images/pa/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ ਰਸਤਾ B - ਸਥਾਨਕ / ਮੁਫ਼ਤ ਪੱਧਰ (Azure ਸਬਸਕ੍ਰਿਪਸ਼ਨ ਦੀ ਲੋੜ ਨਹੀਂ)</strong></summary>

### Foundry Local

Foundry Local ਤੁਹਾਨੂੰ ਆਪਣੇ ਕੰਪਿਊਟਰ 'ਤੇ AI ਮਾਡਲ ਚਲਾਉਣ ਦਿੰਦਾ ਹੈ—ਕਲਾਉਡ ਖਾਤੇ ਦੀ ਲੋੜ ਨਹੀਂ। ਤੁਸੀਂ ਹੇਠਾਂ ਦਿੱਤੇ ਤਰੀਕੇ ਨਾਲ ਮਾਡਲ ਕੈਟਾਲੌਗ ਰਾਹੀਂ Foundry Toolkit ਦੀ ਵਰਤੋਂ ਕਰਕੇ Foundry Local ਮਾਡਲਾਂ ਤੱਕ ਪਹੁੰਚ ਕਰ ਸਕਦੇ ਹੋ:

1. Foundry Toolkit ਐਕਸਟੈਂਸ਼ਨ 'ਤੇ ਜਾਓ।
2. Foundry Toolkit ਨੈਵੀਗੇਸ਼ਨ ਵਿੱਚ ਜਾਓ **Developer Tools** > ਅਤੇ ਚੁਣੋ **Model Catalog**
3. ਨਵੀਂ ਵਿੰਡੋ ਵਿੱਚ, ਚੁਣੋ **local** ਨੈਵੀਗੇਸ਼ਨ ਬਾਰ ਵਿੱਚੋਂ। 
4. ਹੇਠਾਂ ਸਕ੍ਰੋਲ ਕਰੋ **Phi 4 Mini,** ਅਤੇ ਕਲਿੱਕ ਕਰੋ **ਸ਼ਾਮਲ ਕਰਨ ਵਾਲਾ ਬਟਨ** ਇੱਕ ਪੌਪ-ਅੱਪ ਦਿਖਾਈ ਦੇਵੇਗਾ, ਜੋ ਦੱਸੇਗਾ ਕਿ ਮਾਡਲ ਡਾਊਨਲੋਡ ਹੋ ਰਿਹਾ ਹੈ।
5. ਮਾਡਲ ਡਾਊਨਲੋਡ ਹੋ ਜਾਣ ਤੋਂ ਬਾਅਦ, ਤੁਸੀਂ ਅਗਲੇ ਕਦਮ 'ਤੇ ਜਾ ਸਕਦੇ ਹੋ।

</details>

### ✅ ਜਾਂਚ-ਬਿੰਦੂ


- [ ] `Ctrl+Shift+P` → "Foundry Toolkit" ਵਿੱਚ ਉਪਲਬਧ ਕਮਾਂਡਾਂ ਦਿਖਦੀਆਂ ਹਨ
- [ ] Foundry Toolkit ਐਕਸਟੈਂਸ਼ਨ ਇੰਸਟਾਲ ਹੈ ਅਤੇ ਸਾਈਡਬਾਰ ਬਿਨਾਂ ਗਲਤੀਆਂ ਦੇ ਲੋਡ ਹੁੰਦਾ ਹੈ
- [ ] VS Code ਖੁੱਲ੍ਹਦਾ ਹੈ ਅਤੇ ਠੀਕ ਤਰ੍ਹਾਂ ਚੱਲਦਾ ਹੈ
- [ ] `python --version` 3.12+ ਦਿਖਾਉਂਦਾ ਹੈ
- [ ] VS Code Activity Bar ਵਿੱਚ Foundry Toolkit ਆਈਕਨ ਦਿਖਾਈ ਦਿੰਦਾ ਹੈ
- [ ] **ਰਸਤਾ A:** `az login` ਸਫਲ ਹੁੰਦਾ ਹੈ, ਸਬਸਕ੍ਰਿਪਸ਼ਨ ਸਰਗਰਮ ਹੈ
- [ ] **ਰਸਤਾ B:** Foundry Local ਚੱਲ ਰਿਹਾ ਹੈ (`foundry local status`)
- [ ] **ਰਸਤਾ A:** Foundry ਪ੍ਰੋਜੈਕਟ ਸਾਈਡਬਾਰ ਵਿੱਚ ਦਿਖਾਈ ਦਿੰਦਾ ਹੈ, ਮਾਡਲ ਡਿਪਲੌਇ ਹੈ, Azure AI User ਭੂਮਿਕਾ ਨਿਰਧਾਰਤ ਹੈ
- [ ] **ਰਸਤਾ B:** Foundry Local ਮਾਡਲ ਨਾਲ ਚੱਲ ਰਿਹਾ ਹੈ
- [ ] ਤੁਸੀਂ ਨੋਟ ਕਰ ਲਏ ਹਨ ਆਪਣੇ **ਐਂਡਪੌਇੰਟ** ਅਤੇ **ਮਾਡਲ ਡਿਪਲੌਇਮੈਂਟ ਦਾ ਨਾਮ**



**ਪਿਛਲਾ:** [00 - ਪੂਰਵ-ਲੋੜਾਂ](00-prerequisites.md) · **ਅਗਲਾ:** [02 - ਹੋਸਟ ਕੀਤਾ ਏਜੰਟ ਬਣਾਓ →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ਅਸਵੀਕਾਰੋਪਣ**:
ਇਸ ਦਸਤਾਵੇਜ਼ ਦਾ ਅਨੁਵਾਦ ਏਆਈ ਅਨੁਵਾਦ ਸੇਵਾ [Co-op Translator](https://github.com/Azure/co-op-translator) ਦੀ ਵਰਤੋਂ ਕਰਕੇ ਕੀਤਾ ਗਿਆ ਹੈ। ਜਦੋਂ ਕਿ ਅਸੀਂ ਸਹੀਤਾਵਾਂ ਲਈ ਯਤਨਸ਼ੀਲ ਹਾਂ, ਕਿਰਪਾ ਕਰਕੇ ਧਿਆਨ ਰੱਖੋ ਕਿ ਸਵੈਚਾਲਿਤ ਅਨੁਵਾਦਾਂ ਵਿੱਚ ਗਲਤੀਆਂ ਜਾਂ ਅਸਮੱਤਿਆਵਾਂ ਹੋ ਸਕਦੀਆਂ ਹਨ। ਮੂਲ ਦਸਤਾਵੇਜ਼ ਆਪਣੀ ਮੂਲ ਭਾਸ਼ਾ ਵਿੱਚ ਅਧਿਕਾਰਕ ਸਰੋਤ ਮੰਨਿਆ ਜਾਣਾ ਚਾਹੀਦਾ ਹੈ। ਜਰੂਰੀ ਜਾਣਕਾਰੀ ਲਈ, ਪੇਸ਼ੇਵਰ ਮਨੁੱਖੀ ਅਨੁਵਾਦ ਦੀ ਸਿਫ਼ਾਰਸ਼ ਕੀਤੀ ਜਾਂਦੀ ਹੈ। ਅਸੀਂ ਇਸ ਅਨੁਵਾਦ ਦੇ ਉਪਯੋਗ ਤੋਂ ਪੈਦਾ ਹੋਣ ਵਾਲੀਆਂ ਕਿਸੇ ਵੀ ਗਲਤਫਹਿਮੀਆਂ ਜਾਂ ਗਲਤ ਵਿਆਖਿਆਵਾਂ ਲਈ ਜਵਾਬਦੇਹ ਨਹੀਂ ਹਾਂ।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->