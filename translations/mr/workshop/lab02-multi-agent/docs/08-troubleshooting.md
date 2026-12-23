# मॉड्यूल 8 - समस्यानिवारण

या मॉड्यूलमध्ये मल्टी-एजंट वर्कफ्लोसाठी विशिष्ट सामान्य त्रुटी, त्यांचे निराकरण आणि डीबगिंग धोरणे समाविष्ट आहेत.

## एजंट आउटपुटमधील समस्या

### GapAnalyzer म्हणतो “माझ्याकडे अजूनही जुळणारा अहवाल नाही”

**लक्षण:** GapAnalyzer च्या प्रतिसादात “Missing Skills” आणि “Certification Gaps” असलेला जुळणारा अहवाल पेस्ट करण्यास सांगितले जाते. तुम्ही रेझ्युमे आणि नोकरीचे वर्णन दोन्ही पाठवले असतानाही असे घडते.

**कारण:** JD मजकूर पुढे JD Agent कडे पाठवला गेला नाही. `context_mode="last_agent"`, `resume_executor` हा एकमेव executor आहे ज्याला वापरकर्त्याचा मूळ संदेश कधीही दिसतो. जर `RESUME_PARSER_INSTRUCTIONS` त्याच्या आउटपुटमध्ये JD मजकूर समाविष्ट करत नसेल, तर JD Agent कडे विश्लेषण करण्यासाठी JD नसतो, MatchingAgent जुळणीचा गुण मोजू शकत नाही आणि GapAnalyzer ला अर्थहीन इनपुट मिळते.

**निदान:**

सर्व्हर लॉगमध्ये MatchingAgent span शोधा. त्यात पुढील मजकूर असल्यास:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
फॉरवर्डिंगची व्यवस्था नसलेली किंवा बिघडलेली आहे.

