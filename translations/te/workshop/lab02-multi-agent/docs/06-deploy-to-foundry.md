# మాడ్యూల్ 6 - Foundry Agent Service‌కు అమలు చేయడం

⏱️ ~10 నిమిషాలు

ఈ మాడ్యూల్‌లో, మీరు స్థానికంగా పరీక్షించిన బహుళ-ఏజెంట్ వర్క్‌ఫ్లోను [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) లో **Hosted Agent**. గా అమలు చేస్తారు. అమలు ప్రక్రియ Docker కంటైనర్ ఇమేజ్‌ను రూపొందించి, దాన్ని [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)కు పుష్ చేసి, [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **లో హోస్ట్ చేసిన ఏజెంట్ వెర్షన్‌ను సృష్టిస్తుంది.:** Lab 01తో ప్రధాన తేడా `/responses` ఎండ్‌పాయింట్.

### అమలు పైప్‌లైన్

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## ముందస్తు అవసరాల తనిఖీ

అమలు చేయడానికి ముందు, దిగువన ఉన్న ప్రతి అంశాన్ని ధృవీకరించండి:

1. **ఏజెంట్ స్థానిక స్మోక్ పరీక్షల్లో ఉత్తీర్ణమైంది:**
   - మీరు రెండు స్మోక్ పరీక్షలను [మాడ్యూల్ 5](05-test-locally.md) లో పూర్తి చేశారు; వర్క్‌ఫ్లో గ్యాప్ కార్డ్‌లు, Microsoft Learn URLలతో కూడిన పూర్తి అవుట్‌పుట్‌ను రూపొందించింది.

2. **మీకు [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) పాత్ర ఉంది** (అమలు చేయడానికి, కనీసం ఈ పాత్ర అవసరం: **Foundry Project Manager** ప్రాజెక్ట్ పరిధిలో):

   > **గమనిక:** Foundry RBAC పాత్రల పేర్లు ఇటీవల మార్చబడ్డాయి - **Foundry User**, **Foundry Owner**, మరియు **Foundry Project Manager** వీటికి గతంలో Azure AI User, Azure AI Owner, Azure AI Project Manager అని పేర్లు ఉండేవి. పాత్ర IDలు, అనుమతులు మారలేదు.

   - ఇక్కడ ధృవీకరించండి: [Azure Portal](https://portal.azure.com) → మీ Foundry **ప్రాజెక్ట్** వనరు → **యాక్సెస్ నియంత్రణ (IAM)** → **పాత్ర కేటాయింపులు** → ధృవీకరించండి: **Foundry User** (లేదా అంతకంటే ఎక్కువ) మీ ఖాతాకు కేటాయించబడి ఉందో లేదో.

3. **మీరు VS Codeలో Azureకు సైన్ ఇన్ చేసి ఉన్నారు:**
   - VS Code దిగువ-ఎడమ మూలలో ఉన్న Accounts చిహ్నాన్ని తనిఖీ చేయండి. మీ ఖాతా పేరు కనిపించాలి.

4. **`agent.yaml` సరైన విలువలు ఉన్నాయి:**
   - తెరవండి `PersonalCareerCopilot/agent.yaml` మరియు ఈ అంశాలను ధృవీకరించండి:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` ఇది **లేదు** ఇక్కడ జాబితా చేయబడింది - Foundry దీన్ని రన్‌టైమ్‌లో చొప్పిస్తుంది. కేవలం `AZURE_AI_MODEL_DEPLOYMENT_NAME` మాత్రమే ప్రకటించాలి.

5. **`requirements.txt` సరైన వెర్షన్‌లు ఉన్నాయి:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## దశ 1: అమలును ప్రారంభించండి

### ఎంపిక A: Agent Inspector నుంచి అమలు చేయండి (సిఫార్సు చేయబడింది)

Agent Inspector తెరిచి ఉండగా F5 ద్వారా ఏజెంట్ రన్ అవుతుంటే:

1. Agent Inspector ప్యానెల్ **ఎగువ కుడి మూలలో** చూడండి.
2. క్లిక్ చేయండి **Deploy** బటన్‌ను (పైకి బాణం ఉన్న క్లౌడ్ చిహ్నం ↑).
3. అమలు విజార్డ్ తెరుచుకుంటుంది.

![Deploy బటన్‌తో ఉన్న Agent Inspector ఎగువ కుడి మూల (క్లౌడ్ చిహ్నం)](../../../../../translated_images/te/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### ఎంపిక B: Command Palette నుంచి అమలు చేయండి

1. నొక్కండి `Ctrl+Shift+P` తెరవడానికి **Command Palette**.
2. ఇలా టైప్ చేయండి: **Foundry Toolkit: Deploy Hosted Agent** దాన్ని ఎంచుకోండి.
3. అమలు విజార్డ్ తెరుచుకుంటుంది.

---

## దశ 2: అమలును కాన్ఫిగర్ చేయండి

### 2.1 లక్ష్య ప్రాజెక్ట్‌ను ఎంచుకోండి

1. డ్రాప్‌డౌన్‌లో మీ Foundry ప్రాజెక్ట్‌లు కనిపిస్తాయి.
2. వర్క్‌షాప్ అంతటా మీరు ఉపయోగించిన ప్రాజెక్ట్‌ను ఎంచుకోండి (ఉదా., `workshop-agents`).

### 2.2 కంటైనర్ ఏజెంట్ ఫైల్‌ను ఎంచుకోండి

1. ఏజెంట్ ఎంట్రీ పాయింట్‌ను ఎంచుకోమని అడుగుతారు.
2. దీనికి వెళ్లి `workshop/lab02-multi-agent/PersonalCareerCopilot/` దాన్ని ఎంచుకోండి **`main.py`**.

### 2.3 వనరులను కాన్ఫిగర్ చేయండి

| సెట్టింగ్ | సిఫార్సు చేయబడిన విలువ | గమనికలు |
|---------|------------------|-------|
| **అమలు విధానం** | **Container** (సిఫార్సు చేయబడింది) లేదా **Code** | Container ఒక Docker ఇమేజ్‌ను రూపొందిస్తుంది; Code సోర్స్‌ను ZIPగా అప్‌లోడ్ చేస్తుంది (ప్రివ్యూ) |
| **కంటైనర్ రిజిస్ట్రీ** | **డిఫాల్ట్ ACR** | Foundry మీ కోసం ఒకదాన్ని సృష్టించి నిర్వహిస్తుంది |
| **CPU** | `0.5` | డిఫాల్ట్. మోడల్ కాల్‌లు I/O-పై ఆధారపడతాయి కాబట్టి, బహుళ-ఏజెంట్ వర్క్‌ఫ్లోలకు ఎక్కువ CPU అవసరం లేదు |
| **మెమరీ** | `1.0Gi` | డిఫాల్ట్. పెద్ద డేటా ప్రాసెసింగ్ టూల్స్ జోడిస్తే పెంచండి |

---

## దశ 3: నిర్ధారించి అమలు చేయండి

1. విజార్డ్ అమలు సారాంశాన్ని చూపిస్తుంది.
2. సమీక్షించి క్లిక్ చేయండి **Confirm and Deploy**.
3. VS Codeలో ప్రోగ్రెస్‌ను గమనించండి.

### అమలు సమయంలో జరిగేది

VS Codeలోని **Output** ప్యానెల్‌ను గమనించండి (డ్రాప్‌డౌన్‌లో "Microsoft Foundry"ని ఎంచుకోండి):

1. **Docker బిల్డ్** - మీ `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker పుష్** - ఇమేజ్‌ను ACRకు పుష్ చేస్తుంది (మొదటి అమలుకు 1-3 నిమిషాలు).

3. **ఏజెంట్ నమోదు** - Foundry హోస్ట్ చేసిన ఏజెంట్‌ను సృష్టించడానికి `agent.yaml` మెటాడేటాను ఉపయోగిస్తుంది. ఏజెంట్ పేరు `PersonalCareerCopilot`.

4. **కంటైనర్ ప్రారంభం** - Foundry నిర్వహించే ఇన్‌ఫ్రాస్ట్రక్చర్‌లో, సిస్టమ్ నిర్వహించే గుర్తింపుతో కంటైనర్ ప్రారంభమవుతుంది.

> **మొదటి అమలుకు ఎక్కువ సమయం పడుతుంది** (Docker అన్ని లేయర్‌లను పుష్ చేస్తుంది). తర్వాతి అమలుల్లో కాష్ చేసిన లేయర్‌లను తిరిగి ఉపయోగించడం వల్ల వేగంగా పూర్తవుతాయి.

### బహుళ-ఏజెంట్‌కు సంబంధించిన ప్రత్యేక గమనికలు

- **నాలుగు ఏజెంట్లూ ఒకే కంటైనర్‌లో ఉంటాయి.** Foundry ఒకే హోస్ట్ చేసిన ఏజెంట్‌ను చూస్తుంది. WorkflowBuilder గ్రాఫ్ అంతర్గతంగా రన్ అవుతుంది.
- **MCP కాల్‌లు అవుట్‌బౌండ్‌గా వెళ్తాయి.** దీనిని చేరుకోవడానికి కంటైనర్‌కు ఇంటర్నెట్ యాక్సెస్ అవసరం `https://learn.microsoft.com/api/mcp`. Foundry నిర్వహించే ఇన్‌ఫ్రాస్ట్రక్చర్‌లో ఇది డిఫాల్ట్‌గా అందుబాటులో ఉంటుంది.
- **[Managed Identity](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry స్వయంచాలకంగా సృష్టిస్తుంది **ప్రతి ఏజెంట్‌కు ప్రత్యేక Entra గుర్తింపును** ప్రతి Hosted agent కోసం అమలు సమయంలో. హోస్ట్ చేసిన వాతావరణంలో, `DefaultAzureCredential` ఇది స్వయంచాలకంగా ఈ ఏజెంట్ గుర్తింపుకు పరిష్కరించబడుతుంది - Managed Identityని చేతితో కాన్ఫిగర్ చేయాల్సిన అవసరం లేదు.

---

## దశ 4: అమలు స్థితిని ధృవీకరించండి

1. తెరవండి **Foundry Toolkit** సైడ్‌బార్‌ను (Activity Barలోని Foundry Toolkit చిహ్నాన్ని క్లిక్ చేయండి).
2. మీ ప్రాజెక్ట్ కింద ఉన్న **My Resources**, ను క్లిక్ చేయండి **Agents**, ఆపై ఎంచుకోండి **Hosted Agent** ట్యాబ్‌ను.
3. క్లిక్ చేయండి **PersonalCareerCopilot** (లేదా మీ ఏజెంట్ పేరు).
4. ఇది **Hosted agent playground** లో తెరుచుకుంటుంది **Details** ట్యాబ్. తనిఖీ చేయండి **Deployment Details** → **Status**:

![Details ట్యాబ్‌లో తెరిచిన Hosted agent playground; Deployment Detailsలో ఏజెంట్ స్థితి Runningగా కనిపిస్తోంది](../../../../../translated_images/te/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| స్థితి | అర్థం |
|--------|---------|
| **active** | ఏజెంట్ రన్ అవుతోంది, అభ్యర్థనలను స్వీకరించడానికి సిద్ధంగా ఉంది |
| **creating** | కంటైనర్ ప్రారంభమవుతోంది (30–60 సెకన్లు వేచి ఉండండి) |
| **failed** | కంటైనర్ ప్రారంభం కాలేదు (లాగ్‌లను తనిఖీ చేయండి - దిగువ చూడండి) |

> **గమనిక:** Details **ట్యాబ్‌లో** "Running" లేదా "Started" వంటి లేబుల్‌లు కనిపించవచ్చు; అంతర్లీన API స్థితి మాత్రం `active`/`creating`ను ఉపయోగిస్తుంది. ఈ రెండు ప్రదర్శనలూ ఒకే స్థితిని సూచిస్తాయి.

> **బహుళ-ఏజెంట్ ప్రారంభానికి ఎక్కువ సమయం పడుతుంది** ఎందుకంటే ప్రారంభ సమయంలో కంటైనర్ 4 ఏజెంట్ ఇన్‌స్టెన్స్‌లను సృష్టిస్తుంది; ఒకే ఏజెంట్‌తో పోలిస్తే ఇది ఎక్కువ సమయం తీసుకుంటుంది. `creating` 2 నిమిషాల వరకు పట్టడం సాధారణం.

---

## సాధారణ అమలు లోపాలు, పరిష్కారాలు

### లోపం 1: అనుమతి నిరాకరించబడింది - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**పరిష్కారం:** కేటాయించండి **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** పాత్రను (గతంలో దీనిని **Azure AI User**) అని పిలిచేవారు; **ప్రాజెక్ట్** స్థాయిలో. చూడండి [మాడ్యూల్ 8 - సమస్య పరిష్కారం](08-troubleshooting.md) దశలవారీ సూచనల కోసం.

### లోపం 2: Docker రన్ అవడం లేదు

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**పరిష్కారం:**
1. Docker Desktopను ప్రారంభించండి.
2. "Docker Desktop is running" అని కనిపించే వరకు వేచి ఉండండి.
3. ధృవీకరించండి: `docker info`
4. **Windows:** Docker Desktop సెట్టింగ్‌లలో WSL 2 బ్యాకెండ్ ప్రారంభించబడిందని నిర్ధారించండి.
5. మళ్లీ ప్రయత్నించండి.

### లోపం 3: Docker బిల్డ్ సమయంలో pip install విఫలమవుతుంది

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**పరిష్కారం:** ధృవీకరించండి `requirements.txt` సరిపోతుందో లేదో:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

బిల్డ్ ఇంకా విఫలమైతే, మీ Docker నెట్‌వర్క్ PyPIని బ్లాక్ చేస్తుండవచ్చు. తనిఖీ చేయండి `docker info` ప్రాక్సీ సెట్టింగ్‌ల కోసం.

### లోపం 4: హోస్ట్ చేసిన ఏజెంట్‌లో MCP టూల్ విఫలమవుతుంది

అమలు చేసిన తర్వాత Gap Analyzer Microsoft Learn URLలను రూపొందించడం ఆపివేస్తే:

**మూల కారణం:** నెట్‌వర్క్ విధానం కంటైనర్ నుంచి అవుట్‌బౌండ్ HTTPSను బ్లాక్ చేసి ఉండవచ్చు.

**పరిష్కారం:**
1. సాధారణంగా Foundry డిఫాల్ట్ కాన్ఫిగరేషన్‌లో ఇది సమస్య కాదు.
2. ఇది జరిగితే, Foundry ప్రాజెక్ట్ వర్చువల్ నెట్‌వర్క్‌లో అవుట్‌బౌండ్ HTTPSను బ్లాక్ చేసే NSG ఉందేమో తనిఖీ చేయండి.
3. MCP టూల్‌లో అంతర్నిర్మిత ఫాల్‌బ్యాక్ URLలు ఉన్నాయి; కాబట్టి ఏజెంట్ ఇప్పటికీ అవుట్‌పుట్‌ను రూపొందిస్తుంది (లైవ్ URLలు లేకుండానే).

---

### చెక్‌పాయింట్

- [ ] VS Codeలో అమలు కమాండ్ ఎలాంటి లోపాలు లేకుండా పూర్తయింది
- [ ] క్లిక్ చేసినప్పుడు ఏజెంట్ **Hosted Agent** ట్యాబ్‌లో కనిపిస్తుంది **Agents** Foundry Toolkit సైడ్‌బార్‌లోని మీ ప్రాజెక్ట్ కింద
- [ ] ఏజెంట్ పేరు `PersonalCareerCopilot` (లేదా మీరు ఎంచుకున్న పేరు)
- [ ] కంటైనర్ స్థితి **Started** లేదా **Running**
- [ ] (లోపాలు ఉంటే) మీరు లోపాన్ని గుర్తించి, పరిష్కారాన్ని అమలు చేసి, విజయవంతంగా మళ్లీ అమలు చేశారు

---

**మునుపటి:** [05 - స్థానికంగా పరీక్షించండి](05-test-locally.md) · **తదుపరి:** [07 - Playgroundలో ధృవీకరించండి →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**అస్వీకరణ**:
ఈ పత్రం AI అనువాద సేవ [Co-op Translator](https://github.com/Azure/co-op-translator) ఉపయోగించి అనువదించబడింది. మేము ఖచ్చితత్వానికి ప్రయత్నిస్తున్నప్పటికీ, ఆటోమేటెడ్ అనువాదాలు తప్పులు లేదా అసమగ్రతలను కలిగి ఉండవచ్చు. దాని స్వదేశ భాషలో ఉన్న అసలు పత్రాన్ని అధికారం కలిగిన మూలంగా పరిగణించాలి. కీలకమైన సమాచారం కోసం, ప్రొఫెషనల్ మానవ అనువాదాన్ని సిఫారసు చేస్తాము. ఈ అనువాదం ఉపయోగం వల్ల కలిగే ఏవైనా అపార్థాలు లేదా తప్పుదారులు కోసం మేము బాధ్యత వహించము.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->