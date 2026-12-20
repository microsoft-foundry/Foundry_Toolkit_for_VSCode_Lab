# PersonalCareerCopilot - बायोडाटा → जागिरको मिलान मूल्याङ्कनकर्ता

बायोडाटाले जागिरको विवरणसँग कति मेल खान्छ भन्ने मूल्याङ्कन गर्ने र त्यसपछि कमीहरू पूरा गर्न व्यक्तिगत सिकाइ मार्गयोजना तयार गर्ने कार्यप्रवाह-केन्द्रित बहु-एजेन्ट एप।

---

## एजेन्टहरू

| एजेन्ट | भूमिका | उपकरणहरू |
|-------|------|-------|
| **ResumeParser** | बायोडाटाको पाठबाट सीप, अनुभव र प्रमाणपत्रहरू संरचित रूपमा निकाल्छ | - |
| **JobDescriptionAgent** | आवश्यक/र प्राथमिकताका सीप, अनुभव र प्रमाणपत्रहरू जागिरको विवरणबाट निकाल्छ | - |
| **MatchingAgent** | प्रोफाइल र आवश्यकताहरू तुलना गर्छ → मिलान स्कोर (0-100) + मेल खाएका/नपुगेका सीपहरू | - |
| **GapAnalyzer** | Microsoft Learn का स्रोतहरू समावेश गरी व्यक्तिगत सिकाइ मार्गयोजना बनाउँछ | `search_microsoft_learn_for_plan` (MCP) |

## कार्यप्रवाह

```mermaid
flowchart LR
    UserInput["User Input: Resume + Job Description"] --> ResumeParser
    ResumeParser -- "parsed resume + JD relay" --> JobDescriptionAgent
    JobDescriptionAgent -- "JD requirements + resume relay" --> MatchingAgent
    MatchingAgent -- "fit report + gaps" --> GapAnalyzerMCP["Gap Analyzer +\nMicrosoft Learn MCP"]
    GapAnalyzerMCP --> FinalOutput["Final Output:\nFit Score + Roadmap"]
```

---

## छिटो सुरु गर्नुहोस्

### १. वातावरण सेटअप गर्नुहोस्

यो फोल्डर कार्यप्रवाहमा आधारित Lab 02 स्क्याफोल्डको सन्दर्भ कार्यान्वयन हो। यसको `main.py` ले अवस्थित प्रम्प्ट ब्लकहरू प्रयोग गर्छ र `WorkflowBuilder` चार एजेन्टहरूलाई एकसाथ जोड्छ।

```powershell
cd workshop\lab02-multi-agent\PersonalCareerCopilot
python -m venv .venv
.\.venv\Scripts\Activate.ps1          # Windows PowerShell
# source .venv/bin/activate            # macOS / Linux
pip install -r requirements.txt
```

### २. प्रमाणहरू कन्फिगर गर्नुहोस्

एउटा `.env` फाइल यस फोल्डरमा सिर्जना गर्नुहोस्:

```powershell
copy .env .env.bak 2>$null; echo $null > .env
```

सम्पादन गर्नुहोस् `.env`:

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

| मान | कहाँबाट फेला पार्ने |
|-------|------------------|
| `FOUNDRY_PROJECT_ENDPOINT` | Foundry Toolkit साइडबार → आफ्नो प्रोजेक्टमा दायाँ-क्लिक गर्नुहोस् → **Copy Project Endpoint** |
| `AZURE_AI_MODEL_DEPLOYMENT_NAME` | Foundry साइडबार → प्रोजेक्ट विस्तार गर्नुहोस् → **Models + endpoints** → डिप्लोयमेन्टको नाम |

### ३. स्थानीय रूपमा चलाउनुहोस्

```powershell
python -m debugpy --listen 127.0.0.1:5679 main.py --port 8088
```

वा VS Code को कार्य प्रयोग गर्नुहोस्: `Ctrl+Shift+P` → **Tasks: Run Task** → **Run Agent HTTP Server**.

F5 डिबगिङका लागि, यो प्रयोग गर्नुहोस् **Debug Local Agent HTTP Server**.

### ४. Agent Inspector बाट परीक्षण गर्नुहोस्

Agent Inspector खोल्नुहोस्: `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

यो परीक्षण प्रम्प्ट टाँस्नुहोस्:

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**अपेक्षित नतिजा:** मिलान स्कोर (0-100), मेल खाएका/नपुगेका सीपहरू र Microsoft Learn का URL हरू भएको व्यक्तिगत सिकाइ मार्गयोजना।

### ५. Foundry मा डिप्लोय गर्नुहोस्

`Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent** → आफ्नो प्रोजेक्ट छान्नुहोस् → पुष्टि गर्नुहोस्।

---

## प्रोजेक्टको संरचना

