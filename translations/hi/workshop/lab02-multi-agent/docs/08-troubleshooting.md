# मॉड्यूल 8 - समस्या निवारण

इस मॉड्यूल में मल्टी-एजेंट वर्कफ़्लो से जुड़ी आम त्रुटियाँ, उनके समाधान और डीबगिंग रणनीतियाँ शामिल हैं।

## एजेंट आउटपुट से जुड़ी समस्याएँ

### GapAnalyzer कहता है “मेरे पास अब भी मेल खाती रिपोर्ट नहीं है”

**लक्षण:** GapAnalyzer के जवाब में आपसे “Missing Skills” और “Certification Gaps” वाली मेल खाती रिपोर्ट चिपकाने को कहा जाता है। ऐसा तब भी होता है जब आपने रिज़्यूमे और नौकरी का विवरण, दोनों भेजे हों।

**कारण:** JD का टेक्स्ट आगे JD Agent को नहीं भेजा गया। `context_mode="last_agent"`, `resume_executor` ही वह एकमात्र एक्ज़ीक्यूटर है जिसे उपयोगकर्ता का मूल संदेश दिखाई देता है। अगर `RESUME_PARSER_INSTRUCTIONS` अपने आउटपुट में JD का टेक्स्ट शामिल नहीं करता, तो JD Agent के पास पार्स करने के लिए कोई JD नहीं होता, MatchingAgent उपयुक्तता स्कोर की गणना नहीं कर सकता और GapAnalyzer को निरर्थक इनपुट मिलता है।

**निदान:**

सर्वर लॉग में MatchingAgent स्पैन देखें। अगर उसमें यह शामिल हो:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
तो पास-थ्रू मौजूद नहीं है या ठीक से काम नहीं कर रहा।

