# Module 6 - Deploy go Foundry Agent Service

⏱️ ~10 minit

For dis module, you go deploy your multi-agent workflow wey you test for your own machine go [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) as one **Hosted Agent**. Di deployment process go build Docker container image, push am go [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro), and create hosted agent version for [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Main difference from Lab 01:** Di deployment process na di same. Foundry dey treat your multi-agent workflow as one hosted agent - di complexity dey inside di container, but di deployment surface dey di same `/responses` endpoint.

### Deployment pipeline

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Check prerequisites

Before you deploy, check say every item wey dey below don complete:

1. **Agent dey pass local smoke tests:**
   - You don complete both smoke tests for [Module 5](05-test-locally.md) and di workflow produce complete output wey get gap cards and Microsoft Learn URLs.

2. **You get di [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) role** (to deploy, at least you need **Foundry Project Manager** for project scope):

   > **Note:** Dem recently change di names of Foundry RBAC roles - **Foundry User**, **Foundry Owner**, and **Foundry Project Manager** dem bin call Azure AI User, Azure AI Owner, and Azure AI Project Manager before. Role IDs and permissions no change.

   - Check am for [Azure Portal](https://portal.azure.com) → your Foundry **project** resource → **Access control (IAM)** → **Role assignments** → confirm say **Foundry User** (or higher) dey listed for your account.

3. **You don sign in to Azure for VS Code:**
   - Check di Accounts icon for di bottom-left of VS Code. Your account name suppose show.

4. **`agent.yaml` get correct values:**
   - Open `PersonalCareerCopilot/agent.yaml` and check:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` na **no** dey listed here - Foundry go put am in at runtime. Na only `AZURE_AI_MODEL_DEPLOYMENT_NAME` suppose dey declared.

5. **`requirements.txt` get correct versions:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Step 1: Start di deployment

### Option A: Deploy from di Agent Inspector (na di recommended option)

If di agent dey run with F5 and Agent Inspector dey open:

1. Look for di **top-right corner** of di Agent Inspector panel.
2. Click di **Deploy** button (cloud icon wey get arrow wey point up ↑).
3. Di deployment wizard go open.

![Di top-right corner of Agent Inspector wey show di Deploy button (cloud icon)](../../../../../translated_images/pcm/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Option B: Deploy from di Command Palette

1. Press `Ctrl+Shift+P` to open di **Command Palette**.
2. Type: **Foundry Toolkit: Deploy Hosted Agent** then select am.
3. Di deployment wizard go open.

---

## Step 2: Configure di deployment

### 2.1 Select di target project

1. One dropdown go show your Foundry projects.
2. Select di project wey you use throughout di workshop (for example, `workshop-agents`).

### 2.2 Select di container agent file

1. Dem go ask you to select di agent entry point.
2. Go to `workshop/lab02-multi-agent/PersonalCareerCopilot/` then choose **`main.py`**.

### 2.3 Configure resources

| Setting | Recommended value | Notes |
|---------|------------------|-------|
| **Deployment Method** | **Container** (na di recommended one) or **Code** | Container dey build Docker image; Code dey upload source as ZIP (preview) |
| **Container Registry** | **Default ACR** | Foundry go create and manage one for you |
| **CPU** | `0.5` | Default. Multi-agent workflows no need more CPU because model calls dey I/O-bound |
| **Memory** | `1.0Gi` | Default. Increase am if you add big data processing tools |

---

## Step 3: Confirm and deploy

1. Di wizard go show deployment summary.
2. Review am then click **Confirm and Deploy**.
3. Watch di progress for VS Code.

### Wetín happen during deployment

Watch di VS Code **Output** panel (select “Microsoft Foundry” dropdown):

1. **Docker build** - E go build di container from your `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker push** - E go push di image go ACR (e fit take 1-3 minutes for first deploy).

3. **Agent registration** - Foundry go create hosted agent wey dey use `agent.yaml` metadata. Di agent name na `PersonalCareerCopilot`.

4. **Container start** - Di container go start for Foundry managed infrastructure with identity wey di system manage.

> **First deployment dey take longer** (Docker go push all di layers). Later deployments go reuse cached layers and go faster.

### Notes wey concern multi-agent

- **All four agents dey inside one container.** Foundry go see one hosted agent. Di WorkflowBuilder graph dey run inside.
- **MCP calls dey go outside.** Di container need internet access to reach `https://learn.microsoft.com/api/mcp`. Foundry managed infrastructure dey provide am by default.
- **[Managed Identity](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry dey automatically create one **Entra identity wey get its own agent** for each Hosted agent wen dem deploy am. For di hosted environment, `DefaultAzureCredential` go automatically resolve to dis agent identity - you no need configure managed identity by hand.

---

## Step 4: Verify deployment status

1. Open di **Foundry Toolkit** sidebar (click di Foundry Toolkit icon for di Activity Bar).
2. Under your project for **My Resources**, click **Agents**, then select di **Hosted Agent** tab.
3. Click **PersonalCareerCopilot** (or di name of your agent).
4. Di **Hosted agent playground** go open for di **Details** tab. Check di **Deployment Details** → **Status**:

![Hosted agent playground open for di Details tab, wey Deployment Details dey show say di agent status na Running](../../../../../translated_images/pcm/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Status | Meaning |
|--------|---------|
| **active** | Agent dey run and ready to accept requests |
| **creating** | Container dey start (wait 30–60 seconds) |
| **failed** | Container no start successfully (check logs - see below) |

> **Note:** Di **Details** tab fit show labels like “Running” or “Started” even though di API status wey dey behind am use `active`/`creating`. Either display mean di same state.

> **Multi-agent startup dey take longer** pass single-agent because di container dey create 4 agent instances wen e start. `creating` e normal make e take up to 2 minutes.

---

## Common deployment errors and how to fix dem

### Error 1: Permission denied - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**How to fix am:** Give di **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** role (wey dem bin call **Azure AI User**) before **for di** project [level. See](08-troubleshooting.md) Module 8 - Troubleshooting

### for instructions wey show you step by step.

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Error 2: Docker no dey run:**
1. How to fix am
2. Start Docker Desktop.
3. Wait make “Docker Desktop is running” show. `docker info`
4. **Check::** Make sure say WSL 2 backend dey enabled for Docker Desktop settings.
5. Try again.

### Error 3: pip install dey fail during Docker build

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**How to fix am:** Check say `requirements.txt` match:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

If di build still dey fail, your Docker network fit dey block PyPI. Check `docker info` proxy settings.

### Error 4: MCP tool dey fail inside hosted agent

If Gap Analyzer stop to produce Microsoft Learn URLs after deployment:

**Main cause:** Network policy fit dey block outbound HTTPS from di container.

**How to fix am:**
1. Most times, dis no be problem with Foundry default configuration.
2. If e happen, check whether virtual network of di Foundry project get NSG wey dey block outbound HTTPS.
3. Di MCP tool get fallback URLs wey dey inside am, so di agent go still produce output (wey no get live URLs).

---

### Checkpoint

- [ ] Deployment command don finish without errors for VS Code
- [ ] Agent dey show for di **Hosted Agent** tab wen you click **Agents** under your project for di Foundry Toolkit sidebar
- [ ] Agent name na `PersonalCareerCopilot` (or any name wey you choose)
- [ ] Container status dey show **Started** or **Running**
- [ ] (If errors dey) You don identify di error, apply di fix, and redeploy successfully

---

**Previous:** [05 - Test Locally](05-test-locally.md) · **Next:** [07 - Verify in Playground →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dis document don translate wit AI translation service [Co-op Translator](https://github.com/Azure/co-op-translator). Even tho we dey try make am correct, abeg make you know say automated translation fit get errors or mistakes. Di original document for dia own language na im be di correct source. For important info, make person wey sabi human translation do am. We no go responsible for any misunderstanding or wrong understanding wey fit happen because of dis translation.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->