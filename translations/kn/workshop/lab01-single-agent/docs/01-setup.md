# ಸೆಟಪ್: Extension, Project ಮತ್ತು Model

⏱️ ~15 ನಿಮಿಷ

ಈ ಮಾಡ್ಯೂಲ್‌ನಲ್ಲಿ, ನೀವು Foundry Toolkit extension ಅನ್ನು ಇನ್‌ಸ್ಟಾಲ್ ಮಾಡಿ ಪರಿಶೀಲಿಸುತ್ತೀರಿ, (ಗೆ ಸಂಪರ್ಕಿಸುತ್ತೀರಿ ಅಥವಾ) Foundry project ಅನ್ನು ರಚಿಸಿ, ನಿಮ್ಮ agent ಬಳಸುವ model ಅನ್ನು ನಿಯೋಜಿಸುತ್ತೀರಿ.

## ಹಂತ 1: Foundry Toolkit ಇನ್‌ಸ್ಟಾಲ್ ಮಾಡಿ

**VS Code ಗಾಗಿ Foundry Toolkit** ಈ ಕಾರ್ಯಾಗಾರಕ್ಕೆ ಇದು ಮುಖ್ಯ extension ಆಗಿದೆ. ಇದು project ರಚನೆ, model ನಿಯೋಜನೆ, agent scaffolding, ಸ್ಥಳೀಯ ಪರೀಕ್ಷೆ (Agent Inspector), ಮತ್ತು cloud ನಿಯೋಜನೆ—ಎಲ್ಲವನ್ನೂ VS Code ನಿಂದಲೇ ಮಾಡಲು ನೆರವಾಗುತ್ತದೆ.

