# मॉड्यूल 6 - Foundry Agent Service पर डिप्लॉय करें

⏱️ ~10 मिनट

इस मॉड्यूल में, आप अपने स्थानीय रूप से परीक्षण किए गए मल्टी-एजेंट वर्कफ़्लो को [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) के रूप में **Hosted Agent**. डिप्लॉयमेंट प्रक्रिया Docker कंटेनर इमेज बनाती है, उसे [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)में पुश करती है, और [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Lab 01 से मुख्य अंतर:** डिप्लॉयमेंट प्रक्रिया समान है। Foundry आपके मल्टी-एजेंट वर्कफ़्लो को एक ही hosted agent के रूप में देखता है—जटिलता कंटेनर के भीतर है, लेकिन डिप्लॉयमेंट का तरीका समान `/responses` endpoint है।

### डिप्लॉयमेंट पाइपलाइन

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## ज़रूरी शर्तों की जाँच

डिप्लॉय करने से पहले, नीचे दी गई हर चीज़ की पुष्टि करें:

1. **एजेंट स्थानीय smoke tests पास करता है:**
   - आपने दोनों smoke tests पूरे किए हैं [मॉड्यूल 5](05-test-locally.md) में, और वर्कफ़्लो ने gap cards तथा Microsoft Learn URL सहित पूरा आउटपुट तैयार किया।

2. **आपके पास [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) भूमिका है** (डिप्लॉय करने के लिए, कम से कम यह आवश्यक है **Foundry Project Manager** प्रोजेक्ट के दायरे में):

   > **ध्यान दें:** Foundry RBAC भूमिकाओं के नाम हाल ही में बदले गए हैं - **Foundry User**, **Foundry Owner**, और **Foundry Project Manager** के पुराने नाम क्रमशः Azure AI User, Azure AI Owner, और Azure AI Project Manager थे। भूमिका ID और अनुमतियाँ अपरिवर्तित हैं।

   - यहाँ पुष्टि करें [Azure Portal](https://portal.azure.com) → अपने Foundry **प्रोजेक्ट** संसाधन → **पहुँच नियंत्रण (IAM)** → **भूमिका असाइनमेंट** → पुष्टि करें कि **Foundry User** (या उससे ऊँची भूमिका) आपके खाते के लिए सूचीबद्ध है।

3. **आप VS Code में Azure में साइन इन हैं:**
   - VS Code के नीचे-बाएँ कोने में Accounts आइकन देखें। आपके खाते का नाम दिखाई देना चाहिए।

4. **`agent.yaml` के मान सही हैं:**
   - खोलें `PersonalCareerCopilot/agent.yaml` और पुष्टि करें:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` है **नहीं** यहाँ सूचीबद्ध है - Foundry इसे रनटाइम पर इंजेक्ट करता है। केवल `AZURE_AI_MODEL_DEPLOYMENT_NAME` को घोषित करना आवश्यक है।

5. **`requirements.txt` के संस्करण सही हैं:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## चरण 1: डिप्लॉयमेंट शुरू करें

### विकल्प A: Agent Inspector से डिप्लॉय करें (अनुशंसित)

यदि एजेंट Agent Inspector खुला रखते हुए F5 से चल रहा है:

1. Agent Inspector पैनल के **ऊपरी-दाएँ कोने** में देखें।
2. पर क्लिक करें **Deploy** बटन (ऊपर तीर ↑ वाले क्लाउड आइकन).
3. डिप्लॉयमेंट विज़ार्ड खुल जाएगा।

![Agent Inspector का ऊपरी-दायाँ कोना, जिसमें Deploy बटन दिख रहा है (क्लाउड आइकन)](../../../../../translated_images/hi/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### विकल्प B: Command Palette से डिप्लॉय करें

1. दबाएँ `Ctrl+Shift+P` खोलने के लिए **Command Palette**.
2. टाइप करें: **Foundry Toolkit: Deploy Hosted Agent** और इसे चुनें।
3. डिप्लॉयमेंट विज़ार्ड खुल जाएगा।

---

## चरण 2: डिप्लॉयमेंट कॉन्फ़िगर करें

### 2.1 लक्ष्य प्रोजेक्ट चुनें

1. एक ड्रॉपडाउन में आपके Foundry प्रोजेक्ट दिखाई देते हैं।
2. वह प्रोजेक्ट चुनें जिसका उपयोग आपने पूरी वर्कशॉप में किया था (उदाहरण के लिए, `workshop-agents`).

### 2.2 कंटेनर एजेंट फ़ाइल चुनें

1. आपसे एजेंट का entry point चुनने के लिए कहा जाएगा।
2. यहाँ जाएँ `workshop/lab02-multi-agent/PersonalCareerCopilot/` और चुनें **`main.py`**.

### 2.3 संसाधन कॉन्फ़िगर करें

| सेटिंग | अनुशंसित मान | टिप्पणियाँ |
|---------|------------------|-------|
| **डिप्लॉयमेंट विधि** | **Container** (अनुशंसित) या **Code** | Container Docker इमेज बनाता है; Code स्रोत को ZIP के रूप में अपलोड करता है (पूर्वावलोकन) |
| **कंटेनर रजिस्ट्री** | **डिफ़ॉल्ट ACR** | Foundry आपके लिए एक रजिस्ट्री बनाकर उसका प्रबंधन करता है |
| **CPU** | `0.5` | डिफ़ॉल्ट। मल्टी-एजेंट वर्कफ़्लो को अधिक CPU की आवश्यकता नहीं होती, क्योंकि मॉडल कॉल I/O-बाउंड हैं |
| **मेमोरी** | `1.0Gi` | डिफ़ॉल्ट। बड़े डेटा प्रोसेसिंग टूल जोड़ने पर इसे बढ़ाएँ |

---

## चरण 3: पुष्टि करें और डिप्लॉय करें

1. विज़ार्ड डिप्लॉयमेंट का सारांश दिखाता है।
2. समीक्षा करें और क्लिक करें **Confirm and Deploy**.
3. VS Code में प्रगति देखें।

### डिप्लॉयमेंट के दौरान क्या होता है

VS Code का **Output** पैनल देखें ("Microsoft Foundry" ड्रॉपडाउन चुनें):

1. **Docker बिल्ड** - आपके `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker पुश** - इमेज को ACR में पुश करता है (पहली बार डिप्लॉय करने में 1-3 मिनट).

3. **एजेंट पंजीकरण** - Foundry, hosted agent बनाने के लिए `agent.yaml` मेटाडेटा का उपयोग करता है। एजेंट का नाम `PersonalCareerCopilot`.

4. **कंटेनर शुरू होना** - कंटेनर Foundry के प्रबंधित इंफ़्रास्ट्रक्चर में सिस्टम-प्रबंधित पहचान के साथ शुरू होता है।

> **पहला डिप्लॉयमेंट धीमा होता है** (Docker सभी लेयर पुश करता है). बाद के डिप्लॉयमेंट में कैश की गई लेयर दोबारा उपयोग होती हैं और वे तेज़ होते हैं।

### मल्टी-एजेंट से जुड़ी खास बातें

- **सभी चार एजेंट एक ही कंटेनर में हैं.** Foundry को एक ही hosted agent दिखाई देता है। WorkflowBuilder ग्राफ़ आंतरिक रूप से चलता है।
- **MCP कॉल बाहर की ओर जाते हैं.** कंटेनर को पहुँचने के लिए इंटरनेट एक्सेस चाहिए `https://learn.microsoft.com/api/mcp`। Foundry का प्रबंधित इंफ़्रास्ट्रक्चर यह सुविधा डिफ़ॉल्ट रूप से देता है।
- **[Managed Identity](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry अपने-आप एक **प्रत्येक एजेंट के लिए समर्पित Entra पहचान** डिप्लॉयमेंट के समय हर Hosted agent के लिए बनाता है। hosted environment में, `DefaultAzureCredential` अपने-आप इस एजेंट की पहचान पर resolve होता है - managed identity को मैन्युअल रूप से कॉन्फ़िगर करने की आवश्यकता नहीं है।

---

## चरण 4: डिप्लॉयमेंट की स्थिति सत्यापित करें

1. खोलें **Foundry Toolkit** साइडबार (Activity Bar में Foundry Toolkit आइकन पर क्लिक करें).
2. अपने प्रोजेक्ट के अंतर्गत **My Resources**, पर क्लिक करें **Agents**, फिर चुनें **Hosted Agent** टैब।
3. क्लिक करें **PersonalCareerCopilot** (या अपने एजेंट के नाम पर).
4. Hosted agent playground **खुलता है** Details **टैब पर। जाँचें** Deployment Details **की** → **स्थिति**:

![Hosted agent playground, Details टैब पर खुला हुआ है; Deployment Details में एजेंट की स्थिति Running दिखाई दे रही है](../../../../../translated_images/hi/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| स्थिति | अर्थ |
|--------|---------|
| **सक्रिय** | एजेंट चल रहा है और अनुरोध स्वीकार करने के लिए तैयार है |
| **बन रहा है** | कंटेनर शुरू हो रहा है (30–60 सेकंड प्रतीक्षा करें) |
| **विफल** | कंटेनर शुरू नहीं हो पाया (लॉग देखें - नीचे देखें) |

> **ध्यान दें:** Details **टैब पर** "Running" या "Started" जैसे लेबल दिखाई दे सकते हैं, जबकि अंतर्निहित API स्थिति में `active`/`creating`होता है। दोनों प्रदर्शन एक ही स्थिति दर्शाते हैं।

> **मल्टी-एजेंट को शुरू होने में अधिक समय लगता है** क्योंकि कंटेनर शुरू होते समय 4 एजेंट इंस्टेंस बनाता है। `creating` 2 मिनट तक सामान्य है।

---

## डिप्लॉयमेंट की आम त्रुटियाँ और उनके समाधान

### त्रुटि 1: अनुमति अस्वीकृत - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**समाधान:** असाइन करें **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** भूमिका (जिसका पहले नाम था **Azure AI User**) इस **प्रोजेक्ट** स्तर पर। देखें [मॉड्यूल 8 - समस्या निवारण](08-troubleshooting.md) चरण-दर-चरण निर्देशों के लिए।

### त्रुटि 2: Docker नहीं चल रहा

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**समाधान:**
1. Docker Desktop शुरू करें।
2. "Docker Desktop is running" संदेश आने तक प्रतीक्षा करें।
3. पुष्टि करें: `docker info`
4. **Windows:** सुनिश्चित करें कि Docker Desktop सेटिंग्स में WSL 2 backend सक्षम है।
5. फिर से प्रयास करें।

### त्रुटि 3: Docker बिल्ड के दौरान pip install विफल होता है

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**समाधान:** पुष्टि करें कि `requirements.txt` मेल खाता है:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

यदि बिल्ड फिर भी विफल होता है, तो हो सकता है कि आपका Docker नेटवर्क PyPI को ब्लॉक कर रहा हो। जाँचें `docker info` proxy सेटिंग्स के लिए।

### त्रुटि 4: hosted agent में MCP टूल विफल होता है

यदि डिप्लॉयमेंट के बाद Gap Analyzer Microsoft Learn URL बनाना बंद कर देता है:

**मूल कारण:** नेटवर्क नीति कंटेनर से बाहर जाने वाले HTTPS को ब्लॉक कर सकती है।

**समाधान:**
1. आमतौर पर Foundry के डिफ़ॉल्ट कॉन्फ़िगरेशन में यह समस्या नहीं होती।
2. यदि ऐसा होता है, तो जाँचें कि Foundry प्रोजेक्ट का virtual network, बाहर जाने वाले HTTPS को ब्लॉक करने वाला NSG तो नहीं रखता।
3. MCP टूल में fallback URL पहले से मौजूद हैं, इसलिए एजेंट फिर भी आउटपुट देगा (लाइव URL के बिना).

---

### जाँच-बिंदु

- [ ] VS Code में डिप्लॉयमेंट कमांड बिना किसी त्रुटि के पूरी हुई
- [ ] आपके प्रोजेक्ट के अंतर्गत **Hosted Agent** टैब में एजेंट दिखाई देता है, जब आप क्लिक करते हैं **Agents** Foundry Toolkit साइडबार में
- [ ] एजेंट का नाम है `PersonalCareerCopilot` (या आपका चुना हुआ नाम)
- [ ] कंटेनर की स्थिति दिखाती है **Started** या **Running**
- [ ] (यदि त्रुटियाँ हों) आपने त्रुटि की पहचान की, समाधान लागू किया और सफलतापूर्वक फिर से डिप्लॉय किया

---

**पिछला:** [05 - स्थानीय रूप से परीक्षण करें](05-test-locally.md) · **अगला:** [07 - Playground में सत्यापित करें →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
इस दस्तावेज़ का अनुवाद AI अनुवाद सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) का उपयोग करके किया गया है। जबकि हम सटीकता के लिए प्रयास करते हैं, कृपया ध्यान दें कि स्वचालित अनुवादों में त्रुटियाँ या अशुद्धियाँ हो सकती हैं। मूल दस्तावेज़ अपनी मूल भाषा में ही प्रामाणिक स्रोत माना जाना चाहिए। महत्वपूर्ण जानकारी के लिए, पेशेवर मानव अनुवाद की सिफारिश की जाती है। इस अनुवाद के उपयोग से उत्पन्न किसी भी गलतफहमी या गलत व्याख्या के लिए हम उत्तरदायी नहीं हैं।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->