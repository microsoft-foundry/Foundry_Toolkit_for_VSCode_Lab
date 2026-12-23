# मोड्युल 3 - निर्देशनहरू, वातावरण कन्फिगर गर्ने र निर्भरताहरू स्थापना गर्ने

⏱️ ~१५ मिनेट

यस मोड्युलमा, तपाईं तयार गरिएको आधारभूत ढाँचालाई **आफ्नै** बहु-एजेन्ट कार्यप्रवाहमा रूपान्तरण गर्नुहुन्छ—वातावरणीय भेरिएबलहरू सेट गरेर, एजेन्ट निर्देशनहरू लेखेर, MCP उपकरण थपेर, कार्यप्रवाह ग्राफ जोडेर र निर्भरताहरू स्थापना गरेर।

> **सन्दर्भ:** पूर्ण रूपमा काम गर्ने कोड यहाँ [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py)छ। आफ्नै कार्यप्रवाह ग्राफ र प्रम्प्ट ब्लकहरू बनाउँदा यसलाई सन्दर्भका रूपमा प्रयोग गर्नुहोस्।

---

## चारवटा एजेन्टले कसरी मिलेर काम गर्छन्

```mermaid
sequenceDiagram
    participant User
    participant Server as ResponsesHostServer
    participant RP as ResumeParser
    participant JD as JobDescriptionAgent
    participant MA as MatchingAgent
    participant GA as GapAnalyzer

    User->>Server: POST /responses
    Server->>RP: Forward input
    RP-->>JD: Parsed resume and JD relay
    JD-->>MA: JD requirements and resume relay
    MA-->>GA: Fit report and gaps
    GA->>GA: search_microsoft_learn_for_plan()
    GA-->>Server: Learning roadmap
    Server-->>User: Fit score + roadmap
```

---

## चरण 1: वातावरणीय भेरिएबलहरू कन्फिगर गर्नुहोस्

1. आफ्नो प्रोजेक्टको मूल फोल्डरमा रहेको **`.env`** फाइल खोल्नुहोस् (स्काफोल्ड विजार्डले सिर्जना गरेको).
2. ल्याब 01 बाट प्राप्त वास्तविक मानहरू राखेर प्लेसहोल्डरहरू बदल्नुहोस्।

<details open>
<summary><strong>🅰️ मार्ग A - Foundry सदस्यता</strong></summary>

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

