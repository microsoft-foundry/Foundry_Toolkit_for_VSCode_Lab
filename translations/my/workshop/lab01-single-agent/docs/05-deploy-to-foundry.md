# မော်ဂျူး ၅ - Foundry Agent Service သို့ Deploy လုပ်ခြင်း

⏱️ ~၁၀ မိနစ်

> ⚠️ **Path B အသုံးပြုသူများ:** ဤမော်ဂျူးတွင် Foundry subscription လိုအပ်သည်။ Foundry Local ကို အသုံးပြုနေပါက [မော်ဂျူး ၀၇ - အနှစ်ချုပ်](07-summary.md)သို့ ကျော်သွားပါ။ Local development လုပ်ငန်းစဉ်ကို အောင်မြင်စွာ ပြီးဆုံးခဲ့ပါပြီ!

ဤမော်ဂျူးတွင် စက်တွင်းစမ်းသပ်ထားသော agent ကို Microsoft Foundry သို့ **လက်ခံဆောင်ရွက်ထားသော Agent**. Deployment ပြုလုပ်ရာတွင် container image တစ်ခု တည်ဆောက်ပြီး Azure Container Registry သို့ ပို့ကာ Foundry ၏ စီမံခန့်ခွဲထားသော အခြေခံအဆောက်အအုံတွင် agent ကို စတင်မည်ဖြစ်သည်။

### Deployment လုပ်ငန်းစဉ်

```mermaid
flowchart LR
    A["Dockerfile
    main.py"] -->|docker build| B["Container
    Image"]
    B -->|docker push| C["Azure Container
    Registry (ACR)"]
    C -->|register agent| D["Foundry Agent
    Service"]
    D -->|start container| E["/responses
    endpoint ready"]

    style A fill:#9B59B6,color:#fff
    style B fill:#9B59B6,color:#fff
    style C fill:#E67E22,color:#fff
    style D fill:#3498DB,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## ကြိုတင်လိုအပ်ချက်များကို စစ်ဆေးခြင်း

Deployment မလုပ်မီ အောက်ပါတို့ကို စစ်ဆေးပါ-

- [ ] Agent သည် အောက်ပါနေရာမှ local scenario ၃ ခုလုံးကို အောင်မြင်စွာ လုပ်ဆောင်နိုင်သည် [မော်ဂျူး ၀၄](04-test-locally.md)
- [ ] သင့်တွင် project အဆင့်၌ **Azure AI User** role ရှိသည် ([မော်ဂျူး ၀၁၊ RBAC သတ်မှတ်ခြင်း](01-setup.md#deploy-a-model--assign-rbac))
- [ ] VS Code တွင် Azure သို့ ဝင်ရောက်ထားသည် (Accounts အိုင်ကွန်တွင် သင့်အမည်ကို ပြထားသည်)

---

## အဆင့် ၁: Deployment ကို စတင်ပါ

### ရွေးချယ်မှု A: Agent Inspector မှ Deploy လုပ်ရန် (အကြံပြုထားသည်)

Agent Inspector ကို ဖွင့်ထားပါက (စမ်းသပ်ရာမှ):
1. ကို နှိပ်ပါ **Deploy** အပေါ်ညာဘက်ထောင့်ရှိ ခလုတ် (cloud အိုင်ကွန် ↑).

### ရွေးချယ်မှု B: Command Palette မှ Deploy လုပ်ရန်

1. နှိပ်ပါ `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent**.

---

## အဆင့် ၂: Deployment ကို ပြင်ဆင်သတ်မှတ်ပါ

Wizard က အောက်ပါတို့ကို မေးမြန်းပါမည်-

![Project Config](../../../../../translated_images/my/05-foundry-project-setup.ca6ad16a6484e054.webp)

| အချက်ပြစာသား | ရွေးချယ်မှု |
|--------|-----------|
| **Subscription** | သင့် Azure Subscription |
| **ပစ်မှတ် project** | သင့် Foundry project (ဥပမာ၊ `workshop-agents`) |

ကို နှိပ်ပါ **နောက်တစ်ဆင့်** သင့် agent ကို ပြင်ဆင်သတ်မှတ်ရန်။

![Basics config](../../../../../translated_images/my/05-configure-basics.4d5f3d6b0d96f033.webp)

| အချက်ပြစာသား | ရွေးချယ်မှု |
|--------|-----------|
| **Deployment နည်းလမ်း** | Container |
| **Container registry** | **မူရင်း ACR** (Microsoft Foundry က သင့်အတွက် တစ်ခုကို ဖန်တီးပြီး စီမံခန့်ခွဲပေးမည်) |
| **Deploy လုပ်မည့်နေရာ** | Agent အသစ် (အမည်၊ `executive-summary-agent`) |

ကို နှိပ်ပါ **နောက်တစ်ဆင့်** သင့် agent ကို စစ်ဆေးပြီး Deploy လုပ်ရန်။

![စစ်ဆေးပြီး Deploy လုပ်ရန်](../../../../../translated_images/my/05-review-deploy.12b449d426bff886.webp)

| အချက်ပြစာသား | ရွေးချယ်မှု |
|--------|-----------|
| **CPU နှင့် memory** | **CPU core ၀.၅ ခု၊ Gi memory ၁.၀** (မူရင်းတန်ဖိုး - workshop အတွက် လုံလောက်သည်) |

