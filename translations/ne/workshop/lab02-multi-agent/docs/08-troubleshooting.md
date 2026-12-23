# मोड्युल 8 - समस्या निवारण

यस मोड्युलमा बहु-एजेन्ट कार्यप्रवाहसँग सम्बन्धित सामान्य त्रुटि, समाधान र डिबगिङ रणनीतिहरू समेटिएका छन्।

## एजेन्टको आउटपुटसम्बन्धी समस्याहरू

### GapAnalyzer ले “मसँग अझै मिल्दो रिपोर्ट छैन” भन्छ

**लक्षण:** GapAnalyzer को प्रतिक्रियाले “Missing Skills” र “Certification Gaps” भएका मिल्दो रिपोर्ट टाँस्न अनुरोध गर्छ। तपाईंले रिजुमे र जागिरको विवरण दुवै पठाउँदा पनि यस्तो हुन सक्छ।

**कारण:** JD को पाठ JD Agent मा अगाडि पठाइएको थिएन। `context_mode="last_agent"`, `resume_executor` निम्नले मात्र प्रयोगकर्ताको मूल सन्देश देख्छ। यदि `RESUME_PARSER_INSTRUCTIONS` ले आफ्नो आउटपुटमा JD को पाठ समावेश गरेन भने, JD Agent सँग पार्स गर्न JD हुँदैन, MatchingAgent ले मिलान स्कोर गणना गर्न सक्दैन र GapAnalyzer ले अर्थहीन इनपुट पाउँछ।

**निदान:**

सर्भर लगहरूमा MatchingAgent span खोज्नुहोस्। यसमा निम्न कुरा भए:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
अगाडि पठाउने व्यवस्था हराएको वा बिग्रिएको छ।

