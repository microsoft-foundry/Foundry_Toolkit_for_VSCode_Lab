# मॉड्यूल 5 - Foundry Agent Service मध्ये तैनात करा

⏱️ ~10 मिनिटे

> ⚠️ **पथ B वापरकर्ते:** या मॉड्यूलसाठी Foundry सदस्यता आवश्यक आहे. तुम्ही Foundry Local वापरत असल्यास, येथे जा [Module 07 - Summary](07-summary.md). तुम्ही स्थानिक विकास कार्यप्रवाह यशस्वीरित्या पूर्ण केला आहे!

या मॉड्यूलमध्ये, तुम्ही स्थानिक पातळीवर चाचणी केलेला एजंट Microsoft Foundry मध्ये **Hosted Agent**. म्हणून तैनात करता. या तैनातीमध्ये कंटेनर इमेज तयार करून ती Azure Container Registry मध्ये पुश केली जाते आणि Foundry च्या व्यवस्थापित पायाभूत सुविधांमध्ये एजंट सुरू होतो.

### तैनातीची प्रक्रिया

```mermaid
flowchart LR
    A["Dockerfile
    main.py"] -->|docker build| B["Container
    Image"]
    B -->|docker push| C["Azure Container
    Registry (ACR)"]
    C -->|register agent| D["Foundry Agent
    Service"]
    D -->|start container| E["/responses
    endpoint ready"]

    style A fill:#9B59B6,color:#fff
    style B fill:#9B59B6,color:#fff
    style C fill:#E67E22,color:#fff
    style D fill:#3498DB,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## पूर्वअट तपासणी

तैनातीपूर्वी, हे तपासा:

- [ ] मध्ये दिलेल्या सर्व 3 स्थानिक परिस्थितींमध्ये एजंट यशस्वी होतो [Module 04](04-test-locally.md)
- [ ] तुमच्याकडे **Azure AI User** प्रकल्प स्तरावरची भूमिका आहे ([Module 01, Assign RBAC](01-setup.md#deploy-a-model--assign-rbac))
- [ ] VS Code मध्ये तुम्ही Azure मध्ये साइन इन केलेले आहे (खाते चिन्हावर तुमचे नाव दिसते)

---

## टप्पा 1: तैनाती सुरू करा

### पर्याय A: Agent Inspector मधून तैनात करा (शिफारस केलेले)

Agent Inspector उघडा असल्यास (चाचणी करताना):
1. वरच्या उजव्या कोपऱ्यातील **Deploy** बटणावर क्लिक करा (क्लाउड चिन्ह ↑).

### पर्याय B: Command Palette मधून तैनात करा

1. दाबा `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent**.

---

## टप्पा 2: तैनाती कॉन्फिगर करा

विझार्ड तुम्हाला पुढील माहिती विचारेल:

![प्रकल्प कॉन्फिगरेशन](../../../../../translated_images/mr/05-foundry-project-setup.ca6ad16a6484e054.webp)

| सूचना | निवड |
|--------|-----------|
| **सदस्यता** | तुमची Azure सदस्यता |
| **लक्ष्य प्रकल्प** | तुमचा Foundry प्रकल्प (उदा., `workshop-agents`) |

क्लिक करा **पुढे** तुमचा एजंट कॉन्फिगर करण्यासाठी.

![मूलभूत कॉन्फिगरेशन](../../../../../translated_images/mr/05-configure-basics.4d5f3d6b0d96f033.webp)

| सूचना | निवड |
|--------|-----------|
| **तैनातीची पद्धत** | कंटेनर |
| **कंटेनर रजिस्ट्री** | **डीफॉल्ट ACR** (Microsoft Foundry तुमच्यासाठी एक तयार करून व्यवस्थापित करते) |
| **तैनात करण्याचे लक्ष्य** | New Agent (नाव, `executive-summary-agent`) |

क्लिक करा **पुढे** तुमच्या एजंटचे पुनरावलोकन करून तैनात करण्यासाठी.

![पुनरावलोकन आणि तैनाती](../../../../../translated_images/mr/05-review-deploy.12b449d426bff886.webp)

