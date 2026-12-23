# ပြင်ဆင်ခြင်း: Extension၊ Project နှင့် Model

⏱️ ~၁၅ မိနစ်

ဤမော်ဂျူးတွင် Foundry Toolkit extension ကို ထည့်သွင်းပြီး အတည်ပြုကာ၊ (ချိတ်ဆက်ပါ) သင်၏ agent အသုံးပြုမည့် model ကို deploy လုပ်ပါ။

## အဆင့် ၁: Foundry Toolkit ကို ထည့်သွင်းပါ

**VS Code အတွက် Foundry Toolkit** သည် ဤအလုပ်ရုံဆွေးနွေးပွဲအတွက် အဓိက extension ဖြစ်သည်။ ၎င်းသည် project ဖန်တီးခြင်း၊ model deploy လုပ်ခြင်း၊ agent အတွက် အခြေခံပုံစံတည်ဆောက်ခြင်း၊ ဒေသတွင်းစမ်းသပ်ခြင်း (Agent Inspector)နှင့် cloud ပေါ်တွင် deploy လုပ်ခြင်းတို့ကို VS Code မှတစ်ဆင့် လုပ်ဆောင်ပေးသည်။

1. VS Code ကိုဖွင့်ပြီး `Ctrl+Shift+X` ကိုနှိပ်၍ **Extensions** အကန့်ကို ဖွင့်ပါ။
2. ရှာဖွေရန် **Foundry Toolkit**.
3. ထည့်သွင်းရန် **VS Code အတွက် Foundry Toolkit** (ထုတ်ဝေသူ: Microsoft၊ ID: `ms-windows-ai-studio.windows-ai-studio`).
4. ထည့်သွင်းပြီးနောက် **Foundry Toolkit** အိုင်ကွန်သည် Activity Bar တွင် ပေါ်လာသည် (ဘယ်ဘက်ဘေးဘား).

> *မှတ်ချက်: Extension ဗားရှင်းအဟောင်းများတွင် Activity Bar ၌ "AI TOOLKIT" ဟုပြသနိုင်သည်။ လုပ်ဆောင်ချက်များမှာ အတူတူပင်ဖြစ်သည်.*

