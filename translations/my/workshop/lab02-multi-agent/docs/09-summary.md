# မော်ဂျူး ၉ - အနှစ်ချုပ်နှင့် နောက်တစ်ဆင့်များ

⏱️ ~၅ မိနစ်

**ဂုဏ်ယူပါတယ်!** သင်တည်ဆောက်ပြီး၊ စမ်းသပ်ပြီး၊ (Path A ကို အသုံးပြုသူဖြစ်ပါက) Microsoft Foundry နှင့် VS Code အတွက် Foundry Toolkit ကို အသုံးပြု၍ multi-agent workflow တစ်ခုကို ဖြန့်ချိခဲ့ပါပြီ။

---

## သင်တည်ဆောက်ခဲ့သည့်အရာ

ဤ **Resume → Job Fit Evaluator** သည် အောက်ပါတို့ကို လုပ်ဆောင်သည့် hosted multi-agent workflow တစ်ခုဖြစ်သည်။
- HTTP မှတစ်ဆင့် ကိုယ်ရေးရာဇဝင်နှင့် အလုပ်ဖော်ပြချက်ကို လက်ခံရယူသည် (`POST /responses`)
- အထူးပြု agent လေးခုကို အစဉ်လိုက် pipeline ဖြင့် လုပ်ဆောင်သည်။ agent တစ်ခုစီသည် ၎င်း၏နောက်ဆက်တွဲ agent လိုအပ်သည့် ဒေတာကို ပေးပို့သည်
- ကိုက်ညီမှုရမှတ်ကို ပြန်ပေးသည် (အချက်အလက်အသေးစိတ်ခွဲခြမ်းစိတ်ဖြာချက်ပါဝင်သည့် ၀–၁၀၀)၊ ကျွမ်းကျင်မှုနှင့် လက်မှတ်ကွာဟချက်များစာရင်း၊ ကွာဟချက်တစ်ခုစီအတွက် Microsoft Learn လင့်ခ်အစစ်များပါဝင်သည့် ကိုယ်ပိုင်သင်ယူမှုလမ်းပြမြေပုံတို့ကို ပေးသည်
- Microsoft Learn MCP server ကို ခေါ်ယူသည် (`https://learn.microsoft.com/api/mcp`) သတ်မှတ်ထားသည့် ကျွမ်းကျင်မှုကွာဟချက်တစ်ခုစီအတွက် တရားဝင်သင်ယူရေးအရင်းအမြစ်များကို ရယူရန်
- Microsoft Foundry Agent Service တွင် container တစ်ခုတည်းဖြင့် ထုပ်ပိုးထားသော hosted agent တစ်ခုအဖြစ် လုပ်ဆောင်သည်

---

## သင်ယူခဲ့သည့် အဓိကသဘောတရားများ

