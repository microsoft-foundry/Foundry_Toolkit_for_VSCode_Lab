# మాడ్యూల్ 2 - మల్టీ-ఏజెంట్ ప్రాజెక్ట్‌కు ప్రాథమిక నిర్మాణం సృష్టించండి

⏱️ ~5 నిమిషాలు

ఈ మాడ్యూల్‌లో, మీరు [VS Code కోసం Foundry Toolkit](https://aka.ms/foundrytk) ను ఉపయోగించి **మల్టీ-ఏజెంట్ ప్రాజెక్ట్‌కు ప్రాథమిక నిర్మాణాన్ని సృష్టిస్తారు**. విజార్డ్ రూపొందించేది `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`తో పాటు VS Code డీబగ్ కాన్ఫిగరేషన్‌ను కూడా — కాబట్టి మాడ్యూల్ 3లోని 4-ఏజెంట్ వర్క్‌ఫ్లోను అనుసంధానించడంపై మీరు దృష్టి పెట్టవచ్చు.

> **ముఖ్య భావన:** ప్రాథమిక నిర్మాణం అనేది ఒక ఏజెంట్‌తో పనిచేసే నమూనా. ప్లేస్‌హోల్డర్ లాజిక్‌ను మీరు `WorkflowBuilder` మాడ్యూల్ 3లోని గ్రాఫ్‌తో భర్తీ చేస్తారు. మొదటి నుంచి బాయిలర్‌ప్లేట్ కోడ్ రాయాల్సిన అవసరం లేదు.

> **రిఫరెన్స్ అమలు:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) పూర్తిగా పనిచేసే ఉదాహరణ. పని చేస్తూ ఉండగా మీ పనితో పోల్చుకోవడానికి దీన్ని ఉపయోగించండి.

### ప్రాథమిక నిర్మాణం సృష్టించే విజార్డ్ క్రమం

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

## దశ 1: Create Hosted Agent విజార్డ్‌ను తెరవండి

1. నొక్కండి `Ctrl+Shift+P` తెరవడానికి **కమాండ్ పాలెట్**.
2. టైప్ చేయండి: **Foundry Toolkit: Create new Hosted Agent** ఎంచుకోండి.
3. విజార్డ్ ఈ ట్యాబ్‌లో తెరుచుకుంటుంది: **ఏజెంట్ వివరాలు** ట్యాబ్.

> **ప్రత్యామ్నాయంగా:** క్లిక్ చేయండి **Foundry Toolkit** Activity Barలోని చిహ్నం → పక్కన ఉన్న చిహ్నంపై క్లిక్ చేయండి **+** దాని పక్కన ఉన్న **హోస్ట్ చేసిన ఏజెంట్లు** → **కొత్త హోస్ట్ చేసిన ఏజెంట్‌ను సృష్టించండి**.

---

## దశ 2: సెట్టింగ్‌లను ఎంచుకోండి

