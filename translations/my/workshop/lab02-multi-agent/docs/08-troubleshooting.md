# မော်ဂျူး 8 - ပြဿနာဖြေရှင်းခြင်း

ဤမော်ဂျူးတွင် multi-agent workflow နှင့်သက်ဆိုင်သော အဖြစ်များသည့် အမှားများ၊ ပြုပြင်နည်းများနှင့် debugging နည်းဗျူဟာများကို ဖော်ပြထားသည်။

## Agent output ဆိုင်ရာ ပြဿနာများ

### GapAnalyzer က “ကိုက်ညီသော report ကို မရသေးပါ” ဟု ပြောခြင်း

**လက္ခဏာ:** GapAnalyzer ၏ တုံ့ပြန်ချက်တွင် “Missing Skills” နှင့် “Certification Gaps” ပါဝင်သည့် ကိုက်ညီသော report တစ်ခုကို ကူးထည့်ပေးရန် တောင်းဆိုသည်။ resume နှင့် job description နှစ်ခုလုံး ပေးပို့ထားသော်လည်း ဤအခြေအနေ ဖြစ်ပေါ်နိုင်သည်။

**အကြောင်းရင်း:** JD စာသားကို JD Agent ထံ downstream သို့ မပို့ခဲ့ပါ။ အကြောင်းမှာ `context_mode="last_agent"`, `resume_executor` သည်သာ အသုံးပြုသူ၏ မူရင်း message ကို မြင်ရသည့် တစ်ခုတည်းသော executor ဖြစ်သည်။ အကယ်၍ `RESUME_PARSER_INSTRUCTIONS` သည် ၎င်း၏ output တွင် JD စာသားကို မထည့်သွင်းပါက JD Agent တွင် parse လုပ်ရန် JD မရှိတော့ဘဲ MatchingAgent သည် ကိုက်ညီမှုရမှတ်ကို တွက်ချက်၍မရသည့်အပြင် GapAnalyzer သည် အဓိပ္ပာယ်မရှိသော input ကို လက်ခံရရှိမည်။

**ရောဂါရှာဖွေခြင်း:**

server log များတွင် MatchingAgent span ကို ရှာပါ။ ၎င်းတွင် အောက်ပါအတိုင်း ပါဝင်နေပါက-
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
pass-through မပါဝင်ခြင်း သို့မဟုတ် ပျက်နေခြင်း ဖြစ်သည်။