**निराकरण:** याची खात्री करा की `RESUME_PARSER_INSTRUCTIONS` मधील `main.py` मध्ये एक `[JOB DESCRIPTION PASS-THROUGH]` विभाग आणि नियम आहे:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
तसेच याची खात्री करा की `JOB_DESCRIPTION_INSTRUCTIONS` मध्ये एक `[PARSED RESUME PASS-THROUGH]` रिले नियम आहे:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
यांपैकी कोणताही सूचना-ब्लॉक स्कॅफोल्ड विझार्डमधील नमुना असल्यास, त्याऐवजी येथील संपूर्ण आवृत्ती वापरा: [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent आउटपुट देतो “Cannot compute fit score - no JD provided”

याचे मूळ कारण वर दिलेल्या कारणासारखेच आहे. MatchingAgent ला JD Agent चे आउटपुट मिळाले, पण `[PARSED RESUME PASS-THROUGH]` विभाग गहाळ किंवा रिकामा होता, त्यामुळे तो दोन्ही प्रोफाइलची तुलना करू शकला नाही. याची खात्री करा:
1. `JOB_DESCRIPTION_INSTRUCTIONS` मध्ये रिले नियम समाविष्ट आहे: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` एजंटला शोधण्यास सांगते `[JD REQUIREMENTS]` आणि `[PARSED RESUME PASS-THROUGH]` विभाग.

दोन्ही सूचना-ब्लॉक्स येथील संपूर्ण आवृत्त्यांनी बदला: [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### प्रतिसाद दोनदा दिसतो

**लक्षण:** GapAnalyzer आउटपुट (किंवा संपूर्ण पाइपलाइन आउटपुट) Agent Inspector प्रतिसादात दोनदा दिसते.

**कारण:** `WorkflowBuilder` येणाऱ्या कडांसाठी OR-सेमॅंटिक्स वापरते — डाउनस्ट्रीम executor सुरू होतो, जेव्हा **कोणताही** पूर्ववर्ती पूर्ण होतो. जर `matching_executor` ला दोन येणाऱ्या कडा असतील (एक `resume_executor` पासून आणि दुसरी `jd_executor`)पासून, तर तो दोनदा सुरू होतो: एकदा ResumeParser पूर्ण झाल्यावर आणि पुन्हा JD Agent पूर्ण झाल्यावर. त्यामुळे GapAnalyzer देखील दोनदा चालतो.

**निराकरण:** याची खात्री करा की `WorkflowBuilder` ग्राफ हा fan-in नसलेली, काटेकोरपणे अनुक्रमिक पाइपलाइन आहे:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

तुमच्याकडे एखादी अनावश्यक `.add_edge(resume_executor, matching_executor)` ओळ असल्यास, ती काढून टाका. `[PARSED RESUME PASS-THROUGH]` JD Agent च्या आउटपुटमधील रिले आधीच MatchingAgent ला रेझ्युमे उपलब्ध करून देते.

---

## पर्यावरण आणि कॉन्फिगरेशनशी संबंधित समस्या

### गहाळ किंवा चुकीची `.env` मूल्ये

ही `.env` फाइल `PersonalCareerCopilot/` डिरेक्टरीमध्ये असणे आवश्यक आहे (याच स्तरावर `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

अपेक्षित `.env` मजकूर:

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

> दोन्ही पथांमध्ये `FOUNDRY_PROJECT_ENDPOINT`वापरले जाते. मूल्य वेगळे असते: क्लाउडमध्ये `https://` Foundry endpoint; स्थानिक पातळीवर `http://localhost:5273/v1`चालवा `foundry model list` पथ B साठी अचूक मॉडेल उपनाम निश्चित करण्यासाठी.

> **तुमचा `FOUNDRY_PROJECT_ENDPOINT`:** 
- उघडा **Foundry Toolkit** VS Code मधील साइडबार → तुमच्या प्रोजेक्टवर उजवे-क्लिक करा → **प्रोजेक्ट Endpoint कॉपी करा**. 
- किंवा येथे जा [Azure Portal](https://portal.azure.com) → तुमचा Foundry प्रोजेक्ट → **आढावा** → **प्रोजेक्ट endpoint**.

> **तुमचा `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** Foundry Toolkit साइडबारमध्ये, तुमचा प्रोजेक्ट विस्तृत करा → **मॉडेल्स** → तैनात केलेल्या मॉडेलचे नाव शोधा (उदा., `gpt-4.1-mini`).

### Env var प्राधान्यक्रम

`main.py` वापरते `load_dotenv(override=True)`, याचा अर्थ:

| प्राधान्य | स्रोत | दोन्ही सेट असल्यास कोणते लागू होते? |
|----------|--------|------------------------|
| 1 (सर्वाधिक) | `.env` फाइल | होय |
| 2 | शेल / कंटेनर पर्यावरण व्हेरिएबल | तीच की येथे उपस्थित नसल्यास वापरले जाते: `.env` |

स्थानिक विकासात, यामुळे `.env` अधिकृत स्रोत बनते (संपादित केल्याने `.env` रनवर त्वरित परिणाम होतो). होस्टेड तैनातीमध्ये, Foundry कंटेनर स्तरावर पर्यावरण व्हेरिएबल्स इंजेक्ट करते; या लॅब सेटअपसाठी तैनात इमेजमध्ये `.env` समाविष्ट नसल्यामुळे, इंजेक्ट केलेली कंटेनर मूल्ये वापरली जातात.

---

## आवृत्ती सुसंगतता

### पॅकेज आवृत्ती मॅट्रिक्स

मल्टी-एजंट वर्कफ्लोसाठी विशिष्ट पॅकेज आवृत्त्या आवश्यक आहेत. विसंगत आवृत्त्यांमुळे रनटाइम त्रुटी निर्माण होतात.

| पॅकेज | आवश्यक आवृत्ती | तपासणी कमांड |
|---------|-----------------|---------------|
| `agent-framework-foundry` | latest | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | latest | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | latest | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### सामान्य आवृत्ती त्रुटी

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

### सर्व आवृत्त्या एकाच वेळी तपासा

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

## तैनातीतील समस्या

### तैनातीनंतर कंटेनर सुरू होत नाही

1. **कंटेनर लॉग तपासा:**
   - उघडा **Foundry Toolkit** साइडबार → तुमच्या प्रोजेक्टखाली, क्लिक करा **एजंट्स** → **Hosted Agent** टॅब → तुमच्या एजंटवर क्लिक करा. तपासा **स्थिती** मध्ये **तपशील** टॅब, नंतर उघडा **Playground** टॅब आणि वापरा **Logs** टॅब **Session Details** पॅनेलमध्ये कंटेनरचे आउटपुट पाहण्यासाठी.
   - Python स्टॅक ट्रेस किंवा गहाळ मॉड्यूलच्या त्रुटी शोधा.

2. **कंटेनर सुरू होताना येणाऱ्या सामान्य त्रुटी:**

   | लॉगमधील त्रुटी | कारण | निराकरण |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` पॅकेज गहाळ आहे | पॅकेज जोडा आणि पुन्हा तैनात करा |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` किंवा `.env` env vars सेट केलेले नाहीत | अपडेट करा `agent.yaml` → `environment_variables` विभाग (होस्टेड) किंवा `.env` (स्थानिक) |
   | `azure.identity.CredentialUnavailableError` | Managed Identity कॉन्फिगर केलेली नाही | Foundry हे आपोआप सेट करते — तुम्ही extension द्वारे तैनात करत आहात याची खात्री करा |
   | `OSError: port 8088 already in use` | Dockerfile मध्ये चुकीचा पोर्ट उघडला आहे किंवा पोर्टचा संघर्ष आहे | पडताळा `EXPOSE 8088` Dockerfile मध्ये आणि `CMD ["python", "main.py"]` |
   | कंटेनर code 1 सह बंद होतो | यामधील न हाताळलेला अपवाद `main()` | आधी स्थानिक पातळीवर चाचणी करा ([मॉड्यूल 5](05-test-locally.md)) तैनातीपूर्वी त्रुटी शोधण्यासाठी |

3. **दुरुस्ती केल्यानंतर पुन्हा तैनात करा:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Hosted Agent तैनात करा** → तोच एजंट निवडा → नवीन आवृत्ती तैनात करा.

### तैनातीला खूप वेळ लागतो

मल्टी-एजंट कंटेनर सुरू होण्यास जास्त वेळ लागतो, कारण सुरू होताना ते 4 एजंट instance तयार करतात. सुरू होण्याचा सामान्य कालावधी:

| टप्पा | अपेक्षित कालावधी |
|-------|------------------|
| कंटेनर इमेज बिल्ड | 1-3 मिनिटे |
| इमेज ACR वर पुश करणे | 30-60 सेकंद |
| कंटेनर सुरू होणे (एकल एजंट) | 15-30 सेकंद |
| कंटेनर सुरू होणे (मल्टी-एजंट) | 30-120 सेकंद |
| Playground मध्ये एजंट उपलब्ध | "Started" झाल्यानंतर 1-2 मिनिटे |

> "Pending" स्थिती 5 मिनिटांपेक्षा जास्त काळ राहिल्यास, त्रुटींसाठी कंटेनर लॉग तपासा.

---

## RBAC आणि परवानगीच्या समस्या

### `403 Forbidden` किंवा `AuthorizationFailed`

तुम्हाला तुमच्या Foundry प्रोजेक्टवर **[Foundry User](https://aka.ms/foundry-ext-project-role)** भूमिका आवश्यक आहे (पूर्वीचे नाव **Azure AI User** — भूमिका ID बदललेला नाही):

1. येथे जा [Azure Portal](https://portal.azure.com) → तुमचा Foundry **प्रोजेक्ट** संसाधन.
2. क्लिक करा **प्रवेश नियंत्रण (IAM)** → **भूमिका नियुक्त्या**.
3. तुमचे नाव शोधा → याची खात्री करा की **Foundry User** (किंवा जुने लेबल **Azure AI User**) सूचीत आहे.
4. नसल्यास: **जोडा** → **भूमिका नियुक्ती जोडा** → शोधा **Foundry User** → तुमच्या खात्याला नियुक्त करा.

तपशीलांसाठी [Microsoft Foundry साठी RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) दस्तऐवज पाहा.

### मॉडेल तैनातीला प्रवेश मिळत नाही

एजंटकडून मॉडेल-संबंधित त्रुटी आल्यास:

1. मॉडेल तैनात केले आहे याची पडताळणी करा: Foundry साइडबार → प्रोजेक्ट विस्तृत करा → **मॉडेल्स** → यापैकी शोधा `gpt-4.1-mini` (किंवा तुमचे मॉडेल) ज्याची स्थिती **Succeeded**.
2. तैनातीचे नाव जुळते याची पडताळणी करा: तुलना करा `AZURE_AI_MODEL_DEPLOYMENT_NAME` मध्ये `.env` (किंवा `agent.yaml`) साइडबारमधील प्रत्यक्ष तैनातीच्या नावाशी.
3. तैनातीची मुदत संपली असल्यास (फ्री टियर): येथून पुन्हा तैनात करा [Model Catalog](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: Model Catalog उघडा**).

---

## Foundry Local संबंधी समस्या (पथ B)

### Foundry Local सेवा चालू नाही

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| लक्षण | कारण | निराकरण |
|---------|-------|-----|
| आरोग्य तपासणीत असे दिसते `503` | सेवा सुरू केलेली नाही | `foundry local start` किंवा क्लिक करा **सुरू करा** Foundry Toolkit साइडबारमध्ये |
| आरोग्य तपासणीची वेळ संपते | मॉडेल अजूनही लोड होत आहे | सुरू केल्यानंतर 30–60 सेकंद थांबा; मोठी मॉडेल्स अधिक वेळ घेतात |
| `StatusCode: 404` वर `/v1/health` | चुकीचा पोर्ट | डीफॉल्ट आहे `5273`. तपासा `foundry local status` प्रत्यक्ष पोर्टसाठी |
| अपुरे संसाधने | Foundry Local ला ~4 GB RAM मोकळी | इतर अॅप्लिकेशन्स बंद करा |
| मॉडेल डाउनलोड अयशस्वी होते | डिस्कवर कमी जागा | मॉडेल्स 2–8 GB आकाराची असतात. जागा मोकळी करा, नंतर `foundry model pull <name>` |

### मॉडेलच्या नावात विसंगती

```powershell
# List downloaded models and their exact aliases
foundry model list
```

सेट करा `AZURE_AI_MODEL_DEPLOYMENT_NAME` मध्ये `.env` दाखवलेल्या अचूक उपनामावर (उदा., `phi-4-mini`, `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` स्थानिक रनवर (पथ B)

लॅबमधील `main.py` वापरते `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`. Foundry Local ला हे व्हेरिएबल स्थानिक सेवेकडे निर्देशित करणे आवश्यक आहे — **हे नव्हे** `AZURE_AI_PROJECT_ENDPOINT`. तुमच्या `.env` मध्ये हे असल्याची खात्री करा:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP टूल अजूनही बाह्य कॉल करते (पथ B)

हे अपेक्षित आहे. `search_microsoft_learn_for_plan` टूल येथून शिकण्याची संसाधने मिळवते `https://learn.microsoft.com/api/mcp`. **फक्त कौशल्याच्या नावाची क्वेरी** नेटवर्कवरून जाते — रेझ्युमे आणि JD मजकूर पूर्णपणे तुमच्या डिव्हाइसवरच प्रक्रिया केला जातो आणि कधीही पाठवला जात नाही. पूर्णपणे ऑफलाइन काम करणे आवश्यक असल्यास, टूलमध्ये एक `try/except` फॉलबॅक जोडा, जो endpoint उपलब्ध नसताना स्थिर `learn.microsoft.com` URL परत करतो.

---

## मदत मिळवा

वरील निराकरणे करून पाहिल्यानंतरही अडचण येत असल्यास:

1. **सर्व्हर लॉग तपासा** - बहुतेक त्रुटी टर्मिनलमध्ये Python स्टॅक ट्रेस तयार करतात. संपूर्ण ट्रेसबॅक वाचा.
2. **त्रुटी संदेश शोधा** - त्रुटीचा मजकूर कॉपी करून येथे शोधा [Foundry Agent Service साठी Microsoft Q&A](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **समस्या नोंदवा** - येथे समस्या नोंदवा [वर्कशॉप रिपॉझिटरी](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) आणि पुढील माहिती द्या:
   - त्रुटी संदेश किंवा स्क्रीनशॉट
   - तुमच्या पॅकेज आवृत्त्या (`pip list | Select-String "agent-framework"`)
   - तुमची Python आवृत्ती (`python --version`)
   - समस्या स्थानिक पातळीवर आहे की तैनातीनंतर, हे

---

### तपासणी बिंदू

- [ ] तुम्हाला तपासणी आणि दुरुस्ती कशी करायची हे माहीत आहे `.env` कॉन्फिगरेशनच्या समस्या
- [ ] पॅकेज आवृत्त्या आवश्यक मॅट्रिक्सशी जुळतात याची तुम्ही पडताळणी करू शकता
- [ ] तैनातीतील बिघाडांसाठी कंटेनर लॉग कसे तपासायचे हे तुम्हाला माहीत आहे
- [ ] Azure Portal मध्ये RBAC भूमिका पडताळू शकता

---

**मागील:** [07 - Playground मध्ये पडताळा](07-verify-in-playground.md) · **पुढील:** [09 - सारांश →](09-summary.md) · **मुख्यपृष्ठ:** [लॅब 02 README](../README.md) · [वर्कशॉप मुख्यपृष्ठ](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
हा दस्तऐवज AI भाषांतर सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) चा वापर करून अनुवादित केला आहे. जरी आम्ही अचूकतेसाठी प्रयत्न करतो, तरी कृपया लक्षात घ्या की स्वयंचलित भाषांतरांमध्ये त्रुटी किंवा अचूकतेची कमतरता असू शकते. मूळ दस्तऐवज त्याच्या मूळ भाषेत अधिकृत स्रोत मानला पाहिजे. महत्त्वाची माहिती असल्यास, व्यावसायिक मानवी भाषांतराची शिफारस केली जाते. या भाषांतराच्या वापरामुळे उद्भवणाऱ्या कोणत्याही गैरसमज किंवा चुकीच्या अर्थलावणीसाठी आम्ही जबाबदार नाही.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->