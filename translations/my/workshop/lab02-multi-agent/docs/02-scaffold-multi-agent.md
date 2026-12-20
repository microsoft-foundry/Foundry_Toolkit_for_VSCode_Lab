# မော်ဂျူး ၂ - အေးဂျင့်များစွာပါဝင်သော ပရောဂျက်၏ အခြေခံဖွဲ့စည်းပုံကို ဖန်တီးခြင်း

⏱️ ~၅ မိနစ်

ဤမော်ဂျူးတွင် [Foundry Toolkit for VS Code](https://aka.ms/foundrytk) ကို အသုံးပြု၍ **အေးဂျင့်များစွာပါဝင်သော ပရောဂျက်၏ အခြေခံဖွဲ့စည်းပုံကို ဖန်တီးပါမည်**. Wizard သည် `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`နှင့် VS Code အမှားရှာဖွေစစ်ဆေးမှု ဖွဲ့စည်းပုံကို ထုတ်ပေးပေးသဖြင့် မော်ဂျူး ၃ တွင် အေးဂျင့် ၄ ခုပါဝင်သော workflow ကို ချိတ်ဆက်လုပ်ဆောင်ရန်သာ အာရုံစိုက်နိုင်ပါသည်။

> **အဓိကသဘောတရား:** အခြေခံဖွဲ့စည်းပုံမှာ အေးဂျင့်တစ်ခုပါဝင်သည့် အလုပ်လုပ်နိုင်သော ပုံစံငယ်ဖြစ်သည်။ နေရာယူထားသော ယုတ္တိဗေဒကို `WorkflowBuilder` မော်ဂျူး ၃ ရှိ graph ဖြင့် အစားထိုးပါ။ Boilerplate ကို အစမှ ရေးရန်မလိုပါ။

> **ကိုးကားရန် အကောင်အထည်ဖော်မှု:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) သည် အပြည့်အဝအလုပ်လုပ်နိုင်သော နမူနာဖြစ်သည်။ လုပ်ဆောင်သွားစဉ် မိမိလုပ်ဆောင်ထားသည်များနှင့် နှိုင်းယှဉ်ရန် အသုံးပြုပါ။

### အခြေခံဖွဲ့စည်းပုံ Wizard အဆင့်များ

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

## အဆင့် ၁: Create Hosted Agent wizard ကို ဖွင့်ပါ

1. နှိပ်၍ `Ctrl+Shift+P` ကို ဖွင့်ကာ **Command Palette**.
2. ဟု ရိုက်ထည့်ပါ: **Foundry Toolkit: Create new Hosted Agent** ကို ရွေးပါ။
3. Wizard သည် **Agent Details** တက်ဘ်တွင် ဖွင့်လာပါမည်။

> **အခြားနည်းလမ်း:** ကို နှိပ်ပါ **Foundry Toolkit** Activity Bar ရှိ အိုင်ကွန်ကို နှိပ်ပြီး → **+** ဘေးရှိ အိုင်ကွန်ကို နှိပ်ပါ **Hosted Agents** → **Create New Hosted Agent**.

---

## အဆင့် ၂: ဆက်တင်များကို ရွေးပါ

