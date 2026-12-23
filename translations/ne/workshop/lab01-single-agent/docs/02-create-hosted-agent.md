# मोड्युल २ - नयाँ होस्ट गरिएको एजेन्ट सिर्जना गर्नुहोस्

⏱️ ~५ मिनेट

यस मोड्युलमा, तपाईं Foundry Toolkit प्रयोग गरेर **होस्ट गरिएको एजेन्ट परियोजनाको आधार संरचना तयार गर्नुहुन्छ**. आधार संरचनाले परियोजनाको सम्पूर्ण संरचना उत्पन्न गर्छ - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, र VS Code डिबग कन्फिगरेसन पनि - ताकि तपाईं एजेन्टको व्यवहार अनुकूलित गर्नमा ध्यान दिन सक्नुहोस्।

> **मुख्य अवधारणा:** यो `agent/` प्रयोगशालामा रहेको फोल्डर Foundry Toolkit ले के उत्पन्न गर्छ भन्ने उदाहरण हो। यी फाइलहरू तपाईंले सुरुदेखि आफैँ लेख्नुहुन्न।

### आधार संरचना तयार गर्ने विजार्डको प्रक्रिया

```mermaid
flowchart LR
    A["Command Palette:
    Create new Hosted Agent"] --> B["Language:
    Python"]
    B --> C["Framework:
    Agent Framework"]
    C --> D["API type:
    Response API"]
    D --> E["Template:
    Basic"]
    E --> F["Workspace folder
    & agent name"]
    F --> G["Generated project"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#7B68EE,color:#fff
    style E fill:#7B68EE,color:#fff
    style F fill:#7B68EE,color:#fff
    style G fill:#27AE60,color:#fff
```

---

## चरण १: Create Hosted Agent विजार्ड खोल्नुहोस्

1. थिच्नुहोस् `Ctrl+Shift+P` खोल्न **Command Palette**.
2. टाइप गर्नुहोस्: **Foundry Toolkit: Create new Hosted Agent** र यसलाई छान्नुहोस्।