> **मानहरू कहाँ फेला पार्ने:** हेर्नुहोस् [ल्याब 01, मोड्युल 1](../../lab01-single-agent/docs/01-setup.md#deploy-a-model--assign-rbac).

</details>

<details open>
<summary><strong>🅱️ मार्ग B - Foundry Local</strong></summary>

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> सबै इन्फरेन्स तपाईंको मेसिनमै चल्छ—तपाईंको उपकरणबाट कुनै डेटा बाहिर जाँदैन। सटीक मोडेल उपनाम पुष्टि गर्न चलाउनुहोस् `foundry model list` । बाहिर जाने एक मात्र अनुरोध भनेको MCP उपकरणमा गरिने कल हो `https://learn.microsoft.com/api/mcp`.

> **मानहरू कहाँ फेला पार्ने:** हेर्नुहोस् [ल्याब 01, मोड्युल 1 - स्थानीय मार्ग](../../lab01-single-agent/docs/01-setup.md#step-2-set-up-based-on-your-access).

</details>

> **सुरक्षा:** कहिल्यै पनि `.env` लाई संस्करण नियन्त्रणमा कमिट नगर्नुहोस्। यो पहिल्यै `.gitignore`.

---

## चरण 2: एजेन्ट निर्देशनहरू लेख्नुहोस्

निर्देशनहरूले प्रत्येक एजेन्टको भूमिका, आउटपुट ढाँचा र नियमहरू परिभाषित गर्छन्। खोल्नुहोस् `main.py` र परिभाषित गर्नुहोस् (वा बदल्नुहोस्) चारवटा निर्देशन कन्स्ट्यान्टहरू—पूर्ण स्ट्रिङहरू यहाँ छन् [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### 2.1 `RESUME_PARSER_INSTRUCTIONS`
रिजुमेलाई संरचित उम्मेदवार प्रोफाइलमा पार्स गर्छ **र** कामको विवरणलाई जस्ताको तस्तै प्रतिलिपि गरेर `[JOB DESCRIPTION PASS-THROUGH]`मा राख्छ। आउटपुटमा दुवै लेबल गरिएका खण्डहरू हुनुपर्छ।

> **किन जस्ताको तस्तै पठाउने?** सँग `context_mode="last_agent"`ResumeParser भनेको **एक मात्र** एजेन्ट हो जसले प्रयोगकर्ताको मूल सन्देश देख्छ। यदि यसले JD लाई अगाडि जस्ताको तस्तै पठाएन भने, पछिल्ला एजेन्टहरूले त्यो कहिल्यै देख्दैनन्।

### 2.2 `JOB_DESCRIPTION_INSTRUCTIONS`
पढ्छ `[PARSED RESUME]` र `[JOB DESCRIPTION PASS-THROUGH]` ResumeParser को आउटपुटबाट। आउटपुटमा `[JD REQUIREMENTS]` (संरचित आवश्यकताहरू) र `[PARSED RESUME PASS-THROUGH]` (MatchingAgent का लागि जस्ताको तस्तै रिजुमे प्रतिलिपि समावेश हुन्छ).

### 2.3 `MATCHING_AGENT_INSTRUCTIONS`
पढ्छ `[JD REQUIREMENTS]` र `[PARSED RESUME PASS-THROUGH]`। अङ्कसहितको उपयुक्तता प्रतिवेदन तयार गर्छ (0–100) जसमा गणनाको विवरण, मिलेका सीपहरू, नभएका सीपहरू र अनुभवको तालमेल समावेश हुन्छ।

### 2.4 `GAP_ANALYZER_INSTRUCTIONS`
उपयुक्तता प्रतिवेदन पढ्छ। **हरेक** नभएको सीपका लागि, Microsoft Learn का स्रोतहरू ल्याउन `search_microsoft_learn_for_plan` कल गर्छ। प्रत्येक सीपका लागि एउटा विस्तृत सीप-अन्तर कार्ड र हप्ताअनुसारको सिकाइ मार्गचित्र तयार गर्छ।

---

## चरण 3: MCP उपकरण थप्नुहोस्

GapAnalyzer ले [Microsoft Learn MCP सर्भरलाई](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol) प्रत्येक सीप-अन्तरका लागि वास्तविक सिकाइ स्रोतहरू ल्याउन कल गर्छ। पूरा `search_microsoft_learn_for_plan` फङ्सन [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

मा छ। एजेन्ट सिर्जना गर्दा GapAnalyzer मा उपकरण दर्ता गर्नुहोस्:

```python
gap_analyzer = Agent(
    client=client,
    instructions=GAP_ANALYZER_INSTRUCTIONS,
    name="GapAnalyzer",
    tools=[search_microsoft_learn_for_plan],
)
```

> हेर्नुहोस् [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) का लागि पूर्ण `WorkflowBuilder` ग्राफ, जसमा `FoundryChatClient`, `AgentExecutor`र सबै `add_edge()` कलहरू समावेश छन्।

---

## चरण 4: भर्चुअल वातावरण सिर्जना गरी निर्भरताहरू स्थापना गर्नुहोस्

> ⚠️ **यो चरण नछोड्नुहोस्.** निर्भरताहरू स्थापना नगरेमा F5 डिबगिङ असफल हुनेछ।

### 4.1 भर्चुअल वातावरण सिर्जना गर्नुहोस्

```powershell
python -m venv .venv
```

### 4.2 यसलाई सक्रिय गर्नुहोस्

| अपरेटिङ सिस्टम | आदेश |
|----|---------|
| **Windows (PowerShell)** | `.\.venv\Scripts\Activate.ps1` |
| **Windows (CMD)** | `.venv\Scripts\activate.bat` |
| **macOS / Linux** | `source .venv/bin/activate` |

तपाईंले टर्मिनल प्रम्प्टमा `(.venv)` देख्नुपर्छ।

### 4.3 निर्भरताहरू स्थापना गर्नुहोस्

```powershell
pip install -r requirements.txt
```

### 4.4 पुष्टि गर्नुहोस्

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

अपेक्षित: `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, र `debugpy` सूचीबद्ध छन्।

---

## चरण 5: प्रमाणीकरण जाँच गर्नुहोस्

<details open>
<summary><strong>🅰️ मार्ग A - Azure प्रमाणपत्र</strong></summary>

```powershell
az account show --query "{name:name, id:id}" --output table
```

यदि यो असफल भयो भने, चलाउनुहोस् [`az login`](https://learn.microsoft.com/cli/azure/authenticate-azure-cli-interactively).

चारवटै एजेन्टले एउटै `FoundryChatClient` र एउटै `DefaultAzureCredential`प्रयोग गर्छन्। एउटाका लागि प्रमाणीकरण काम गरेमा, सबैका लागि काम गर्छ।

</details>

<details open>
<summary><strong>🅱️ मार्ग B - Foundry Local</strong></summary>

स्थानीय परीक्षणका लागि प्रमाणीकरण आवश्यक छैन।

</details>

---

### ✅ जाँचबिन्दु

> जबसम्म निम्न सर्तहरू पूरा हुँदैनन्, **न** मोड्युल 04 मा अघि बढ्नुहोस्: **(1)** `(.venv)` तपाईंको प्रम्प्टमा देखिएको छ र **(2)** `pip install -r requirements.txt` सफलतापूर्वक पूरा भएको छ।

- [ ] `.env` मा मान्य endpoint र मोडेल डिप्लोयमेन्ट नाम छ (प्लेसहोल्डर होइनन्)
- [ ] मा ४ वटै एजेन्ट निर्देशन कन्स्ट्यान्टहरू परिभाषित छन् `main.py` (ResumeParser, JD Agent, MatchingAgent, GapAnalyzer)
- [ ] `search_microsoft_learn_for_plan` MCP उपकरण परिभाषित गरी GapAnalyzer मा दर्ता गरिएको छ
- [ ] `FoundryChatClient` + 4 `Agent` + 4 `AgentExecutor` मा वस्तुहरू सिर्जना भएका छन् `main()`
- [ ] `WorkflowBuilder` सबै ३ वटा `add_edge()` कलसहितको सही क्रमिक ग्राफ बनाउँछ
- [ ] भर्चुअल वातावरण सिर्जना गरी सक्रिय गरिएको छ (`(.venv)` प्रम्प्टमा देखिन्छ)
- [ ] `pip install -r requirements.txt` त्रुटिविना पूरा भएको छ
- [ ] **मार्ग A:** `az account show` सफल हुन्छ वा VS Code को Accounts आइकनमा साइन इन गरिएको खाता देखिन्छ

---

**अघिल्लो:** [02 - बहु-एजेन्ट प्रोजेक्टको स्काफोल्ड तयार गर्नुहोस्](02-scaffold-multi-agent.md) · **अर्को:** [04 - समन्वयका ढाँचाहरू →](04-orchestration-patterns.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
यो दस्तावेज़ AI अनुवाद सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) प्रयोग गरेर अनुवाद गरिएको हो। हामी सही हुन प्रयास गर्छौं, तर कृपया जानकार हुनुस् कि स्वचालित अनुवादमा त्रुटिहरू वा अशुद्धताहरू हुन सक्छन्। मूल दस्तावेज़ यसको मूल भाषामा आधिकारिक स्रोत मानिनुपर्छ। महत्वपूर्ण जानकारीका लागि व्यावसायिक मानव अनुवाद सिफारिस गरिन्छ। यस अनुवादको प्रयोगबाट उत्पन्न कुनै पनि गलत बुझाइ वा त्रुटिको लागि हामी जिम्मेवार छैनौं।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->