![နမူနာမှ Hosted Agent ဖန်တီးခြင်း - Workflows template ကို ရွေးထားသည့် Agent Details တက်ဘ်](../../../../../translated_images/my/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. ဘယ်ဘက် လမ်းညွှန်မှုရှိ/ရွေးချယ်စရာများကဏ္ဍတွင် အောက်ပါတို့ကို ရွေးပါ:

| မီနူး | ရွေးချယ်မှု | မှတ်ချက်များ |
|--------|-----------|-------|
| **ဘာသာစကား** | Python | C# (.NET) ကိုလည်း ပံ့ပိုးထားသည် |
| **ဖရိမ်ဝပ်** | Agent Framework | ပေးဆောင်သည် `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **API အမျိုးအစား** | Response API | `POST /responses` - ပလက်ဖောင်းက စီမံပေးသော မှတ်တမ်း၊ streaming ပံ့ပိုးမှု |
| **Template** | **Workflows** | တောင်းဆိုချက်များကို အေးဂျင့်များစွာမှတစ်ဆင့် အစဉ်လိုက် လုပ်ဆောင်သည် |

2. ရွေးပြီးပါက **ရှေ့သို့**

![နမူနာမှ Hosted Agent ဖန်တီးခြင်း - ဖိုင်တွဲအမည်အဖြစ် PersonalCareerCopilot ပြထားသည့် Create တက်ဘ်](../../../../../translated_images/my/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. နောက်ဝင်းဒိုးတွင် အောက်ပါတို့ကို ရွေးပါ:

| မီနူး | ရွေးချယ်မှု | မှတ်ချက်များ |
|--------|-----------|-------|
| **Workspace ဖိုင်တွဲ** | ရည်ရွယ်ထားသော ဖိုင်တွဲသို့ သွားရန် Browse ကိုနှိပ်ပါ | ဥပမာ `workshop/lab02-multi-agent/` ဤ repo အတွင်းရှိ |
| **အေးဂျင့်အမည်** | `PersonalCareerCopilot` | ဤအမည်သည် ပရောဂျက်လမ်းညွှန်ဖိုင်တွဲ၏ အမည်ဖြစ်လာမည် |
| **Model Deployment** | အသုံးပြုရန် deploy လုပ်ထားသော model ကို ရွေးပါ | ဥပမာ `gpt-4.1-mini` Lab 01 မှ |

4. ကို နှိပ်၍ **ဖန်တီးပါ** ပရောဂျက်၏ အခြေခံဖွဲ့စည်းပုံကို ဖန်တီးရန်။ VS Code သည် ဖိုင်များကို ထုတ်ပေးပြီး ဖိုင်တွဲကို ဖွင့်ပေးပါမည်။

> **အကြံပြုချက်:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) သည် အေးဂျင့်များစွာပါဝင်သော ဖွံ့ဖြိုးတည်ဆောက်မှုအတွက် မြန်နှုန်းနှင့် အရည်အသွေးကို ကောင်းစွာ မျှတစေသည်။

---

## အဆင့် ၃: ထုတ်ပေးထားသော ပရောဂျက်ကို စစ်ဆေးပါ

အခြေခံဖွဲ့စည်းပုံ ဖန်တီးပြီးနောက် Explorer တွင် အောက်ပါဖိုင်များကို မြင်ရကြောင်း အတည်ပြုပါ (`Ctrl+Shift+E`):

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

> **အရေးကြီးသည်:** ဤအခြေခံဖွဲ့စည်းပုံပါ ဖိုင်တွဲကို VS Code တွင် တိုက်ရိုက်ဖွင့်ပါ၊ သို့မှသာ `.vscode/launch.json` နှင့် `tasks.json` တို့သည် F5 ဖြင့် အမှားရှာဖွေစစ်ဆေးရာတွင် မှန်ကန်စွာ အလုပ်လုပ်မည်ဖြစ်သည်။

### အဓိကဖိုင်များ၏ ရှင်းလင်းချက်

| ဖိုင် | ရည်ရွယ်ချက် |
|------|---------|
| `agent.yaml` | ကြေညာသည် `kind: hosted`၊ environment variable များကို ချိတ်ဆက်သတ်မှတ်ပြီး `/responses` ပရိုတိုကောကို သတ်မှတ်သည် |
| `main.py` | အခြေခံပုံစံ - `FoundryChatClient` → `Agent` → `ResponsesHostServer`တစ်ခု။ ၎င်းကို အေးဂျင့် ၄ ခုနှင့် `WorkflowBuilder` ဖြင့် မော်ဂျူး ၃ တွင် အစားထိုးပါ |
| `Dockerfile` | `python:3.12-slim`ကို ထည့်သွင်းပြီး `requirements.txt`ကို ဖော်ထုတ်ကာ port 8088 ကို ဖွင့်ပြီး `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **ကိုးကားရန်:** ကြည့်ပါ [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) နှင့် [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) တို့တွင် ထုတ်ပေးထားသော အကြောင်းအရာအပြည့်အစုံကို ကြည့်နိုင်သည်။

---

### ✅ စစ်ဆေးရန်

- [ ] Wizard ဖြင့် အခြေခံဖွဲ့စည်းပုံ ဖန်တီးပြီးပါပြီ - ပရောဂျက်ဖိုင်တွဲအသစ်ကို Explorer တွင် မြင်ရသည်
- [ ] မျှော်မှန်းထားသော ဖိုင်အားလုံး ရှိနေသည်: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` တွင် `kind: hosted` နှင့် `protocol: responses`
- [ ] `main.py` ကို import လုပ်သည် `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] အခြေခံဖွဲ့စည်းပုံ ဖန်တီးထားသော ဖိုင်တွဲကို VS Code workspace ၏ အမြစ်အဖြစ် ဖွင့်ထားသည်
- [ ] နားလည်ထားသည် `main.py` သည် အခြေခံပုံစံသာဖြစ်ပြီး - `WorkflowBuilder` ကို မော်ဂျူး ၃ တွင် ထည့်သွင်းမည်ဖြစ်သည်

---

**ယခင်:** [၀၁ - အေးဂျင့်များစွာပါဝင်သော တည်ဆောက်ပုံကို နားလည်ခြင်း](01-understand-multi-agent.md) · **နောက်တစ်ခု:** [၀၃ - အေးဂျင့်များနှင့် ပတ်ဝန်းကျင်ကို ပြင်ဆင်သတ်မှတ်ခြင်း →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ပြောကြားချက်**
ဤစာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှန်ကန်မှုအတွက် ကြိုးပမ်းနေသော်လည်း၊ စက်ကိရိယာဘာသာပြန်ခြင်းများတွင် အမှားများ သို့မဟုတ် မှားယွင်းချက်များ ပါဝင်နိုင်ကြောင်း သတိပြုပါရန် လိုအပ်ပါသည်။ မူလစာတမ်းကို မူရင်းဘာသာဖြင့်သာ ယုံကြည်စိတ်ချရသော အချက်အလက်အဖြစ် သတ်မှတ်သင့်သည်။ အရေးကြီးသည့် သတင်းအချက်အလက်များအတွက် ပရော်ဖက်ရှင်နယ် လူသားဘာသာပြန်သူဝန်ဆောင်မှုကို အကြံပြုပါသည်။ ဤဘာသာပြန်ချက်ကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော နားလည်မှုကွာခြားမှုများ သို့မဟုတ် မမှန်ကန်သော အသုံးပြုမှုများအတွက် ကျွန်ုပ်တို့ တာဝန်မခံပါ။
<!-- CO-OP TRANSLATOR DISCLAIMER END -->