---

## အဆင့် ၃: Deploy လုပ်ပြီး စောင့်ကြည့်ပါ

1. ကို နှိပ်ပါ **Deploy**.
2. ကို ကြည့်ရှုပါ **Output** panel (ရွေးချယ်ပါ **Microsoft Foundry** dropdown မှ).
3. Deployment သည် အောက်ပါအဆင့်များအတိုင်း လုပ်ဆောင်မည်-
   - **Docker build** - သင့် Dockerfile မှ container ကို တည်ဆောက်သည်
   - **Docker push** - image ကို ACR သို့ ပို့သည် (ပထမဆုံး deploy လုပ်ရာတွင် ၁–၃ မိနစ်)
   - **Agent မှတ်ပုံတင်ခြင်း** - Foundry တွင် hosted agent ကို ဖန်တီးသည်
   - **Container စတင်ခြင်း** - system-managed identity ဖြင့် စတင်သည်

4. ပြီးဆုံးသည့်အခါ အသိပေးချက်တစ်ခု ပေါ်လာမည်-
   > **executive-summary-agent ကို အောင်မြင်စွာ deploy လုပ်ပြီးပါပြီ.** `View logs` `Run agent`

5. ကို နှိပ်ပါ **Run agent** Agent Playground ကို ဖွင့်ရန်။

![Deployment အောင်မြင်ကြောင်းပြသထားပြီး Agent Playground တွင် Running အခြေအနေကို ပြထားသည်](../../../../../translated_images/my/05-deployed-asset.b59e6a5eef31c0b1.webp)

### Deployment အခြေအနေတန်ဖိုးများ

| အခြေအနေ | အဓိပ္ပာယ် |
|--------|---------|
| **လုပ်ဆောင်နေသည်** | Container အသင့်ဖြစ်ပြီး agent က တုံ့ပြန်နေသည် |
| **ဆိုင်းငံ့နေသည်** | Container စတင်နေသည် - စက္ကန့် ၃၀–၆၀ စောင့်ပါ |
| **မအောင်မြင်ပါ** | မှတ်တမ်းများကို စစ်ဆေးပါ (အောက်ပါ ပြဿနာဖြေရှင်းနည်းကို ကြည့်ပါ) |

---

## အဖြစ်များသော deployment အမှားများ

| အမှား | အရင်းခံအကြောင်းရင်း | ဖြေရှင်းနည်း |
|-------|-----------|-----|
| `agents/write` ခွင့်ပြုချက် ငြင်းပယ်ခံရသည် | မရှိခြင်း **Azure AI User** project အဆင့်ရှိ role | [မော်ဂျူး ၀၁၊ RBAC သတ်မှတ်ခြင်း](01-setup.md#deploy-a-model--assign-rbac) |
| Docker အလုပ်မလုပ်ပါ | Docker Desktop ကို မစတင်ရသေးပါ | Docker Desktop ကို စတင်ပါ → အတည်ပြုပါ `docker info` |
| ACR ခွင့်ပြုချက် | Managed identity က image ကို ဆွဲယူ၍မရပါ | ကြည့်ပါ [မော်ဂျူး ၀၈ - ပြဿနာဖြေရှင်းခြင်း](08-troubleshooting.md) |

---

### ✅ စစ်ဆေးရန်

- [ ] Deployment ကို အမှားအယွင်းမရှိဘဲ ပြီးစီးခဲ့သည်
- [ ] Agent ကို အောက်ပါနေရာရှိ **Hosted Agent** တဘ်တွင် တွေ့ရသည်။ သင် **Agents** ကို Foundry Toolkit sidebar ရှိ သင့် project အောက်တွင် နှိပ်သောအခါ
- [ ] Container အခြေအနေမှာ **လုပ်ဆောင်နေသည်**
- [ ] Agent Playground တဘ်ကို ဖွင့်ထားပြီး agent အသေးစိတ်နှင့် endpoint URL ကို ပြထားသည်

---

**ယခင်:** [၀၄ - Local တွင် စမ်းသပ်ခြင်း](04-test-locally.md) · **နောက်တစ်ခု:** [၀၆ - Playground တွင် အတည်ပြုခြင်း →](06-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ပြောကြားချက်**
ဤစာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှန်ကန်မှုအတွက် ကြိုးပမ်းနေသော်လည်း၊ စက်ကိရိယာဘာသာပြန်ခြင်းများတွင် အမှားများ သို့မဟုတ် မှားယွင်းချက်များ ပါဝင်နိုင်ကြောင်း သတိပြုပါရန် လိုအပ်ပါသည်။ မူလစာတမ်းကို မူရင်းဘာသာဖြင့်သာ ယုံကြည်စိတ်ချရသော အချက်အလက်အဖြစ် သတ်မှတ်သင့်သည်။ အရေးကြီးသည့် သတင်းအချက်အလက်များအတွက် ပရော်ဖက်ရှင်နယ် လူသားဘာသာပြန်သူဝန်ဆောင်မှုကို အကြံပြုပါသည်။ ဤဘာသာပြန်ချက်ကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော နားလည်မှုကွာခြားမှုများ သို့မဟုတ် မမှန်ကန်သော အသုံးပြုမှုများအတွက် ကျွန်ုပ်တို့ တာဝန်မခံပါ။
<!-- CO-OP TRANSLATOR DISCLAIMER END -->