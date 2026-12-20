# मॉड्यूल 2 - नवीन होस्ट केलेला एजंट तयार करा

⏱️ ~5 मिनिटे

या मॉड्यूलमध्ये, तुम्ही Foundry Toolkit वापरून **होस्ट केलेल्या एजंट प्रकल्पाची मूलभूत रचना तयार करता**. मूलभूत रचनेत संपूर्ण प्रकल्प संरचना तयार होते - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, आणि VS Code डीबग कॉन्फिगरेशन - त्यामुळे तुम्ही एजंटचे वर्तन सानुकूलित करण्यावर लक्ष केंद्रित करू शकता.

> **मुख्य संकल्पना:** या `agent/` लॅबमधील फोल्डर हे Foundry Toolkit काय तयार करते याचे उदाहरण आहे. तुम्ही या फाइल्स सुरुवातीपासून स्वतः लिहीत नाही.

### मूलभूत रचना तयार करण्याच्या विझार्डची प्रक्रिया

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

## पायरी 1: Create Hosted Agent विझार्ड उघडा

1. दाबा `Ctrl+Shift+P` उघडण्यासाठी **Command Palette**.
2. टाइप करा: **Foundry Toolkit: Create new Hosted Agent** आणि तो निवडा.

> **पर्याय: Foundry Portal द्वारे तयार करा**
> तुम्हाला ब्राउझर वापरायचा असल्यास, तुम्ही येथे तुमचा प्रकल्प तयार करू शकता [https://ai.azure.com](https://ai.azure.com). प्रकल्प तयार झाल्यावर, VS Code वर परत या आणि त्याला जोडण्यासाठी **Foundry Toolkit** साइडबार वापरा.

> **पर्याय:** Foundry Toolkit साइडबारमध्ये, तुमच्या प्रकल्पाखालील **Agents** वर माउस ठेवा, **+** चिन्हावर क्लिक करा, नंतर **टेम्पलेटसह कोडमध्ये तयार करा**.

## पायरी 2: सेटिंग्ज निवडा

![नमुना वापरून होस्ट केलेला एजंट तयार करा - भाषा, फ्रेमवर्क, प्रोटोकॉल आणि टेम्पलेट फिल्टर दाखवणारा Agent Details टॅब](../../../../../translated_images/mr/02-hosted-agents-sample.0aabd1638936c591.webp)

1. डाव्या बाजूच्या नेव्हिगेशनमधील/पर्याय विभागात पुढील गोष्टी निवडा:

| मेनू | निवड | टिपा |
|--------|-----------|-------|
| **भाषा** | Python | C# देखील समर्थित |
| **फ्रेमवर्क** | Agent Framework | Agent Framework SDK वापरून सुरुवात करण्यासाठी सोपा पर्याय |
| **API प्रकार** | Response API | `POST /responses` - संवादात्मक, ज्यामध्ये प्लॅटफॉर्म इतिहास व्यवस्थापित करते |
| **टेम्पलेट** | मूलभूत | Agent Framework SDK वापरून सुरुवात करण्यासाठी सोपा पर्याय |

2. निवडल्यानंतर, क्लिक करा **पुढे**

![होस्ट केलेला एजंट तयार करा - Workspace Folder, Folder Name आणि Environment Setup पर्याय दाखवणारा Create टॅब](../../../../../translated_images/mr/02-create-hosted-agents.9f10b6a566df3053.webp)

3. पुढील विंडोमध्ये, पुढील गोष्टी निवडा:

| मेनू | निवड | टिपा |
|--------|-----------|-------|
| **वर्कस्पेस फोल्डर** | लक्ष्य फोल्डर निवडा | उदा., `/workspace/Foundry_Toolkit_for_VSCode_Lab/` किंवा या रेपोमधील सबफोल्डर |
| **एजंटचे नाव** | नाव प्रविष्ट करा | उदा., `executive-summary-agent` |
| **पर्यावरण सेटअप** | आत्तासाठी सेटअप वगळा |  |

क्लिक करा **तयार करा** आमचा एजंट तयार करण्यासाठी. होस्ट केलेल्या एजंटच्या नावासह एक नवीन फोल्डर तयार होईल.

## पायरी 3: तयार झालेला प्रकल्प तपासा

मूलभूत रचना तयार झाल्यानंतर, Explorer मध्ये या फाइल्स दिसत असल्याची खात्री करा (`Ctrl+Shift+E`):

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

### महत्त्वाच्या फाइल्सची माहिती

| फाइल | उद्देश |
|------|---------|
| `agent.yaml` | एजंटला असे घोषित करते `kind: hosted`, पर्यावरणीय व्हेरिएबल्स मॅप करते, आणि `/responses` प्रोटोकॉल परिभाषित करते |
| `main.py` | तयार करते `FoundryChatClient` → त्याला एका मध्ये गुंडाळते `Agent` सूचनांसह → द्वारे सेवा देते `ResponsesHostServer` 8088 पोर्टवर |
| `Dockerfile` | वापरते `python:3.12-slim`, अवलंबित्वे स्थापित करते, 8088 पोर्ट उघडते, आणि चालवते `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **महत्त्वाचे:** मूलभूत रचना तयार केलेले एजंट फोल्डर थेट VS Code मध्ये उघडा (ते `agent/` फोल्डर स्वतः) जेणेकरून `.vscode/launch.json` आणि `tasks.json` F5 डीबगिंगसाठी योग्यरीत्या कार्य करतील.

---

### ✅ तपासणी बिंदू

- [ ] अपेक्षित सर्व फाइल्ससह मूलभूत रचना तयार केलेला प्रकल्प
- [ ] `agent.yaml` दाखवते `kind: hosted` आणि `protocol: responses`
- [ ] `main.py` इंपोर्ट करते `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] एजंट फोल्डर VS Code मध्ये वर्कस्पेस रूट म्हणून उघडलेले आहे

---

**मागील:** [01 - सेटअप](01-setup.md) · **पुढील:** [03 - कॉन्फिगर करा आणि कोड लिहा →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
हा दस्तऐवज AI भाषांतर सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) चा वापर करून अनुवादित केला आहे. जरी आम्ही अचूकतेसाठी प्रयत्न करतो, तरी कृपया लक्षात घ्या की स्वयंचलित भाषांतरांमध्ये त्रुटी किंवा अचूकतेची कमतरता असू शकते. मूळ दस्तऐवज त्याच्या मूळ भाषेत अधिकृत स्रोत मानला पाहिजे. महत्त्वाची माहिती असल्यास, व्यावसायिक मानवी भाषांतराची शिफारस केली जाते. या भाषांतराच्या वापरामुळे उद्भवणाऱ्या कोणत्याही गैरसमज किंवा चुकीच्या अर्थलावणीसाठी आम्ही जबाबदार नाही.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->