| सूचना | निवड |
|--------|-----------|
| **CPU आणि मेमरी** | **0.5 CPU कोर, 1.0 Gi मेमरी** (डीफॉल्ट—कार्यशाळेसाठी पुरेसे) |

---

## टप्पा 3: तैनात करा आणि निरीक्षण करा

1. क्लिक करा **Deploy**.
2. निरीक्षण करा **Output** पॅनेल (निवडा **Microsoft Foundry** ड्रॉपडाउनमधून).
3. तैनाती पुढील टप्प्यांतून जाते:
   - **Docker build** - तुमच्या Dockerfile मधून कंटेनर तयार करतो
   - **Docker push** - इमेज ACR मध्ये पुश करतो (पहिल्या तैनातीला 1–3 मिनिटे)
   - **एजंटची नोंदणी** - Foundry मध्ये Hosted Agent तयार करतो
   - **कंटेनर सुरू करणे** - प्रणाली-व्यवस्थापित ओळख वापरून सुरू होतो

4. पूर्ण झाल्यावर, एक सूचना दिसते:
   > **executive-summary-agent यशस्वीरित्या तैनात झाला आहे.** `View logs` `Run agent`

5. क्लिक करा **Run agent** Agent Playground उघडण्यासाठी.

![तैनाती यशस्वी झाल्याचे दृश्य; Agent Playground मध्ये स्थिती Running दिसते](../../../../../translated_images/mr/05-deployed-asset.b59e6a5eef31c0b1.webp)

### तैनाती स्थितीची मूल्ये

| स्थिती | अर्थ |
|--------|---------|
| **Running** | कंटेनर तयार आहे, एजंट प्रतिसाद देत आहे |
| **Pending** | कंटेनर सुरू होत आहे—30–60 सेकंद प्रतीक्षा करा |
| **Failed** | नोंदी तपासा (खालील समस्यानिवारण पहा) |

---

## तैनातीतील सामान्य त्रुटी

| त्रुटी | मूळ कारण | निराकरण |
|-------|-----------|-----|
| `agents/write` permission denied | गहाळ **Azure AI User** प्रकल्प स्तरावरची भूमिका | [Module 01, Assign RBAC](01-setup.md#deploy-a-model--assign-rbac) |
| Docker not running | Docker Desktop सुरू केलेले नाही | Docker Desktop सुरू करा → पडताळा `docker info` |
| ACR अधिकृतता | व्यवस्थापित ओळख इमेज pull करू शकत नाही | पहा [Module 08 - Troubleshooting](08-troubleshooting.md) |

---

### ✅ तपासणी बिंदू

- [ ] तैनाती त्रुटींशिवाय पूर्ण झाली
- [ ] एजंट दिसतो **Hosted Agent** टॅबवर, तुम्ही क्लिक केल्यावर **Agents** Foundry Toolkit साइडबारमधील तुमच्या प्रकल्पाखाली
- [ ] कंटेनरची स्थिती अशी दिसते **Running**
- [ ] Agent Playground टॅब उघडला असून त्यात एजंटचे तपशील आणि endpoint URL दिसतो

---

**मागील:** [04 - स्थानिक पातळीवर चाचणी करा](04-test-locally.md) · **पुढील:** [06 - Playground मध्ये पडताळा →](06-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
हा दस्तऐवज AI भाषांतर सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) चा वापर करून अनुवादित केला आहे. जरी आम्ही अचूकतेसाठी प्रयत्न करतो, तरी कृपया लक्षात घ्या की स्वयंचलित भाषांतरांमध्ये त्रुटी किंवा अचूकतेची कमतरता असू शकते. मूळ दस्तऐवज त्याच्या मूळ भाषेत अधिकृत स्रोत मानला पाहिजे. महत्त्वाची माहिती असल्यास, व्यावसायिक मानवी भाषांतराची शिफारस केली जाते. या भाषांतराच्या वापरामुळे उद्भवणाऱ्या कोणत्याही गैरसमज किंवा चुकीच्या अर्थलावणीसाठी आम्ही जबाबदार नाही.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->