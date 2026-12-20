# मोड्युल २ - बहु-एजेन्ट परियोजनाको प्रारम्भिक संरचना तयार गर्नुहोस्

⏱️ ~५ मिनेट

यस मोड्युलमा, तपाईं [Foundry Toolkit for VS Code](https://aka.ms/foundrytk) को प्रयोग गरेर **बहु-एजेन्ट परियोजनाको प्रारम्भिक संरचना तयार गर्नुहुन्छ**. विजार्डले उत्पन्न गर्छ `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`, र VS Code डिबग कन्फिगरेसन पनि तयार पार्छ—ताकि तपाईं मोड्युल ३ मा ४-एजेन्टको कार्यप्रवाह जोड्नमा ध्यान दिन सक्नुहोस्।

> **मुख्य अवधारणा:** यो प्रारम्भिक संरचना एउटा एजेन्टसहितको कार्यरत आधार हो। तपाईंले प्लेसहोल्डर तर्कलाई `WorkflowBuilder` मोड्युल ३ को ग्राफले प्रतिस्थापन गर्नुहुन्छ। तपाईंले सुरुदेखि आधारभूत कोड लेख्नुपर्दैन।

> **सन्दर्भ कार्यान्वयन:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) पूर्ण रूपमा काम गर्ने उदाहरण हो। काम गर्दै जाँदा आफ्नो कामसँग तुलना गर्न यसलाई प्रयोग गर्नुहोस्।

### प्रारम्भिक संरचना विजार्डको प्रक्रिया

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

## चरण १: Create Hosted Agent विजार्ड खोल्नुहोस्

1. थिच्नुहोस् `Ctrl+Shift+P` खोल्न **कमाण्ड प्यालेट**.
2. टाइप गर्नुहोस्: **Foundry Toolkit: Create new Hosted Agent** र त्यसलाई चयन गर्नुहोस्।
3. विजार्ड **एजेन्ट विवरण** ट्याबमा खुल्छ।

> **वैकल्पिक तरिका:** क्लिक गर्नुहोस् **Foundry Toolkit** Activity Bar मा रहेको आइकन → छेउको आइकनमा क्लिक गर्नुहोस् **+** छेउमा **Hosted Agents** → **नयाँ Hosted Agent सिर्जना गर्नुहोस्**.

---

## चरण २: सेटिङहरू छान्नुहोस्