**समाधान:** यकिन गर्नुहोस् कि `RESUME_PARSER_INSTRUCTIONS` मा रहेको `main.py` मा एउटा `[JOB DESCRIPTION PASS-THROUGH]` खण्ड र निम्न नियम छन्:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
यो पनि यकिन गर्नुहोस् कि `JOB_DESCRIPTION_INSTRUCTIONS` मा एउटा `[PARSED RESUME PASS-THROUGH]` रिले नियम छ:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
यदि कुनै निर्देशन ब्लक scaffold wizard बाट आएको खाली ढाँचा हो भने, त्यसलाई यहाँको पूर्ण संस्करणले बदल्नुहोस् [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent ले “Cannot compute fit score - no JD provided” आउटपुट गर्छ

यो माथिको समस्याकै मूल कारण हो। MatchingAgent ले JD Agent को आउटपुट पायो, तर `[PARSED RESUME PASS-THROUGH]` खण्ड हराएको वा खाली थियो, त्यसैले यसले दुई प्रोफाइलको तुलना गर्न सकेन। यकिन गर्नुहोस्:
1. `JOB_DESCRIPTION_INSTRUCTIONS` मा रिले नियम समावेश छ: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` एजेन्टलाई खोज्न निर्देशन दिन्छ `[JD REQUIREMENTS]` र `[PARSED RESUME PASS-THROUGH]` खण्डहरू।

दुवै निर्देशन ब्लकलाई यहाँका पूर्ण संस्करणले बदल्नुहोस् [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### प्रतिक्रिया दुई पटक देखिन्छ

**लक्षण:** GapAnalyzer को आउटपुट (वा सम्पूर्ण पाइपलाइनको आउटपुट) Agent Inspector को प्रतिक्रियामा दुई पटक देखिन्छ।

**कारण:** `WorkflowBuilder` ले आउने किनारहरूका लागि OR-semantics प्रयोग गर्छ - तलको executor तुरुन्तै चल्छ जब **कुनै पनि** पूर्ववर्ती कार्य पूरा हुन्छ। यदि `matching_executor` मा आउने दुई किनारा छन् (एउटा `resume_executor` बाट र अर्को `jd_executor`)बाट, यो दुई पटक चल्छ: पहिले ResumeParser पूरा हुँदा र फेरि JD Agent पूरा हुँदा। त्यसपछि GapAnalyzer पनि दुई पटक चल्छ।

**समाधान:** यकिन गर्नुहोस् कि `WorkflowBuilder` ग्राफमा fan-in नभई कडाइका साथ क्रमिक पाइपलाइन छ:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

यदि कुनै अनावश्यक `.add_edge(resume_executor, matching_executor)` पङ्क्ति छ भने, हटाउनुहोस्। JD Agent को आउटपुटमा रहेको `[PARSED RESUME PASS-THROUGH]` रिलेले MatchingAgent लाई रिजुमेमा पहुँच दिन्छ।

---

## वातावरण र कन्फिगरेसनसम्बन्धी समस्याहरू

### हराएका वा गलत `.env` मानहरू

फाइल `.env` मा हुनुपर्छ `PersonalCareerCopilot/` डाइरेक्टरी (को समान स्तरमा `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

अपेक्षित `.env` सामग्री:

**मार्ग A - Foundry cloud:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**मार्ग B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> दुवै मार्गले `FOUNDRY_PROJECT_ENDPOINT`प्रयोग गर्छन्, तर मान फरक हुन्छ: cloud ले `https://` Foundry endpoint प्रयोग गर्छ; local ले `http://localhost:5273/v1`चलाउनुहोस् `foundry model list` मार्ग B का लागि ठ्याक्कै model alias पुष्टि गर्न।

> **आफ्नो `FOUNDRY_PROJECT_ENDPOINT`:** 
- खोल्नुहोस् **Foundry Toolkit** VS Code को sidebar मा → आफ्नो project मा दायाँ-क्लिक गर्नुहोस् → **Copy Project Endpoint**. 
- वा यहाँ जानुहोस् [Azure Portal](https://portal.azure.com) → आफ्नो Foundry project → **Overview** → **Project endpoint**.

> **आफ्नो `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** Foundry Toolkit sidebar मा, आफ्नो project विस्तार गर्नुहोस् → **Models** → आफ्नो deploy गरिएको model को नाम खोज्नुहोस् (जस्तै, `gpt-4.1-mini`).

### वातावरणीय चरको प्राथमिकता

`main.py` ले `load_dotenv(override=True)`प्रयोग गर्छ, जसको अर्थ:

| प्राथमिकता | स्रोत | दुवै सेट हुँदा कुन लागू हुन्छ? |
|----------|--------|------------------------|
| 1 (सबैभन्दा उच्च) | `.env` फाइल | हुन्छ |
| 2 | Shell / कन्टेनर वातावरणीय चर | एउटै key यहाँ नभएको बेला प्रयोग हुन्छ `.env` |

स्थानीय विकासमा, यसले `.env` लाई सत्यको मूल स्रोत बनाउँछ (सम्पादन गर्दा `.env` चलाइहरूमा तुरुन्तै प्रभाव पर्छ)। होस्ट गरिएको deployment मा, Foundry ले कन्टेनर स्तरमा वातावरणीय चरहरू हाल्छ; यस प्रयोगशाला सेटअपमा `.env` deploy गरिएको image को भाग नभएकाले, कन्टेनरमा हालिएका मानहरू प्रयोग हुन्छन्।

---

## संस्करण अनुकूलता

### प्याकेज संस्करण तालिका

बहु-एजेन्ट कार्यप्रवाहका लागि निश्चित प्याकेज संस्करणहरू आवश्यक छन्। नमिलेका संस्करणले runtime त्रुटिहरू निम्त्याउँछन्।

| प्याकेज | आवश्यक संस्करण | जाँच गर्ने आदेश |
|---------|-----------------|---------------|
| `agent-framework-foundry` | नवीनतम | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | नवीनतम | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | नवीनतम | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### सामान्य संस्करण त्रुटिहरू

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

### सबै संस्करण एकैचोटि जाँच्नुहोस्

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

## Deployment सम्बन्धी समस्याहरू

### Deployment पछि कन्टेनर सुरु हुँदैन

1. **कन्टेनर लगहरू जाँच्नुहोस्:**
   - खोल्नुहोस् **Foundry Toolkit** sidebar → आफ्नो project अन्तर्गत, क्लिक गर्नुहोस् **Agents** → **Hosted Agent** ट्याब → आफ्नो एजेन्टमा क्लिक गर्नुहोस्। जाँच्नुहोस् **Status** लाई **Details** ट्याबमा, त्यसपछि खोल्नुहोस् **Playground** ट्याब र प्रयोग गर्नुहोस् **Logs** ट्याबलाई **Session Details** प्यानलमा, कन्टेनरको आउटपुट हेर्न।
   - Python stack trace वा हराएका module सम्बन्धी त्रुटि खोज्नुहोस्।

2. **कन्टेनर सुरु हुँदा देखिने सामान्य विफलताहरू:**

   | लगमा भएको त्रुटि | कारण | समाधान |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` प्याकेज छैन | प्याकेज थपेर फेरि deploy गर्नुहोस् |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` वा `.env` वातावरणीय चरहरू सेट गरिएका छैनन् | अद्यावधिक गर्नुहोस् `agent.yaml` → `environment_variables` खण्ड (होस्ट गरिएको) वा `.env` (स्थानीय) |
   | `azure.identity.CredentialUnavailableError` | Managed Identity कन्फिगर गरिएको छैन | Foundry ले यसलाई स्वचालित रूपमा सेट गर्छ - तपाईंले extension मार्फत deploy गरिरहनुभएको छ भनी यकिन गर्नुहोस् |
   | `OSError: port 8088 already in use` | Dockerfile मा गलत पोर्ट खुलाइएको छ वा पोर्टमा द्वन्द्व छ | यकिन गर्नुहोस् `EXPOSE 8088` Dockerfile मा र `CMD ["python", "main.py"]` |
   | कन्टेनर code 1 सहित बन्द हुन्छ | मा ह्यान्डल नगरिएको अपवाद `main()` | पहिले स्थानीय रूपमा परीक्षण गर्नुहोस् ([मोड्युल 5](05-test-locally.md)) deploy गर्नुअघि त्रुटिहरू पत्ता लगाउन |

3. **समस्या समाधान गरेपछि फेरि deploy गर्नुहोस्:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent** → उही एजेन्ट चयन गर्नुहोस् → नयाँ संस्करण deploy गर्नुहोस्।

### Deployment गर्न धेरै समय लाग्छ

बहु-एजेन्ट कन्टेनर सुरु हुन बढी समय लाग्छ, किनकि सुरु हुँदा तिनले 4 वटा agent instance बनाउँछन्। सामान्य सुरुआत समय:

| चरण | अपेक्षित अवधि |
|-------|------------------|
| कन्टेनर image निर्माण | 1-3 मिनेट |
| ACR मा image push | 30-60 सेकेन्ड |
| कन्टेनर सुरु (एकल एजेन्ट) | 15-30 सेकेन्ड |
| कन्टेनर सुरु (बहु-एजेन्ट) | 30-120 सेकेन्ड |
| Playground मा एजेन्ट उपलब्ध | "Started" पछि 1-2 मिनेट |

> यदि "Pending" स्थिति 5 मिनेटभन्दा बढी कायम रह्यो भने, त्रुटिका लागि कन्टेनर लगहरू जाँच्नुहोस्।

---

## RBAC र अनुमति सम्बन्धी समस्याहरू

### `403 Forbidden` वा `AuthorizationFailed`

तपाईंलाई आफ्नो Foundry project मा **[Foundry User](https://aka.ms/foundry-ext-project-role)** भूमिका चाहिन्छ (यसलाई पहिले **Azure AI User** भनिन्थ्यो - भूमिका ID परिवर्तन भएको छैन):

1. जानुहोस् [Azure Portal](https://portal.azure.com) → आफ्नो Foundry **project** स्रोतमा।
2. क्लिक गर्नुहोस् **Access control (IAM)** → **Role assignments**.
3. आफ्नो नाम खोज्नुहोस् → यकिन गर्नुहोस् कि **Foundry User** (वा पुरानो नाम **Azure AI User**) सूचीमा छ।
4. नभएमा: **थप्नुहोस्** → **Add role assignment** → खोज्नुहोस् **Foundry User** → आफ्नो खातामा भूमिका तोक्नुहोस्।

थप विवरणका लागि हेर्नुहोस् [Microsoft Foundry का लागि RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) सम्बन्धी दस्तावेज।

### Model deployment मा पहुँच छैन

यदि एजेन्टले model सम्बन्धी त्रुटिहरू फर्काउँछ भने:

1. Model deploy गरिएको छ कि छैन यकिन गर्नुहोस्: Foundry sidebar → project विस्तार गर्नुहोस् → **Models** → खोज्नुहोस् `gpt-4.1-mini` (वा आफ्नो model) जसको स्थिति **Succeeded**.
2. Deployment को नाम मिलेको छ कि छैन यकिन गर्नुहोस्: तुलना गर्नुहोस् `AZURE_AI_MODEL_DEPLOYMENT_NAME` मा `.env` (वा `agent.yaml`) sidebar मा भएको वास्तविक deployment नामसँग।
3. यदि deployment को म्याद सकिएको छ (निःशुल्क तह): यहाँबाट फेरि deploy गर्नुहोस् [Model Catalog](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog**).

---

## Foundry Local सम्बन्धी समस्याहरू (मार्ग B)

### Foundry Local सेवा चलिरहेको छैन

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| लक्षण | कारण | समाधान |
|---------|-------|-----|
| Health check ले देखाउँछ `503` | सेवा सुरु गरिएको छैन | `foundry local start` वा क्लिक गर्नुहोस् **Start** Foundry Toolkit sidebar मा |
| Health check को समय सकिन्छ | Model अझै लोड हुँदैछ | सुरु गरेपछि 30–60 सेकेन्ड पर्खनुहोस्; ठूला model लाई अझ बढी समय लाग्छ |
| `StatusCode: 404` मा `/v1/health` | गलत पोर्ट | पूर्वनिर्धारित हो `5273`। जाँच्नुहोस् `foundry local status` वास्तविक पोर्टका लागि |
| अपर्याप्त स्रोतहरू | Foundry Local लाई चाहिन्छ ~4 GB खाली RAM | अन्य अनुप्रयोगहरू बन्द गर्नुहोस् |
| Model डाउनलोड असफल हुन्छ | डिस्कमा खाली ठाउँ कम छ | Model हरू 2–8 GB का हुन्छन्। ठाउँ खाली गर्नुहोस्, त्यसपछि `foundry model pull <name>` |

### Model को नाम मिलेन

```powershell
# List downloaded models and their exact aliases
foundry model list
```

सेट गर्नुहोस् `AZURE_AI_MODEL_DEPLOYMENT_NAME` मा `.env` देखिएको ठ्याक्कै alias मा (जस्तै, `phi-4-mini`, होइन `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` स्थानीय रूपमा चलाउँदा (मार्ग B)

प्रयोगशालाको `main.py` प्रयोग गर्छ `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`। Foundry Local ले यो चरलाई स्थानीय सेवातर्फ देखाउनुपर्ने हुन्छ - **होइन** `AZURE_AI_PROJECT_ENDPOINT`। यकिन गर्नुहोस् कि तपाईंको `.env` मा यो छ:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP tool ले अझै बाहिरी अनुरोध गर्छ (मार्ग B)

यो अपेक्षित व्यवहार हो। `search_microsoft_learn_for_plan` tool ले सिकाइका स्रोतहरू यहाँबाट ल्याउँछ `https://learn.microsoft.com/api/mcp`. **केवल skill-name query मात्र** नेटवर्कमा जान्छ - रिजुमे र JD को पाठ पूर्ण रूपमा तपाईंको यन्त्रमा प्रशोधन गरिन्छ र कहिल्यै पठाइँदैन। पूर्ण रूपमा अफलाइन सञ्चालन आवश्यक भएमा, tool मा एउटा `try/except` fallback थप्नुहोस्, जसले endpoint पहुँचयोग्य नभएको बेला स्थिर `learn.microsoft.com` URL फर्काउँछ।

---

## सहायता प्राप्त गर्ने

माथिका समाधान प्रयास गरेपछि पनि समस्या समाधान नभएमा:

1. **सर्भर लगहरू जाँच्नुहोस्** - धेरैजसो त्रुटिले terminal मा Python stack trace देखाउँछन्। पूरा traceback पढ्नुहोस्।
2. **त्रुटि सन्देश खोज्नुहोस्** - त्रुटि पाठ प्रतिलिपि गरी यहाँ खोज्नुहोस् [Microsoft Q&A for Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **समस्या रिपोर्ट खोल्नुहोस्** - यहाँ समस्या रिपोर्ट गर्नुहोस् [कार्यशाला repository](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) सहित:
   - त्रुटि सन्देश वा स्क्रिनसट
   - तपाईंका प्याकेज संस्करणहरू (`pip list | Select-String "agent-framework"`)
   - तपाईंको Python संस्करण (`python --version`)
   - समस्या स्थानीय रूपमा हो कि deployment पछि हो

---

### चेकपोइन्ट

- [ ] तपाईंलाई कसरी जाँच्ने र समाधान गर्ने थाहा छ `.env` कन्फिगरेसनसम्बन्धी समस्याहरू
- [ ] प्याकेज संस्करणहरू आवश्यक तालिकासँग मेल खान्छन् कि जाँच्न सक्नुहुन्छ
- [ ] Deployment विफलताका लागि कन्टेनर लगहरू कसरी जाँच्ने तपाईंलाई थाहा छ
- [ ] Azure Portal मा RBAC भूमिका यकिन गर्न सक्नुहुन्छ

---

**अघिल्लो:** [07 - Playground मा यकिन गर्नुहोस्](07-verify-in-playground.md) · **अर्को:** [09 - सारांश →](09-summary.md) · **गृहपृष्ठ:** [Lab 02 README](../README.md) · [कार्यशाला गृहपृष्ठ](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
यो दस्तावेज़ AI अनुवाद सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) प्रयोग गरेर अनुवाद गरिएको हो। हामी सही हुन प्रयास गर्छौं, तर कृपया जानकार हुनुस् कि स्वचालित अनुवादमा त्रुटिहरू वा अशुद्धताहरू हुन सक्छन्। मूल दस्तावेज़ यसको मूल भाषामा आधिकारिक स्रोत मानिनुपर्छ। महत्वपूर्ण जानकारीका लागि व्यावसायिक मानव अनुवाद सिफारिस गरिन्छ। यस अनुवादको प्रयोगबाट उत्पन्न कुनै पनि गलत बुझाइ वा त्रुटिको लागि हामी जिम्मेवार छैनौं।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->