**समाधान:** पुष्टि करें कि `RESUME_PARSER_INSTRUCTIONS` में `main.py` एक `[JOB DESCRIPTION PASS-THROUGH]` सेक्शन और यह नियम मौजूद है:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
यह भी पुष्टि करें कि `JOB_DESCRIPTION_INSTRUCTIONS` में एक `[PARSED RESUME PASS-THROUGH]` रिले नियम मौजूद है:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
अगर इनमें से कोई निर्देश ब्लॉक स्कैफ़ोल्ड विज़ार्ड का स्टब है, तो उसे यहाँ दिए गए पूरे संस्करण से बदलें: [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent “उपयुक्तता स्कोर की गणना नहीं कर सकता - कोई JD नहीं दिया गया” आउटपुट देता है

यह ऊपर बताए गए उसी मूल कारण का मामला है। MatchingAgent को JD Agent का आउटपुट मिला, लेकिन `[PARSED RESUME PASS-THROUGH]` सेक्शन मौजूद नहीं था या खाली था, इसलिए वह दोनों प्रोफ़ाइलों की तुलना नहीं कर सका। पुष्टि करें कि:
1. `JOB_DESCRIPTION_INSTRUCTIONS` में रिले नियम शामिल है: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` एजेंट को इन्हें खोजने का निर्देश देता है: `[JD REQUIREMENTS]` और `[PARSED RESUME PASS-THROUGH]` सेक्शन।

दोनों निर्देश ब्लॉक को यहाँ दिए गए पूरे संस्करणों से बदलें: [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### जवाब दो बार दिखाई देता है

**लक्षण:** GapAnalyzer का आउटपुट (या पूरे पाइपलाइन का आउटपुट) Agent Inspector के जवाब में दो बार दिखाई देता है।

**कारण:** `WorkflowBuilder` आने वाले एजों के लिए OR-सेमांटिक्स का उपयोग करता है—डाउनस्ट्रीम एक्ज़ीक्यूटर जैसे ही सक्रिय हो जाता है, जब **कोई भी** पिछला एक्ज़ीक्यूटर पूरा हो जाता है। अगर `matching_executor` के दो आने वाले एज हैं (एक `resume_executor` से और एक `jd_executor`)से, तो यह दो बार सक्रिय होता है: एक बार ResumeParser पूरा होने पर और फिर JD Agent पूरा होने पर। इसके बाद GapAnalyzer भी दो बार चलता है।

**समाधान:** सुनिश्चित करें कि `WorkflowBuilder` ग्राफ़ बिना किसी फैन-इन के एक सख़्त अनुक्रमिक पाइपलाइन हो:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

अगर कोई अतिरिक्त `.add_edge(resume_executor, matching_executor)` लाइन है, तो उसे हटा दें। JD Agent के आउटपुट में मौजूद `[PARSED RESUME PASS-THROUGH]` रिले से MatchingAgent को पहले ही रिज़्यूमे का ऐक्सेस मिल जाता है।

---

## परिवेश और कॉन्फ़िगरेशन से जुड़ी समस्याएँ

### गुम या गलत `.env` मान

फ़ाइल `.env` में होनी चाहिए `PersonalCareerCopilot/` डायरेक्टरी (के समान स्तर पर `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

अपेक्षित `.env` सामग्री:

**पथ A - Foundry क्लाउड:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**पथ B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> दोनों पथों में `FOUNDRY_PROJECT_ENDPOINT`का उपयोग होता है। मान अलग होता है: क्लाउड में `https://` Foundry एंडपॉइंट होता है; लोकल में `http://localhost:5273/v1`चलाएँ `foundry model list` ताकि पथ B के लिए मॉडल का सटीक उपनाम पता चल सके।

> **अपना `FOUNDRY_PROJECT_ENDPOINT`:** 
- खोजने के लिए **VS Code में Foundry Toolkit** साइडबार खोलें → अपने प्रोजेक्ट पर राइट-क्लिक करें → **Copy Project Endpoint**. 
- या यहाँ जाएँ: [Azure Portal](https://portal.azure.com) → अपना Foundry प्रोजेक्ट → **Overview** → **Project endpoint**.

> **अपना `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** खोजने के लिए Foundry Toolkit साइडबार में अपना प्रोजेक्ट खोलें → **Models** → अपने डिप्लॉय किए गए मॉडल का नाम खोजें (उदाहरण के लिए, `gpt-4.1-mini`).

### परिवेश वेरिएबल की प्राथमिकता

`main.py` का उपयोग करता है `load_dotenv(override=True)`जिसका अर्थ है:

| प्राथमिकता | स्रोत | दोनों सेट होने पर किसका उपयोग होगा? |
|----------|--------|------------------------|
| 1 (सबसे अधिक) | `.env` फ़ाइल | हाँ |
| 2 | शेल / कंटेनर परिवेश वेरिएबल | तभी उपयोग होता है जब वही कुंजी यहाँ मौजूद न हो: `.env` |

लोकल डेवलपमेंट में, इसका अर्थ है कि `.env` सत्य का स्रोत है (संपादन से `.env` रन तुरंत प्रभावित होते हैं)। होस्ट किए गए डिप्लॉयमेंट में, Foundry कंटेनर स्तर पर परिवेश वेरिएबल जोड़ता है; चूँकि `.env` इस लैब सेटअप के लिए डिप्लॉय की गई इमेज का हिस्सा नहीं है, इसलिए कंटेनर में जोड़े गए मान उपयोग होते हैं।

---

## संस्करण संगतता

### पैकेज संस्करण मैट्रिक्स

मल्टी-एजेंट वर्कफ़्लो के लिए पैकेज के खास संस्करण आवश्यक हैं। संस्करण मेल न खाने पर रनटाइम त्रुटियाँ होती हैं।

| पैकेज | आवश्यक संस्करण | जाँच कमांड |
|---------|-----------------|---------------|
| `agent-framework-foundry` | नवीनतम | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | नवीनतम | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | नवीनतम | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### आम संस्करण त्रुटियाँ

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

### सभी संस्करणों की एक साथ पुष्टि करें

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

अपेक्षित आउटपुट:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## डिप्लॉयमेंट से जुड़ी समस्याएँ

### डिप्लॉयमेंट के बाद कंटेनर शुरू नहीं होता

1. **कंटेनर लॉग देखें:**
   - खोलें **Foundry Toolkit** साइडबार → अपने प्रोजेक्ट के अंतर्गत, क्लिक करें **Agents** → **Hosted Agent** टैब → अपने एजेंट पर क्लिक करें। इसमें **Status** को **Details** टैब में देखें, फिर **Playground** टैब खोलें और **Logs** टैब का उपयोग **Session Details** पैनल में कंटेनर का आउटपुट देखने के लिए करें।
   - Python स्टैक ट्रेस या गुम मॉड्यूल से जुड़ी त्रुटियाँ खोजें।

2. **कंटेनर शुरू होने में आने वाली आम विफलताएँ:**

   | लॉग में त्रुटि | कारण | समाधान |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` पैकेज मौजूद नहीं है | पैकेज जोड़ें, फिर दोबारा डिप्लॉय करें |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` या `.env` परिवेश वेरिएबल सेट नहीं हैं | सेक्शन अपडेट करें `agent.yaml` → `environment_variables` सेक्शन (होस्ट किए गए) या `.env` (लोकल) |
   | `azure.identity.CredentialUnavailableError` | Managed Identity कॉन्फ़िगर नहीं है | Foundry इसे अपने-आप सेट करता है—सुनिश्चित करें कि आप एक्सटेंशन के ज़रिए डिप्लॉय कर रहे हैं |
   | `OSError: port 8088 already in use` | Dockerfile में गलत पोर्ट दिया गया है या पोर्ट का टकराव है | Dockerfile में `EXPOSE 8088` की पुष्टि करें और `CMD ["python", "main.py"]` |
   | कंटेनर कोड 1 के साथ बंद हो जाता है | में अनहैंडल्ड अपवाद `main()` | पहले लोकल पर परीक्षण करें ([मॉड्यूल 5](05-test-locally.md)) डिप्लॉय करने से पहले त्रुटियाँ पकड़ने के लिए |

3. **ठीक करने के बाद दोबारा डिप्लॉय करें:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: डिप्लॉय Hosted Agent** → उसी एजेंट को चुनें → नया संस्करण डिप्लॉय करें।

### डिप्लॉयमेंट में बहुत समय लगता है

मल्टी-एजेंट कंटेनर शुरू होने में अधिक समय लेते हैं, क्योंकि स्टार्टअप पर वे 4 एजेंट इंस्टेंस बनाते हैं। शुरू होने में आम तौर पर इतना समय लगता है:

| चरण | अपेक्षित अवधि |
|-------|------------------|
| कंटेनर इमेज बनाना | 1-3 मिनट |
| इमेज को ACR पर पुश करना | 30-60 सेकंड |
| कंटेनर शुरू होना (एकल एजेंट) | 15-30 सेकंड |
| कंटेनर शुरू होना (मल्टी-एजेंट) | 30-120 सेकंड |
| Playground में एजेंट उपलब्ध होना | "Started" के 1-2 मिनट बाद |

> अगर "Pending" स्थिति 5 मिनट से ज़्यादा बनी रहती है, तो त्रुटियों के लिए कंटेनर लॉग देखें।

---

## RBAC और अनुमति से जुड़ी समस्याएँ

### `403 Forbidden` या `AuthorizationFailed`

आपके पास अपने Foundry प्रोजेक्ट पर **[Foundry User](https://aka.ms/foundry-ext-project-role)** भूमिका होनी चाहिए (जिसका पुराना नाम था **Azure AI User** - भूमिका ID वही है):

1. यहाँ जाएँ: [Azure Portal](https://portal.azure.com) → अपना Foundry **प्रोजेक्ट** संसाधन।
2. क्लिक करें **Access control (IAM)** → **Role assignments**.
3. अपना नाम खोजें → पुष्टि करें कि **Foundry User** (या पुराना लेबल **Azure AI User**) सूची में मौजूद है।
4. अगर मौजूद नहीं है: **जोड़ें** → **Add role assignment** → खोजें **Foundry User** → इसे अपने खाते को असाइन करें।

विवरण के लिए देखें [Microsoft Foundry के लिए RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) दस्तावेज़।

### मॉडल डिप्लॉयमेंट ऐक्सेस नहीं किया जा सकता

अगर एजेंट मॉडल से जुड़ी त्रुटियाँ लौटाता है:

1. मॉडल डिप्लॉय हुआ है या नहीं, इसकी पुष्टि करें: Foundry साइडबार → प्रोजेक्ट खोलें → **Models** → देखें कि `gpt-4.1-mini` (या आपका मॉडल) इस स्थिति में है **Succeeded**.
2. पुष्टि करें कि डिप्लॉयमेंट का नाम मेल खाता है: तुलना करें `AZURE_AI_MODEL_DEPLOYMENT_NAME` में `.env` (या `agent.yaml`) साइडबार में दिए गए वास्तविक डिप्लॉयमेंट नाम से।
3. अगर डिप्लॉयमेंट की अवधि समाप्त हो गई है (मुफ़्त टियर): यहाँ से फिर डिप्लॉय करें [Model Catalog](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: Model Catalog खोलें**).

---

## Foundry Local से जुड़ी समस्याएँ (पथ B)

### Foundry Local सेवा नहीं चल रही

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| लक्षण | कारण | समाधान |
|---------|-------|-----|
| हेल्थ चेक यह लौटाता है `503` | सेवा शुरू नहीं हुई | `foundry local start` या क्लिक करें **Start** Foundry Toolkit साइडबार में |
| हेल्थ चेक का समय समाप्त हो जाता है | मॉडल अब भी लोड हो रहा है | शुरू करने के बाद 30–60 सेकंड प्रतीक्षा करें; बड़े मॉडल अधिक समय लेते हैं |
| `StatusCode: 404` पर `/v1/health` | गलत पोर्ट | डिफ़ॉल्ट पोर्ट है `5273`। वास्तविक पोर्ट पता करने के लिए देखें `foundry local status` वास्तविक पोर्ट |
| संसाधन पर्याप्त नहीं हैं | Foundry Local को चाहिए ~4 GB खाली RAM | अन्य ऐप्लिकेशन बंद करें |
| मॉडल डाउनलोड विफल होता है | डिस्क में जगह कम है | मॉडल 2–8 GB के होते हैं। जगह खाली करें, फिर `foundry model pull <name>` |

### मॉडल का नाम मेल नहीं खाता

```powershell
# List downloaded models and their exact aliases
foundry model list
```

सेट करें `AZURE_AI_MODEL_DEPLOYMENT_NAME` में `.env` दिखाए गए सटीक उपनाम पर (उदाहरण के लिए, `phi-4-mini`, न कि `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` लोकल रन पर (पथ B)

लैब का `main.py` उपयोग करता है `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`। Foundry Local के लिए इस वेरिएबल का स्थानीय सेवा की ओर संकेत करना ज़रूरी है - **न कि** `AZURE_AI_PROJECT_ENDPOINT`। सुनिश्चित करें कि आपकी `.env` में यह मौजूद है:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP टूल अब भी आउटबाउंड कॉल करता है (पथ B)

यह अपेक्षित व्यवहार है। `search_microsoft_learn_for_plan` टूल सीखने के संसाधन यहाँ से प्राप्त करता है `https://learn.microsoft.com/api/mcp`. **नेटवर्क पर केवल स्किल-नाम की क्वेरी** भेजी जाती है—रिज़्यूमे और JD टेक्स्ट पूरी तरह आपके डिवाइस पर प्रोसेस होते हैं और कभी भेजे नहीं जाते। अगर पूरी तरह ऑफ़लाइन संचालन आवश्यक है, तो टूल में एक `try/except` फ़ॉलबैक जोड़ें, जो स्थिर `learn.microsoft.com` URL लौटाए, जब एंडपॉइंट उपलब्ध न हो।

---

## मदद प्राप्त करना

अगर ऊपर दिए गए समाधान आज़माने के बाद भी समस्या हल नहीं हुई:

1. **सर्वर लॉग देखें** - अधिकतर त्रुटियों में टर्मिनल पर Python स्टैक ट्रेस मिलता है। पूरा ट्रेसबैक पढ़ें।
2. **त्रुटि संदेश खोजें** - त्रुटि का टेक्स्ट कॉपी करें और यहाँ खोजें: [Microsoft Q&A पर Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **समस्या दर्ज करें** - यहाँ समस्या दर्ज करें: [वर्कशॉप रिपॉज़िटरी](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) और इसमें ये जानकारी दें:
   - त्रुटि संदेश या स्क्रीनशॉट
   - आपके पैकेज संस्करण (`pip list | Select-String "agent-framework"`)
   - आपका Python संस्करण (`python --version`)
   - क्या समस्या लोकल पर है या डिप्लॉयमेंट के बाद

---

### जाँच बिंदु

- [ ] आप जानते हैं कि `.env` कॉन्फ़िगरेशन से जुड़ी समस्याओं की जाँच और समाधान कैसे करें
- [ ] आप पुष्टि कर सकते हैं कि पैकेज संस्करण आवश्यक मैट्रिक्स से मेल खाते हैं
- [ ] आप जानते हैं कि डिप्लॉयमेंट विफलताओं के लिए कंटेनर लॉग कैसे देखें
- [ ] आप Azure Portal में RBAC भूमिकाओं की पुष्टि कर सकते हैं

---

**पिछला:** [07 - Playground में पुष्टि करें](07-verify-in-playground.md) · **अगला:** [09 - सारांश →](09-summary.md) · **होम:** [लैब 02 README](../README.md) · [वर्कशॉप होम](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
इस दस्तावेज़ का अनुवाद AI अनुवाद सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) का उपयोग करके किया गया है। जबकि हम सटीकता के लिए प्रयास करते हैं, कृपया ध्यान दें कि स्वचालित अनुवादों में त्रुटियाँ या अशुद्धियाँ हो सकती हैं। मूल दस्तावेज़ अपनी मूल भाषा में ही प्रामाणिक स्रोत माना जाना चाहिए। महत्वपूर्ण जानकारी के लिए, पेशेवर मानव अनुवाद की सिफारिश की जाती है। इस अनुवाद के उपयोग से उत्पन्न किसी भी गलतफहमी या गलत व्याख्या के लिए हम उत्तरदायी नहीं हैं।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->