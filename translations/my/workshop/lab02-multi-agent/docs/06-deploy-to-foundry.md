# မော်ဂျူး ၆ - Foundry Agent Service သို့ Deploy လုပ်ခြင်း

⏱️ ~၁၀ မိနစ်

ဤမော်ဂျူးတွင် သင့်စက်တွင်း၌ စမ်းသပ်ပြီးသော multi-agent workflow ကို [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) အဖြစ် **Hosted Agent**. Deploy လုပ်သည့်လုပ်ငန်းစဉ်သည် Docker container image တစ်ခုကို တည်ဆောက်ပြီး ၎င်းကို [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)သို့ push လုပ်ကာ [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Lab 01 နှင့် အဓိကကွာခြားချက်:** Deploy လုပ်သည့်လုပ်ငန်းစဉ်မှာ တူညီပါသည်။ Foundry သည် သင့် multi-agent workflow ကို hosted agent တစ်ခုတည်းအဖြစ် သတ်မှတ်သည်။ ရှုပ်ထွေးမှုများသည် container အတွင်း၌ရှိသော်လည်း deploy လုပ်ပုံမှာ တူညီပါသည် `/responses` endpoint။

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

## လိုအပ်ချက်များကို စစ်ဆေးခြင်း

Deploy မလုပ်မီ အောက်ပါအချက်အားလုံးကို စစ်ဆေးပါ။

1. **Agent သည် စက်တွင်း smoke test များကို အောင်မြင်ထားသည်:**
   - သင်သည် [မော်ဂျူး ၅](05-test-locally.md) တွင် smoke test နှစ်ခုလုံးကို ပြီးမြောက်ခဲ့ပြီး workflow မှ gap card များနှင့် Microsoft Learn URL များပါဝင်သော ရလဒ်အပြည့်အစုံကို ထုတ်ပေးထားသည်။

2. **သင့်တွင် [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) role ရှိသည်** (Deploy လုပ်ရန် အနည်းဆုံးလိုအပ်သည်မှာ **Foundry Project Manager** project scope တွင်):

   > **မှတ်ချက်:** Foundry RBAC role များ၏အမည်များကို မကြာသေးမီက ပြောင်းလဲထားသည်။ **Foundry User**, **Foundry Owner**, နှင့် **Foundry Project Manager** တို့ကို ယခင်က Azure AI User၊ Azure AI Owner နှင့် Azure AI Project Manager ဟု အမည်ပေးထားသည်။ Role ID များနှင့် ခွင့်ပြုချက်များမှာ မပြောင်းလဲပါ။

   - ဤနေရာတွင် စစ်ဆေးပါ [Azure Portal](https://portal.azure.com) → သင့် Foundry **project** resource → **Access control (IAM)** → **Role assignments** → အောက်ပါအတိုင်းရှိကြောင်း အတည်ပြုပါ **Foundry User** (သို့မဟုတ် ပိုမြင့်သော role) ကို သင့်အကောင့်အတွက် သတ်မှတ်ထားသည်။

3. **VS Code တွင် Azure သို့ အကောင့်ဝင်ထားသည်:**
   - VS Code ၏ ဘယ်ဘက်အောက်ထောင့်ရှိ Accounts အိုင်ကွန်ကို စစ်ဆေးပါ။ သင့်အကောင့်အမည်ကို မြင်ရသင့်သည်။

4. **`agent.yaml` တန်ဖိုးများ မှန်ကန်သည်:**
   - ဖွင့်ပြီး `PersonalCareerCopilot/agent.yaml` အောက်ပါတို့ကို စစ်ဆေးပါ။
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` သည် **မ** ဤနေရာတွင် ဖော်ပြထားပါ။ Foundry သည် ၎င်းကို runtime တွင် ထည့်သွင်းပေးသည်။ `AZURE_AI_MODEL_DEPLOYMENT_NAME` ကိုသာ ကြေညာထားရန် လိုအပ်သည်။

5. **`requirements.txt` ဗားရှင်းများ မှန်ကန်သည်:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## အဆင့် ၁: Deployment စတင်ခြင်း

### ရွေးချယ်စရာ A: Agent Inspector မှ Deploy လုပ်ခြင်း (အကြံပြုထားသည်)

Agent Inspector ဖွင့်ထားစဉ် F5 ဖြင့် agent ကို run ထားပါက-

1. ကို ကြည့်ပါ **ညာဘက်အပေါ်ထောင့်** ရှိ Agent Inspector panel ၏။
2. ကို နှိပ်ပါ **Deploy** ခလုတ် (အပေါ်သို့မြှားပါ cloud အိုင်ကွန် ↑).
3. Deployment wizard ပွင့်လာပါမည်။

![Deploy ခလုတ်ကို ပြသထားသော Agent Inspector ၏ ညာဘက်အပေါ်ထောင့် (cloud အိုင်ကွန်)](../../../../../translated_images/my/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### ရွေးချယ်စရာ B: Command Palette မှ Deploy လုပ်ခြင်း

1. နှိပ်ပါ `Ctrl+Shift+P` ဖွင့်ရန် **Command Palette**.
2. ရိုက်ထည့်ပါ- **Foundry Toolkit: Deploy Hosted Agent** ကို ရွေးချယ်ပါ။
3. Deployment wizard ပွင့်လာပါမည်။

---

## အဆင့် ၂: Deployment ကို ပြင်ဆင်သတ်မှတ်ခြင်း

### ၂.၁ ပစ်မှတ် project ကို ရွေးချယ်ခြင်း

1. dropdown တွင် သင့် Foundry project များကို ပြသပါမည်။
2. Workshop တစ်လျှောက်လုံး အသုံးပြုခဲ့သော project ကို ရွေးချယ်ပါ (ဥပမာ၊ `workshop-agents`).

### ၂.၂ Container agent ဖိုင်ကို ရွေးချယ်ခြင်း

1. Agent entry point ကို ရွေးချယ်ရန် တောင်းဆိုပါမည်။
2. သို့ သွားပြီး `workshop/lab02-multi-agent/PersonalCareerCopilot/` ကို ရွေးချယ်ပါ **`main.py`**.

### ၂.၃ Resource များကို ပြင်ဆင်သတ်မှတ်ခြင်း

| ဆက်တင် | အကြံပြုထားသော တန်ဖိုး | မှတ်ချက်များ |
|---------|------------------|-------|
| **Deployment Method** | **Container** (အကြံပြုထားသည်) သို့မဟုတ် **Code** | Container သည် Docker image ကို တည်ဆောက်ပြီး Code သည် source ကို ZIP အဖြစ် upload လုပ်သည် (အစမ်းကြည့်ရှုမှု) |
| **Container Registry** | **မူလသတ်မှတ်ထားသော ACR** | Foundry သည် သင့်အတွက် တစ်ခုကို ဖန်တီးပြီး စီမံခန့်ခွဲပေးသည် |
| **CPU** | `0.5` | မူလသတ်မှတ်ချက်။ Model call များသည် I/O-bound ဖြစ်သောကြောင့် multi-agent workflow များတွင် CPU ပိုမလိုအပ်ပါ/I/O-bound |
| **Memory** | `1.0Gi` | မူလသတ်မှတ်ချက်။ ကြီးမားသော data processing tool များ ထည့်ပါက တိုးမြှင့်ပါ |

---

## အဆင့် ၃: အတည်ပြုပြီး Deploy လုပ်ခြင်း

1. Wizard တွင် deployment အကျဉ်းချုပ်ကို ပြသပါမည်။
2. ပြန်လည်စစ်ဆေးပြီး နှိပ်ပါ **Confirm and Deploy**.
3. VS Code တွင် လုပ်ငန်းစဉ်အခြေအနေကို ကြည့်ရှုပါ။

### Deployment လုပ်စဉ် ဖြစ်ပျက်သည့်အရာများ

VS Code ၏ **Output** panel ကို ကြည့်ရှုပါ ("Microsoft Foundry" dropdown ကို ရွေးချယ်ပါ):

1. **Docker build** - သင့် `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker push** - Image ကို ACR သို့ push လုပ်သည် (ပထမဆုံး deploy လုပ်ချိန်တွင် ၁-၃ မိနစ်ကြာသည်).

3. **Agent registration** - Foundry သည် hosted agent တစ်ခုကို ဖန်တီးပြီး `agent.yaml` metadata ကို အသုံးပြုသည်။ Agent အမည်မှာ `PersonalCareerCopilot`.

4. **Container စတင်ခြင်း** - Container သည် Foundry ၏ စီမံခန့်ခွဲထားသော infrastructure ပေါ်တွင် system-managed identity ဖြင့် စတင်သည်။

> **ပထမဆုံး deployment သည် ပိုကြာသည်** (Docker သည် layer အားလုံးကို push လုပ်သောကြောင့်)ဖြစ်သည်။ နောက်ပိုင်း deployment များတွင် cache ထဲရှိ layer များကို ပြန်သုံးသဖြင့် ပိုမြန်သည်။

### Multi-agent အတွက် သီးသန့်မှတ်ချက်များ

- **Agent လေးခုလုံးသည် container တစ်ခုတည်းအတွင်းတွင် ရှိသည်.** Foundry သည် hosted agent တစ်ခုတည်းကို မြင်ရသည်။ WorkflowBuilder graph သည် အတွင်းပိုင်းတွင် run သည်။
- **MCP call များသည် ပြင်ပသို့ ဆက်သွယ်သည်.** Container သည် `https://learn.microsoft.com/api/mcp`သို့ ဆက်သွယ်ရန် internet access လိုအပ်သည်။ Foundry ၏ စီမံခန့်ခွဲထားသော infrastructure တွင် ၎င်းကို မူလအတိုင်း ပံ့ပိုးထားသည်။
- **[Managed Identity](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry သည် **agent တစ်ခုစီအတွက် သီးသန့် Entra identity** ကို Hosted agent တစ်ခုစီအတွက် deploy လုပ်ချိန်တွင် အလိုအလျောက် ဖန်တီးပေးသည်။ Hosted ပတ်ဝန်းကျင်တွင် `DefaultAzureCredential` သည် ဤ agent identity သို့ အလိုအလျောက် resolve လုပ်သဖြင့် managed identity ကို ကိုယ်တိုင်ပြင်ဆင်သတ်မှတ်ရန် မလိုအပ်ပါ။

---

## အဆင့် ၄: Deployment အခြေအနေကို စစ်ဆေးခြင်း

1. ဖွင့်ပါ **Foundry Toolkit** sidebar ကို (Activity Bar ရှိ Foundry Toolkit အိုင်ကွန်ကို နှိပ်ပါ).
2. သင့် project အောက်ရှိ **My Resources**, ကို နှိပ်ပါ **Agents**, ထို့နောက် **Hosted Agent** tab ကို ရွေးပါ။
3. နှိပ်ပါ **PersonalCareerCopilot** (သို့မဟုတ် သင့် agent အမည်ကို).
4. ဖြစ်သော **Hosted agent playground** သည် **Details** tab တွင် ပွင့်လာပါမည်။ စစ်ဆေးပါ **Deployment Details** → **Status**:

![Details tab တွင် ဖွင့်ထားသော Hosted agent playground၊ Deployment Details တွင် agent ၏အခြေအနေကို Running ဟု ပြထားသည်](../../../../../translated_images/my/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| အခြေအနေ | အဓိပ္ပာယ် |
|--------|---------|
| **active** | Agent သည် လည်ပတ်နေပြီး request များကို လက်ခံရန် အသင့်ဖြစ်နေသည် |
| **creating** | Container စတင်နေသည် (စက္ကန့် ၃၀–၆၀ စောင့်ပါ) |
| **failed** | Container စတင်ရန် မအောင်မြင်ပါ (log များကို စစ်ဆေးပါ - အောက်တွင် ကြည့်ပါ) |

> **မှတ်ချက်:** ဤ **Details** tab တွင် "Running" သို့မဟုတ် "Started" ကဲ့သို့သော label များကို ပြသနိုင်သော်လည်း အခြေခံ API အခြေအနေမှာ `active`/`creating`ဖြစ်သည်။ နှစ်မျိုးစလုံးသည် တူညီသောအခြေအနေကို ဖော်ပြသည်။

> **Multi-agent စတင်ချိန်သည် ပိုကြာသည်** အဘယ်ကြောင့်ဆိုသော် container သည် စတင်ချိန်တွင် agent instance ၄ ခုကို ဖန်တီးရသောကြောင့် single-agent ထက် `creating` ၂ မိနစ်အထိ ကြာခြင်းသည် ပုံမှန်ဖြစ်သည်။

---

## တွေ့ရများသော deployment အမှားများနှင့် ဖြေရှင်းနည်းများ

### အမှား ၁: ခွင့်ပြုချက်မရှိပါ - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**ဖြေရှင်းနည်း:** သတ်မှတ်ပေးပါ **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** role ကို (ယခင်က **Azure AI User**) ဟု အမည်ပေးထားသော **project** အဆင့်တွင်။ ကြည့်ပါ [မော်ဂျူး ၈ - ပြဿနာဖြေရှင်းခြင်း](08-troubleshooting.md) အဆင့်ဆင့် လမ်းညွှန်ချက်များအတွက်။

### အမှား ၂: Docker မလည်ပတ်နေပါ

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**ဖြေရှင်းနည်း:**
1. Docker Desktop ကို စတင်ပါ။
2. "Docker Desktop is running" ဟု ပြသသည်အထိ စောင့်ပါ။
3. အတည်ပြုရန်- `docker info`
4. **Windows:** Docker Desktop ဆက်တင်များတွင် WSL 2 backend ကို ဖွင့်ထားကြောင်း သေချာပါစေ။
5. ပြန်ကြိုးစားပါ။

### အမှား ၃: Docker build လုပ်စဉ် pip install မအောင်မြင်ပါ

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**ဖြေရှင်းနည်း:** စစ်ဆေးပါ `requirements.txt` ကိုက်ညီကြောင်း-
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Build လုပ်ရာတွင် ဆက်လက်အမှားဖြစ်နေပါက Docker network သည် PyPI ကို ပိတ်ဆို့ထားနိုင်သည်။ စစ်ဆေးပါ `docker info` proxy ဆက်တင်များအတွက်။

### အမှား ၄: Hosted agent တွင် MCP tool မအောင်မြင်ပါ

Deploy လုပ်ပြီးနောက် Gap Analyzer က Microsoft Learn URL များ ထုတ်ပေးမှုရပ်သွားပါက-

**အကြောင်းရင်း:** Network policy သည် container မှ အပြင်သို့ထွက်သော HTTPS ကို ပိတ်ဆို့ထားနိုင်သည်။

**ဖြေရှင်းနည်း:**
1. ဤပြဿနာသည် Foundry ၏ မူလသတ်မှတ်ချက်တွင် ဖြစ်လေ့မရှိပါ။
2. ဖြစ်ပွားပါက Foundry project ၏ virtual network တွင် အပြင်သို့ထွက်သော HTTPS ကို ပိတ်ဆို့ထားသည့် NSG ရှိမရှိ စစ်ဆေးပါ။
3. MCP tool တွင် fallback URL များ ပါဝင်ပြီးဖြစ်သောကြောင့် agent သည် ရလဒ်ကို ဆက်လက်ထုတ်ပေးနိုင်သည် (အချိန်နှင့်တစ်ပြေးညီ URL များမပါဘဲ).

---

### စစ်ဆေးရန်အချက်များ

- [ ] Deployment command သည် VS Code တွင် အမှားမရှိဘဲ ပြီးဆုံးခဲ့သည်
- [ ] သင့် project အောက်ရှိ Foundry Toolkit sidebar တွင် **Hosted Agent** ကို နှိပ်သောအခါ tab တွင် agent ပေါ်လာသည် **Agents** ကို နှိပ်သောအခါ
- [ ] Agent အမည်မှာ `PersonalCareerCopilot` (သို့မဟုတ် သင်ရွေးချယ်ထားသော အမည်ဖြစ်သည်)
- [ ] Container အခြေအနေမှာ **Started** သို့မဟုတ် **Running**
- [ ] (အမှားများရှိပါက) အမှားကို ရှာဖွေတွေ့ရှိပြီး ဖြေရှင်းနည်းကို အသုံးပြုကာ အောင်မြင်စွာ ပြန်လည် deploy လုပ်ခဲ့သည်

---

**ယခင်:** [၀၅ - စက်တွင်းတွင် စမ်းသပ်ခြင်း](05-test-locally.md) · **နောက်တစ်ခု:** [၀၇ - Playground တွင် အတည်ပြုခြင်း →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ပြောကြားချက်**
ဤစာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှန်ကန်မှုအတွက် ကြိုးပမ်းနေသော်လည်း၊ စက်ကိရိယာဘာသာပြန်ခြင်းများတွင် အမှားများ သို့မဟုတ် မှားယွင်းချက်များ ပါဝင်နိုင်ကြောင်း သတိပြုပါရန် လိုအပ်ပါသည်။ မူလစာတမ်းကို မူရင်းဘာသာဖြင့်သာ ယုံကြည်စိတ်ချရသော အချက်အလက်အဖြစ် သတ်မှတ်သင့်သည်။ အရေးကြီးသည့် သတင်းအချက်အလက်များအတွက် ပရော်ဖက်ရှင်နယ် လူသားဘာသာပြန်သူဝန်ဆောင်မှုကို အကြံပြုပါသည်။ ဤဘာသာပြန်ချက်ကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော နားလည်မှုကွာခြားမှုများ သို့မဟုတ် မမှန်ကန်သော အသုံးပြုမှုများအတွက် ကျွန်ုပ်တို့ တာဝန်မခံပါ။
<!-- CO-OP TRANSLATOR DISCLAIMER END -->