![VS Code Activity Bar တွင် Foundry Toolkit အိုင်ကွန်ကို ရွေးထားပြီး၊ ဘေးဘားတွင် My Resources ကို ပြထားသည် (Models၊ Agents၊ Tools၊ Knowledge နှင့် Evaluations များပါဝင်သော project) နှင့် Developer Tools](../../../../../translated_images/my/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## အဆင့် ၂: သင့်ဝင်ရောက်အသုံးပြုခွင့်အပေါ် မူတည်၍ စတင်ပြင်ဆင်ပါ

> **သင့်အတွက် သင့်လျော်သောနည်းလမ်းကို ရွေးပါ:** သင့်ပြင်ဆင်မှုနှင့် ကိုက်ညီသည့် အောက်ပါအပိုင်းကို ချဲ့ဖွင့်ပါ။ ပြီးမြောက်ရန် လိုအပ်သည်မှာ **တစ်ခု** သော နည်းလမ်းသာဖြစ်သည်။

<details>
<summary><strong>🅰️ နည်းလမ်း A - Azure cloud (Azure subscription လိုအပ်သည်)</strong></summary>

### Azure CLI

1. ဤနေရာမှ ထည့်သွင်းပါ [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. အတည်ပြုရန်: `az --version` (2.80.0+ ကို မျှော်လင့်ပါ).
3. ဝင်ရောက်ရန်: `az login`

### အထောက်အထားစိစစ်ခြင်း ရွေးချယ်စရာများ

ဤ [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) သည် [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) ကို အသုံးပြုပြီး အထောက်အထားစိစစ်နည်းလမ်းများစွာကို အစဉ်လိုက် စမ်းသပ်သည်။ သင့်ပတ်ဝန်းကျင်နှင့် ကိုက်ညီသည့်နည်းလမ်းကို ရွေးပါ:

#### ရွေးချယ်စရာ ၁: VS Code အကောင့်များ (အလုပ်ရုံဆွေးနွေးပွဲများအတွက် အကြံပြုသည်)
1. ကိုနှိပ်ပါ **Accounts** အိုင်ကွန် (လူပုံသဏ္ဌာန်) VS Code ၏ ဘယ်ဘက်အောက်ထောင့်တွင်။
2. ရွေးပါ **Microsoft Foundry ကို အသုံးပြုရန် အကောင့်ဝင်ပါ** (သို့မဟုတ် **Azure ဖြင့် အကောင့်ဝင်ပါ**).
3. ဘရောက်ဆာတစ်ခု ပွင့်လာမည်။ သင်၏ subscription ကို အသုံးပြုခွင့်ရှိသော Azure အကောင့်ဖြင့် အကောင့်ဝင်ပါ။
4. VS Code သို့ ပြန်သွားပါ။ ဘယ်ဘက်အောက်ထောင့်တွင် သင့်အကောင့်အမည်ကို တွေ့ရမည်။

#### ရွေးချယ်စရာ ၂: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### ရွေးချယ်စရာ ၃: Service Principal (လုပ်ငန်းသုံး/CI)
ကန့်သတ်ထားသော ပတ်ဝန်းကျင်များ သို့မဟုတ် CI/CD pipeline များအတွက် ဤပတ်ဝန်းကျင် variable များကို သင့် `.env` ဖိုင်တွင် သတ်မှတ်ပါ:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **အလုပ်လုပ်ပုံ `DefaultAzureCredential` ဖြစ်သည်:** ၎င်းသည် ပတ်ဝန်းကျင် variable များကို ဦးစွာစမ်းသပ်ပြီး၊ ထို့နောက် managed identity၊ ထို့နောက် VS Code အကောင့်ဝင်ခြင်း၊ နောက်ဆုံးတွင် Azure CLI ကို စမ်းသပ်ကာ ပထမဆုံး အောင်မြင်သည့်နည်းလမ်းကို အသုံးပြုသည်။ ကြည့်ရန် [အထောက်အထားစိစစ်မှု အစဉ်လိုက်ဆက်နွယ်မှုဆိုင်ရာ စာရွက်စာတမ်းများ](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. ထည့်သွင်းရန်: `winget install microsoft.azd` (Windows) သို့မဟုတ် ကြည့်ရန် [ထည့်သွင်းမှုဆိုင်ရာ စာရွက်စာတမ်းများ](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. အတည်ပြုရန်: `azd version`
3. ဝင်ရောက်ရန်: `azd auth login`

### Docker Desktop (မဖြစ်မနေမဟုတ်ပါ)

Container များကို ဒေသတွင်းတွင် တည်ဆောက်လိုပါကသာ Docker လိုအပ်သည်။ Foundry extension သည် deployment ပြုလုပ်စဉ် တည်ဆောက်မှုများကို အလိုအလျောက် ကိုင်တွယ်ပေးသည်။

1. ဤနေရာမှ ထည့်သွင်းပါ [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. အတည်ပြုရန်: `docker info`

### Azure subscription နှင့် RBAC

1. ဤနေရာတွင် အကောင့်ဝင်ပါ [portal.azure.com](https://portal.azure.com).
2. ဤနေရာသို့ သွားပါ **Subscriptions** အနည်းဆုံးတစ်ခုသည် **Active**.
3. ဖြစ်ကြောင်း အတည်ပြုပါ။ သင့် **Subscription ID** ကို မှတ်သားထားပါ။ Module 01 တွင် လိုအပ်မည်ဖြစ်သည်။

![Active subscription တစ်ခုနှင့် Subscription ID ကို ပြထားသော Azure Portal Subscriptions မျက်နှာပြင်](../../../../../translated_images/my/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC အခြေအနေဇယား

[Hosted Agent](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) ကို deploy လုပ်ရန် **data action** ခွင့်ပြုချက်များ လိုအပ်ပြီး၊ ပုံမှန် Azure `Owner` နှင့် `Contributor` role များတွင် ၎င်းတို့ မပါဝင်ပါ။ သင်လိုအပ်သော role များကို ဆုံးဖြတ်ရန် အောက်ပါဇယားကို အသုံးပြုပါ: **မ** ပါဝင်ပါ။

| အခြေအနေ | လိုအပ်သော role များ | သတ်မှတ်ရမည့်နေရာ |
|----------|---------------|----------------------|
| Foundry project အသစ်ဖန်တီးရန် | **Azure AI Owner** Foundry resource တွင် | Azure Portal ရှိ Foundry resource |
| ရှိပြီးသား project သို့ deploy လုပ်ရန် (resource အသစ်များ) | **Azure AI Owner** + **Contributor** subscription တွင် | Subscription နှင့် Foundry resource |
| အပြည့်အဝပြင်ဆင်ပြီးသော project သို့ deploy လုပ်ရန် | **Reader** account တွင် + **Azure AI User** project တွင် | Azure Portal ရှိ Account နှင့် Project |
| ဒေသတွင်းစမ်းသပ်မှုသာ (deployment မလုပ်ပါ) | **Azure AI User** project တွင် | Azure Portal ရှိ Project |

> **အရေးကြီးသောအချက်:** Azure `Owner` နှင့် `Contributor` role များသည် *စီမံခန့်ခွဲမှု* ခွင့်ပြုချက်များကိုသာ (ARM လုပ်ဆောင်ချက်များအတွက်)လွှမ်းခြုံသည်။ လိုအပ်သည်မှာ [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (သို့မဟုတ် ပိုမြင့်သော role) ဖြစ်ပြီး *data action* များ၊ ဥပမာ `agents/write` agent များကို ဖန်တီးပြီး deploy လုပ်ရန် လိုအပ်သော လုပ်ဆောင်ချက်အတွက် ဖြစ်သည်။

## Foundry project သို့ ချိတ်ဆက်ပါ သို့မဟုတ် ဖန်တီးပါ

![VS Code Command Palette ရှိ Foundry Toolkit command များ](../../../../../translated_images/my/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. နှိပ်ပါ `Ctrl+Shift+P` → ရိုက်ထည့်ပါ **Foundry Toolkit: Create Project** → ၎င်းကို ရွေးပါ။
2. သင့် **Azure subscription** ကို dropdown မှ ရွေးပါ။
3. ရွေးပါ သို့မဟုတ် ဖန်တီးပါ **resource group** (ဥပမာ၊ `rg-hosted-agents-workshop`).
4. ရွေးပါ **ဒေသ** hosted agent များကို ပံ့ပိုးသော: `East US`, `West US 2`၊ သို့မဟုတ် `Sweden Central`။ ကြည့်ရန် [ဒေသအလိုက် ရရှိနိုင်မှု](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. project အမည်တစ်ခု ထည့်ပါ (ဥပမာ၊ `workshop-agents`).
6. Provisioning ပြီးစီးရန် ၂–၅ မိနစ် စောင့်ပါ။ VS Code တွင် တိုးတက်မှုအကြောင်းကြားချက်တစ်ခု ပေါ်လာမည်။
7. ပြီးသွားသောအခါ သင့် project သည် **Foundry Toolkit** ဘေးဘားရှိ **My Resources**.

![အောက်တွင် ပေါ်လာမည်။ My Resources အောက်တွင် Models နှင့် Agents node များပါဝင်သော project ကို ပြထားသည့် Foundry Toolkit ဘေးဘား](../../../../../translated_images/my/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Model တစ်ခုကို deploy လုပ်ပြီး RBAC သတ်မှတ်ပါ

သင့် hosted agent သည် တုံ့ပြန်ချက်များ ဖန်တီးရန် AI model တစ်ခု လိုအပ်သည်။

#### Model ရွေးချယ်မှု ဇယား
သင့်လိုအပ်ချက်များအပေါ် မူတည်၍ model အဆင့်အမျိုးမျိုးမှ ရွေးချယ်နိုင်သည်:

| Model | အသင့်တော်ဆုံးအသုံးပြုမှု | ကုန်ကျစရိတ် | မှတ်ချက်များ |
|-------|----------|------|-------|
| `gpt-4.1` | အရည်အသွေးမြင့်ပြီး အဓိပ္ပာယ်နက်ရှိုင်းသော တုံ့ပြန်ချက်များ | ပိုမြင့်သည် | အကောင်းဆုံးရလဒ်များ၊ နောက်ဆုံးစမ်းသပ်မှုအတွက် အကြံပြုသည် |
| `gpt-4.1-mini/gpt-5-mini` | မြန်ဆန်သော ပြုပြင်စမ်းသပ်မှု၊ ကုန်ကျစရိတ်နည်းသည် | ပိုနည်းသည် | အလုပ်ရုံဆွေးနွေးပွဲ ဖွံ့ဖြိုးရေးနှင့် လျင်မြန်သောစမ်းသပ်မှုအတွက် ကောင်းမွန်သည် |
| `gpt-4.1-nano` | ပေါ့ပါးသော လုပ်ဆောင်ချက်များ | အနည်းဆုံး | ကုန်ကျစရိတ်အသက်သာဆုံးဖြစ်သော်လည်း တုံ့ပြန်ချက်များ ပိုမိုရိုးရှင်းသည် |

1. နှိပ်ပါ `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (သို့မဟုတ် ဘေးဘားရှိ **Model Catalog** ကို **Developer Tools** → **အောက်တွင် နှိပ်ပါ**).
2. ရှာဖွေရန် **gpt-4.1** catalog တွင်။
3. ရှာပါ **OpenAI GPT-4.1-mini** (သို့မဟုတ် `gpt-5-mini` ပိုမိုကောင်းမွန်သော အရည်အသွေးအတွက်) ပြီးလျှင် နှိပ်ပါ **Deploy**.

![Microsoft Foundry သို့ deploy လုပ်နိုင်သော gpt-4.1 model များကို ပြထားသည့် Model Catalog](../../../../../translated_images/my/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. deployment ပြင်ဆင်မှုတွင်:
   - **Deployment အမည်:** မူလအမည်အတိုင်းထားပါ သို့မဟုတ် စိတ်ကြိုက်အမည် ထည့်ပါ။ **ဤအမည်ကို မှတ်သားထားပါ.**
   - **ပစ်မှတ်:** ရွေးပါ **Foundry Toolkit သို့ Deploy လုပ်ရန်** → သင့် project ကို ရွေးပါ။
5. နှိပ်ပါ **Deploy** ပြီးလျှင် ၁–၃ မိနစ် စောင့်ပါ။

> **အကြံပြုချက်:** အသုံးပြုပါ `gpt-4.1-mini/gpt-5-mini` အလုပ်ရုံဆွေးနွေးပွဲအတွက် - မြန်ဆန်ပြီး၊ ဈေးသက်သာကာ၊ ရလဒ်ကောင်းများ ထုတ်ပေးသည်။

### သင့်တန်ဖိုးများကို မှတ်သားပါ

Deployment ပြီးနောက် ဤတန်ဖိုးနှစ်ခုကို မှတ်သားပါ (Module 03 တွင် လိုအပ်မည်):

| တန်ဖိုး | ရှာတွေ့နိုင်သည့်နေရာ |
|-------|-----------------|
| **Project endpoint** | ဘေးဘားရှိ သင့် project ကိုနှိပ်ပါ → အသေးစိတ်မြင်ကွင်းတွင် URL ကို ပြထားသည် (ဥပမာ၊ `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Model deployment အမည်** | Project ကို ချဲ့ဖွင့်ပါ → **Models** → deploy လုပ်ထားသော model ၏ဘေးရှိ အမည် (ဥပမာ၊ `gpt-4.1-mini/gpt-5-mini`) |

### RBAC role သတ်မှတ်ပါ

> ⚠️ **ဤအဆင့်ကို မေ့လျော့တတ်ကြသည်.** မှန်ကန်သော role မရှိပါက Module 05 တွင် deployment မအောင်မြင်ပါ။

#### ဘယ် role ကို လိုအပ်သလဲ။
သင့်အခြေအနေအပေါ် မူတည်၍ အောက်ပါ role ပေါင်းစပ်မှုများ လိုအပ်သည်:

| အခြေအနေ | လိုအပ်သော role များ | သတ်မှတ်ရမည့်နေရာ |
|----------|---------------|----------------------|
| Foundry project အသစ်ဖန်တီးရန် | **Azure AI Owner** Foundry resource တွင် | Azure Portal ရှိ Foundry resource |
| ရှိပြီးသား project သို့ deploy လုပ်ရန် (resource အသစ်များ) | **Azure AI Owner** + **Contributor** subscription တွင် | Subscription နှင့် Foundry resource |
| အပြည့်အဝပြင်ဆင်ပြီးသော project သို့ deploy လုပ်ရန် | **Reader** account တွင် + **Azure AI User** project တွင် | Azure Portal ရှိ Account နှင့် Project |

**အရေးကြီးသောအချက်:** Azure `Owner` နှင့် `Contributor` role များသည် *စီမံခန့်ခွဲမှု* ခွင့်ပြုချက်များကိုသာ လွှမ်းခြုံသည်။ လိုအပ်သည်မှာ **Azure AI User** (သို့မဟုတ် ပိုမြင့်သော role) ဖြစ်ပြီး *data action* များ၊ ဥပမာ `agents/write` agent များကို ဖန်တီးပြီး deploy လုပ်ရန် လိုအပ်သည်။

1. ဖွင့်ပါ [portal.azure.com](https://portal.azure.com).
2. သင့် **Foundry project** အမည်ကို ရှာပါ → အမျိုးအစား **"Foundry Toolkit project"** (ဖြစ်သော ရလဒ်ကိုနှိပ်ပါ။ မိခင် account ကို မရွေးပါနှင့်).
3. နှိပ်ပါ **Access control (IAM)** ဘယ်ဘက်လမ်းညွှန်မီနူးတွင်။
4. နှိပ်ပါ **+ Add** → **Add role assignment**.
5. **Role တက်ဘ်:** ရှာဖွေရန် **Azure AI User**, ကိုရွေးပြီး၊ **Next**.
6. **ကိုနှိပ်ပါ။ Members တက်ဘ်:** ရွေးပါ **User, group, or service principal** → နှိပ်ပါ **+ Select members** → သင့်ကိုယ်သင် ရှာပြီးရွေးပါ → နှိပ်ပါ **Select**.
7. နှိပ်ပါ **Review + assign** → **Review + assign** ကို ထပ်မံနှိပ်ပါ။
8. **၁–၂ မိနစ် စောင့်ပါ** ပြောင်းလဲမှုများ သက်ရောက်ရန်။

> **ဤ role ကို ဘာကြောင့် လိုအပ်သလဲ?** Azure `Owner`/`Contributor` သည် စီမံခန့်ခွဲမှုခွင့်ပြုချက်များကိုသာ ပေးသည်။ **Azure AI User** role သည် `agents/write` agent များကို ဖန်တီးပြီး deploy လုပ်ရန် လိုအပ်သော data action ကို ခွင့်ပြုသည်။ ကြည့်ရန် [Foundry RBAC စာရွက်စာတမ်းများ](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure AI User role သတ်မှတ်ထားကြောင်း ပြသသည့် Azure Portal Access Control IAM စာမျက်နှာ](../../../../../translated_images/my/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ နည်းလမ်း B - ဒေသတွင်း / အခမဲ့အဆင့် (Azure subscription မလိုအပ်ပါ)</strong></summary>

### Foundry Local

Foundry Local သည် သင့်စက်ပေါ်တွင် AI model များကို အသုံးပြုခွင့်ပေးသည် - cloud အကောင့်မလိုပါ။ အောက်ပါအတိုင်း model catalog မှတစ်ဆင့် Foundry Toolkit ကို အသုံးပြုပြီး Foundry Local model များကို အသုံးပြုနိုင်သည်:

1. Foundry Toolkit extension သို့ သွားပါ။
2. Foundry Toolkit လမ်းညွှန်မီနူးတွင် **Developer Tools** > သို့ သွားပြီး **Model Catalog**
3. ဝင်းဒိုးအသစ်တွင် **local** ကို လမ်းညွှန်ဘားမှ ရွေးပါ။ 
4. အောက်သို့ ဆင်းပြီး **Phi 4 Mini,** ကိုရှာကာ **add ခလုတ်** ကိုနှိပ်ပါ။ Model ကို ဒေါင်းလုဒ်လုပ်နေကြောင်း ပြသသည့် ပေါ့ပ်အပ်တစ်ခု ပေါ်လာမည်။
5. Model ဒေါင်းလုဒ်ပြီးသည်နှင့် နောက်တစ်ဆင့်သို့ ဆက်လုပ်နိုင်သည်။

</details>

### ✅ စစ်ဆေးရန်


- [ ] `Ctrl+Shift+P` → "Foundry Toolkit" တွင် အသုံးပြုနိုင်သော command များ ပေါ်လာသည်
- [ ] Foundry Toolkit extension ကို ထည့်သွင်းပြီး၊ ဘေးဘားသည် အမှားမရှိဘဲ ပွင့်လာသည်
- [ ] VS Code ပွင့်ပြီး မှန်ကန်စွာ အလုပ်လုပ်သည်
- [ ] `python --version` 3.12+ ကို ပြသည်
- [ ] VS Code Activity Bar တွင် Foundry Toolkit အိုင်ကွန်ကို မြင်ရသည်
- [ ] **နည်းလမ်း A:** `az login` အောင်မြင်ပြီး၊ subscription သည် Active ဖြစ်သည်
- [ ] **နည်းလမ်း B:** Foundry Local အလုပ်လုပ်နေသည် (`foundry local status`)
- [ ] **နည်းလမ်း A:** Foundry project ကို ဘေးဘားတွင် မြင်ရပြီး၊ model ကို deploy လုပ်ထားကာ Azure AI User role သတ်မှတ်ထားသည်
- [ ] **နည်းလမ်း B:** Foundry Local သည် model တစ်ခုဖြင့် အလုပ်လုပ်နေသည်
- [ ] သင်သည် သင့် **endpoint** နှင့် **model deployment အမည်**



**ယခင်:** [00 - ကြိုတင်လိုအပ်ချက်များ](00-prerequisites.md) · **နောက်တစ်ခု:** [02 - Hosted Agent ဖန်တီးခြင်း →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ပြောကြားချက်**
ဤစာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှန်ကန်မှုအတွက် ကြိုးပမ်းနေသော်လည်း၊ စက်ကိရိယာဘာသာပြန်ခြင်းများတွင် အမှားများ သို့မဟုတ် မှားယွင်းချက်များ ပါဝင်နိုင်ကြောင်း သတိပြုပါရန် လိုအပ်ပါသည်။ မူလစာတမ်းကို မူရင်းဘာသာဖြင့်သာ ယုံကြည်စိတ်ချရသော အချက်အလက်အဖြစ် သတ်မှတ်သင့်သည်။ အရေးကြီးသည့် သတင်းအချက်အလက်များအတွက် ပရော်ဖက်ရှင်နယ် လူသားဘာသာပြန်သူဝန်ဆောင်မှုကို အကြံပြုပါသည်။ ဤဘာသာပြန်ချက်ကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော နားလည်မှုကွာခြားမှုများ သို့မဟုတ် မမှန်ကန်သော အသုံးပြုမှုများအတွက် ကျွန်ုပ်တို့ တာဝန်မခံပါ။
<!-- CO-OP TRANSLATOR DISCLAIMER END -->