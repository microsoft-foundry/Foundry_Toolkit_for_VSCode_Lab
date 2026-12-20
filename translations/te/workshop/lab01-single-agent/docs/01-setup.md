# సెటప్: Extension, Project & Model

⏱️ ~15 నిమిషాలు

ఈ మాడ్యూల్‌లో, మీరు Foundry Toolkit extension‌ను ఇన్‌స్టాల్ చేసి ధృవీకరిస్తారు, అలాగే (లేదా కనెక్ట్ అవుతారు) ఒక Foundry project‌కు; మీ agent ఉపయోగించే model‌ను deploy చేస్తారు.

## దశ 1: Foundry Toolkit‌ను ఇన్‌స్టాల్ చేయండి

**VS Code కోసం Foundry Toolkit** ఈ వర్క్‌షాప్‌కు ప్రధాన extension. ఇది project సృష్టి, model deployment, agent scaffolding, స్థానిక పరీక్షలు (Agent Inspector), అలాగే cloud deployment‌ను VS Code నుంచే అందిస్తుంది.

1. VS Code‌ను తెరిచి, తర్వాత నొక్కండి `Ctrl+Shift+X` తెరవడానికి **Extensions** ప్యానెల్‌ను.
2. వెతకండి **Foundry Toolkit**.
3. ఇన్‌స్టాల్ చేయండి **VS Code కోసం Foundry Toolkit** (ప్రచురణకర్త: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. ఇన్‌స్టాలేషన్ తర్వాత, **Foundry Toolkit** చిహ్నం Activity Bar‌లో కనిపిస్తుంది (ఎడమ సైడ్‌బార్).

> *గమనిక: పాత extension సంచికల్లో Activity Bar‌లో "AI TOOLKIT" కనిపించవచ్చు. కార్యాచరణ మాత్రం ఒకటే.*

![VS Code Activity Bar‌లో Foundry Toolkit చిహ్నం ఎంచుకోబడింది; సైడ్‌బార్‌లో My Resources చూపిస్తోంది (Models, Agents, Tools, Knowledge, Evaluations ఉన్న project) మరియు Developer Tools](../../../../../translated_images/te/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## దశ 2: మీ యాక్సెస్ ఆధారంగా సెటప్ చేయండి

> **మీ మార్గాన్ని ఎంచుకోండి:** మీ సెటప్‌కు సరిపోయే క్రింది విభాగాన్ని విస్తరించండి. మీరు పూర్తి చేయాల్సింది **ఒక** మార్గం మాత్రమే.

<details>
<summary><strong>🅰️ మార్గం A - Azure cloud (Azure subscription అవసరం)</strong></summary>

### Azure CLI

1. ఇక్కడి నుంచి ఇన్‌స్టాల్ చేయండి [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. ధృవీకరించండి: `az --version` (2.80.0+ ఉండాలి).
3. సైన్ ఇన్ చేయండి: `az login`

### ప్రామాణీకరణ ఎంపికలు

ది [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) ఉపయోగిస్తుంది [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) ఇది వరుసగా అనేక ప్రామాణీకరణ పద్ధతులను ప్రయత్నిస్తుంది. మీ వాతావరణానికి సరిపోయేదాన్ని ఎంచుకోండి:

#### ఎంపిక 1: VS Code ఖాతాలు (వర్క్‌షాప్‌లకు సిఫార్సు చేయబడింది)
1. క్లిక్ చేయండి **Accounts** చిహ్నాన్ని (వ్యక్తి ఆకారపు చిహ్నం) VS Code దిగువ-ఎడమ మూలలో.
2. ఎంచుకోండి **Microsoft Foundryను ఉపయోగించడానికి సైన్ ఇన్ చేయండి** (లేదా **Azureతో సైన్ ఇన్ చేయండి**).
3. బ్రౌజర్ తెరుచుకుంటుంది — మీ subscription‌కు యాక్సెస్ ఉన్న Azure ఖాతాతో సైన్ ఇన్ చేయండి.
4. VS Code‌కు తిరిగి వెళ్లండి. దిగువ-ఎడమ మూలలో మీ ఖాతా పేరు కనిపించాలి.

#### ఎంపిక 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### ఎంపిక 3: Service Principal (ఎంటర్‌ప్రైజ్/CI)
పరిమితులు ఉన్న వాతావరణాలు లేదా CI/CD pipelines కోసం, మీ `.env` ఫైల్‌లో ఈ environment variables‌ను సెట్ చేయండి:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **ఇది `DefaultAzureCredential` పనిచేసే విధానం:** మొదట environment variables‌ను, తర్వాత managed identityని, ఆపై VS Code sign-in‌ను, చివరగా Azure CLIని ప్రయత్నిస్తుంది — ముందుగా విజయవంతమైనదాన్ని ఉపయోగిస్తుంది. చూడండి [credential chain డాక్యుమెంటేషన్](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. ఇన్‌స్టాల్ చేయండి: `winget install microsoft.azd` (Windows) లేదా చూడండి [ఇన్‌స్టాలేషన్ డాక్యుమెంటేషన్](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. ధృవీకరించండి: `azd version`
3. సైన్ ఇన్ చేయండి: `azd auth login`

### Docker Desktop (ఐచ్ఛికం)

మీరు స్థానికంగా containers‌ను build చేయాలనుకుంటే మాత్రమే Docker అవసరం. deployment సమయంలో Foundry extension స్వయంచాలకంగా builds‌ను నిర్వహిస్తుంది.

1. ఇక్కడి నుంచి ఇన్‌స్టాల్ చేయండి [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. ధృవీకరించండి: `docker info`

### Azure subscription & RBAC

1. ఇక్కడ సైన్ ఇన్ చేయండి [portal.azure.com](https://portal.azure.com).
2. ఇక్కడికి వెళ్లండి **Subscriptions** మరియు కనీసం ఒకటి **Active**.
3. అని నిర్ధారించండి. మీ **Subscription ID** ని నమోదు చేసుకోండి — Module 01లో ఇది అవసరం.

![Active subscription మరియు Subscription ID చూపిస్తున్న Azure Portal Subscriptions పేజీ](../../../../../translated_images/te/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC సన్నివేశాల పట్టిక

[Hosted Agent](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) deployment‌కు **data action** అనుమతులు అవసరం; సాధారణ Azure `Owner` మరియు `Contributor` పాత్రల్లో ఇవి **ఉండవు** మీకు ఏ పాత్రలు అవసరమో తెలుసుకోవడానికి క్రింది పట్టికను ఉపయోగించండి:

| సన్నివేశం | అవసరమైన పాత్రలు | వాటిని ఎక్కడ కేటాయించాలి |
|----------|---------------|----------------------|
| కొత్త Foundry project సృష్టించండి | **Azure AI Owner** Foundry resource‌పై | Azure Portal‌లోని Foundry resource |
| ఇప్పటికే ఉన్న project‌కు deploy చేయండి (కొత్త resources) | **Azure AI Owner** + **Contributor** subscription‌పై | Subscription + Foundry resource |
| పూర్తిగా కాన్ఫిగర్ చేసిన project‌కు deploy చేయండి | **Reader** account‌పై + **Azure AI User** project‌పై | Azure Portal‌లో Account + Project |
| స్థానిక పరీక్ష మాత్రమే (deployment లేదు) | **Azure AI User** project‌పై | Azure Portal‌లోని Project |

> **ముఖ్య విషయం:** Azure `Owner` మరియు `Contributor` పాత్రలు కేవలం *నిర్వహణ* అనుమతులనే ((ARM operations) కవర్ చేస్తాయి. మీకు)కావాలి [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (లేదా అంతకంటే ఉన్నతమైన పాత్ర) కోసం *data actions* వంటి `agents/write` agent‌లను సృష్టించి deploy చేయడానికి ఇది అవసరం.

## Foundry project‌కు కనెక్ట్ అవ్వండి లేదా సృష్టించండి

![VS Code Command Palette‌లో Foundry Toolkit ఆదేశాలు](../../../../../translated_images/te/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. నొక్కండి `Ctrl+Shift+P` → టైప్ చేయండి **Foundry Toolkit: Create Project** → దాన్ని ఎంచుకోండి.
2. మీ **Azure subscription** ను dropdown నుంచి ఎంచుకోండి.
3. ఒక **resource group** (ఉదా., `rg-hosted-agents-workshop`).
4. ఒక **region** ను ఎంచుకోండి; అది hosted agents‌కు మద్దతు ఇవ్వాలి: `East US`, `West US 2`, లేదా `Sweden Central`. చూడండి [ప్రాంతాల లభ్యత](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. project పేరు నమోదు చేయండి (ఉదా., `workshop-agents`).
6. provisioning కోసం 2–5 నిమిషాలు వేచి ఉండండి. VS Code‌లో పురోగతి నోటిఫికేషన్ కనిపిస్తుంది.
7. పూర్తయిన తర్వాత, మీ project **Foundry Toolkit** సైడ్‌బార్‌లో **My Resources**.

![Foundry Toolkit సైడ్‌బార్‌లో My Resources కింద project, దాని Models మరియు Agents నోడ్‌లతో కనిపిస్తోంది](../../../../../translated_images/te/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## ఒక model‌ను deploy చేసి RBAC కేటాయించండి

ప్రతిస్పందనలు రూపొందించడానికి మీ hosted agent‌కు AI model అవసరం.

#### Model ఎంపిక పట్టిక
మీ అవసరాలను బట్టి, వివిధ స్థాయుల models‌లో ఒకదాన్ని ఎంచుకోవచ్చు:

| Model | అత్యుత్తమ వినియోగం | ధర | గమనికలు |
|-------|----------|------|-------|
| `gpt-4.1` | అధిక నాణ్యతగల, సూక్ష్మమైన ప్రతిస్పందనలు | ఎక్కువ | అత్యుత్తమ ఫలితాలు; తుది పరీక్షలకు సిఫార్సు చేయబడింది |
| `gpt-4.1-mini/gpt-5-mini` | వేగవంతమైన పునరావృత పరీక్షలు, తక్కువ ఖర్చు | తక్కువ | వర్క్‌షాప్ అభివృద్ధి, వేగవంతమైన పరీక్షలకు అనుకూలం |
| `gpt-4.1-nano` | తేలికపాటి పనులు | అత్యల్పం | అత్యంత ఖర్చు-సమర్థవంతమైనది, కానీ సరళమైన ప్రతిస్పందనలు |

1. నొక్కండి `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (లేదా సైడ్‌బార్‌లోని **Model Catalog** లో **Developer Tools** → **క్రింద క్లిక్ చేయండి**).
2. వెతకండి **gpt-4.1** క్యాటలాగ్‌లో.
3. కనుగొనండి **OpenAI GPT-4.1-mini** (లేదా `gpt-5-mini` మెరుగైన నాణ్యత కోసం) మరియు క్లిక్ చేయండి **Deploy**.

![Microsoft Foundryకు deploy చేయడానికి అందుబాటులో ఉన్న gpt-4.1 models‌ను చూపిస్తున్న Model Catalog](../../../../../translated_images/te/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. deployment కాన్ఫిగరేషన్‌లో:
   - **Deployment పేరు:** డిఫాల్ట్ పేరును అలాగే ఉంచండి లేదా మీకు నచ్చిన పేరును నమోదు చేయండి. **ఈ పేరును గుర్తుంచుకోండి.**
   - **లక్ష్యం:** ఎంచుకోండి **Deploy to Foundry Toolkit** → మీ project‌ను ఎంచుకోండి.
5. క్లిక్ చేయండి **Deploy** మరియు 1–3 నిమిషాలు వేచి ఉండండి.

> **సిఫార్సు:** ఉపయోగించండి `gpt-4.1-mini/gpt-5-mini` వర్క్‌షాప్ కోసం — వేగవంతమైనది, సరసమైనది, మంచి ఫలితాలనిస్తుంది.

### మీ విలువలను నమోదు చేసుకోండి

deployment తర్వాత, ఈ రెండు విలువలను నమోదు చేసుకోండి (Module 03లో అవి అవసరం):

| విలువ | ఎక్కడ కనుగొనాలి |
|-------|-----------------|
| **Project endpoint** | సైడ్‌బార్‌లో మీ project‌పై క్లిక్ చేయండి → వివరాల వీక్షణలో URL కనిపిస్తుంది (ఉదా., `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Model deployment పేరు** | project‌ను విస్తరించండి → **Models** → deploy చేసిన model పక్కన ఉన్న పేరు (ఉదా., `gpt-4.1-mini/gpt-5-mini`) |

### RBAC పాత్రను కేటాయించండి

> ⚠️ **చాలామంది మిస్ చేసే దశ ఇదే.** సరైన పాత్ర లేకపోతే, Module 05లో deployment విఫలమవుతుంది.

#### నాకు ఏ పాత్ర అవసరం?
మీ సన్నివేశాన్ని బట్టి, కింది పాత్రల కలయికలు అవసరం:

| సన్నివేశం | అవసరమైన పాత్రలు | వాటిని ఎక్కడ కేటాయించాలి |
|----------|---------------|----------------------|
| కొత్త Foundry project సృష్టించండి | **Azure AI Owner** Foundry resource‌పై | Azure Portal‌లోని Foundry resource |
| ఇప్పటికే ఉన్న project‌కు deploy చేయండి (కొత్త resources) | **Azure AI Owner** + **Contributor** subscription‌పై | Subscription + Foundry resource |
| పూర్తిగా కాన్ఫిగర్ చేసిన project‌కు deploy చేయండి | **Reader** account‌పై + **Azure AI User** project‌పై | Azure Portal‌లో Account + Project |

**ముఖ్య విషయం:** Azure `Owner` మరియు `Contributor` పాత్రలు కేవలం *నిర్వహణ* అనుమతులనే కవర్ చేస్తాయి. మీకు అవసరం **Azure AI User** (లేదా అంతకంటే ఉన్నతమైన పాత్ర) కోసం *data actions* వంటి `agents/write` agent‌లను సృష్టించి deploy చేయడానికి అవసరం.

1. తెరవండి [portal.azure.com](https://portal.azure.com).
2. మీ **Foundry project** పేరు కోసం వెతికి → ఈ రకమైన ఫలితంపై క్లిక్ చేయండి **"Foundry Toolkit project"** (పేరెంట్ account కాదు).
3. క్లిక్ చేయండి **Access control (IAM)** ఎడమ నావిగేషన్‌లో.
4. క్లిక్ చేయండి **+ Add** → **Add role assignment**.
5. **Role ట్యాబ్:** వెతకండి **Azure AI User**, దాన్ని ఎంచుకుని, క్లిక్ చేయండి **Next**.
6. **Members ట్యాబ్:** ఎంచుకోండి **User, group, or service principal** → క్లిక్ చేయండి **+ Select members** → మీరే వెతికి ఎంచుకోండి → క్లిక్ చేయండి **Select**.
7. క్లిక్ చేయండి **Review + assign** → **Review + assign** మళ్లీ.
8. **ప్రచారం కావడానికి 1–2 నిమిషాలు వేచి ఉండండి.** ప్రచారం కావడానికి

> **ఈ పాత్ర ఎందుకు?** Azure `Owner`/`Contributor` కేవలం నిర్వహణ అనుమతులనే ఇస్తుంది. అయితే **Azure AI User** పాత్ర `agents/write` agent‌లను సృష్టించి deploy చేయడానికి అవసరమైన data action‌ను అనుమతిస్తుంది. చూడండి [Foundry RBAC డాక్యుమెంటేషన్](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure AI User పాత్ర కేటాయింపును చూపిస్తున్న Azure Portal Access Control IAM పేజీ](../../../../../translated_images/te/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ మార్గం B - స్థానికం / ఉచిత స్థాయి (Azure subscription అవసరం లేదు)</strong></summary>

### Foundry Local

Foundry Local మీ స్వంత కంప్యూటర్‌లో AI models‌ను అమలు చేయడానికి వీలు కల్పిస్తుంది — cloud account అవసరం లేదు. క్రింది విధంగా model catalog ద్వారా Foundry Toolkit‌తో Foundry Local models‌ను యాక్సెస్ చేయవచ్చు:

1. Foundry Toolkit extension‌కు వెళ్లండి.
2. Foundry Toolkit నావిగేషన్‌లో **Developer Tools** > కు వెళ్లి ఎంచుకోండి **Model Catalog**
3. కొత్త విండోలో, నావిగేషన్ బార్ నుంచి **local** ను ఎంచుకోండి. 
4. క్రిందికి స్క్రోల్ చేసి **Phi 4 Mini,** పైకి వెళ్లి క్లిక్ చేయండి **add బటన్‌ను** model డౌన్‌లోడ్ అవుతోందని తెలిపే పాప్-అప్ కనిపిస్తుంది.
5. model డౌన్‌లోడ్ అయిన తర్వాత, తదుపరి దశకు వెళ్లవచ్చు.

</details>

### ✅ తనిఖీ జాబితా


- [ ] `Ctrl+Shift+P` → "Foundry Toolkit"లో అందుబాటులో ఉన్న ఆదేశాలు కనిపిస్తాయి
- [ ] Foundry Toolkit extension ఇన్‌స్టాల్ అయింది; సైడ్‌బార్ ఎలాంటి లోపాలు లేకుండా తెరుచుకుంటుంది
- [ ] VS Code సరిగ్గా తెరుచుకుని పనిచేస్తుంది
- [ ] `python --version` 3.12+ చూపిస్తుంది
- [ ] VS Code Activity Bar‌లో Foundry Toolkit చిహ్నం కనిపిస్తుంది
- [ ] **మార్గం A:** `az login` విజయవంతమవుతుంది, subscription Active‌లో ఉంది
- [ ] **మార్గం B:** Foundry Local నడుస్తోంది (`foundry local status`)
- [ ] **మార్గం A:** Foundry project సైడ్‌బార్‌లో కనిపిస్తుంది, model deploy అయింది, Azure AI User పాత్ర కేటాయించబడింది
- [ ] **మార్గం B:** model‌తో Foundry Local నడుస్తోంది
- [ ] మీరు నమోదు చేసుకున్నారు **endpoint** మరియు **model deployment పేరు**



**మునుపటి:** [00 - ముందస్తు అవసరాలు](00-prerequisites.md) · **తదుపరి:** [02 - Hosted Agent‌ను సృష్టించండి →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**అస్వీకరణ**:
ఈ పత్రం AI అనువాద సేవ [Co-op Translator](https://github.com/Azure/co-op-translator) ఉపయోగించి అనువదించబడింది. మేము ఖచ్చితత్వానికి ప్రయత్నిస్తున్నప్పటికీ, ఆటోమేటెడ్ అనువాదాలు తప్పులు లేదా అసమగ్రతలను కలిగి ఉండవచ్చు. దాని స్వదేశ భాషలో ఉన్న అసలు పత్రాన్ని అధికారం కలిగిన మూలంగా పరిగణించాలి. కీలకమైన సమాచారం కోసం, ప్రొఫెషనల్ మానవ అనువాదాన్ని సిఫారసు చేస్తాము. ఈ అనువాదం ఉపయోగం వల్ల కలిగే ఏవైనా అపార్థాలు లేదా తప్పుదారులు కోసం మేము బాధ్యత వహించము.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->