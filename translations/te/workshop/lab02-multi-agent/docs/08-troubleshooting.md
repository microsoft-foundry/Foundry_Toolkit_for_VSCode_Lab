# మాడ్యూల్ 8 - సమస్యల పరిష్కారం

ఈ మాడ్యూల్‌లో బహుళ-ఏజెంట్ వర్క్‌ఫ్లోకు సంబంధించిన సాధారణ లోపాలు, పరిష్కారాలు, డీబగ్గింగ్ వ్యూహాలు ఉన్నాయి.

## ఏజెంట్ అవుట్‌పుట్ సమస్యలు

### GapAnalyzer “సరిపోలే నివేదిక ఇంకా నా వద్ద లేదు” అని చెబుతోంది

**లక్షణం:** GapAnalyzer ప్రతిస్పందనలో “Missing Skills” మరియు “Certification Gaps” ఉన్న సరిపోలే నివేదికను పేస్ట్ చేయమని అడుగుతుంది. మీరు రెజ్యూమ్ మరియు ఉద్యోగ వివరణ రెండింటినీ పంపినా ఇది జరుగుతుంది.

**కారణం:** JD Agent‌కు JD టెక్స్ట్ తదుపరి దశకు పంపబడలేదు. దీనితో `context_mode="last_agent"`, `resume_executor` వినియోగదారు అసలు సందేశాన్ని చూసే ఏకైక ఎగ్జిక్యూటర్. ఒకవేళ `RESUME_PARSER_INSTRUCTIONS` దాని అవుట్‌పుట్‌లో JD టెక్స్ట్‌ను చేర్చకపోతే, JD Agent‌కు విశ్లేషించడానికి JD ఉండదు, MatchingAgent సరిపోలిక స్కోర్‌ను లెక్కించలేదు, GapAnalyzer‌కు అర్థంలేని ఇన్‌పుట్ అందుతుంది.

**నిర్ధారణ:**

సర్వర్ లాగ్‌లలో MatchingAgent span కోసం చూడండి. అందులో ఇది ఉంటే:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
ఫార్వర్డ్ చేయడం లేదు లేదా సరిగా పనిచేయడం లేదు.