![नमुनाबाट Hosted Agent सिर्जना गर्नुहोस् - Workflows टेम्प्लेट चयन गरिएको Agent Details ट्याब](../../../../../translated_images/ne/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. बायाँ नेभिगेसनको/विकल्प खण्डमा निम्न चयन गर्नुहोस्:

| मेनु | चयन | टिप्पणीहरू |
|--------|-----------|-------|
| **भाषा** | Python | C# (.NET) पनि समर्थित छ |
| **फ्रेमवर्क** | Agent Framework | उपलब्ध गराउँछ `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **API प्रकार** | Response API | `POST /responses` — प्लेटफर्मद्वारा व्यवस्थापन गरिएको इतिहास र स्ट्रिमिङ समर्थन |
| **टेम्प्लेट** | **Workflows** | अनुरोधहरूलाई क्रमशः धेरै एजेन्टमार्फत प्रशोधन गर्छ |

2. चयन गरेपछि, क्लिक गर्नुहोस् **अर्को**

![नमुनाबाट Hosted Agent सिर्जना गर्नुहोस् - फोल्डरको नाम PersonalCareerCopilot देखाइएको Create ट्याब](../../../../../translated_images/ne/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. अर्को विन्डोमा, निम्न चयन गर्नुहोस्:

| मेनु | चयन | टिप्पणीहरू |
|--------|-----------|-------|
| **वर्कस्पेस फोल्डर** | लक्षित फोल्डरमा ब्राउज गर्नुहोस् | जस्तै, `workshop/lab02-multi-agent/` यो रिपोजिटरीमा |
| **एजेन्टको नाम** | `PersonalCareerCopilot` | यो परियोजना डाइरेक्टरीको नाम बन्छ |
| **मोडेल डिप्लोयमेन्ट** | आफूले डिप्लोय गरेको मोडेल चयन गर्नुहोस् | जस्तै, `gpt-4.1-mini` Lab 01 बाट |

4. क्लिक गर्नुहोस् **सिर्जना गर्नुहोस्** परियोजनाको प्रारम्भिक संरचना तयार गर्न। VS Code ले फाइलहरू उत्पन्न गरेर फोल्डर खोल्छ।

> **सुझाव:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) बहु-एजेन्ट विकासका लागि गति र गुणस्तरबीच राम्रो सन्तुलन कायम गर्छ।

---

## चरण ३: उत्पन्न गरिएको परियोजना जाँच्नुहोस्

प्रारम्भिक संरचना तयार भएपछि, Explorer मा यी फाइलहरू देखिएका छन् भनी जाँच्नुहोस् (`Ctrl+Shift+E`):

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

> **महत्त्वपूर्ण:** यसरी तयार गरिएको फोल्डरलाई VS Code मा सिधै खोल्नुहोस्, ताकि `.vscode/launch.json` र `tasks.json` F5 डिबगिङका लागि सही रूपमा लागू होऊन्।

### मुख्य फाइलहरूको व्याख्या

| फाइल | उद्देश्य |
|------|---------|
| `agent.yaml` | घोषणा गर्छ `kind: hosted`, वातावरणीय चलहरू म्याप गर्छ, र `/responses` प्रोटोकल परिभाषित गर्छ |
| `main.py` | आधार: एउटा `FoundryChatClient` → `Agent` → `ResponsesHostServer`. तपाईंले यसलाई ४ एजेन्ट + `WorkflowBuilder` मोड्युल ३ मा थपिने कुराले प्रतिस्थापन गर्नुहुन्छ |
| `Dockerfile` | `python:3.12-slim`, स्थापना गर्छ `requirements.txt`, पोर्ट 8088 खुला गर्छ, र चलाउँछ `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **सन्दर्भ:** हेर्नुहोस् [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) र [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) पूर्ण रूपमा उत्पन्न गरिएको सामग्रीका लागि।

---

### ✅ जाँचबिन्दु

- [ ] प्रारम्भिक संरचना विजार्ड पूरा भयो — नयाँ परियोजना फोल्डर Explorer मा देखिन्छ
- [ ] अपेक्षित सबै फाइलहरू उपस्थित छन्: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` देखाउँछ `kind: hosted` र `protocol: responses`
- [ ] `main.py` आयात गर्छ `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] प्रारम्भिक संरचना तयार गरिएको फोल्डर VS Code वर्कस्पेसको मूल फोल्डरका रूपमा खुला छ
- [ ] तपाईंले बुझ्नुभएको छ कि `main.py` एउटा आधार हो - `WorkflowBuilder` मोड्युल ३ मा थपिन्छ

---

**अघिल्लो:** [०१ - बहु-एजेन्ट संरचना बुझ्नुहोस्](01-understand-multi-agent.md) · **अर्को:** [०३ - एजेन्ट र वातावरण कन्फिगर गर्नुहोस् →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
यो दस्तावेज़ AI अनुवाद सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) प्रयोग गरेर अनुवाद गरिएको हो। हामी सही हुन प्रयास गर्छौं, तर कृपया जानकार हुनुस् कि स्वचालित अनुवादमा त्रुटिहरू वा अशुद्धताहरू हुन सक्छन्। मूल दस्तावेज़ यसको मूल भाषामा आधिकारिक स्रोत मानिनुपर्छ। महत्वपूर्ण जानकारीका लागि व्यावसायिक मानव अनुवाद सिफारिस गरिन्छ। यस अनुवादको प्रयोगबाट उत्पन्न कुनै पनि गलत बुझाइ वा त्रुटिको लागि हामी जिम्मेवार छैनौं।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->