1. VS Code ತೆರೆಯಿರಿ, ನಂತರ ಒತ್ತಿರಿ `Ctrl+Shift+X` ತೆರೆಯಲು **Extensions** ಫಲಕವನ್ನು.
2. ಹುಡುಕಿ **Foundry Toolkit**.
3. ಇನ್‌ಸ್ಟಾಲ್ ಮಾಡಿ **VS Code ಗಾಗಿ Foundry Toolkit** (ಪ್ರಕಾಶಕರು: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. ಇನ್‌ಸ್ಟಾಲ್ ಆದ ನಂತರ, **Foundry Toolkit** ಚಿಹ್ನೆಯು Activity Bar ನಲ್ಲಿ ಕಾಣಿಸುತ್ತದೆ (ಎಡ ಸೈಡ್‌ಬಾರ್).

> *ಗಮನಿಸಿ: ಹಳೆಯ extension ಆವೃತ್ತಿಗಳಲ್ಲಿ Activity Bar ನಲ್ಲಿ “AI TOOLKIT” ಕಾಣಿಸಬಹುದು. ಕಾರ್ಯವಿಧಾನ ಒಂದೇ ಆಗಿರುತ್ತದೆ.*

![VS Code Activity Bar ನಲ್ಲಿ Foundry Toolkit ಚಿಹ್ನೆ ಆಯ್ಕೆಮಾಡಿರುವುದು, ಸೈಡ್‌ಬಾರ್‌ನಲ್ಲಿ My Resources ತೋರಿಸುತ್ತಿರುವುದು (Models, Agents, Tools, Knowledge ಮತ್ತು Evaluations ಹೊಂದಿರುವ project) ಮತ್ತು Developer Tools](../../../../../translated_images/kn/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## ಹಂತ 2: ನಿಮ್ಮ ಪ್ರವೇಶಕ್ಕೆ ಅನುಗುಣವಾಗಿ ಸೆಟಪ್ ಮಾಡಿ

> **ನಿಮ್ಮ ಮಾರ್ಗವನ್ನು ಆಯ್ಕೆಮಾಡಿ:** ನಿಮ್ಮ ಸೆಟಪ್‌ಗೆ ಹೊಂದುವ ಕೆಳಗಿನ ವಿಭಾಗವನ್ನು ವಿಸ್ತರಿಸಿ. ನೀವು ಪೂರ್ಣಗೊಳಿಸಬೇಕಾದದ್ದು **ಒಂದು** ಮಾರ್ಗ ಮಾತ್ರ.

<details>
<summary><strong>🅰️ ಮಾರ್ಗ A - Azure cloud (Azure subscription ಅಗತ್ಯವಿದೆ)</strong></summary>

### Azure CLI

1. ಇಲ್ಲಿಂದ ಇನ್‌ಸ್ಟಾಲ್ ಮಾಡಿ [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. ಪರಿಶೀಲಿಸಿ: `az --version` (2.80.0+ ನಿರೀಕ್ಷಿಸಿ).
3. ಸೈನ್ ಇನ್ ಮಾಡಿ: `az login`

### ದೃಢೀಕರಣ ಆಯ್ಕೆಗಳು

ಇದು [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) ಬಳಸುತ್ತದೆ [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) ಇದು ಕ್ರಮವಾಗಿ ಹಲವು ದೃಢೀಕರಣ ವಿಧಾನಗಳನ್ನು ಪ್ರಯತ್ನಿಸುತ್ತದೆ. ನಿಮ್ಮ ಪರಿಸರಕ್ಕೆ ಸೂಕ್ತವಾದುದನ್ನು ಆಯ್ಕೆಮಾಡಿ:

#### ಆಯ್ಕೆ 1: VS Code ಖಾತೆಗಳು (ಕಾರ್ಯಾಗಾರಗಳಿಗೆ ಶಿಫಾರಸು ಮಾಡಲಾಗಿದೆ)
1. VS Code ನ ಕೆಳಗಿನ ಎಡ ಮೂಲೆಯಲ್ಲಿರುವ **Accounts** ಚಿಹ್ನೆಯನ್ನು (ವ್ಯಕ್ತಿಯ ಸಿಲೂಯೆಟ್) ಕ್ಲಿಕ್ ಮಾಡಿ.
2. ಆಯ್ಕೆಮಾಡಿ **Microsoft Foundry ಬಳಸಲು ಸೈನ್ ಇನ್ ಮಾಡಿ** (ಅಥವಾ **Azure ಮೂಲಕ ಸೈನ್ ಇನ್ ಮಾಡಿ**).
3. ಬ್ರೌಸರ್ ತೆರೆಯುತ್ತದೆ—ನಿಮ್ಮ subscription ಗೆ ಪ್ರವೇಶವಿರುವ Azure ಖಾತೆಯೊಂದಿಗೆ ಸೈನ್ ಇನ್ ಮಾಡಿ.
4. VS Code ಗೆ ಹಿಂತಿರುಗಿ. ಕೆಳಗಿನ ಎಡ ಮೂಲೆಯಲ್ಲಿ ನಿಮ್ಮ ಖಾತೆಯ ಹೆಸರು ಕಾಣಿಸಬೇಕು.

#### ಆಯ್ಕೆ 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### ಆಯ್ಕೆ 3: Service Principal (ಎಂಟರ್‌ಪ್ರೈಸ್/CI)
ನಿಯಂತ್ರಿತ ಪರಿಸರಗಳು ಅಥವಾ CI ಗಾಗಿ/CD ಪೈಪ್‌ಲೈನ್‌ಗಳಲ್ಲಿ, ನಿಮ್ಮ `.env` ಫೈಲ್‌ನಲ್ಲಿ ಈ ಪರಿಸರ ಚರಗಳನ್ನು ಹೊಂದಿಸಿ:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **ಇದು ಹೇಗೆ `DefaultAzureCredential` ಕಾರ್ಯನಿರ್ವಹಿಸುತ್ತದೆ:** ಇದು ಮೊದಲು ಪರಿಸರ ಚರಗಳನ್ನು, ನಂತರ managed identity, ನಂತರ VS Code ಸೈನ್-ಇನ್, ಮತ್ತು ಕೊನೆಯಲ್ಲಿ Azure CLI ಅನ್ನು ಪ್ರಯತ್ನಿಸುತ್ತದೆ—ಮೊದಲು ಯಶಸ್ವಿಯಾದುದನ್ನು ಬಳಸುತ್ತದೆ. ನೋಡಿ [credential chain ದಸ್ತಾವೇಜುಗಳು](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. ಇನ್‌ಸ್ಟಾಲ್ ಮಾಡಿ: `winget install microsoft.azd` (Windows) ಅಥವಾ ನೋಡಿ [ಇನ್‌ಸ್ಟಾಲ್ ದಸ್ತಾವೇಜುಗಳು](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. ಪರಿಶೀಲಿಸಿ: `azd version`
3. ಸೈನ್ ಇನ್ ಮಾಡಿ: `azd auth login`

### Docker Desktop (ಐಚ್ಛಿಕ)

ನೀವು ಕಂಟೇನರ್‌ಗಳನ್ನು ಸ್ಥಳೀಯವಾಗಿ ನಿರ್ಮಿಸಲು ಬಯಸಿದರೆ ಮಾತ್ರ Docker ಅಗತ್ಯ. ನಿಯೋಜನೆಯ ಸಮಯದಲ್ಲಿ Foundry extension ಸ್ವಯಂಚಾಲಿತವಾಗಿ build ಮಾಡುತ್ತದೆ.

1. ಇಲ್ಲಿಂದ ಇನ್‌ಸ್ಟಾಲ್ ಮಾಡಿ [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. ಪರಿಶೀಲಿಸಿ: `docker info`

### Azure subscription ಮತ್ತು RBAC

1. ಇಲ್ಲಿ ಸೈನ್ ಇನ್ ಮಾಡಿ [portal.azure.com](https://portal.azure.com).
2. ಇಲ್ಲಿಗೆ ಹೋಗಿ **Subscriptions** ಮತ್ತು ಕನಿಷ್ಠ ಒಂದು subscription **ಸಕ್ರಿಯವಾಗಿದೆ**.
3. ನಿಮ್ಮ **Subscription ID** ಯನ್ನು ಗಮನಿಸಿ—ಇದು Module 01 ರಲ್ಲಿ ಬೇಕಾಗುತ್ತದೆ.

![ಸಕ್ರಿಯ subscription ಮತ್ತು Subscription ID ತೋರಿಸುವ Azure Portal ನ Subscriptions ಫಲಕ](../../../../../translated_images/kn/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC ಸನ್ನಿವೇಶಗಳ ಕೋಷ್ಟಕ

[ಹೋಸ್ಟ್ ಮಾಡಿದ Agent](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) ನಿಯೋಜನೆಗೆ **ಡೇಟಾ ಕ್ರಿಯೆಯ** ಅನುಮತಿಗಳು ಅಗತ್ಯ; ಸಾಮಾನ್ಯ Azure `Owner` ಮತ್ತು `Contributor` ಪಾತ್ರಗಳಲ್ಲಿ ಇವು **ಸೇರಿರುವುದಿಲ್ಲ. ನಿಮಗೆ ಅಗತ್ಯವಿರುವ ಪಾತ್ರಗಳನ್ನು ನಿರ್ಧರಿಸಲು ಕೆಳಗಿನ ಕೋಷ್ಟಕ ಬಳಸಿ:** ಪಾತ್ರಗಳನ್ನು ನಿರ್ಧರಿಸಲು ಕೆಳಗಿನ ಕೋಷ್ಟಕ ಬಳಸಿ:

| ಸನ್ನಿವೇಶ | ಅಗತ್ಯವಿರುವ ಪಾತ್ರಗಳು | ಅವುಗಳನ್ನು ಎಲ್ಲಿ ನಿಯೋಜಿಸಬೇಕು |
|----------|---------------|----------------------|
| ಹೊಸ Foundry project ರಚಿಸಿ | **Azure AI Owner** Foundry ಸಂಪನ್ಮೂಲದಲ್ಲಿ | Azure Portal ನಲ್ಲಿನ Foundry ಸಂಪನ್ಮೂಲ |
| ಈಗಿರುವ project ಗೆ ನಿಯೋಜಿಸಿ (ಹೊಸ ಸಂಪನ್ಮೂಲಗಳು) | **Azure AI Owner** + **Contributor** subscription ನಲ್ಲಿ | Subscription + Foundry ಸಂಪನ್ಮೂಲ |
| ಸಂಪೂರ್ಣವಾಗಿ ಕಾನ್ಫಿಗರ್ ಮಾಡಿದ project ಗೆ ನಿಯೋಜಿಸಿ | **Reader** ಖಾತೆಯಲ್ಲಿ + **Azure AI User** project ನಲ್ಲಿ | Azure Portal ನಲ್ಲಿನ Account + Project |
| ಸ್ಥಳೀಯ ಪರೀಕ್ಷೆ ಮಾತ್ರ (ನಿಯೋಜನೆ ಇಲ್ಲ) | **Azure AI User** project ನಲ್ಲಿ | Azure Portal ನಲ್ಲಿನ Project |

> **ಮುಖ್ಯ ಅಂಶ:** Azure `Owner` ಮತ್ತು `Contributor` ಪಾತ್ರಗಳು ಕೇವಲ *ನಿರ್ವಹಣಾ* ಅನುಮತಿಗಳನ್ನು (ARM ಕಾರ್ಯಾಚರಣೆಗಳು)ಒಳಗೊಂಡಿರುತ್ತವೆ. ನಿಮಗೆ [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (ಅಥವಾ ಅದಕ್ಕಿಂತ ಹೆಚ್ಚಿನ ಪಾತ್ರ) ಅಗತ್ಯವಿದೆ *ಡೇಟಾ ಕ್ರಿಯೆಗಳಿಗೆ* ಉದಾಹರಣೆಗೆ `agents/write` agentಗಳನ್ನು ರಚಿಸಲು ಮತ್ತು ನಿಯೋಜಿಸಲು ಇದು ಅಗತ್ಯ.

## Foundry project ಗೆ ಸಂಪರ್ಕಿಸಿ ಅಥವಾ ರಚಿಸಿ

![VS Code Command Palette ನಲ್ಲಿನ Foundry Toolkit ಆಜ್ಞೆಗಳು](../../../../../translated_images/kn/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. ಒತ್ತಿರಿ `Ctrl+Shift+P` → ಟೈಪ್ ಮಾಡಿ **Foundry Toolkit: Create Project** → ಅದನ್ನು ಆಯ್ಕೆಮಾಡಿ.
2. ಡ್ರಾಪ್‌ಡೌನ್‌ನಿಂದ ನಿಮ್ಮ **Azure subscription** ಆಯ್ಕೆಮಾಡಿ.
3. ಒಂದು **resource group** (ಉದಾ., `rg-hosted-agents-workshop`).
4. ಒಂದು **ಪ್ರದೇಶ** ಆಯ್ಕೆಮಾಡಿ; ಅದು hosted agents ಅನ್ನು ಬೆಂಬಲಿಸಬೇಕು: `East US`, `West US 2`, ಅಥವಾ `Sweden Central`. ನೋಡಿ [ಪ್ರದೇಶದ ಲಭ್ಯತೆ](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. project ಹೆಸರನ್ನು ನಮೂದಿಸಿ (ಉದಾ., `workshop-agents`).
6. ಸಂಪನ್ಮೂಲ ಒದಗಿಸುವಿಕೆಗಾಗಿ 2–5 ನಿಮಿಷ ಕಾಯಿರಿ. VS Code ನಲ್ಲಿ ಪ್ರಗತಿಯ ಅಧಿಸೂಚನೆ ಕಾಣಿಸುತ್ತದೆ.
7. ಪೂರ್ಣಗೊಂಡಾಗ, ನಿಮ್ಮ project **Foundry Toolkit** ಸೈಡ್‌ಬಾರ್‌ನ **My Resources ಅಡಿಯಲ್ಲಿ ಕಾಣಿಸುತ್ತದೆ**.

![My Resources ಅಡಿಯಲ್ಲಿ project ಮತ್ತು ಅದರ Models ಹಾಗೂ Agents ನೋಡ್‌ಗಳನ್ನು ತೋರಿಸುವ Foundry Toolkit ಸೈಡ್‌ಬಾರ್](../../../../../translated_images/kn/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Model ಅನ್ನು ನಿಯೋಜಿಸಿ ಮತ್ತು RBAC ನಿಯೋಜಿಸಿ

ನಿಮ್ಮ hosted agent ಗೆ ಪ್ರತಿಕ್ರಿಯೆಗಳನ್ನು ರಚಿಸಲು AI model ಅಗತ್ಯವಿದೆ.

#### Model ಆಯ್ಕೆ ಕೋಷ್ಟಕ
ನಿಮ್ಮ ಅಗತ್ಯಕ್ಕೆ ಅನುಗುಣವಾಗಿ, ವಿವಿಧ ಮಾದರಿ ಹಂತಗಳಿಂದ ಆಯ್ಕೆಮಾಡಬಹುದು:

| Model | ಅತ್ಯುತ್ತಮ ಬಳಕೆ | ವೆಚ್ಚ | ಟಿಪ್ಪಣಿಗಳು |
|-------|----------|------|-------|
| `gpt-4.1` | ಉತ್ತಮ ಗುಣಮಟ್ಟದ, ಸೂಕ್ಷ್ಮ ಅರ್ಥವಿರುವ ಪ್ರತಿಕ್ರಿಯೆಗಳು | ಹೆಚ್ಚು | ಅತ್ಯುತ್ತಮ ಫಲಿತಾಂಶಗಳು; ಅಂತಿಮ ಪರೀಕ್ಷೆಗೆ ಶಿಫಾರಸು ಮಾಡಲಾಗಿದೆ |
| `gpt-4.1-mini/gpt-5-mini` | ವೇಗದ ಪುನರಾವರ್ತನೆ, ಕಡಿಮೆ ವೆಚ್ಚ | ಕಡಿಮೆ | ಕಾರ್ಯಾಗಾರದ ಅಭಿವೃದ್ಧಿ ಮತ್ತು ತ್ವರಿತ ಪರೀಕ್ಷೆಗೆ ಉತ್ತಮ |
| `gpt-4.1-nano` | ಹಗುರವಾದ ಕಾರ್ಯಗಳು | ಅತ್ಯಂತ ಕಡಿಮೆ | ಅತ್ಯಂತ ವೆಚ್ಚ-ಪರಿಣಾಮಕಾರಿ, ಆದರೆ ಸರಳ ಪ್ರತಿಕ್ರಿಯೆಗಳು |

1. ಒತ್ತಿರಿ `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (ಅಥವಾ ಸೈಡ್‌ಬಾರ್‌ನಲ್ಲಿರುವ **Model Catalog** Developer Tools ಅಡಿಯಲ್ಲಿ **ಕ್ಲಿಕ್ ಮಾಡಿ** → **Discover**).
2. ಹುಡುಕಿ **gpt-4.1** ಕ್ಯಾಟಲಾಗ್‌ನಲ್ಲಿ.
3. ಹುಡುಕಿ **OpenAI GPT-4.1-mini** (ಅಥವಾ `gpt-5-mini` ಉತ್ತಮ ಗುಣಮಟ್ಟಕ್ಕಾಗಿ) ಮತ್ತು ಕ್ಲಿಕ್ ಮಾಡಿ **Deploy**.

![Microsoft Foundry ಗೆ ನಿಯೋಜಿಸಲು ಲಭ್ಯವಿರುವ gpt-4.1 ಮಾದರಿಗಳನ್ನು ತೋರಿಸುವ Model Catalog](../../../../../translated_images/kn/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. ನಿಯೋಜನೆ ಸಂರಚನೆಯಲ್ಲಿ:
   - **ನಿಯೋಜನೆಯ ಹೆಸರು:** ಡೀಫಾಲ್ಟ್ ಹೆಸರನ್ನೇ ಇರಿಸಿ ಅಥವಾ ಕಸ್ಟಮ್ ಹೆಸರನ್ನು ನಮೂದಿಸಿ. **ಈ ಹೆಸರನ್ನು ನೆನಪಿಟ್ಟುಕೊಳ್ಳಿ.**
   - **ಗುರಿ:** ಆಯ್ಕೆಮಾಡಿ **Deploy to Foundry Toolkit** → ನಿಮ್ಮ project ಆಯ್ಕೆಮಾಡಿ.
5. ಕ್ಲಿಕ್ ಮಾಡಿ **Deploy** ಮತ್ತು 1–3 ನಿಮಿಷ ಕಾಯಿರಿ.

> **ಶಿಫಾರಸು:** ಬಳಸಿ `gpt-4.1-mini/gpt-5-mini` ಕಾರ್ಯಾಗಾರಕ್ಕಾಗಿ—ವೇಗವಾಗಿದೆ, ಕೈಗೆಟುಕುವ ಬೆಲೆಯಿದೆ ಮತ್ತು ಉತ್ತಮ ಫಲಿತಾಂಶಗಳನ್ನು ನೀಡುತ್ತದೆ.

### ನಿಮ್ಮ ಮೌಲ್ಯಗಳನ್ನು ಗಮನಿಸಿ

ನಿಯೋಜನೆಯ ನಂತರ, ಈ ಎರಡು ಮೌಲ್ಯಗಳನ್ನು ಗಮನಿಸಿ (ಅವು Module 03 ರಲ್ಲಿ ಬೇಕಾಗುತ್ತವೆ):

| ಮೌಲ್ಯ | ಎಲ್ಲಿ ಕಂಡುಹಿಡಿಯಬೇಕು |
|-------|-----------------|
| **Project endpoint** | ಸೈಡ್‌ಬಾರ್‌ನಲ್ಲಿರುವ ನಿಮ್ಮ project ಕ್ಲಿಕ್ ಮಾಡಿ → ವಿವರಗಳ ವೀಕ್ಷಣೆಯಲ್ಲಿ URL ಕಾಣಿಸುತ್ತದೆ (ಉದಾ., `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Model ನಿಯೋಜನೆಯ ಹೆಸರು** | project ವಿಸ್ತರಿಸಿ → **Models** → ನಿಯೋಜಿಸಿದ model ಪಕ್ಕದಲ್ಲಿರುವ ಹೆಸರು (ಉದಾ., `gpt-4.1-mini/gpt-5-mini`) |

### RBAC ಪಾತ್ರವನ್ನು ನಿಯೋಜಿಸಿ

> ⚠️ **ಇದು ಸಾಮಾನ್ಯವಾಗಿ ತಪ್ಪಿಹೋಗುವ ಹಂತ.** ಸರಿಯಾದ ಪಾತ್ರವಿಲ್ಲದಿದ್ದರೆ, Module 05 ರಲ್ಲಿ ನಿಯೋಜನೆ ವಿಫಲವಾಗುತ್ತದೆ.

#### ನನಗೆ ಯಾವ ಪಾತ್ರ ಬೇಕು?
ನಿಮ್ಮ ಸನ್ನಿವೇಶಕ್ಕೆ ಅನುಗುಣವಾಗಿ, ಈ ಕೆಳಗಿನ ಪಾತ್ರಗಳ ಸಂಯೋಜನೆಗಳು ಅಗತ್ಯ:

| ಸನ್ನಿವೇಶ | ಅಗತ್ಯವಿರುವ ಪಾತ್ರಗಳು | ಅವುಗಳನ್ನು ಎಲ್ಲಿ ನಿಯೋಜಿಸಬೇಕು |
|----------|---------------|----------------------|
| ಹೊಸ Foundry project ರಚಿಸಿ | **Azure AI Owner** Foundry ಸಂಪನ್ಮೂಲದಲ್ಲಿ | Azure Portal ನಲ್ಲಿನ Foundry ಸಂಪನ್ಮೂಲ |
| ಈಗಿರುವ project ಗೆ ನಿಯೋಜಿಸಿ (ಹೊಸ ಸಂಪನ್ಮೂಲಗಳು) | **Azure AI Owner** + **Contributor** subscription ನಲ್ಲಿ | Subscription + Foundry ಸಂಪನ್ಮೂಲ |
| ಸಂಪೂರ್ಣವಾಗಿ ಕಾನ್ಫಿಗರ್ ಮಾಡಿದ project ಗೆ ನಿಯೋಜಿಸಿ | **Reader** ಖಾತೆಯಲ್ಲಿ + **Azure AI User** project ನಲ್ಲಿ | Azure Portal ನಲ್ಲಿನ Account + Project |

**ಮುಖ್ಯ ಅಂಶ:** Azure `Owner` ಮತ್ತು `Contributor` ಪಾತ್ರಗಳು ಕೇವಲ *ನಿರ್ವಹಣಾ* ಅನುಮತಿಗಳನ್ನು ಮಾತ್ರ ಒಳಗೊಂಡಿರುತ್ತವೆ. ನಿಮಗೆ **Azure AI User** (ಅಥವಾ ಅದಕ್ಕಿಂತ ಹೆಚ್ಚಿನ ಪಾತ್ರ) ಅಗತ್ಯವಿದೆ *ಡೇಟಾ ಕ್ರಿಯೆಗಳಿಗೆ* ಉದಾಹರಣೆಗೆ `agents/write` agentಗಳನ್ನು ರಚಿಸಲು ಮತ್ತು ನಿಯೋಜಿಸಲು ಇದು ಅಗತ್ಯ.

1. ತೆರೆಯಿರಿ [portal.azure.com](https://portal.azure.com).
2. ನಿಮ್ಮ **Foundry project** ಹೆಸರನ್ನು ಹುಡುಕಿ → ಫಲಿತಾಂಶದ ಪ್ರಕಾರ **"Foundry Toolkit project"** (ಅದು ಮೇಲ್ಮಟ್ಟದ ಖಾತೆಯಲ್ಲ).
3. ಕ್ಲಿಕ್ ಮಾಡಿ **ಪ್ರವೇಶ ನಿಯಂತ್ರಣ (IAM)** ಎಡ ನ್ಯಾವಿಗೇಶನ್‌ನಲ್ಲಿ.
4. ಕ್ಲಿಕ್ ಮಾಡಿ **+ Add** → **Add role assignment**.
5. **Role ಟ್ಯಾಬ್:** ಹುಡುಕಿ **Azure AI User**, ಅದನ್ನು ಆಯ್ಕೆಮಾಡಿ, ಕ್ಲಿಕ್ ಮಾಡಿ **Next**.
6. **Members ಟ್ಯಾಬ್:** ಆಯ್ಕೆಮಾಡಿ **User, group, or service principal** → ಕ್ಲಿಕ್ ಮಾಡಿ **+ Select members** → ನಿಮ್ಮನ್ನು ಹುಡುಕಿ ಆಯ್ಕೆಮಾಡಿ → ಕ್ಲಿಕ್ ಮಾಡಿ **Select**.
7. ಕ್ಲಿಕ್ ಮಾಡಿ **Review + assign** → **Review + assign** ಮತ್ತೊಮ್ಮೆ.
8. **ಪ್ರಸರಣಕ್ಕಾಗಿ 1–2 ನಿಮಿಷ ಕಾಯಿರಿ.** ಪ್ರಸರಣಕ್ಕಾಗಿ ಕಾಯಿರಿ.

> **ಈ ಪಾತ್ರ ಏಕೆ?** Azure `Owner`/`Contributor` ನಿರ್ವಹಣಾ ಅನುಮತಿಗಳನ್ನು ಮಾತ್ರ ನೀಡುತ್ತದೆ. ಆದರೆ **Azure AI User** ಪಾತ್ರವು `agents/write` agentಗಳನ್ನು ರಚಿಸಲು ಮತ್ತು ನಿಯೋಜಿಸಲು ಅಗತ್ಯವಿರುವ ಡೇಟಾ ಕ್ರಿಯೆಯನ್ನು ನೀಡುತ್ತದೆ. ನೋಡಿ [Foundry RBAC ದಸ್ತಾವೇಜುಗಳು](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure AI User ಪಾತ್ರ ನಿಯೋಜನೆಯನ್ನು ತೋರಿಸುವ Azure Portal Access Control IAM ಪುಟ](../../../../../translated_images/kn/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ ಮಾರ್ಗ B - ಸ್ಥಳೀಯ / ಉಚಿತ ಶ್ರೇಣಿ (Azure subscription ಅಗತ್ಯವಿಲ್ಲ)</strong></summary>

### Foundry Local

Foundry Local ನಿಮ್ಮ ಸ್ವಂತ ಗಣಕದಲ್ಲಿ AI ಮಾದರಿಗಳನ್ನು ಚಲಾಯಿಸಲು ನೆರವಾಗುತ್ತದೆ—cloud ಖಾತೆಯ ಅಗತ್ಯವಿಲ್ಲ. ಕೆಳಗಿನಂತೆ model catalog ಮೂಲಕ Foundry Toolkit ಬಳಸಿ Foundry Local ಮಾದರಿಗಳನ್ನು ಪ್ರವೇಶಿಸಬಹುದು:

1. Foundry Toolkit extension ಗೆ ಹೋಗಿ.
2. Foundry Toolkit ನ್ಯಾವಿಗೇಶನ್‌ನಲ್ಲಿ **Developer Tools** > ಗೆ ಹೋಗಿ ಮತ್ತು ಆಯ್ಕೆಮಾಡಿ **Model Catalog**
3. ಹೊಸ ವಿಂಡೋದಲ್ಲಿ, ಆಯ್ಕೆಮಾಡಿ **local** ನ್ಯಾವಿಗೇಶನ್ ಬಾರ್‌ನಿಂದ. 
4. ಕೆಳಗೆ ಸ್ಕ್ರಾಲ್ ಮಾಡಿ **Phi 4 Mini,** ಮತ್ತು ಕ್ಲಿಕ್ ಮಾಡಿ **add ಬಟನ್** ಮಾದರಿ ಡೌನ್‌ಲೋಡ್ ಆಗುತ್ತಿದೆ ಎಂದು ಸೂಚಿಸುವ ಪಾಪ್-ಅಪ್ ಕಾಣಿಸುತ್ತದೆ.
5. ಮಾದರಿ ಡೌನ್‌ಲೋಡ್ ಆದ ನಂತರ, ಮುಂದಿನ ಹಂತಕ್ಕೆ ಮುಂದುವರಿಯಬಹುದು.

</details>

### ✅ ಪರಿಶೀಲನಾ ಹಂತ


- [ ] `Ctrl+Shift+P` → “Foundry Toolkit” ನಲ್ಲಿ ಲಭ್ಯವಿರುವ ಆಜ್ಞೆಗಳು ಕಾಣಿಸುತ್ತವೆ
- [ ] Foundry Toolkit extension ಇನ್‌ಸ್ಟಾಲ್ ಆಗಿದೆ ಮತ್ತು ಸೈಡ್‌ಬಾರ್ ದೋಷಗಳಿಲ್ಲದೆ ಲೋಡ್ ಆಗುತ್ತದೆ
- [ ] VS Code ತೆರೆಯುತ್ತದೆ ಮತ್ತು ಸರಿಯಾಗಿ ಕಾರ್ಯನಿರ್ವಹಿಸುತ್ತದೆ
- [ ] `python --version` 3.12+ ತೋರಿಸುತ್ತದೆ
- [ ] VS Code Activity Bar ನಲ್ಲಿ Foundry Toolkit ಚಿಹ್ನೆ ಕಾಣಿಸುತ್ತದೆ
- [ ] **ಮಾರ್ಗ A:** `az login` ಯಶಸ್ವಿಯಾಗಿದೆ, subscription ಸಕ್ರಿಯವಾಗಿದೆ
- [ ] **ಮಾರ್ಗ B:** Foundry Local ಚಾಲನೆಯಲ್ಲಿದೆ (`foundry local status`)
- [ ] **ಮಾರ್ಗ A:** Foundry project ಸೈಡ್‌ಬಾರ್‌ನಲ್ಲಿ ಕಾಣಿಸುತ್ತದೆ, model ನಿಯೋಜಿಸಲಾಗಿದೆ, Azure AI User ಪಾತ್ರ ನಿಯೋಜಿಸಲಾಗಿದೆ
- [ ] **ಮಾರ್ಗ B:** Foundry Local ನಲ್ಲಿ model ಚಾಲನೆಯಲ್ಲಿದೆ
- [ ] ನೀವು ನಿಮ್ಮ **endpoint** ಮತ್ತು **model ನಿಯೋಜನೆಯ ಹೆಸರನ್ನು**



**ಹಿಂದಿನದು:** [00 - ಪೂರ್ವಾಪೇಕ್ಷಿತಗಳು](00-prerequisites.md) · **ಮುಂದಿನದು:** [02 - Hosted Agent ರಚಿಸಿ →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ಅಸ್ವೀಕಾರ**:
ಈ ದಸ್ತಾವೇಜು AI ಅನುವಾದ ಸೇವೆ [Co-op Translator](https://github.com/Azure/co-op-translator) ಬಳಸಿ ಅನುವಾದಿಸಲಾಗಿದೆ. ನಾವು ನಿಖರತೆಯನ್ನು ಸಾಧಿಸಲು ಪ್ರಯತ್ನಿಸುತ್ತಿದ್ದರೂ, ದಯವಿಟ್ಟು ಗಮನಿಸಿ, ಸ್ವಯಂಚಾಲಿತ ಅನುವಾದಗಳಲ್ಲಿ ದೋಷಗಳು ಅಥವಾ ಅಸಡ್ಡೆಗಳು ಇರಬಹುದು. ಮೂಲ ಭಾಷೆಯಲ್ಲಿರುವ ಮೂಲ ದಸ್ತಾವೇಜು ಪ್ರಾಮಾಣಿಕ ಮೂಲವೆಂದು ಪರಿಗಣಿಸಬೇಕು. ಪ್ರಮುಖ ಮಾಹಿತಿಗಾಗಿ, ವೃತ್ತಿಪರ ಮಾನವ ಅನುವಾದವನ್ನು ಶಿಫಾರಸು ಮಾಡಲಾಗುತ್ತದೆ. ಈ ಅನುವಾದವನ್ನು ಬಳಸುವ ಮೂಲಕ ಉಂಟಾಗುವ ಯಾವುದೇ ತಪ್ಪು ಅರ್ಥಗಳ ಅಥವಾ ತಪ್ಪು ವ್ಯಾಖ್ಯಾನಗಳ ಬಗ್ಗೆ ನಾವು ಹೊಣೆಗಾರರಲ್ಲ.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->