# အခန်း ၄ - Orchestration ပုံစံများ

⏱️ ~၁၀ မိနစ်

ဤအခန်းတွင် Resume Job Fit Evaluator တွင် အသုံးပြုထားသော orchestration ပုံစံများကို လေ့လာပြီး workflow graph ကို ဖတ်ရှုခြင်း၊ ပြင်ဆင်ခြင်းနှင့် ကိုယ်တိုင် [အေးဂျင့်များစွာပါဝင်သည့် workflow များကို တည်ဆောက်ခြင်း](https://learn.microsoft.com/agent-framework/workflows/).

---

## ပုံစံ ၁: အစဉ်လိုက်ချိတ်ဆက်မှု

workflow တွင် အခြေခံအကျဆုံးပုံစံမှာ **အစဉ်လိုက်ချိတ်ဆက်မှု** ဖြစ်ပြီး agent တစ်ခုစီ၏ output ကို နောက် agent ထံ တိုက်ရိုက်ပေးပို့သည်။

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

code တွင်၊ `add_edge()` ခေါ်ဆိုမှုတစ်ခုစီသည် ချိတ်ဆက်မှု၏ အဆင့်တစ်ဆင့်ကို ဖန်တီးသည်။

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **fan-out မဟုတ်ဘဲ sequential ကို ဘာကြောင့်ရွေးပြီး/fan-in ကို ဘာကြောင့်မရွေးသလဲ။?** `WorkflowBuilder` သည် **OR-semantics** ကို အသုံးပြုသောကြောင့် အဝင် edge များအတွက် downstream executor သည် **တစ်ခုခုသော** အရင် agent က ပြီးဆုံးသည်နှင့် ချက်ချင်း အလုပ်လုပ်သည်။ အကယ်၍ `matching_executor` တွင် အဝင် edge နှစ်ခုရှိပြီး (နှစ်ခုလုံးမှ `resume_executor` နှင့် `jd_executor`)ထံသို့ ချိတ်ဆက်ထားပါက ResumeParser ပြီးဆုံးသည့်အခါတစ်ကြိမ်၊ JD Agent ပြီးဆုံးသည့်အခါတစ်ကြိမ် စုစုပေါင်း နှစ်ကြိမ် အလုပ်လုပ်မည်ဖြစ်သည်။ ထို့ကြောင့် GapAnalyzer လည်း နှစ်ကြိမ်အလုပ်လုပ်ပြီး output ကိုလည်း နှစ်ကြိမ်ဖော်ပြမည်။ အစဉ်လိုက် pipeline က ဤပြဿနာကို လုံးဝရှောင်ရှားပေးသည်။

## ပုံစံ ၂: အကြောင်းအရာ လွှဲပြောင်းခြင်း

အကြောင်းမှာ `context_mode="last_agent"` ဆိုသည်မှာ executor တစ်ခုစီသည် ၎င်း၏ **တိုက်ရိုက်ရှေ့က agent ၏ output ကိုသာ မြင်ရသည်**, ဖြစ်သောကြောင့် sequential chain ထဲရှိ agent များသည် နောက်ပိုင်း agent များလိုအပ်သည့် data များကို ရှေ့သို့ တိတိကျကျ ပေးပို့ရမည်။

ဤ workflow တွင်-
- **ResumeParser** သည် JD ကို မူရင်းအတိုင်း ကူးယူထည့်သွင်းသည် `[JOB DESCRIPTION PASS-THROUGH]` (သို့မှသာ JD Agent က ၎င်းကို ရှာတွေ့နိုင်သည်).
- **JD Agent** သည် `[PARSED RESUME]` ကို မူရင်းအတိုင်း ကူးယူထည့်သွင်းသည် `[PARSED RESUME PASS-THROUGH]` (သို့မှသာ MatchingAgent က profile နှစ်ခုလုံးကို နှိုင်းယှဉ်နိုင်သည်).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

Relay အပိုင်းတစ်ခုစီကို ကူးယူထည့်သွင်းရာတွင် **မူရင်းအတိုင်း** ထားရမည်။ အကျဉ်းချုပ်ခြင်း သို့မဟုတ် စကားပြန်ရေးခြင်းသည် ၎င်းအပေါ် မူတည်နေသည့် downstream agent ကို အလုပ်မလုပ်နိုင်အောင် ဖြစ်စေသည်။

---

## Graph အပြည့်အစုံ

အစဉ်လိုက်ချိတ်ဆက်မှုနှင့် အကြောင်းအရာလွှဲပြောင်းမှု ပုံစံများကို ပေါင်းစပ်လိုက်လျှင် workflow အပြည့်အစုံကို ရရှိသည်။

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

agent ကို စက်တွင်းတွင် လုပ်ဆောင်နေချိန် Agent Inspector တွင်လည်း ဤ graph ဖွဲ့စည်းပုံကို တွေ့ရမည်။ ကြည့်ရှုရန် [အခန်း ၅ - စက်တွင်းတွင် စမ်းသပ်ခြင်း](05-test-locally.md) ဖန်သားပြင်ပုံများကို ကြည့်ပါ။

---

## WorkflowBuilder code ကို ဖတ်ရှုခြင်း

workflow graph ကို `main()` function တွင် [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py)တည်ဆောက်ထားသည်။ `add_edge()` ခေါ်ဆိုမှုသုံးခုက အစဉ်လိုက် pipeline ကို တည်ဆောက်သည်။

| # | Edge | အကျိုးသက်ရောက်မှု |
|---|------|--------|
| 1 | `resume_executor → jd_executor` | JD Agent က လက်ခံရရှိသည် `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgent က လက်ခံရရှိသည် `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzer က fit report နှင့် gap list ကို လက်ခံရရှိသည် |

---

## Graph ကို ပြင်ဆင်ခြင်း

### Agent အသစ်တစ်ခု ထည့်ခြင်း

ပဉ္စမမြောက် agent တစ်ခု ထည့်ရန် (ဥပမာ၊ **InterviewPrepAgent** ကို GapAnalyzer ၏ နောက်တွင် ထည့်ခြင်း):

1. သတ်မှတ်ပါ `INTERVIEW_PREP_INSTRUCTIONS` constant တစ်ခုကို။
2. ဖန်တီးပါ `Agent` + `AgentExecutor` object များကို (ရှိပြီးသား agent လေးခုနှင့် ပုံစံတူ).
3. ထည့်ပါ `.add_edge(gap_executor, interview_exec)` အတွင်းသို့ `WorkflowBuilder`.
4. ပြင်ဆင်ပါ `output_executors=[interview_exec]`.

> **အရေးကြီးသည်:** `start_executor` သည် raw user input ကို လက်ခံရရှိသော တစ်ခုတည်းသော agent ဖြစ်သည်။ ကျန် agent အားလုံးသည် ၎င်းတို့၏ အထက်ဘက် edge မှ output ကို လက်ခံရရှိသည်။

---

## Graph တွင် မကြာခဏတွေ့ရသော အမှားများ

| အမှား | လက္ခဏာ | ဖြေရှင်းနည်း |
|---------|---------|-----|
| သို့ edge မရှိခြင်း `output_executors` | Agent အလုပ်လုပ်သော်လည်း output ဗလာဖြစ်နေသည် | ထံမှ `start_executor` အထိ agent တစ်ခုစီသို့ လမ်းကြောင်းရှိကြောင်း သေချာပါစေ `output_executors` |
| အဝိုင်းပတ် မှီခိုမှု | အဆုံးမရှိ loop ဖြစ်ခြင်း သို့မဟုတ် အချိန်ကုန်ဆုံးခြင်း | မည်သည့် agent ကမျှ အထက်ဘက် agent ထံ ပြန်လည်ပေးပို့နေခြင်းမရှိကြောင်း စစ်ဆေးပါ |
| အတွင်းရှိ Agent `output_executors` တွင် အဝင် edge မရှိခြင်း | Output ဗလာဖြစ်ခြင်း | အနည်းဆုံး တစ်ခု ထည့်ပါ `add_edge(source, that_agent)` |
| Output agent အများအပြား `output_executors` fan-in မရှိဘဲ | Agent တစ်ခုတည်း၏ တုံ့ပြန်ချက်သာ output တွင် ပါဝင်သည် | Output များကို စုစည်းပေးမည့် output agent တစ်ခုတည်းကို သုံးပါ၊ သို့မဟုတ် output အများအပြားကို လက်ခံပါ |
| မရှိခြင်း `start_executor` | `ValueError` တည်ဆောက်ချိန်တွင် | အမြဲတမ်း သတ်မှတ်ပါ `start_executor` အတွင်းတွင် `WorkflowBuilder()` |

---

## Graph ကို အမှားရှာဖွေခြင်း

### Agent Inspector ကို အသုံးပြုခြင်း

1. F5 နှိပ်၍ agent ကို စက်တွင်းတွင် စတင်ပါ။
2. Agent Inspector ကို ဖွင့်ပါ (`Ctrl+Shift+P` → **Foundry Toolkit: Agent Inspector ကို ဖွင့်ပါ**).
3. စမ်းသပ်ရန် မက်ဆေ့ချ်တစ်ခု ပို့ပါ။
4. Inspector ၏ တုံ့ပြန်ချက် panel တွင် **streaming output ကို** ရှာကြည့်ပါ။ ၎င်းတွင် agent တစ်ခုစီ၏ ပါဝင်ပံ့ပိုးမှုကို အစဉ်လိုက် ဖော်ပြသည်။


### Logging ကို အသုံးပြုခြင်း

ဒေတာစီးဆင်းမှုကို ခြေရာခံရန် `main.py` သို့ logging ထည့်ပါ။

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

Server log များတွင် agent များ လုပ်ဆောင်သည့် အစဉ်နှင့် MCP tool ခေါ်ဆိုမှုများကို ပြသသည်။

```
INFO:agent_framework:Executing agent: ResumeParser
INFO:agent_framework:Executing agent: JobDescriptionAgent
INFO:agent_framework:Executing agent: MatchingAgent
INFO:agent_framework:Executing agent: GapAnalyzer
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Kubernetes")
POST https://learn.microsoft.com/api/mcp → 200
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Terraform")
POST https://learn.microsoft.com/api/mcp → 200
```

---

### စစ်ဆေးရန်စာရင်း

- [ ] workflow ထဲရှိ orchestration ပုံစံနှစ်မျိုးဖြစ်သော အစဉ်လိုက်ချိတ်ဆက်မှုနှင့် အကြောင်းအရာလွှဲပြောင်းမှုကို သင်ခွဲခြားသိရှိနိုင်သည်
- [ ] ဘာကြောင့် `context_mode="last_agent"` agent များအကြား data ကို တိတိကျကျ လွှဲပေးရန် လိုအပ်သည်ကို နားလည်သည်
- [ ] code ကို ဖတ်ရှုနိုင်ပြီး `WorkflowBuilder` တစ်ခုစီကို `add_edge()` ခေါ်ဆိုမှုတစ်ခုစီနှင့် visual graph ပေါ်ရှိ နေရာကို ဆက်စပ်ဖော်ထုတ်နိုင်သည်
- [ ] pipeline ၏ အဆုံးတွင် agent အသစ်တစ်ခု ထည့်နည်းကို သိရှိသည်
- [ ] Graph တွင် ဖြစ်တတ်သော အမှားများနှင့် ၎င်းတို့၏ လက္ခဏာများကို ခွဲခြားသိရှိနိုင်သည်

---

**ယခင်:** [၀၃ - Agent များနှင့် ပတ်ဝန်းကျင်ကို ပြင်ဆင်သတ်မှတ်ခြင်း](03-configure-agents.md) · **နောက်တစ်ခု:** [၀၅ - စက်တွင်းတွင် စမ်းသပ်ခြင်း →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ပြောကြားချက်**
ဤစာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှန်ကန်မှုအတွက် ကြိုးပမ်းနေသော်လည်း၊ စက်ကိရိယာဘာသာပြန်ခြင်းများတွင် အမှားများ သို့မဟုတ် မှားယွင်းချက်များ ပါဝင်နိုင်ကြောင်း သတိပြုပါရန် လိုအပ်ပါသည်။ မူလစာတမ်းကို မူရင်းဘာသာဖြင့်သာ ယုံကြည်စိတ်ချရသော အချက်အလက်အဖြစ် သတ်မှတ်သင့်သည်။ အရေးကြီးသည့် သတင်းအချက်အလက်များအတွက် ပရော်ဖက်ရှင်နယ် လူသားဘာသာပြန်သူဝန်ဆောင်မှုကို အကြံပြုပါသည်။ ဤဘာသာပြန်ချက်ကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော နားလည်မှုကွာခြားမှုများ သို့မဟုတ် မမှန်ကန်သော အသုံးပြုမှုများအတွက် ကျွန်ုပ်တို့ တာဝန်မခံပါ။
<!-- CO-OP TRANSLATOR DISCLAIMER END -->