| သဘောတရား | သင်လက်တွေ့လုပ်ဆောင်ခဲ့သည့်အရာ |
|---------|-------------------|
| **Multi-agent orchestration** | `WorkflowBuilder` အစဉ်လိုက် pipeline တစ်ခုကို အသုံးပြုခြင်း `add_edge()` |
| **Agent အထူးပြုလုပ်ခြင်း** | ရည်ရွယ်ချက်ကျဉ်းမြောင်းသည့် agent လေးခုသည် အထွေထွေသုံး agent တစ်ခုထက် ပိုမိုကောင်းမွန်သည် |
| **Content Router ပုံစံ** | ResumeParser သည် router အဖြစ်လည်း လုပ်ဆောင်ပြီး JD စာသားကို `[JOB DESCRIPTION PASS-THROUGH]` အပိုင်းတွင် ထိန်းသိမ်းထားသဖြင့် နောက်ဆက်တွဲ agent များက ၎င်းကို ရယူအသုံးပြုနိုင်သည် (လိုအပ်သည်၊ အကြောင်းမှာ `context_mode="last_agent"` ဆိုသည်မှာ `start_executor` မူရင်းအသုံးပြုသူမက်ဆေ့ချ်ကို မြင်ရသည်) |
| **Content Relay ပုံစံ** | JD Agent သည် `[PARSED RESUME PASS-THROUGH]` ကို ရှေ့သို့ ပေးပို့သဖြင့် MatchingAgent သည် profile နှစ်ခုစလုံးကို ရရှိသည်။ fan-in ဂရပ်များကြောင့် ဖြစ်ပေါ်တတ်သည့် OR-semantics နှစ်ကြိမ်အစပျိုးမှုကို ရှောင်ရှားသည် |
| **MCP ကိရိယာ ပေါင်းစည်းခြင်း** | `@tool` + `streamable_http_client` ပြင်ပ MCP server ကို ခေါ်ယူခြင်း |
| **Hosted Agent lifecycle** | အခြေခံပုံစံဖန်တီးခြင်း → ပြင်ဆင်သတ်မှတ်ခြင်း → စက်တွင်းစမ်းသပ်ခြင်း → ဖြန့်ချိခြင်း → cloud တွင် အတည်ပြုခြင်း |
| **`context_mode="last_agent"`** | executor တစ်ခုစီသည် ၎င်း၏ တိုက်ရိုက်ရှေ့ကအဆင့်၏ output ကိုသာ မြင်ရသည် |
| **Foundry Toolkit workflow** | အခြေခံပုံစံဖန်တီးသည့် wizard၊ Agent Inspector၊ Workflow Visualizer၊ တစ်ချက်နှိပ်ဖြင့် ဖြန့်ချိခြင်း |

---

## သင်ပြီးမြောက်ခဲ့သည့်အရာများ

<details open>
<summary><strong>🅰️ Path A - Foundry စာရင်းသွင်းမှု</strong></summary>

- [x] Lab 01 စနစ်ထည့်သွင်းမှုကို အတည်ပြုပြီးဖြစ်သည်- project၊ model နှင့် RBAC တို့ ဆက်လက်အသက်ဝင်နေသည်
- [x] Workflows template ကို အသုံးပြု၍ multi-agent project တစ်ခုကို အခြေခံပုံစံမှ ဖန်တီးခဲ့သည်
- [x] agent ညွှန်ကြားချက်အစုံ လေးစုံကို ရေးသားခဲ့သည် (ResumeParser၊ JD Agent၊ MatchingAgent၊ GapAnalyzer)
- [x] Microsoft Learn MCP ကိရိယာကို ပေါင်းစည်းခဲ့သည် `streamable_http_client`
- [x] workflow graph ကို ချိတ်ဆက်သတ်မှတ်ခဲ့သည် `WorkflowBuilder` (content relay ပါသော အစဉ်လိုက် pipeline)
- [x] smoke test ၂ ခုဖြင့် စက်တွင်းတွင် စမ်းသပ်ခဲ့သည် (Agent Inspector) - ကိုက်ညီမှုရမှတ်၊ ကွာဟချက်ကတ်များနှင့် MCP URL များ
- [x] Foundry Agent Service သို့ ဖြန့်ချိခဲ့သည် (container ဖြင့် ထုပ်ပိုးထားပြီး၊ managed identity အသုံးပြုသည်)
- [x] cloud playground တွင် အတည်ပြုခဲ့သည် - စက်တွင်းရလဒ်များနှင့် ဖွဲ့စည်းပုံပိုင်း ကိုက်ညီမှုရှိသည်

</details>

<details open>
<summary><strong>🅱️ Path B - Foundry Local</strong></summary>

- [x] Lab 01 စနစ်ထည့်သွင်းမှုကို အတည်ပြုပြီးဖြစ်သည်- Foundry Local သည် စက်တွင်း model ဖြင့် လုပ်ဆောင်နေသည်
- [x] Workflows template ကို အသုံးပြု၍ multi-agent project တစ်ခုကို အခြေခံပုံစံမှ ဖန်တီးခဲ့သည်
- [x] agent ညွှန်ကြားချက်အစုံ လေးစုံကို ရေးသားပြီး workflow graph ကို ချိတ်ဆက်သတ်မှတ်ခဲ့သည်
- [x] Microsoft Learn MCP ကိရိယာကို ပေါင်းစည်းခဲ့သည်
- [x] smoke test ၂ ခုဖြင့် စက်တွင်းတွင် စမ်းသပ်ခဲ့သည်
- [x] cloud အရင်းအမြစ်များ မလိုအပ်ဘဲ multi-agent လုပ်ဆောင်ပုံကို အတည်ပြုခဲ့သည်

