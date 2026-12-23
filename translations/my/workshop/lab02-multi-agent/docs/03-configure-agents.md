# မော်ဂျူး 3 - Instructions၊ Environment နှင့် Dependency များကို ပြင်ဆင်သတ်မှတ်ခြင်းနှင့် တပ်ဆင်ခြင်း

⏱️ ~၁၅ မိနစ်

ဤမော်ဂျူးတွင် scaffold ပြုလုပ်ထားသော stub ကို **သင့်** multi-agent workflow အဖြစ် ပြောင်းလဲမည်ဖြစ်ပြီး၊ environment variable များသတ်မှတ်ခြင်း၊ agent instruction များရေးသားခြင်း၊ MCP tool ထည့်သွင်းခြင်း၊ workflow graph ကို ချိတ်ဆက်ခြင်းနှင့် dependency များတပ်ဆင်ခြင်းတို့ကို လုပ်ဆောင်ပါမည်။

> **ကိုးကားရန်:** အပြည့်အစုံနှင့် အလုပ်လုပ်နိုင်သော code ကို [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py)တွင် တွေ့နိုင်သည်။ သင့်ကိုယ်ပိုင် workflow graph နှင့် prompt block များတည်ဆောက်ရာတွင် ကိုးကားရန်အဖြစ် အသုံးပြုပါ။

---

## Agent လေးခု အတူတကွ မည်သို့အလုပ်လုပ်သည်

```mermaid
sequenceDiagram
    participant User
    participant Server as ResponsesHostServer
    participant RP as ResumeParser
    participant JD as JobDescriptionAgent
    participant MA as MatchingAgent
    participant GA as GapAnalyzer

    User->>Server: POST /responses
    Server->>RP: Forward input
    RP-->>JD: Parsed resume and JD relay
    JD-->>MA: JD requirements and resume relay
    MA-->>GA: Fit report and gaps
    GA->>GA: search_microsoft_learn_for_plan()
    GA-->>Server: Learning roadmap
    Server-->>User: Fit score + roadmap
```

---

## အဆင့် 1: Environment variable များကို ပြင်ဆင်သတ်မှတ်ခြင်း

1. သင့် project root ထဲရှိ **`.env`** ဖိုင်ကို ဖွင့်ပါ (scaffold wizard က ဖန်တီးပေးထားသော).
2. placeholder များကို Lab 01 မှ သင်ရရှိထားသော အမှန်တကယ်တန်ဖိုးများဖြင့် အစားထိုးပါ။

<details open>
<summary><strong>🅰️ လမ်းကြောင်း A - Foundry subscription</strong></summary>

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