![నమూనా నుంచి హోస్ట్ చేసిన ఏజెంట్‌ను సృష్టించండి - Workflows టెంప్లేట్ ఎంచుకున్న Agent Details ట్యాబ్](../../../../../translated_images/te/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. ఎడమవైపు నావిగేషన్‌లోని/ఎంపికల విభాగంలో, కింది వాటిని ఎంచుకోండి:

| మెను | ఎంపిక | గమనికలు |
|--------|-----------|-------|
| **భాష** | Python | C# (.NET) కూడా మద్దతు ఉంది |
| **ఫ్రేమ్‌వర్క్** | Agent Framework | అందిస్తుంది `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **API రకం** | Response API | `POST /responses` - ప్లాట్‌ఫారమ్ నిర్వహించే చరిత్ర, స్ట్రీమింగ్‌కు మద్దతు |
| **టెంప్లేట్** | **Workflows** | అభ్యర్థనలను అనేక ఏజెంట్ల ద్వారా వరుసగా ప్రాసెస్ చేస్తుంది |

2. ఎంచుకున్న తర్వాత, క్లిక్ చేయండి **తదుపరి**

![నమూనా నుంచి హోస్ట్ చేసిన ఏజెంట్‌ను సృష్టించండి - ఫోల్డర్ పేరుగా PersonalCareerCopilot చూపుతున్న Create ట్యాబ్](../../../../../translated_images/te/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. తదుపరి విండోలో, కింది వాటిని ఎంచుకోండి:

| మెను | ఎంపిక | గమనికలు |
|--------|-----------|-------|
| **వర్క్‌స్పేస్ ఫోల్డర్** | లక్ష్య ఫోల్డర్‌కు బ్రౌజ్ చేయండి | ఉదా., `workshop/lab02-multi-agent/` ఈ రెపోలో |
| **ఏజెంట్ పేరు** | `PersonalCareerCopilot` | ఇది ప్రాజెక్ట్ డైరెక్టరీ పేరుగా మారుతుంది |
| **మోడల్ డిప్లాయ్‌మెంట్** | మీరు డిప్లాయ్ చేసిన మోడల్‌ను ఎంచుకోండి | ఉదా., `gpt-4.1-mini` ల్యాబ్ 01 నుంచి |

4. క్లిక్ చేయండి **సృష్టించు** ప్రాజెక్ట్ ప్రాథమిక నిర్మాణాన్ని సృష్టించడానికి. VS Code ఫైళ్లను రూపొందించి ఫోల్డర్‌ను తెరుస్తుంది.

> **చిట్కా:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) మల్టీ-ఏజెంట్ అభివృద్ధికి వేగం, నాణ్యత మధ్య మంచి సమతుల్యతను అందిస్తుంది.

---

## దశ 3: రూపొందించిన ప్రాజెక్ట్‌ను పరిశీలించండి

ప్రాథమిక నిర్మాణం పూర్తయ్యాక, Explorerలో ఈ ఫైళ్లు కనిపిస్తున్నాయో లేదో నిర్ధారించండి (`Ctrl+Shift+E`):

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

> **ముఖ్యమైనది:** ప్రాథమిక నిర్మాణం సృష్టించిన ఈ ఫోల్డర్‌ను VS Codeలో నేరుగా తెరవండి, తద్వారా `.vscode/launch.json` మరియు `tasks.json` F5 డీబగ్గింగ్ కోసం సరిగ్గా వర్తిస్తాయి.

### ముఖ్యమైన ఫైళ్ల వివరణ

| ఫైల్ | ఉద్దేశం |
|------|---------|
| `agent.yaml` | ప్రకటిస్తుంది `kind: hosted`, env varsను మ్యాప్ చేస్తుంది, `/responses` ప్రోటోకాల్‌ను నిర్వచిస్తుంది |
| `main.py` | నమూనాలో: ఒక `FoundryChatClient` → `Agent` → `ResponsesHostServer`. దీన్ని మీరు 4 ఏజెంట్లు + `WorkflowBuilder` తో మాడ్యూల్ 3లో భర్తీ చేస్తారు |
| `Dockerfile` | `python:3.12-slim`, ఇన్‌స్టాల్ చేస్తుంది `requirements.txt`, పోర్ట్ 8088ను అందుబాటులో ఉంచుతుంది, అమలు చేస్తుంది `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **రిఫరెన్స్:** చూడండి [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) మరియు [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) పూర్తిగా రూపొందించిన కంటెంట్ కోసం.

---

### ✅ తనిఖీ దశ

- [ ] విజార్డ్ ద్వారా ప్రాథమిక నిర్మాణం సృష్టించబడింది - కొత్త ప్రాజెక్ట్ ఫోల్డర్ Explorerలో కనిపిస్తోంది
- [ ] అవసరమైన అన్ని ఫైళ్లు ఉన్నాయి: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` ఇందులో `kind: hosted` ఉన్నాయని చూపిస్తుంది `protocol: responses`
- [ ] `main.py` దిగుమతి చేస్తుంది `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] ప్రాథమిక నిర్మాణం సృష్టించిన ఫోల్డర్ VS Code వర్క్‌స్పేస్ రూట్‌గా తెరిచి ఉంది
- [ ] మీకు అర్థమైంది `main.py` ఒక నమూనా మాత్రమే — `WorkflowBuilder` మాడ్యూల్ 3లో జోడించబడుతుంది

---

**మునుపటి:** [01 - మల్టీ-ఏజెంట్ నిర్మాణాన్ని అర్థం చేసుకోండి](01-understand-multi-agent.md) · **తదుపరి:** [03 - ఏజెంట్లు & ఎన్విరాన్‌మెంట్‌ను కాన్ఫిగర్ చేయండి →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**అస్వీకరణ**:
ఈ పత్రం AI అనువాద సేవ [Co-op Translator](https://github.com/Azure/co-op-translator) ఉపయోగించి అనువదించబడింది. మేము ఖచ్చితత్వానికి ప్రయత్నిస్తున్నప్పటికీ, ఆటోమేటెడ్ అనువాదాలు తప్పులు లేదా అసమగ్రతలను కలిగి ఉండవచ్చు. దాని స్వదేశ భాషలో ఉన్న అసలు పత్రాన్ని అధికారం కలిగిన మూలంగా పరిగణించాలి. కీలకమైన సమాచారం కోసం, ప్రొఫెషనల్ మానవ అనువాదాన్ని సిఫారసు చేస్తాము. ఈ అనువాదం ఉపయోగం వల్ల కలిగే ఏవైనా అపార్థాలు లేదా తప్పుదారులు కోసం మేము బాధ్యత వహించము.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->