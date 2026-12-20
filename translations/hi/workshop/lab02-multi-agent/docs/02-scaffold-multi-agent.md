# मॉड्यूल 2 - मल्टी-एजेंट प्रोजेक्ट का स्कैफ़ोल्ड तैयार करें

⏱️ ~5 मिनट

इस मॉड्यूल में, आप उपयोग करते हैं [Foundry Toolkit for VS Code](https://aka.ms/foundrytk) के लिए **मल्टी-एजेंट प्रोजेक्ट का स्कैफ़ोल्ड तैयार करना**. विज़ार्ड जनरेट करता है `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`, और VS Code की डिबग कॉन्फ़िगरेशन - ताकि आप मॉड्यूल 3 में 4-एजेंट वर्कफ़्लो को जोड़ने पर ध्यान दे सकें।

> **मुख्य अवधारणा:** स्कैफ़ोल्ड एक एजेंट वाला काम करने योग्य स्टब है। आप प्लेसहोल्डर लॉजिक को मॉड्यूल 3 के `WorkflowBuilder` ग्राफ़ से बदलते हैं। आपको बॉयलरप्लेट शुरू से लिखने की ज़रूरत नहीं है।

> **संदर्भ कार्यान्वयन:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) एक संपूर्ण, काम करने वाला उदाहरण है। आगे बढ़ते हुए अपने काम की तुलना इससे करें।

### स्कैफ़ोल्ड विज़ार्ड का क्रम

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

## चरण 1: Create Hosted Agent विज़ार्ड खोलें

1. दबाएँ `Ctrl+Shift+P` खोलने के लिए **Command Palette**.
2. टाइप करें: **Foundry Toolkit: Create new Hosted Agent** और इसे चुनें।
3. विज़ार्ड इस टैब पर खुलता है: **Agent Details** टैब।

> **वैकल्पिक तरीका:** क्लिक करें **Foundry Toolkit** Activity Bar में आइकन → इसके पास वाले **+** आइकन पर क्लिक करें **Hosted Agents** → **Create New Hosted Agent**.

---

## चरण 2: सेटिंग चुनें

![नमूने से Create Hosted Agent - Workflows टेम्पलेट चुने हुए Agent Details टैब का दृश्य](../../../../../translated_images/hi/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. बाईं ओर के नेविगेशन में/options सेक्शन में ये चुनें:

| मेनू | चयन | टिप्पणियाँ |
|--------|-----------|-------|
| **भाषा** | Python | C# (.NET) भी समर्थित है |
| **फ़्रेमवर्क** | Agent Framework | प्रदान करता है `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **API प्रकार** | Response API | `POST /responses` - प्लेटफ़ॉर्म द्वारा प्रबंधित इतिहास, स्ट्रीमिंग सहायता |
| **टेम्पलेट** | **Workflows** | अनुरोधों को कई एजेंटों के माध्यम से क्रमवार प्रोसेस करता है |

2. चयन करने के बाद, क्लिक करें **Next**

![नमूने से Create Hosted Agent - Create टैब में फ़ोल्डर नाम के रूप में PersonalCareerCopilot दिखता है](../../../../../translated_images/hi/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. अगली विंडो में, ये चुनें:

| मेनू | चयन | टिप्पणियाँ |
|--------|-----------|-------|
| **वर्कस्पेस फ़ोल्डर** | लक्ष्य फ़ोल्डर तक ब्राउज़ करें | उदाहरण के लिए, `workshop/lab02-multi-agent/` इस रिपॉज़िटरी में |
| **एजेंट का नाम** | `PersonalCareerCopilot` | यही प्रोजेक्ट डायरेक्टरी का नाम बनेगा |
| **मॉडल डिप्लॉयमेंट** | अपना डिप्लॉय किया गया मॉडल चुनें | उदाहरण के लिए, `gpt-4.1-mini` Lab 01 से |

4. क्लिक करें **Create** प्रोजेक्ट का स्कैफ़ोल्ड तैयार करने के लिए। VS Code फ़ाइलें जनरेट करके फ़ोल्डर खोलता है।

> **सुझाव:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) मल्टी-एजेंट डेवलपमेंट के लिए गति और गुणवत्ता के बीच अच्छा संतुलन रखता है।

---

## चरण 3: जनरेट किए गए प्रोजेक्ट की जाँच करें

स्कैफ़ोल्ड तैयार होने के बाद, Explorer में जाँचें कि ये फ़ाइलें दिखाई दे रही हैं (`Ctrl+Shift+E`):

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

> **महत्वपूर्ण:** इस स्कैफ़ोल्ड किए गए फ़ोल्डर को सीधे VS Code में खोलें, ताकि `.vscode/launch.json` और `tasks.json` F5 डिबगिंग के लिए सही ढंग से लागू हों।

### मुख्य फ़ाइलों की व्याख्या

| फ़ाइल | उद्देश्य |
|------|---------|
| `agent.yaml` | घोषित करता है `kind: hosted`, env vars को मैप करता है, और `/responses` प्रोटोकॉल को परिभाषित करता है |
| `main.py` | स्टब: एक `FoundryChatClient` → `Agent` → `ResponsesHostServer`. आप इसे 4 एजेंटों + `WorkflowBuilder` से मॉड्यूल 3 में बदलेंगे |
| `Dockerfile` | `python:3.12-slim`, इंस्टॉल करता है `requirements.txt`, पोर्ट 8088 दिखाता है, चलाता है `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **संदर्भ:** देखें [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) और [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) पूरी जनरेट की गई सामग्री के लिए।

---

### ✅ जाँच बिंदु

- [ ] स्कैफ़ोल्ड विज़ार्ड पूरा हुआ - नया प्रोजेक्ट फ़ोल्डर Explorer में दिखाई देता है
- [ ] सभी अपेक्षित फ़ाइलें मौजूद हैं: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` दिखाता है `kind: hosted` और `protocol: responses`
- [ ] `main.py` इम्पोर्ट करता है `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] स्कैफ़ोल्ड किया गया फ़ोल्डर VS Code वर्कस्पेस की रूट डायरेक्टरी के रूप में खुला है
- [ ] आप समझते हैं कि `main.py` एक स्टब है - `WorkflowBuilder` मॉड्यूल 3 में जोड़ा जाएगा

---

**पिछला:** [01 - मल्टी-एजेंट आर्किटेक्चर को समझें](01-understand-multi-agent.md) · **अगला:** [03 - एजेंट और एनवायरनमेंट कॉन्फ़िगर करें →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
इस दस्तावेज़ का अनुवाद AI अनुवाद सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) का उपयोग करके किया गया है। जबकि हम सटीकता के लिए प्रयास करते हैं, कृपया ध्यान दें कि स्वचालित अनुवादों में त्रुटियाँ या अशुद्धियाँ हो सकती हैं। मूल दस्तावेज़ अपनी मूल भाषा में ही प्रामाणिक स्रोत माना जाना चाहिए। महत्वपूर्ण जानकारी के लिए, पेशेवर मानव अनुवाद की सिफारिश की जाती है। इस अनुवाद के उपयोग से उत्पन्न किसी भी गलतफहमी या गलत व्याख्या के लिए हम उत्तरदायी नहीं हैं।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->