**ပြုပြင်နည်း:** အောက်ပါတို့ကို အတည်ပြုပါ- `RESUME_PARSER_INSTRUCTIONS` ထဲတွင် `main.py` ပါဝင်ပြီး `[JOB DESCRIPTION PASS-THROUGH]` section နှင့် အောက်ပါ rule ပါဝင်ကြောင်း-
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
ထို့အပြင် `JOB_DESCRIPTION_INSTRUCTIONS` တွင် `[PARSED RESUME PASS-THROUGH]` relay rule ပါဝင်ကြောင်းလည်း အတည်ပြုပါ-
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
instruction block နှစ်ခုအနက် တစ်ခုခုသည် scaffold wizard မှ ဖန်တီးထားသော အလွတ်ပုံစံသာ ဖြစ်ပါက၊ ၎င်းကို [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent က “fit score တွက်ချက်၍မရပါ - JD မပေးထားပါ” ဟု output ထုတ်ခြင်း

ဤသည်မှာ အထက်ပါအကြောင်းရင်းနှင့် အတူတူပင်ဖြစ်သည်။ MatchingAgent သည် JD Agent ၏ output ကို လက်ခံရရှိသော်လည်း `[PARSED RESUME PASS-THROUGH]` section မပါဝင်ခြင်း သို့မဟုတ် ဗလာဖြစ်နေခြင်းကြောင့် profile နှစ်ခုကို နှိုင်းယှဉ်၍မရခဲ့ပါ။ အောက်ပါတို့ကို အတည်ပြုပါ-
1. `JOB_DESCRIPTION_INSTRUCTIONS` တွင် relay rule ပါဝင်ကြောင်း- `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` agent အား အောက်ပါတို့ကို ရှာရန် ညွှန်ကြားထားကြောင်း `[JD REQUIREMENTS]` နှင့် `[PARSED RESUME PASS-THROUGH]` sections များ။

instruction block နှစ်ခုလုံးကို [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### တုံ့ပြန်ချက် နှစ်ကြိမ် ပေါ်လာခြင်း

**လက္ခဏာ:** GapAnalyzer output (သို့မဟုတ် pipeline တစ်ခုလုံး၏ output) Agent Inspector တုံ့ပြန်ချက်တွင် နှစ်ကြိမ် ပေါ်လာသည်။

**အကြောင်းရင်း:** `WorkflowBuilder` သည် ဝင်လာသော edge များအတွက် OR-semantics ကို အသုံးပြုသည်။ ထို့ကြောင့် downstream executor သည် **မည်သည့်** predecessor မဆို ပြီးဆုံးသည်နှင့် ချက်ချင်း အလုပ်လုပ်သည်။ အကယ်၍ `matching_executor` တွင် ဝင်လာသော edge နှစ်ခုရှိပြီး (တစ်ခုသည် `resume_executor` မှဖြစ်ကာ နောက်တစ်ခုသည် `jd_executor`)မှ ဖြစ်ပါက၊ ၎င်းသည် နှစ်ကြိမ် အလုပ်လုပ်မည်ဖြစ်သည်- ResumeParser ပြီးဆုံးချိန်တွင် တစ်ကြိမ်၊ JD Agent ပြီးဆုံးချိန်တွင် တစ်ကြိမ်။ ထို့နောက် GapAnalyzer လည်း နှစ်ကြိမ် အလုပ်လုပ်မည်။

**ပြုပြင်နည်း:** သင်၏ `WorkflowBuilder` graph သည် fan-in မရှိသော အဆင့်ဆင့် pipeline သက်သက် ဖြစ်ကြောင်း သေချာပါစေ-

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

အပို `.add_edge(resume_executor, matching_executor)` line ရှိပါက ဖယ်ရှားပါ။ JD Agent ၏ output ထဲရှိ `[PARSED RESUME PASS-THROUGH]` relay ကြောင့် MatchingAgent သည် resume ကို ရရှိနိုင်ပြီးဖြစ်သည်။

---

## ပတ်ဝန်းကျင်နှင့် configuration ဆိုင်ရာ ပြဿနာများ

### ပျောက်နေသော သို့မဟုတ် မှားယွင်းနေသော `.env` တန်ဖိုးများ

ဖိုင်သည် `.env` directory ထဲတွင် ရှိရမည် `PersonalCareerCopilot/` directory (နှင့် တူညီသောအဆင့်တွင် `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

မျှော်မှန်းထားသော `.env` အကြောင်းအရာ-

**လမ်းကြောင်း A - Foundry cloud:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**လမ်းကြောင်း B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> လမ်းကြောင်းနှစ်ခုလုံးတွင် `FOUNDRY_PROJECT_ENDPOINT`ကို အသုံးပြုသည်။ တန်ဖိုးသာ ကွာခြားသည်- cloud တွင် `https://` Foundry endpoint ကို အသုံးပြုပြီး၊ local တွင် `http://localhost:5273/v1`ကို အသုံးပြုသည်။ လမ်းကြောင်း B အတွက် model alias အတိအကျကို အတည်ပြုရန် `foundry model list` ကို လုပ်ဆောင်ပါ။

> **သင်၏ `FOUNDRY_PROJECT_ENDPOINT`:** 
- ကို ရှာဖွေခြင်း **Foundry Toolkit** sidebar ကို VS Code တွင် ဖွင့်ပါ → သင့် project ကို right-click လုပ်ပါ → **Copy Project Endpoint**. 
- သို့မဟုတ် [Azure Portal](https://portal.azure.com) → သင့် Foundry project → **Overview** → **Project endpoint**.

> **သင်၏ `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** ကို ရှာဖွေခြင်း **Models** → သင် deploy လုပ်ထားသော model အမည်ကို ရှာပါ (ဥပမာ `gpt-4.1-mini`).

### Env var ဦးစားပေးအစီအစဉ်

`main.py` သည် `load_dotenv(override=True)`ကို အသုံးပြုသည်။ ဆိုလိုသည်မှာ-

| ဦးစားပေးမှု | ရင်းမြစ် | နှစ်ခုလုံး သတ်မှတ်ထားပါက အနိုင်ရသည့်တန်ဖိုး |
|----------|--------|------------------------|
| 1 (အမြင့်ဆုံး) | `.env` ဖိုင် | ဟုတ်သည် |
| 2 | Shell / container environment variable | တူညီသော key ကို `.env` |

တွင် မတွေ့ရသည့်အခါ အသုံးပြုသည် `.env` local development တွင် ဤအရာကြောင့် (အမှန်တကယ် အသုံးပြုမည့်ရင်းမြစ် ဖြစ်လာပြီး `.env` ပြင်ဆင်မှုများသည် run များအပေါ် ချက်ချင်း သက်ရောက်သည်)ဖြစ်သည်။ Hosted deployment တွင် Foundry သည် environment variable များကို container အဆင့်တွင် ထည့်သွင်းပေးသည်။ `.env` သည် ဤ lab setup အတွက် deploy လုပ်ထားသော image ၏ အစိတ်အပိုင်း မဟုတ်သောကြောင့် container ထဲသို့ ထည့်သွင်းပေးထားသော တန်ဖိုးများကို အသုံးပြုသည်။

---

## ဗားရှင်း ကိုက်ညီမှု

### Package ဗားရှင်းဇယား

multi-agent workflow တွင် သတ်မှတ်ထားသော package ဗားရှင်းများ လိုအပ်သည်။ ဗားရှင်းများ မကိုက်ညီပါက runtime error များ ဖြစ်ပေါ်မည်။

| Package | လိုအပ်သော ဗားရှင်း | စစ်ဆေးရန် Command |
|---------|-----------------|---------------|
| `agent-framework-foundry` | နောက်ဆုံးဗားရှင်း | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | နောက်ဆုံးဗားရှင်း | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | နောက်ဆုံးဗားရှင်း | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### အဖြစ်များသော ဗားရှင်းအမှားများ

**`ImportError: cannot import name 'WorkflowBuilder' from 'agent_framework'`**

```powershell
# Fix: reinstall agent-framework-foundry
pip install agent-framework-foundry agent-framework-foundry-hosting
```

**`AttributeError: module 'mcp.client' has no attribute 'streamable_http'`**

```powershell
# Fix: upgrade mcp package
pip install mcp --upgrade
```

### ဗားရှင်းအားလုံးကို တစ်ကြိမ်တည်း အတည်ပြုပါ

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

မျှော်မှန်းထားသော output-

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## Deployment ဆိုင်ရာ ပြဿနာများ

### deployment ပြီးနောက် container စတင်မရခြင်း

1. **container log များကို စစ်ဆေးပါ:**
   - ဖွင့်ပါ **Foundry Toolkit** sidebar → သင့် project အောက်တွင် **Agents** → **Hosted Agent** tab ကို နှိပ်ပါ → သင့် agent ကို နှိပ်ပါ။ **Status** ကို **Details** tab တွင် စစ်ဆေးပါ၊ ထို့နောက် **Playground** tab ကို ဖွင့်ပြီး **Logs** tab ကို **Session Details** panel ထဲတွင် အသုံးပြုကာ container ၏ output ကို ကြည့်ပါ။
   - Python stack trace များ သို့မဟုတ် ပျောက်နေသော module အမှားများကို ရှာပါ။

2. **အဖြစ်များသော container စတင်မှု မအောင်မြင်ခြင်းများ:**

   | log ထဲရှိ အမှား | အကြောင်းရင်း | ပြုပြင်နည်း |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` package တစ်ခု ပျောက်နေသည် | package ကို ထည့်သွင်းပြီး ပြန်လည် deploy လုပ်ပါ |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` သို့မဟုတ် `.env` env var များ မသတ်မှတ်ထားပါ | ကို အပ်ဒိတ်လုပ်ပါ `agent.yaml` → `environment_variables` section (hosted) သို့မဟုတ် `.env` (local) |
   | `azure.identity.CredentialUnavailableError` | Managed Identity ကို configure မလုပ်ထားပါ | Foundry က ၎င်းကို အလိုအလျောက် သတ်မှတ်ပေးသည်။ extension မှတစ်ဆင့် deploy လုပ်နေကြောင်း သေချာပါစေ |
   | `OSError: port 8088 already in use` | Dockerfile တွင် မှားယွင်းသော port ကို ဖော်ပြထားခြင်း သို့မဟုတ် port ပဋိပက္ခရှိခြင်း | ကို အတည်ပြုပါ `EXPOSE 8088` Dockerfile ထဲတွင် ရှိကြောင်းနှင့် `CMD ["python", "main.py"]` |
   | Container သည် code 1 ဖြင့် ပိတ်သွားသည် | တွင် ကိုင်တွယ်မထားသော exception `main()` | အရင်ဆုံး local တွင် စမ်းသပ်ပါ ([မော်ဂျူး 5](05-test-locally.md)) deployment မလုပ်မီ အမှားများကို ရှာဖွေရန် |

3. **ပြင်ဆင်ပြီးနောက် ပြန်လည် deploy လုပ်ပါ:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Hosted Agent ကို Deploy လုပ်ရန်** → တူညီသော agent ကို ရွေးပါ → ဗားရှင်းအသစ်ကို deploy လုပ်ပါ။

### Deployment အလွန်ကြာနေခြင်း

multi-agent container များသည် စတင်ချိန်တွင် agent instance 4 ခု ဖန်တီးသောကြောင့် စတင်ရန် ပိုကြာသည်။ ပုံမှန် စတင်ချိန်များ-

| အဆင့် | မျှော်မှန်းထားသော ကြာချိန် |
|-------|------------------|
| Container image တည်ဆောက်ခြင်း | 1-3 မိနစ် |
| Image ကို ACR သို့ push လုပ်ခြင်း | 30-60 စက္ကန့် |
| Container စတင်ခြင်း (single agent) | 15-30 စက္ကန့် |
| Container စတင်ခြင်း (multi-agent) | 30-120 စက္ကန့် |
| Playground တွင် Agent အသင့်ဖြစ်ခြင်း | “Started” ဖြစ်ပြီးနောက် 1-2 မိနစ် |

> “Pending” status သည် 5 မိနစ်ကျော် ဆက်ရှိနေပါက အမှားများရှိမရှိ container log များကို စစ်ဆေးပါ။

---

## RBAC နှင့် ခွင့်ပြုချက်ဆိုင်ရာ ပြဿနာများ

### `403 Forbidden` သို့မဟုတ် `AuthorizationFailed`

သင့် Foundry project တွင် **[Foundry User](https://aka.ms/foundry-ext-project-role)** role လိုအပ်သည် (ယခင်က အမည်မှာ **Azure AI User** ဖြစ်ပြီး role ID သည် မပြောင်းလဲပါ):

1. သို့ သွားပါ [Azure Portal](https://portal.azure.com) → သင့် Foundry **project** resource။
2. ကို နှိပ်ပါ **Access control (IAM)** → **Role assignments**.
3. သင့်အမည်ကို ရှာပါ → အောက်ပါတို့ကို အတည်ပြုပါ **Foundry User** (သို့မဟုတ် အဟောင်းအမည် **Azure AI User**) ကို စာရင်းတွင် ထည့်ထားကြောင်း။
4. မရှိပါက- **ထည့်သွင်းပါ** → **Add role assignment** → အောက်ပါတို့ကို ရှာပါ **Foundry User** → သင့်အကောင့်သို့ သတ်မှတ်ပါ။

အသေးစိတ်အတွက် [Microsoft Foundry အတွက် RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) documentation ကို ကြည့်ပါ။

### Model deployment ကို ဝင်ရောက်၍မရခြင်း

agent က model နှင့်သက်ဆိုင်သော အမှားများ ပြန်ပေးပါက-

1. model ကို deploy လုပ်ထားကြောင်း အတည်ပြုပါ- Foundry sidebar → project ကို ချဲ့ပါ → **Models** → အောက်ပါတို့ ရှိမရှိ စစ်ဆေးပါ `gpt-4.1-mini` (သို့မဟုတ် သင့် model) သည် အောက်ပါ status ရှိကြောင်း **Succeeded**.
2. deployment အမည် ကိုက်ညီကြောင်း အတည်ပြုပါ- `AZURE_AI_MODEL_DEPLOYMENT_NAME` ကို `.env` (သို့မဟုတ် `agent.yaml`) ရှိ အမှန်တကယ် deployment အမည်နှင့် နှိုင်းယှဉ်ပါ။
3. deployment သက်တမ်းကုန်သွားပါက (အခမဲ့ tier): အောက်ပါတို့မှ ပြန်လည် deploy လုပ်ပါ [Model Catalog](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: Model Catalog ကို ဖွင့်ရန်**).

---

## Foundry Local ဆိုင်ရာ ပြဿနာများ (လမ်းကြောင်း B)

### Foundry Local service အလုပ်မလုပ်ခြင်း

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| လက္ခဏာ | အကြောင်းရင်း | ပြုပြင်နည်း |
|---------|-------|-----|
| Health check က အောက်ပါတို့ကို ပြန်ပေးသည် `503` | Service ကို မစတင်ရသေးပါ | `foundry local start` သို့မဟုတ် **Start** ကို Foundry Toolkit sidebar တွင် နှိပ်ပါ |
| Health check အချိန်ကုန်သွားသည် | Model ကို တင်နေဆဲဖြစ်သည် | စတင်ပြီးနောက် 30–60 စက္ကန့် စောင့်ပါ။ model ကြီးများသည် ပိုကြာနိုင်သည် |
| `StatusCode: 404` တွင် `/v1/health` | Port မှားနေသည် | မူရင်းမှာ `5273`ဖြစ်သည်။ `foundry local status` ကို စစ်ဆေး၍ အမှန်တကယ် port ကို ရှာပါ |
| အရင်းအမြစ် မလုံလောက်ခြင်း | Foundry Local အတွက် ~RAM 4 GB လွတ်နေရန် လိုအပ်သည် | အခြား application များကို ပိတ်ပါ |
| Model download မအောင်မြင်ခြင်း | Disk နေရာ နည်းနေသည် | Model များသည် 2–8 GB ရှိသည်။ နေရာလွတ်ရအောင် လုပ်ပြီးနောက် `foundry model pull <name>` |

### Model အမည် မကိုက်ညီခြင်း

```powershell
# List downloaded models and their exact aliases
foundry model list
```

သတ်မှတ်ပါ `AZURE_AI_MODEL_DEPLOYMENT_NAME` ထဲတွင် `.env` ဖော်ပြထားသည့် alias အတိအကျကို (ဥပမာ `phi-4-mini`ဖြစ်ပြီး `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` မဟုတ်ပါ (လမ်းကြောင်း B)

lab ၏ `main.py` သည် `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`ကို အသုံးပြုသည်။ Foundry Local တွင် ဤ variable သည် local service ကို ညွှန်ပြရမည်- **မဟုတ်** `AZURE_AI_PROJECT_ENDPOINT`သင့် `.env` တွင် အောက်ပါတို့ ပါဝင်ကြောင်း သေချာပါစေ-

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP tool က outbound call လုပ်နေဆဲဖြစ်ခြင်း (လမ်းကြောင်း B)

ဤသည်မှာ မျှော်လင့်ထားသည့်အတိုင်း ဖြစ်သည်။ `search_microsoft_learn_for_plan` tool သည် learning resource များကို အောက်ပါတို့မှ ရယူသည် `https://learn.microsoft.com/api/mcp`. **skill-name query တစ်ခုတည်းသာ** ကွန်ရက်မှတစ်ဆင့် ပို့လွှတ်သည်။ resume နှင့် JD စာသားများကို သင့်စက်ပေါ်တွင်သာ အပြည့်အဝ လုပ်ဆောင်ပြီး ဘယ်တော့မှ ပို့လွှတ်ခြင်းမရှိပါ။ အင်တာနက်မရှိဘဲ လုံးဝအလုပ်လုပ်ရန် လိုအပ်ပါက၊ `try/except` endpoint မရောက်နိုင်သည့်အခါ ပုံသေ `learn.microsoft.com` URL ကို ပြန်ပေးမည့် fallback ကို tool ထဲတွင် ထည့်ပါ။

---

## အကူအညီရယူခြင်း

အထက်ပါ ပြုပြင်နည်းများကို စမ်းကြည့်ပြီးနောက် အဆင်မပြေသေးပါက-

1. **server log များကို စစ်ဆေးပါ** - အမှားအများစုသည် terminal တွင် Python stack trace ကို ထုတ်ပေးသည်။ traceback အပြည့်အစုံကို ဖတ်ပါ။
2. **အမှားစာသားကို ရှာဖွေပါ** - အမှားစာသားကို ကူးယူပြီး အောက်ပါတို့တွင် ရှာဖွေပါ [Foundry Agent Service အတွက် Microsoft Q&A](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **ပြဿနာတစ်ခု တင်ပါ** - အောက်ပါတို့တွင် ပြဿနာတစ်ခု တင်ပါ [workshop repository](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) တွင် အောက်ပါတို့ကို ထည့်ပါ-
   - အမှားစာသား သို့မဟုတ် screenshot
   - သင့် package ဗားရှင်းများ (`pip list | Select-String "agent-framework"`)
   - သင့် Python ဗားရှင်း (`python --version`)
   - ပြဿနာသည် local တွင်ဖြစ်ခြင်းလား သို့မဟုတ် deployment ပြီးနောက်ဖြစ်ခြင်းလား

---

### စစ်ဆေးရန်အချက်

- [ ] configuration ပြဿနာများကို စစ်ဆေးပြီး ပြုပြင်နည်းကို သိရှိသည် `.env` configuration ဆိုင်ရာ ပြဿနာများ
- [ ] package ဗားရှင်းများသည် လိုအပ်သော matrix နှင့် ကိုက်ညီကြောင်း အတည်ပြုနိုင်သည်
- [ ] deployment မအောင်မြင်မှုများအတွက် container log များကို စစ်ဆေးနည်းကို သိရှိသည်
- [ ] Azure Portal တွင် RBAC role များကို အတည်ပြုနိုင်သည်

---

**ယခင်:** [07 - Playground တွင် အတည်ပြုရန်](07-verify-in-playground.md) · **နောက်တစ်ခု:** [09 - အနှစ်ချုပ် →](09-summary.md) · **မူလစာမျက်နှာ:** [Lab 02 README](../README.md) · [Workshop မူလစာမျက်နှာ](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ပြောကြားချက်**
ဤစာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှန်ကန်မှုအတွက် ကြိုးပမ်းနေသော်လည်း၊ စက်ကိရိယာဘာသာပြန်ခြင်းများတွင် အမှားများ သို့မဟုတ် မှားယွင်းချက်များ ပါဝင်နိုင်ကြောင်း သတိပြုပါရန် လိုအပ်ပါသည်။ မူလစာတမ်းကို မူရင်းဘာသာဖြင့်သာ ယုံကြည်စိတ်ချရသော အချက်အလက်အဖြစ် သတ်မှတ်သင့်သည်။ အရေးကြီးသည့် သတင်းအချက်အလက်များအတွက် ပရော်ဖက်ရှင်နယ် လူသားဘာသာပြန်သူဝန်ဆောင်မှုကို အကြံပြုပါသည်။ ဤဘာသာပြန်ချက်ကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော နားလည်မှုကွာခြားမှုများ သို့မဟုတ် မမှန်ကန်သော အသုံးပြုမှုများအတွက် ကျွန်ုပ်တို့ တာဝန်မခံပါ။
<!-- CO-OP TRANSLATOR DISCLAIMER END -->