**పరిష్కారం:** దీనిని నిర్ధారించండి: `RESUME_PARSER_INSTRUCTIONS` లోని `main.py` ఒక `[JOB DESCRIPTION PASS-THROUGH]` విభాగం, ఈ నియమం ఉన్నాయి:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
ఇది కూడా నిర్ధారించండి: `JOB_DESCRIPTION_INSTRUCTIONS` లో `[PARSED RESUME PASS-THROUGH]` రీలే నియమం ఉంది:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
ఈ సూచనల బ్లాక్‌లలో ఏదైనా scaffold wizard నుంచి వచ్చిన నమూనా మాత్రమే అయితే, దాన్ని పూర్తి వెర్షన్‌తో భర్తీ చేయండి: [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent “సరిపోలిక స్కోర్‌ను లెక్కించలేను - JD అందించలేదు” అని చూపుతోంది

ఇది పైన పేర్కొన్న అదే మూల కారణం. MatchingAgent‌కు JD Agent అవుట్‌పుట్ అందింది, కానీ `[PARSED RESUME PASS-THROUGH]` విభాగం లేదు లేదా ఖాళీగా ఉంది, అందువల్ల రెండు ప్రొఫైళ్లను పోల్చలేకపోయింది. వీటిని నిర్ధారించండి:
1. `JOB_DESCRIPTION_INSTRUCTIONS` రీలే నియమం ఉందని నిర్ధారిస్తుంది: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` ఏజెంట్‌కు వెతకమని చెబుతుంది `[JD REQUIREMENTS]` మరియు `[PARSED RESUME PASS-THROUGH]` విభాగాల కోసం.

రెండు సూచనల బ్లాక్‌లనూ పూర్తి వెర్షన్‌లతో భర్తీ చేయండి: [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### ప్రతిస్పందన రెండుసార్లు కనిపిస్తోంది

**లక్షణం:** GapAnalyzer అవుట్‌పుట్ (లేదా మొత్తం పైప్‌లైన్ అవుట్‌పుట్) Agent Inspector ప్రతిస్పందనలో రెండుసార్లు కనిపిస్తోంది.

**కారణం:** `WorkflowBuilder` ఇన్‌కమింగ్ ఎడ్జ్‌లకు OR-సెమాంటిక్స్‌ను ఉపయోగిస్తుంది - దిగువ ఎగ్జిక్యూటర్, **ఏదైనా** ముందస్తు దశ పూర్తయిన వెంటనే అమలవుతుంది. ఒకవేళ `matching_executor` కు రెండు ఇన్‌కమింగ్ ఎడ్జ్‌లు ఉంటే (ఒకటి `resume_executor` నుంచి, మరొకటి `jd_executor`)నుంచి వస్తే, అది రెండుసార్లు అమలవుతుంది: ఒకసారి ResumeParser పూర్తయ్యాక, మళ్లీ JD Agent పూర్తయ్యాక. అప్పుడు GapAnalyzer కూడా రెండుసార్లు అమలవుతుంది.

**పరిష్కారం:** ఇది నిర్ధారించండి: `WorkflowBuilder` గ్రాఫ్‌లో ఫ్యాన్-ఇన్ లేకుండా, ఖచ్చితంగా వరుస క్రమంలో సాగే పైప్‌లైన్ ఉండాలి:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

అనవసరమైన `.add_edge(resume_executor, matching_executor)` లైన్ ఉంటే, దాన్ని తొలగించండి. JD Agent అవుట్‌పుట్‌లోని `[PARSED RESUME PASS-THROUGH]` రీలే ఇప్పటికే MatchingAgent‌కు రెజ్యూమ్‌ను అందుబాటులో ఉంచుతుంది.

---

## పర్యావరణం మరియు కాన్ఫిగరేషన్ సమస్యలు

### లేని లేదా తప్పు `.env` విలువలు

ఈ `.env` ఫైల్ తప్పనిసరిగా `PersonalCareerCopilot/` డైరెక్టరీలో ఉండాలి (అదే స్థాయిలో `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

ఆశించిన `.env` కంటెంట్:

**మార్గం A - Foundry క్లౌడ్:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**మార్గం B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> రెండు మార్గాలూ `FOUNDRY_PROJECT_ENDPOINT`ను ఉపయోగిస్తాయి. విలువలో తేడా ఉంది: క్లౌడ్‌లో `https://` Foundry ఎండ్‌పాయింట్‌ను ఉపయోగిస్తే, లోకల్‌లో `http://localhost:5273/v1`ను ఉపయోగించండి `foundry model list` మార్గం B కోసం ఖచ్చితమైన మోడల్ అలియాస్‌ను నిర్ధారించడానికి.

> **మీ `FOUNDRY_PROJECT_ENDPOINT`:** 
- ను కనుగొనడం **Foundry Toolkit** VS Code‌లోని సైడ్‌బార్‌ను తెరవండి → మీ ప్రాజెక్ట్‌పై కుడి-క్లిక్ చేయండి → **ప్రాజెక్ట్ ఎండ్‌పాయింట్‌ను కాపీ చేయండి**. 
- లేదా దీనికి వెళ్లండి [Azure Portal](https://portal.azure.com) → మీ Foundry ప్రాజెక్ట్ → **అవలోకనం** → **ప్రాజెక్ట్ ఎండ్‌పాయింట్**.

> **మీ `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** ను కనుగొనడం: Foundry Toolkit సైడ్‌బార్‌లో, మీ ప్రాజెక్ట్‌ను విస్తరించండి → **మోడల్‌లు** → అమలు చేసిన మీ మోడల్ పేరును కనుగొనండి (ఉదా., `gpt-4.1-mini`).

### పర్యావరణ వేరియబుల్ ప్రాధాన్యత క్రమం

`main.py` ఉపయోగిస్తుంది `load_dotenv(override=True)`, అంటే:

| ప్రాధాన్యత | మూలం | రెండూ సెట్ చేసినప్పుడు ఏది వర్తిస్తుంది? |
|----------|--------|------------------------|
| 1 (అత్యధిక) | `.env` ఫైల్ | అవును |
| 2 | షెల్ / కంటైనర్ పర్యావరణ వేరియబుల్ | అదే కీ `.env` |

లోకల్ డెవలప్‌మెంట్‌లో ఇది `.env` ప్రామాణిక మూలంగా (సవరణలు `.env` రన్‌లను వెంటనే ప్రభావితం చేస్తాయి). హోస్ట్ చేసిన డిప్లాయ్‌మెంట్‌లో Foundry కంటైనర్ స్థాయిలో పర్యావరణ వేరియబుల్‌లను చొప్పిస్తుంది; ఈ ల్యాబ్ సెటప్‌లో `.env` అమలు చేసిన ఇమేజ్‌లో భాగం కానందున, చొప్పించిన కంటైనర్ విలువలే ఉపయోగించబడతాయి.

---

## వెర్షన్ అనుకూలత

### ప్యాకేజీ వెర్షన్ పట్టిక

బహుళ-ఏజెంట్ వర్క్‌ఫ్లోకు నిర్దిష్ట ప్యాకేజీ వెర్షన్‌లు అవసరం. సరిపోని వెర్షన్‌ల వల్ల రన్‌టైమ్ లోపాలు వస్తాయి.

| ప్యాకేజీ | అవసరమైన వెర్షన్ | తనిఖీ ఆదేశం |
|---------|-----------------|---------------|
| `agent-framework-foundry` | తాజా | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | తాజా | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | తాజా | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### సాధారణ వెర్షన్ లోపాలు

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

### అన్ని వెర్షన్‌లను ఒకేసారి నిర్ధారించండి

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

ఆశించిన అవుట్‌పుట్:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## డిప్లాయ్‌మెంట్ సమస్యలు

### డిప్లాయ్‌మెంట్ తర్వాత కంటైనర్ ప్రారంభం కావడం లేదు

1. **కంటైనర్ లాగ్‌లను తనిఖీ చేయండి:**
   - తెరవండి **Foundry Toolkit** సైడ్‌బార్ → మీ ప్రాజెక్ట్ కింద, క్లిక్ చేయండి **ఏజెంట్‌లు** → **హోస్ట్ చేసిన ఏజెంట్** ట్యాబ్ → మీ ఏజెంట్‌పై క్లిక్ చేయండి. ఇక్కడ **స్థితిని** లో తనిఖీ చేయండి **వివరాలు** ట్యాబ్, ఆపై తెరవండి **ప్లేగ్రౌండ్** ట్యాబ్, అలాగే **లాగ్‌లు** ట్యాబ్‌ను **సెషన్ వివరాలు** ప్యానెల్‌లో ఉపయోగించి కంటైనర్ అవుట్‌పుట్‌ను చూడండి.
   - Python స్టాక్ ట్రేస్‌లు లేదా మాడ్యూల్‌లు లేవనే లోపాల కోసం చూడండి.

2. **సాధారణ కంటైనర్ ప్రారంభ వైఫల్యాలు:**

   | లాగ్‌లలోని లోపం | కారణం | పరిష్కారం |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` ప్యాకేజీ లేదు | ప్యాకేజీని జోడించి, మళ్లీ డిప్లాయ్ చేయండి |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` లేదా `.env` పర్యావరణ వేరియబుల్‌లు సెట్ కాలేదు | నవీకరించండి `agent.yaml` → `environment_variables` విభాగం (హోస్ట్ చేసిన) లేదా `.env` (లోకల్) |
   | `azure.identity.CredentialUnavailableError` | Managed Identity కాన్ఫిగర్ చేయబడలేదు | Foundry దీన్ని ఆటోమేటిక్‌గా సెట్ చేస్తుంది - ఎక్స్‌టెన్షన్ ద్వారా డిప్లాయ్ చేస్తున్నారని నిర్ధారించండి |
   | `OSError: port 8088 already in use` | Dockerfile‌లో తప్పు పోర్ట్ లేదా పోర్ట్ ఘర్షణ | నిర్ధారించండి `EXPOSE 8088` Dockerfile‌లో, అలాగే `CMD ["python", "main.py"]` |
   | కంటైనర్ కోడ్ 1తో నిష్క్రమిస్తోంది | లో హ్యాండిల్ చేయని మినహాయింపు `main()` | ముందుగా లోకల్‌గా పరీక్షించండి ([మాడ్యూల్ 5](05-test-locally.md)) డిప్లాయ్ చేయడానికి ముందు లోపాలను గుర్తించడానికి |

3. **పరిష్కరించిన తర్వాత మళ్లీ డిప్లాయ్ చేయండి:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: హోస్ట్ చేసిన ఏజెంట్‌ను డిప్లాయ్ చేయండి** → అదే ఏజెంట్‌ను ఎంచుకోండి → కొత్త వెర్షన్‌ను డిప్లాయ్ చేయండి.

### డిప్లాయ్‌మెంట్‌కు చాలా సమయం పడుతోంది

ప్రారంభ సమయంలో 4 ఏజెంట్ ఇన్‌స్టెన్స్‌లను సృష్టిస్తాయి కాబట్టి బహుళ-ఏజెంట్ కంటైనర్‌లు ప్రారంభం కావడానికి ఎక్కువ సమయం పడుతుంది. సాధారణ ప్రారంభ సమయాలు:

| దశ | ఆశించిన వ్యవధి |
|-------|------------------|
| కంటైనర్ ఇమేజ్ బిల్డ్ | 1-3 నిమిషాలు |
| ACRకు ఇమేజ్‌ను పుష్ చేయడం | 30-60 సెకన్లు |
| కంటైనర్ ప్రారంభం (ఒకే ఏజెంట్) | 15-30 సెకన్లు |
| కంటైనర్ ప్రారంభం (బహుళ-ఏజెంట్) | 30-120 సెకన్లు |
| ప్లేగ్రౌండ్‌లో ఏజెంట్ అందుబాటులోకి రావడం | “Started” అయిన తర్వాత 1-2 నిమిషాలు |

> “Pending” స్థితి 5 నిమిషాలకు మించి కొనసాగితే, లోపాల కోసం కంటైనర్ లాగ్‌లను తనిఖీ చేయండి.

---

## RBAC మరియు అనుమతి సమస్యలు

### `403 Forbidden` లేదా `AuthorizationFailed`

మీ Foundry ప్రాజెక్ట్‌లో మీకు ఈ పాత్ర అవసరం: **[Foundry User](https://aka.ms/foundry-ext-project-role)** పాత్ర (గతంలో దీనికి పేరు **Azure AI User** - పాత్ర ID మారలేదు):

1. వెళ్లండి [Azure Portal](https://portal.azure.com) → మీ Foundry **ప్రాజెక్ట్** వనరుకు.
2. క్లిక్ చేయండి **యాక్సెస్ నియంత్రణ (IAM)** → **పాత్ర కేటాయింపులు**.
3. మీ పేరును వెతకండి → నిర్ధారించండి **Foundry User** (లేదా పాత లేబుల్ **Azure AI User**) జాబితాలో ఉందని.
4. లేకపోతే: **జోడించండి** → **పాత్ర కేటాయింపును జోడించండి** → వెతకండి **Foundry User** → మీ ఖాతాకు కేటాయించండి.

వివరాల కోసం చూడండి [Microsoft Foundry కోసం RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) డాక్యుమెంటేషన్.

### మోడల్ డిప్లాయ్‌మెంట్‌ను యాక్సెస్ చేయలేరు

ఏజెంట్ మోడల్‌కు సంబంధించిన లోపాలను చూపిస్తే:

1. మోడల్ డిప్లాయ్ చేయబడిందో నిర్ధారించండి: Foundry సైడ్‌బార్ → ప్రాజెక్ట్‌ను విస్తరించండి → **మోడల్‌లు** → దీని కోసం తనిఖీ చేయండి `gpt-4.1-mini` (లేదా మీ మోడల్) ఈ స్థితితో **విజయవంతమైంది**.
2. డిప్లాయ్‌మెంట్ పేరు సరిపోతుందో నిర్ధారించండి: పోల్చండి `AZURE_AI_MODEL_DEPLOYMENT_NAME` లోని `.env` (లేదా `agent.yaml`) సైడ్‌బార్‌లోని వాస్తవ డిప్లాయ్‌మెంట్ పేరుతో.
3. డిప్లాయ్‌మెంట్ గడువు ముగిసినట్లయితే (ఉచిత శ్రేణి): మళ్లీ డిప్లాయ్ చేయండి [మోడల్ కేటలాగ్](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: మోడల్ కేటలాగ్‌ను తెరవండి**).

---

## Foundry Local సమస్యలు (మార్గం B)

### Foundry Local సర్వీస్ అమలులో లేదు

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| లక్షణం | కారణం | పరిష్కారం |
|---------|-------|-----|
| హెల్త్ చెక్‌లో ఇది వస్తుంది `503` | సర్వీస్ ప్రారంభం కాలేదు | `foundry local start` లేదా క్లిక్ చేయండి **ప్రారంభించు** Foundry Toolkit సైడ్‌బార్‌లో |
| హెల్త్ చెక్ సమయం ముగుస్తోంది | మోడల్ ఇంకా లోడ్ అవుతోంది | ప్రారంభించిన తర్వాత 30–60 సెకన్లు వేచి ఉండండి; పెద్ద మోడల్‌లకు ఎక్కువ సమయం పడుతుంది |
| `StatusCode: 404` లో `/v1/health` | తప్పు పోర్ట్ | డిఫాల్ట్ `5273`. నిజమైన పోర్ట్ కోసం తనిఖీ చేయండి `foundry local status` లో |
| వనరులు సరిపోవడం లేదు | Foundry Local‌కు అవసరం ~4 GB ఖాళీ RAM | ఇతర అప్లికేషన్‌లను మూసివేయండి |
| మోడల్ డౌన్‌లోడ్ విఫలమవుతోంది | డిస్క్ స్థలం తక్కువ | మోడల్‌లు 2–8 GB ఉంటాయి. స్థలాన్ని ఖాళీ చేసి, ఆపై `foundry model pull <name>` |

### మోడల్ పేరు సరిపోలడం లేదు

```powershell
# List downloaded models and their exact aliases
foundry model list
```

సెట్ చేయండి `AZURE_AI_MODEL_DEPLOYMENT_NAME` లో `.env` చూపిన ఖచ్చితమైన అలియాస్‌కు (ఉదా., `phi-4-mini`, దీనికి బదులుగా `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` లోకల్ రన్‌లో (మార్గం B)

ల్యాబ్‌లోని `main.py` ఉపయోగిస్తుంది `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`. ఈ వేరియబుల్ స్థానిక సర్వీస్‌ను సూచించేలా Foundry Local‌కు అవసరం - **కాదు** `AZURE_AI_PROJECT_ENDPOINT`. మీ `.env` లో ఇది ఉందని నిర్ధారించండి:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP టూల్ ఇప్పటికీ అవుట్‌బౌండ్ కాల్ చేస్తోంది (మార్గం B)

ఇది ఆశించిన ప్రవర్తనే. `search_microsoft_learn_for_plan` టూల్ అభ్యాస వనరులను పొందుతుంది `https://learn.microsoft.com/api/mcp`. **నైపుణ్య పేరు ప్రశ్న మాత్రమే** నెట్‌వర్క్ ద్వారా వెళుతుంది - రెజ్యూమ్ మరియు JD టెక్స్ట్ పూర్తిగా మీ పరికరంలోనే ప్రాసెస్ చేయబడతాయి, ఎప్పుడూ ప్రసారం కావు. పూర్తిగా ఆఫ్‌లైన్ ఆపరేషన్ అవసరమైతే, టూల్‌లో ఒక `try/except` ఫాల్‌బ్యాక్‌ను జోడించండి; అది స్థిరమైన `learn.microsoft.com` ఎండ్‌పాయింట్ అందుబాటులో లేనప్పుడు URLను అందిస్తుంది.

---

## సహాయం పొందడం

పైన పేర్కొన్న పరిష్కారాలను ప్రయత్నించినా సమస్య పరిష్కారం కాకపోతే:

1. **సర్వర్ లాగ్‌లను తనిఖీ చేయండి** - చాలా లోపాల వల్ల టెర్మినల్‌లో Python స్టాక్ ట్రేస్ వస్తుంది. పూర్తి ట్రేస్‌బ్యాక్‌ను చదవండి.
2. **లోప సందేశాన్ని వెతకండి** - లోపం వచనాన్ని కాపీ చేసి, ఇక్కడ వెతకండి [Foundry Agent Service కోసం Microsoft Q&A](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **సమస్యను నివేదించండి** - ఇక్కడ సమస్యను నివేదించండి [వర్క్‌షాప్ రిపాజిటరీ](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) తో పాటు:
   - లోప సందేశం లేదా స్క్రీన్‌షాట్
   - మీ ప్యాకేజీ వెర్షన్‌లు (`pip list | Select-String "agent-framework"`)
   - మీ Python వెర్షన్ (`python --version`)
   - సమస్య లోకల్‌గా ఉందా లేదా డిప్లాయ్‌మెంట్ తర్వాత వచ్చిందా

---

### తనిఖీ స్థానం

- [ ] వీటిని తనిఖీ చేయడం, పరిష్కరించడం మీకు తెలుసు `.env` కాన్ఫిగరేషన్ సమస్యలు
- [ ] ప్యాకేజీ వెర్షన్‌లు అవసరమైన పట్టికతో సరిపోతున్నాయో నిర్ధారించగలరు
- [ ] డిప్లాయ్‌మెంట్ వైఫల్యాల కోసం కంటైనర్ లాగ్‌లను ఎలా తనిఖీ చేయాలో మీకు తెలుసు
- [ ] Azure Portal‌లో RBAC పాత్రలను నిర్ధారించగలరు

---

**మునుపటి:** [07 - ప్లేగ్రౌండ్‌లో నిర్ధారించండి](07-verify-in-playground.md) · **తదుపరి:** [09 - సారాంశం →](09-summary.md) · **హోమ్:** [ల్యాబ్ 02 README](../README.md) · [వర్క్‌షాప్ హోమ్](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**అస్వీకరణ**:
ఈ పత్రం AI అనువాద సేవ [Co-op Translator](https://github.com/Azure/co-op-translator) ఉపయోగించి అనువదించబడింది. మేము ఖచ్చితత్వానికి ప్రయత్నిస్తున్నప్పటికీ, ఆటోమేటెడ్ అనువాదాలు తప్పులు లేదా అసమగ్రతలను కలిగి ఉండవచ్చు. దాని స్వదేశ భాషలో ఉన్న అసలు పత్రాన్ని అధికారం కలిగిన మూలంగా పరిగణించాలి. కీలకమైన సమాచారం కోసం, ప్రొఫెషనల్ మానవ అనువాదాన్ని సిఫారసు చేస్తాము. ఈ అనువాదం ఉపయోగం వల్ల కలిగే ఏవైనా అపార్థాలు లేదా తప్పుదారులు కోసం మేము బాధ్యత వహించము.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->