> **တန်ဖိုးများကို ဘယ်မှာရှာရမည်:** ကို ကြည့်ပါ [Lab 01၊ မော်ဂျူး 1](../../lab01-single-agent/docs/01-setup.md#deploy-a-model--assign-rbac).

</details>

<details open>
<summary><strong>🅱️ လမ်းကြောင်း B - Foundry Local</strong></summary>

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> Inference အားလုံးကို သင့်စက်ပေါ်တွင်သာ လုပ်ဆောင်သည် — သင့်စက်မှ မည်သည့်ဒေတာမျှ ထွက်မသွားပါ။ အတိအကျအသုံးပြုမည့် model alias ကို အတည်ပြုရန် `foundry model list` ကို လုပ်ဆောင်ပါ။ အပြင်ဘက်သို့ ပို့သော တစ်ခုတည်းသော request သည် `https://learn.microsoft.com/api/mcp`.

> **တန်ဖိုးများကို ဘယ်မှာရှာရမည်:** ကို ကြည့်ပါ [Lab 01၊ မော်ဂျူး 1 - local လမ်းကြောင်း](../../lab01-single-agent/docs/01-setup.md#step-2-set-up-based-on-your-access).

</details>

> **လုံခြုံရေး:** ကို version control ထဲသို့ ဘယ်တော့မှ commit မလုပ်ပါနှင့်။ ၎င်းသည် `.env` ထဲတွင် ရှိပြီးသားဖြစ်သင့်သည် `.gitignore`.

---

## အဆင့် 2: Agent instruction များရေးသားခြင်း

Instruction များက agent တစ်ခုစီ၏ အခန်းကဏ္ဍ၊ output ပုံစံနှင့် စည်းမျဉ်းများကို သတ်မှတ်ပေးသည်။ ဖွင့်ပါ `main.py` ပြီးလျှင် သတ်မှတ်ပါ (သို့မဟုတ် အစားထိုးပါ) instruction constant လေးခုကို — အပြည့်အစုံသော string များကို [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### 2.1 `RESUME_PARSER_INSTRUCTIONS`
ကိုယ်ရေးရာဇဝင်ကို ဖွဲ့စည်းတည်ဆောက်ထားသော ကိုယ်စားလှယ်လောင်းအချက်အလက်အဖြစ် ခွဲခြမ်းစိတ်ဖြာသည် **နှင့်** အလုပ်ဖော်ပြချက်ကို မူရင်းအတိုင်း `[JOB DESCRIPTION PASS-THROUGH]`ထဲသို့ ကူးယူသည်။ Output တွင် အညွှန်းတပ်ထားသော အပိုင်းနှစ်ခုလုံး ပါဝင်ရမည်။

> **မူရင်းအတိုင်း လွှဲပြောင်းပေးရခြင်း၏ အကြောင်းရင်း?** ဖြင့် `context_mode="last_agent"`ResumeParser သည် မူရင်းအသုံးပြုသူမက်ဆေ့ချ်ကို မြင်ရသော **တစ်ဦးတည်းသော** agent ဖြစ်သည်။ ၎င်းက JD ကို နောက်ဆင့်သို့ မကူးပေးပါက နောက်ဆင့်ရှိ agent များသည် ၎င်းကို မမြင်ရတော့ပါ။

### 2.2 `JOB_DESCRIPTION_INSTRUCTIONS`
ကို ဖတ်ရှုသည် `[PARSED RESUME]` နှင့် `[JOB DESCRIPTION PASS-THROUGH]` တို့ကို ResumeParser output မှ ဖတ်ရှုသည်။ ထုတ်ပေးသည် `[JD REQUIREMENTS]` (ဖွဲ့စည်းတည်ဆောက်ထားသော လိုအပ်ချက်များ) နှင့် `[PARSED RESUME PASS-THROUGH]` (MatchingAgent အတွက် ကိုယ်ရေးရာဇဝင်မူရင်းမိတ္တူ).

### 2.3 `MATCHING_AGENT_INSTRUCTIONS`
ကို ဖတ်ရှုသည် `[JD REQUIREMENTS]` နှင့် `[PARSED RESUME PASS-THROUGH]`ကို ဖတ်ရှုသည်။ အမှတ်ပေးထားသော ကိုက်ညီမှုအစီရင်ခံစာကို ထုတ်ပေးသည် (0–100) တွက်ချက်မှုအသေးစိတ်၊ ကိုက်ညီသောကျွမ်းကျင်မှုများ၊ မရှိသောကျွမ်းကျင်မှုများနှင့် အတွေ့အကြုံကိုက်ညီမှုတို့ ပါဝင်သည်။

### 2.4 `GAP_ANALYZER_INSTRUCTIONS`
ကိုက်ညီမှုအစီရင်ခံစာကို ဖတ်ရှုသည်။ **မရှိသော** ကျွမ်းကျင်မှုတစ်ခုစီအတွက် Microsoft Learn အရင်းအမြစ်များ ရယူရန် `search_microsoft_learn_for_plan` ကို ခေါ်သည်။ ကျွမ်းကျင်မှုတစ်ခုစီအတွက် အသေးစိတ် gap card တစ်ခုစီနှင့် အပတ်အလိုက် သင်ယူမှုအစီအစဉ်ကို ထုတ်ပေးသည်။

---

## အဆင့် 3: MCP tool ထည့်သွင်းခြင်း

GapAnalyzer သည် [Microsoft Learn MCP server](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol) ကို ခေါ်၍ ကျွမ်းကျင်မှုကွာဟချက်တစ်ခုစီအတွက် အမှန်တကယ်သင်ယူရေးအရင်းအမြစ်များ ရယူသည်။ အပြည့်အစုံသော `search_microsoft_learn_for_plan` function ကို [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

agent ကို ဖန်တီးသည့်အခါ GapAnalyzer တွင် tool ကို မှတ်ပုံတင်ပါ-

```python
gap_analyzer = Agent(
    client=client,
    instructions=GAP_ANALYZER_INSTRUCTIONS,
    name="GapAnalyzer",
    tools=[search_microsoft_learn_for_plan],
)
```

> အပြည့်အစုံသော [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) ပါဝင်သည့် `WorkflowBuilder` graph ကို ကြည့်ပါ `FoundryChatClient`, `AgentExecutor`နှင့် `add_edge()` ခေါ်ဆိုမှုများအားလုံး ပါဝင်သည်။

---

## အဆင့် 4: Virtual environment ဖန်တီးခြင်းနှင့် Dependency များတပ်ဆင်ခြင်း

> ⚠️ **ဤအဆင့်ကို မကျော်ပါနှင့်.** Dependency များကို မတပ်ဆင်ထားပါက F5 ဖြင့် debugging လုပ်ခြင်း မအောင်မြင်ပါ။

### 4.1 Virtual environment ဖန်တီးခြင်း

```powershell
python -m venv .venv
```

### 4.2 ၎င်းကို အသက်သွင်းခြင်း

| OS | Command |
|----|---------|
| **Windows (PowerShell)** | `.\.venv\Scripts\Activate.ps1` |
| **Windows (CMD)** | `.venv\Scripts\activate.bat` |
| **macOS / Linux** | `source .venv/bin/activate` |

သင့် terminal prompt တွင် `(.venv)` ကို မြင်ရပါမည်။

### 4.3 Dependency များတပ်ဆင်ခြင်း

```powershell
pip install -r requirements.txt
```

### 4.4 အတည်ပြုစစ်ဆေးခြင်း

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

မျှော်မှန်းရလဒ်: `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`နှင့် `debugpy` တို့ကို စာရင်းထဲတွင် တွေ့ရမည်။

---

## အဆင့် 5: Authentication ကို အတည်ပြုစစ်ဆေးခြင်း

<details open>
<summary><strong>🅰️ လမ်းကြောင်း A - Azure credential</strong></summary>

```powershell
az account show --query "{name:name, id:id}" --output table
```

ဤအဆင့် မအောင်မြင်ပါက [`az login`](https://learn.microsoft.com/cli/azure/authenticate-azure-cli-interactively).

agent လေးခုလုံးသည် `FoundryChatClient` တစ်ခုတည်းနှင့် `DefaultAzureCredential`တစ်ခုတည်းကို မျှဝေသုံးစွဲသည်။ တစ်ခုအတွက် authentication အလုပ်လုပ်ပါက အားလုံးအတွက် အလုပ်လုပ်သည်။

</details>

<details open>
<summary><strong>🅱️ လမ်းကြောင်း B - Foundry Local</strong></summary>

Local စမ်းသပ်မှုအတွက် authentication မလိုအပ်ပါ။

</details>

---

### ✅ စစ်ဆေးရန်အချက်

> အောက်ပါအချက်များ မပြည့်မီမချင်း **မ** မော်ဂျူး 04 သို့ ဆက်မသွားပါနှင့်- **(1)** `(.venv)` သည် သင့် prompt တွင် မြင်ရပြီး **(2)** `pip install -r requirements.txt` ကို အောင်မြင်စွာ ပြီးစီးထားရမည်။

- [ ] `.env` တွင် မှန်ကန်သော endpoint နှင့် model deployment name ရှိရမည် (placeholder မဖြစ်ရပါ)
- [ ] တွင် agent instruction constant 4 ခုလုံး သတ်မှတ်ပြီးဖြစ်ရမည် `main.py` (ResumeParser၊ JD Agent၊ MatchingAgent၊ GapAnalyzer)
- [ ] `search_microsoft_learn_for_plan` MCP tool ကို သတ်မှတ်ပြီး GapAnalyzer တွင် မှတ်ပုံတင်ထားရမည်
- [ ] `FoundryChatClient` + 4 `Agent` + 4 `AgentExecutor` object များကို `main()`
- [ ] `WorkflowBuilder` ထဲတွင် ဖန်တီးထားပြီး အစဉ်လိုက် graph မှန်ကန်စွာ တည်ဆောက်ထားကာ `add_edge()` ခေါ်ဆိုမှု 3 ခုလုံး ပါဝင်ရမည်
- [ ] Virtual environment ကို ဖန်တီးပြီး အသက်သွင်းထားရမည် (`(.venv)` prompt တွင် မြင်ရမည်)
- [ ] `pip install -r requirements.txt` အမှားမရှိဘဲ ပြီးစီးရမည်
- [ ] **လမ်းကြောင်း A:** `az account show` အောင်မြင်ရမည် သို့မဟုတ် VS Code Accounts အိုင်ကွန်တွင် အကောင့်ဝင်ထားကြောင်း ပြသရမည်

---

**ယခင်:** [02 - Multi-Agent Project ကို Scaffold လုပ်ခြင်း](02-scaffold-multi-agent.md) · **နောက်တစ်ခု:** [04 - Orchestration ပုံစံများ →](04-orchestration-patterns.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ပြောကြားချက်**
ဤစာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှန်ကန်မှုအတွက် ကြိုးပမ်းနေသော်လည်း၊ စက်ကိရိယာဘာသာပြန်ခြင်းများတွင် အမှားများ သို့မဟုတ် မှားယွင်းချက်များ ပါဝင်နိုင်ကြောင်း သတိပြုပါရန် လိုအပ်ပါသည်။ မူလစာတမ်းကို မူရင်းဘာသာဖြင့်သာ ယုံကြည်စိတ်ချရသော အချက်အလက်အဖြစ် သတ်မှတ်သင့်သည်။ အရေးကြီးသည့် သတင်းအချက်အလက်များအတွက် ပရော်ဖက်ရှင်နယ် လူသားဘာသာပြန်သူဝန်ဆောင်မှုကို အကြံပြုပါသည်။ ဤဘာသာပြန်ချက်ကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော နားလည်မှုကွာခြားမှုများ သို့မဟုတ် မမှန်ကန်သော အသုံးပြုမှုများအတွက် ကျွန်ုပ်တို့ တာဝန်မခံပါ။
<!-- CO-OP TRANSLATOR DISCLAIMER END -->