> **वैकल्पिक: Foundry Portal मार्फत सिर्जना गर्नुहोस्**
> यदि तपाईं ब्राउजर प्रयोग गर्न रुचाउनुहुन्छ भने, तपाईं आफ्नो परियोजना यहाँ सिर्जना गर्न सक्नुहुन्छ [https://ai.azure.com](https://ai.azure.com)। परियोजनाको व्यवस्था भएपछि, VS Code मा फर्कनुहोस् र यसमा जडान हुन **Foundry Toolkit** साइडबार प्रयोग गर्नुहोस्।

> **वैकल्पिक:** Foundry Toolkit साइडबारमा, आफ्नो परियोजनाअन्तर्गत रहेको **Agents** माथि माउस लैजानुहोस्, **+** आइकनमा क्लिक गर्नुहोस्, त्यसपछि **Create in Code With Template छान्नुहोस्**.

## चरण २: सेटिङहरू छान्नुहोस्

![Create Hosted Agent बाट सिर्जना गर्नुहोस् - Language, Framework, Protocol, र Template फिल्टरहरू देखाइएको Agent Details ट्याब](../../../../../translated_images/ne/02-hosted-agents-sample.0aabd1638936c591.webp)

1. बायाँतर्फको नेभिगेसनको/विकल्प खण्डमा निम्न कुराहरू छान्नुहोस्:

| मेनु | छनोट | टिप्पणीहरू |
|--------|-----------|-------|
| **भाषा** | Python | C# पनि समर्थित छ |
| **फ्रेमवर्क** | Agent Framework | Agent Framework SDK प्रयोग गरेर सुरु गर्ने सरल विकल्प |
| **API प्रकार** | Response API | `POST /responses` - संवादात्मक, प्लेटफर्मले व्यवस्थापन गर्ने इतिहाससहित |
| **टेम्प्लेट** | Basic | Agent Framework SDK प्रयोग गरेर सुरु गर्ने सरल विकल्प |

2. छानिसकेपछि, क्लिक गर्नुहोस् **Next**

![Create Hosted Agent - Workspace Folder, Folder Name, र Environment Setup विकल्पहरू देखाइएको Create ट्याब](../../../../../translated_images/ne/02-create-hosted-agents.9f10b6a566df3053.webp)

3. अर्को विन्डोमा, निम्न कुराहरू छान्नुहोस्:

| मेनु | छनोट | टिप्पणीहरू |
|--------|-----------|-------|
| **वर्कस्पेस फोल्डर** | लक्ष्य फोल्डर छान्नुहोस् | जस्तै, `/workspace/Foundry_Toolkit_for_VSCode_Lab/` वा यो रिपोजिटरीको कुनै उपफोल्डर |
| **एजेन्टको नाम** | एउटा नाम प्रविष्ट गर्नुहोस् | जस्तै, `executive-summary-agent` |
| **Environment Setup** | अहिलेलाई सेटअप छोड्नुहोस् |  |

क्लिक गर्नुहोस् **create** हाम्रो एजेन्ट सिर्जना गर्न। होस्ट गरिएको एजेन्टको नामसहित एउटा नयाँ फोल्डर बनाइनेछ।

## चरण ३: उत्पन्न गरिएको परियोजना जाँच गर्नुहोस्

आधार संरचना तयार भएपछि, Explorer मा यी फाइलहरू देखिएका छन् भनी जाँच गर्नुहोस् (`Ctrl+Shift+E`):

```
📂 executive-summary-agent/
├── .env                ← Environment variables (placeholders)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Agent entry point (your main code)
└── requirements.txt    ← Python dependencies
```

### मुख्य फाइलहरूको व्याख्या

| फाइल | उद्देश्य |
|------|---------|
| `agent.yaml` | एजेन्टलाई `kind: hosted`का रूपमा घोषणा गर्छ, वातावरणीय चरहरू म्याप गर्छ, र `/responses` प्रोटोकल परिभाषित गर्छ |
| `main.py` | एउटा `FoundryChatClient` सिर्जना गर्छ → त्यसलाई एउटा `Agent` मा बेर्छ, निर्देशनहरू थप्छ → र `ResponsesHostServer` मार्फत पोर्ट 8088 मा सेवा दिन्छ |
| `Dockerfile` | प्रयोग गर्छ `python:3.12-slim`, निर्भरताहरू स्थापना गर्छ, पोर्ट 8088 खुला गर्छ, र चलाउँछ `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **महत्त्वपूर्ण:** आधार संरचना तयार गरिएको एजेन्टको फोल्डर VS Code मा सिधै खोल्नुहोस् (त्यो `agent/` फोल्डर नै) ताकि `.vscode/launch.json` र `tasks.json` F5 डिबगिङका लागि ठीकसँग काम गरून्।

---

### ✅ जाँचबिन्दु

- [ ] अपेक्षित सबै फाइलसहितको परियोजनाको आधार संरचना तयार भयो
- [ ] `agent.yaml` देखाउँछ `kind: hosted` र `protocol: responses`
- [ ] `main.py` आयात गर्छ `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] एजेन्टको फोल्डर VS Code मा वर्कस्पेसको मूल फोल्डरका रूपमा खुला छ

---

**अघिल्लो:** [०१ - सेटअप](01-setup.md) · **अर्को:** [०३ - कन्फिगर र कोड गर्नुहोस् →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
यो दस्तावेज़ AI अनुवाद सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) प्रयोग गरेर अनुवाद गरिएको हो। हामी सही हुन प्रयास गर्छौं, तर कृपया जानकार हुनुस् कि स्वचालित अनुवादमा त्रुटिहरू वा अशुद्धताहरू हुन सक्छन्। मूल दस्तावेज़ यसको मूल भाषामा आधिकारिक स्रोत मानिनुपर्छ। महत्वपूर्ण जानकारीका लागि व्यावसायिक मानव अनुवाद सिफारिस गरिन्छ। यस अनुवादको प्रयोगबाट उत्पन्न कुनै पनि गलत बुझाइ वा त्रुटिको लागि हामी जिम्मेवार छैनौं।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->