```
PersonalCareerCopilot/
├── .env                ← Your credentials (git-ignored)
├── agent.yaml          ← Hosted agent definition (name, resources, env vars)
├── Dockerfile          ← Container image for Foundry deployment
├── main.py             ← 4-agent workflow (instructions, MCP tool, WorkflowBuilder)
└── requirements.txt    ← Python dependencies
```

## मुख्य फाइलहरू

### `agent.yaml`

Foundry Agent Service का लागि होस्ट गरिएको एजेन्ट परिभाषित गर्छ:
- `kind: hosted` - व्यवस्थित कन्टेनरका रूपमा चल्छ
- `protocols` - `responses` प्रोटोकल प्रयोग गर्छ `version: 2.0.0`सहित, जसले `/responses` HTTP अन्तबिन्दु उपलब्ध गराउँछ
- `environment_variables` - `AZURE_AI_MODEL_DEPLOYMENT_NAME` यहाँ घोषणा गरिएको छ; `FOUNDRY_PROJECT_ENDPOINT` डिप्लोय गर्दा स्वतः प्रविष्ट गरिन्छ

### `main.py`

यसमा समावेश छन्:
- **एजेन्टका निर्देशनहरू** - चारवटा `*_INSTRUCTIONS` स्थिरांक, प्रत्येक एजेन्टका लागि एउटा
- **MCP उपकरण** - `search_microsoft_learn_for_plan()` कलहरू `https://learn.microsoft.com/api/mcp` Streamable HTTP मार्फत
- **एजेन्ट सिर्जना** - चारवटा `Agent()` + `AgentExecutor()` एउटै साझा गर्ने उदाहरणहरू `FoundryChatClient`
- **कार्यप्रवाह ग्राफ** - `WorkflowBuilder` एजेन्टहरूलाई क्रमिक पाइपलाइनका रूपमा जोड्छ: ResumeParser → JD Agent → MatchingAgent → GapAnalyzer
- **सर्भर सुरु गर्ने प्रक्रिया** - `ResponsesHostServer` ८०८८ पोर्टमा चल्छ

### `requirements.txt`

| प्याकेज | उद्देश्य |
|---------|----------|
| `agent-framework-foundry` | मुख्य रनटाइम: `Agent`, `AgentExecutor`, `WorkflowBuilder`, `@tool`, `FoundryChatClient` |
| `agent-framework-foundry-hosting` | `ResponsesHostServer` + Foundry होस्टिङ एकीकरण |
| `mcp<2,>=1.24.0` | GapAnalyzer का लागि MCP क्लाइन्ट (`streamable_http_client`) |
| `debugpy` | Python डिबगिङ (VS Code मा F5) |

---

## समस्या निवारण

| समस्या | समाधान |
|-------|-----|
| `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` वा `KeyError: 'AZURE_AI_MODEL_DEPLOYMENT_NAME'` | सिर्जना गर्नुहोस् `.env` दुवैसहित `FOUNDRY_PROJECT_ENDPOINT` र `AZURE_AI_MODEL_DEPLOYMENT_NAME` सेट गर्नुहोस् |
| `ModuleNotFoundError: No module named 'agent_framework'` | भर्चुअल वातावरण सक्रिय गरेर चलाउनुहोस् `pip install -r requirements.txt` |
| नतिजामा Microsoft Learn का URL छैनन् | इन्टरनेट जडान जाँच्नुहोस् `https://learn.microsoft.com/api/mcp` |
| केवल १ वटा ग्याप कार्ड (छाँटिएको) | पुष्टि गर्नुहोस् `GAP_ANALYZER_INSTRUCTIONS` यसमा `CRITICAL:` ब्लक समावेश छ |
| पोर्ट ८०८८ प्रयोगमा छ | अन्य सर्भरहरू बन्द गर्नुहोस्: `netstat -ano \| findstr :8088` |

विस्तृत समस्या निवारणका लागि, हेर्नुहोस् [Module 8 - Troubleshooting](../docs/08-troubleshooting.md).

---

**पूर्ण चरणबद्ध मार्गदर्शन:** [Lab 02 Docs](../docs/README.md) · **फर्कनुहोस्:** [Lab 02 README](../README.md) · [कार्यशाला गृहपृष्ठ](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
यो दस्तावेज़ AI अनुवाद सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) प्रयोग गरेर अनुवाद गरिएको हो। हामी सही हुन प्रयास गर्छौं, तर कृपया जानकार हुनुस् कि स्वचालित अनुवादमा त्रुटिहरू वा अशुद्धताहरू हुन सक्छन्। मूल दस्तावेज़ यसको मूल भाषामा आधिकारिक स्रोत मानिनुपर्छ। महत्वपूर्ण जानकारीका लागि व्यावसायिक मानव अनुवाद सिफारिस गरिन्छ। यस अनुवादको प्रयोगबाट उत्पन्न कुनै पनि गलत बुझाइ वा त्रुटिको लागि हामी जिम्मेवार छैनौं।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->