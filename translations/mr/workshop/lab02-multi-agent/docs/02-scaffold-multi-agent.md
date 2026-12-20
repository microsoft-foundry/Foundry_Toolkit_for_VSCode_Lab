# मॉड्यूल 2 - बहु-एजंट प्रकल्पाची पायाभरणी करा

⏱️ ~5 मिनिटे

या मॉड्यूलमध्ये, तुम्ही [Foundry Toolkit for VS Code](https://aka.ms/foundrytk) वापरून **बहु-एजंट प्रकल्पाची पायाभरणी करता**. विझार्ड तयार करतो `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`, तसेच VS Code डीबग कॉन्फिगरेशनही तयार करतो — त्यामुळे मॉड्यूल 3 मध्ये 4-एजंट वर्कफ्लो जोडण्यावर तुम्ही लक्ष केंद्रित करू शकता.

> **मुख्य संकल्पना:** या पायाभूत प्रकल्पात एका एजंटसह कार्यरत नमुना दिला आहे. प्लेसहोल्डर लॉजिकऐवजी तुम्ही `WorkflowBuilder` मॉड्यूल 3 मधील ग्राफ वापरता. सुरुवातीपासून बॉयलरप्लेट कोड लिहिण्याची गरज नाही.

> **संदर्भ अंमलबजावणी:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) हे संपूर्णपणे कार्यरत उदाहरण आहे. काम करताना त्याच्याशी तुमच्या कामाची तुलना करा.

### पायाभरणी विझार्डची प्रक्रिया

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

## पायरी 1: Create Hosted Agent विझार्ड उघडा

1. दाबा `Ctrl+Shift+P` उघडण्यासाठी **Command Palette**.
2. टाइप करा: **Foundry Toolkit: Create new Hosted Agent** आणि तो निवडा.
3. विझार्ड या टॅबवर उघडतो: **Agent Details** .

> **पर्यायी पद्धत:** क्लिक करा **Foundry Toolkit** Activity Bar मधील आयकॉन → बाजूच्या आयकॉनवर क्लिक करा **+** च्या शेजारी **Hosted Agents** → **Create New Hosted Agent**.

---

## पायरी 2: सेटिंग्ज निवडा

![नमुन्यातून Hosted Agent तयार करा — Workflows टेम्पलेट निवडलेला Agent Details टॅब](../../../../../translated_images/mr/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. डाव्या बाजूच्या नेव्हिगेशनमधील/पर्याय विभागात खालील निवडा:

| मेनू | निवड | टिपा |
|--------|-----------|-------|
| **भाषा** | Python | C# (.NET) यालाही समर्थन आहे |
| **फ्रेमवर्क** | Agent Framework | पुरवतो `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **API प्रकार** | Response API | `POST /responses` - प्लॅटफॉर्म-व्यवस्थापित इतिहास, स्ट्रीमिंगसाठी समर्थन |
| **टेम्पलेट** | **Workflows** | विनंत्यांवर क्रमाने अनेक एजंटद्वारे प्रक्रिया करतो |

2. निवडल्यानंतर, क्लिक करा **Next**

![नमुन्यातून Hosted Agent तयार करा — Create टॅबमध्ये फोल्डरचे नाव PersonalCareerCopilot दिसत आहे](../../../../../translated_images/mr/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. पुढील विंडोमध्ये, खालील निवडा:

| मेनू | निवड | टिपा |
|--------|-----------|-------|
| **वर्कस्पेस फोल्डर** | लक्ष्य फोल्डर ब्राउझ करा | उदा., `workshop/lab02-multi-agent/` या रेपोमध्ये |
| **एजंटचे नाव** | `PersonalCareerCopilot` | हे प्रकल्पाच्या डिरेक्टरीचे नाव बनेल |
| **मॉडेल डिप्लॉयमेंट** | तुमचे डिप्लॉय केलेले मॉडेल निवडा | उदा., `gpt-4.1-mini` Lab 01 मधून |

4. क्लिक करा **Create** प्रकल्पाची पायाभरणी करण्यासाठी. VS Code फाइल्स तयार करून फोल्डर उघडते.

> **टीप:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) बहु-एजंट विकासासाठी वेग आणि गुणवत्ता यांचा चांगला समतोल साधते.

---

## पायरी 3: तयार झालेल्या प्रकल्पाची तपासणी करा

पायाभरणी पूर्ण झाल्यावर, Explorer मध्ये या फाइल्स दिसत असल्याची खात्री करा (`Ctrl+Shift+E`):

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

> **महत्त्वाचे:** पायाभरणी केलेले हे फोल्डर थेट VS Code मध्ये उघडा, जेणेकरून `.vscode/launch.json` आणि `tasks.json` F5 डीबगिंगसाठी योग्यरीत्या लागू होतील.

### महत्त्वाच्या फाइल्सची माहिती

| फाइल | उद्देश |
|------|---------|
| `agent.yaml` | घोषित करते `kind: hosted`, env vars मॅप करते, आणि `/responses` प्रोटोकॉल परिभाषित करते |
| `main.py` | नमुना: एक `FoundryChatClient` → `Agent` → `ResponsesHostServer`. मॉड्यूल 3 मध्ये तुम्ही याऐवजी 4 एजंट + `WorkflowBuilder` वापरता |
| `Dockerfile` | `python:3.12-slim`, इंस्टॉल करते `requirements.txt`, पोर्ट 8088 उघड करते, चालवते `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **संदर्भ:** पहा [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) आणि [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) संपूर्ण तयार केलेल्या मजकुरासाठी.

---

### ✅ तपासणी टप्पा

- [ ] विझार्डद्वारे पायाभरणी पूर्ण — Explorer मध्ये नवीन प्रकल्प फोल्डर दिसत आहे
- [ ] अपेक्षित सर्व फाइल्स उपस्थित आहेत: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` दाखवते `kind: hosted` आणि `protocol: responses`
- [ ] `main.py` इम्पोर्ट करते `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] पायाभरणी केलेले फोल्डर VS Code वर्कस्पेसचे मूळ म्हणून उघडले आहे
- [ ] तुम्हाला समजले आहे की `main.py` हा नमुना आहे — `WorkflowBuilder` मॉड्यूल 3 मध्ये जोडले जाते

---

**मागील:** [01 - बहु-एजंट आर्किटेक्चर समजून घ्या](01-understand-multi-agent.md) · **पुढील:** [03 - एजंट आणि वातावरण कॉन्फिगर करा →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
हा दस्तऐवज AI भाषांतर सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) चा वापर करून अनुवादित केला आहे. जरी आम्ही अचूकतेसाठी प्रयत्न करतो, तरी कृपया लक्षात घ्या की स्वयंचलित भाषांतरांमध्ये त्रुटी किंवा अचूकतेची कमतरता असू शकते. मूळ दस्तऐवज त्याच्या मूळ भाषेत अधिकृत स्रोत मानला पाहिजे. महत्त्वाची माहिती असल्यास, व्यावसायिक मानवी भाषांतराची शिफारस केली जाते. या भाषांतराच्या वापरामुळे उद्भवणाऱ्या कोणत्याही गैरसमज किंवा चुकीच्या अर्थलावणीसाठी आम्ही जबाबदार नाही.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->