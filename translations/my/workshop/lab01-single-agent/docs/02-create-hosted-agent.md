# မော်ဂျူး ၂ - Hosted Agent အသစ်တစ်ခု ဖန်တီးခြင်း

⏱️ ~၅ မိနစ်

ဤမော်ဂျူးတွင် Foundry Toolkit ကို အသုံးပြုပြီး **hosted agent ပရောဂျက်တစ်ခု၏ အခြေခံဖွဲ့စည်းပုံကို ဖန်တီးမည်**. ၎င်းက ပရောဂျက်ဖွဲ့စည်းပုံအပြည့်အစုံကို ဖန်တီးပေးသည် - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`နှင့် VS Code debug configuration တို့အပါအဝင် - ထို့ကြောင့် agent ၏ အပြုအမူကို စိတ်ကြိုက်ပြင်ဆင်ခြင်းကိုသာ အာရုံစိုက်နိုင်သည်။

> **အဓိကအယူအဆ:** ဤလက်တွေ့ခန်းရှိ `agent/` ဖိုင်တွဲသည် Foundry Toolkit က ဖန်တီးပေးသည့် ဥပမာတစ်ခုဖြစ်သည်။ ဤဖိုင်များကို အစမှစ၍ ကိုယ်တိုင်ရေးသားရန် မလိုပါ။

### အခြေခံဖွဲ့စည်းပုံဖန်တီးသည့် wizard အဆင့်များ

```mermaid
flowchart LR
    A["Command Palette:
    Create new Hosted Agent"] --> B["Language:
    Python"]
    B --> C["Framework:
    Agent Framework"]
    C --> D["API type:
    Response API"]
    D --> E["Template:
    Basic"]
    E --> F["Workspace folder
    & agent name"]
    F --> G["Generated project"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#7B68EE,color:#fff
    style E fill:#7B68EE,color:#fff
    style F fill:#7B68EE,color:#fff
    style G fill:#27AE60,color:#fff
```

---

## အဆင့် ၁ - Create Hosted Agent wizard ကို ဖွင့်ပါ

1. နှိပ်ပါ `Ctrl+Shift+P` ဖွင့်ရန် **Command Palette**.
2. ရိုက်ထည့်ပါ- **Foundry Toolkit: Create new Hosted Agent** ထို့နောက် ၎င်းကို ရွေးချယ်ပါ။

> **အခြားနည်းလမ်း- Foundry Portal မှတစ်ဆင့် ဖန်တီးခြင်း**
> ဘရောက်ဇာကို အသုံးပြုလိုပါက သင့်ပရောဂျက်ကို [https://ai.azure.com](https://ai.azure.com)တွင် ဖန်တီးနိုင်သည်။ ပရောဂျက်ကို စတင်အသုံးပြုနိုင်အောင် ပြင်ဆင်ပြီးသည်နှင့် VS Code သို့ ပြန်သွားပြီး **Foundry Toolkit** sidebar ကို အသုံးပြု၍ ၎င်းနှင့် ချိတ်ဆက်ပါ။

> **အခြားနည်းလမ်း:** Foundry Toolkit sidebar တွင် သင့်ပရောဂျက်အောက်ရှိ **Agents** ပေါ်သို့ cursor တင်ပြီး **+** အိုင်ကွန်ကို နှိပ်ကာ **Create in Code With Template ကို ရွေးချယ်ပါ**.

## အဆင့် ၂ - ဆက်တင်များကို ရွေးချယ်ပါ

![Create Hosted Agent မှ Sample - Language၊ Framework၊ Protocol နှင့် Template စစ်ထုတ်မှုများကို ပြသထားသော Agent Details တဘ်](../../../../../translated_images/my/02-hosted-agents-sample.0aabd1638936c591.webp)

1. ဘယ်ဘက်ရှိ လမ်းညွှန်မှု/ရွေးချယ်စရာများအပိုင်းတွင် အောက်ပါတို့ကို ရွေးချယ်ပါ-

| မီနူး | ရွေးချယ်မှု | မှတ်ချက်များ |
|--------|-----------|-------|
| **ဘာသာစကား** | Python | C# ကိုလည်း ပံ့ပိုးထားသည် |
| **Framework** | Agent Framework | Agent Framework SDK ကို အသုံးပြုထားသည့် ရိုးရှင်းသော စတင်အသုံးပြုနိုင်မည့် နမူနာ |
| **API အမျိုးအစား** | Response API | `POST /responses` - စကားပြောဆိုနိုင်ပြီး မှတ်တမ်းကို ပလက်ဖောင်းက စီမံပေးသည် |
| **Template** | Basic | Agent Framework SDK ကို အသုံးပြုထားသည့် ရိုးရှင်းသော စတင်အသုံးပြုနိုင်မည့် နမူနာ |

2. ရွေးချယ်ပြီးပါက **Next**

![Create Hosted Agent - Workspace Folder၊ Folder Name နှင့် Environment Setup ရွေးချယ်စရာများကို ပြသထားသော Create တဘ်](../../../../../translated_images/my/02-create-hosted-agents.9f10b6a566df3053.webp)

3. နောက်ဝင်းဒိုးတွင် အောက်ပါတို့ကို ရွေးချယ်ပါ-

| မီနူး | ရွေးချယ်မှု | မှတ်ချက်များ |
|--------|-----------|-------|
| **Workspace folder** | သိမ်းဆည်းမည့် ဖိုင်တွဲကို ရွေးချယ်ပါ | ဥပမာ၊ `/workspace/Foundry_Toolkit_for_VSCode_Lab/` သို့မဟုတ် ဤ repo အတွင်းရှိ ဖိုင်တွဲခွဲတစ်ခု |
| **Agent name** | အမည်တစ်ခု ထည့်ပါ | ဥပမာ၊ `executive-summary-agent` |
| **Environment Setup** | ယခုအတွက် စနစ်ထည့်သွင်းမှုကို ကျော်ပါ |  |

နှိပ်ပါ **ဖန်တီးရန်** ကျွန်ုပ်တို့၏ agent ကို ဖန်တီးရန်။ hosted agent အမည်ဖြင့် ဖိုင်တွဲအသစ်တစ်ခု ဖန်တီးပေးမည်။

## အဆင့် ၃ - ဖန်တီးထားသော ပရောဂျက်ကို စစ်ဆေးပါ

အခြေခံဖွဲ့စည်းပုံ ဖန်တီးပြီးပါက Explorer တွင် အောက်ပါဖိုင်များ ရှိမရှိ စစ်ဆေးပါ (`Ctrl+Shift+E`):

```
📂 executive-summary-agent/
├── .env                ← Environment variables (placeholders)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Agent entry point (your main code)
└── requirements.txt    ← Python dependencies
```

### အဓိကဖိုင်များ၏ ရှင်းလင်းချက်

| ဖိုင် | ရည်ရွယ်ချက် |
|------|---------|
| `agent.yaml` | agent ကို `kind: hosted`အဖြစ် သတ်မှတ်ကြေညာပြီး environment variables များကို ချိတ်ဆက်သတ်မှတ်ကာ `/responses` protocol ကို သတ်မှတ်သည် |
| `main.py` | တစ်ခုကို ဖန်တီးသည် `FoundryChatClient` → ၎င်းကို `Agent` တစ်ခုအဖြစ် ထုပ်ပိုးပြီး ညွှန်ကြားချက်များဖြင့် သတ်မှတ်ကာ `ResponsesHostServer` မှတစ်ဆင့် port 8088 တွင် ဝန်ဆောင်မှုပေးသည် |
| `Dockerfile` | ကို အသုံးပြုသည် `python:3.12-slim`၊ dependencies များကို ထည့်သွင်းကာ port 8088 ကို ဖွင့်ပြီး လုပ်ဆောင်သည် `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **အရေးကြီးသည်:** အခြေခံဖွဲ့စည်းပုံမှ ဖန်တီးထားသော agent ဖိုင်တွဲကို VS Code တွင် တိုက်ရိုက်ဖွင့်ပါ (ထို `agent/` ဖိုင်တွဲကိုယ်တိုင်) သို့မှသာ `.vscode/launch.json` နှင့် `tasks.json` တို့သည် F5 ဖြင့် debugging လုပ်ရာတွင် မှန်ကန်စွာ အလုပ်လုပ်မည်ဖြစ်သည်။

---

### ✅ စစ်ဆေးရန်

- [ ] မျှော်မှန်းထားသည့် ဖိုင်အားလုံးပါဝင်သော ပရောဂျက်ကို အခြေခံဖွဲ့စည်းပုံမှ ဖန်တီးပြီးဖြစ်သည်
- [ ] `agent.yaml` တွင် `kind: hosted` ကို ပြသထားသည် `protocol: responses`
- [ ] `main.py` များကို import လုပ်ထားသည် `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] agent ဖိုင်တွဲကို workspace root အဖြစ် VS Code တွင် ဖွင့်ထားသည်

---

**ယခင်:** [01 - စနစ်ထည့်သွင်းခြင်း](01-setup.md) · **နောက်တစ်ခု:** [03 - ပြင်ဆင်သတ်မှတ်ခြင်းနှင့် ကုဒ်ရေးခြင်း →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ပြောကြားချက်**
ဤစာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှန်ကန်မှုအတွက် ကြိုးပမ်းနေသော်လည်း၊ စက်ကိရိယာဘာသာပြန်ခြင်းများတွင် အမှားများ သို့မဟုတ် မှားယွင်းချက်များ ပါဝင်နိုင်ကြောင်း သတိပြုပါရန် လိုအပ်ပါသည်။ မူလစာတမ်းကို မူရင်းဘာသာဖြင့်သာ ယုံကြည်စိတ်ချရသော အချက်အလက်အဖြစ် သတ်မှတ်သင့်သည်။ အရေးကြီးသည့် သတင်းအချက်အလက်များအတွက် ပရော်ဖက်ရှင်နယ် လူသားဘာသာပြန်သူဝန်ဆောင်မှုကို အကြံပြုပါသည်။ ဤဘာသာပြန်ချက်ကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော နားလည်မှုကွာခြားမှုများ သို့မဟုတ် မမှန်ကန်သော အသုံးပြုမှုများအတွက် ကျွန်ုပ်တို့ တာဝန်မခံပါ။
<!-- CO-OP TRANSLATOR DISCLAIMER END -->