</details>

---

## နောက်တစ်ဆင့်များ

### ဆက်လက်လေ့လာရန်

| အရင်းအမြစ် | ဖော်ပြချက် |
|----------|-------------|
| **[Agent Framework SDK ကိုးကားလမ်းညွှန်](https://learn.microsoft.com/agent-framework/)** | အတွက် API စာရွက်စာတမ်းများ `agent-framework-foundry`, `WorkflowBuilder`, `AgentExecutor` |
| **[MCP ကိရိယာ ကတ်တလောက်](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)** | agent များကို အခြား MCP server များနှင့် ချိတ်ဆက်ရန် (Bing၊ GitHub၊ စိတ်ကြိုက်) |
| **[အသိပညာ ထည့်သွင်းရန် (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | စာရွက်စာတမ်းများ၊ vector store များ သို့မဟုတ် Bing ရှာဖွေမှုဖြင့် agent များ၏ အဖြေများကို အခြေခံခိုင်မာစေပါ |
| **[Foundry Evaluations](https://learn.microsoft.com/azure/foundry/concepts/evaluation-overview)** | အလိုအလျောက် အကဲဖြတ်ကိရိယာများဖြင့် အကြီးစားအဆင့်တွင် agent အရည်အသွေးကို တိုင်းတာပါ |
| **[Microsoft Foundry စာရွက်စာတမ်းများ](https://learn.microsoft.com/azure/foundry/)** | ပလက်ဖောင်းတစ်ခုလုံးဆိုင်ရာ ကိုးကားလမ်းညွှန် |
| **[Foundry Toolkit - အသစ်များ](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Extension ထုတ်ဝေမှုမှတ်စုများနှင့် ပြောင်းလဲမှုမှတ်တမ်း |

### ဤ workflow ကို တိုးချဲ့ရန် အကြံဉာဏ်များ

- **ပဉ္စမ agent တစ်ခု ထည့်ပါ** - ကွာဟချက်အစီရင်ခံစာကို အခြေခံ၍ ဖြစ်နိုင်ခြေရှိသော အင်တာဗျူးမေးခွန်းများကို ထုတ်ပေးသည့် အင်တာဗျူးနည်းပြ
- **Bing grounding ကိရိယာတစ်ခု ထည့်ပါ** - လိုအပ်ချက်များကို ပိုမိုပြည့်စုံစေရန် အလားတူအလုပ်ကြော်ငြာများကို JD Agent က ရှာဖွေခွင့်ပြုပါ
- **ကိုယ်ရေးရာဇဝင်ဒေတာဘေ့စ်သို့ ချိတ်ဆက်ပါ** - စိတ်ကြိုက်ပြုလုပ်ထားသော `@tool`
- **မတူညီသည့် model များကို စမ်းကြည့်ပါ** - နှိုင်းယှဉ်ပါ `gpt-4.1` နှင့် `gpt-4.1-mini` output အရည်အသွေးနှင့် latency
- **Foundry ဖြင့် အကဲဖြတ်ပါ** - ကိုက်ညီမှုအစီရင်ခံစာများကို ရည်ညွှန်းဒေတာအစုံနှင့် နှိုင်းယှဉ်အမှတ်ပေးရန် Evaluations လုပ်ဆောင်ချက်ကို အသုံးပြုပါ

### Path B အသုံးပြုသူများအတွက်- cloud ဖြန့်ချိမှုသို့ အဆင့်မြှင့်ပါ

cloud သို့ ဖြန့်ချိရန် အသင့်ဖြစ်သည့်အခါ-
1. Azure စာရင်းသွင်းမှုတစ်ခု ရယူပါ ([azure.microsoft.com/အခမဲ့](https://azure.microsoft.com/free/))
2. ပြီးမြောက်ပါ [Lab 01၊ Module 01](../../lab01-single-agent/docs/01-setup.md) (project ဖန်တီးခြင်း၊ model ဖြန့်ချိခြင်း၊ RBAC သတ်မှတ်ခြင်း)
3. သင့် `.env` ကို Foundry project endpoint နှင့် model ဖြန့်ချိမှုအမည်ဖြင့် အပ်ဒိတ်လုပ်ပါ
4. မှ ဆက်လုပ်ပါ [Module 06 - Foundry သို့ ဖြန့်ချိခြင်း](06-deploy-to-foundry.md)

---

## အရင်းအမြစ်များကို ရှင်းလင်းပါ (ရွေးချယ်နိုင်သည်)

ဤ workshop အတွင်း ဖန်တီးထားသည့် Azure အရင်းအမြစ်များကို ဖယ်ရှားလိုပါက-

### နည်းလမ်း ၁: resource group ကို ဖျက်ပါ (အရာအားလုံးကို ဖယ်ရှားပေးသည်)

```powershell
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### နည်းလမ်း ၂: hosted agent ကိုသာ ဖျက်ပါ

1. ဖွင့်ပါ [ai.azure.com](https://ai.azure.com) → သင့် project → **Build** → **Agents**.
2. ကို ရှာပါ **PersonalCareerCopilot** → ကို နှိပ်ပါ **Delete**.

### နည်းလမ်း ၃: model ဖြန့်ချိမှုကို ဖျက်ပါ

1. Foundry ဘေးဘားတွင် သင့် project ကို ချဲ့ဖွင့်ပါ → **Models**.
2. model ဖြန့်ချိမှုကို ညာကလစ်နှိပ်ပါ → **Delete**.

> **ကုန်ကျစရိတ်ဆိုင်ရာ မှတ်ချက်:** Hosted agent များသည် လုပ်ဆောင်နေချိန်တွင်သာ ကုန်ကျစရိတ်ရှိသည်။ agent ကို ရပ်တန့်ခြင်း သို့မဟုတ် ဖျက်ခြင်းပြုလုပ်ပါက ဆက်လက်ကောက်ခံမှု မရှိပါ။ model ဖြန့်ချိမှုအတွက် သီးသန့်ထားသော capacity ကြောင့် ကုန်ကျစရိတ်အနည်းငယ် ရှိနိုင်သည်။ အသုံးမပြုတော့ပါက ၎င်းကို ဖျက်ပါ။

---

**ယခင်:** [၀၈ - ပြဿနာဖြေရှင်းခြင်း](08-troubleshooting.md) · **ပင်မစာမျက်နှာ:** [Lab 02 README](../README.md) · [Workshop ပင်မစာမျက်နှာ](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ပြောကြားချက်**
ဤစာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှန်ကန်မှုအတွက် ကြိုးပမ်းနေသော်လည်း၊ စက်ကိရိယာဘာသာပြန်ခြင်းများတွင် အမှားများ သို့မဟုတ် မှားယွင်းချက်များ ပါဝင်နိုင်ကြောင်း သတိပြုပါရန် လိုအပ်ပါသည်။ မူလစာတမ်းကို မူရင်းဘာသာဖြင့်သာ ယုံကြည်စိတ်ချရသော အချက်အလက်အဖြစ် သတ်မှတ်သင့်သည်။ အရေးကြီးသည့် သတင်းအချက်အလက်များအတွက် ပရော်ဖက်ရှင်နယ် လူသားဘာသာပြန်သူဝန်ဆောင်မှုကို အကြံပြုပါသည်။ ဤဘာသာပြန်ချက်ကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော နားလည်မှုကွာခြားမှုများ သို့မဟုတ် မမှန်ကန်သော အသုံးပြုမှုများအတွက် ကျွန်ုပ်တို့ တာဝန်မခံပါ။
<!-- CO-OP TRANSLATOR DISCLAIMER END -->