# தொகுதி 8 - சிக்கல் தீர்த்தல்

பல முகவர் பணிச்சூழலுக்கே உரிய பொதுவான பிழைகள், தீர்வுகள் மற்றும் பிழைத்திருத்த உத்திகளை இந்தத் தொகுதி விளக்குகிறது.

## முகவர் வெளியீட்டுச் சிக்கல்கள்

### GapAnalyzer “பொருந்தும் அறிக்கை இன்னும் என்னிடம் இல்லை” என்று கூறுகிறது

**அறிகுறி:** “Missing Skills” மற்றும் “Certification Gaps” கொண்ட பொருந்தும் அறிக்கையை ஒட்டுமாறு GapAnalyzer பதில் கேட்கிறது. நீங்கள் ரெஸ்யூமே மற்றும் வேலை விவரம் இரண்டையும் அனுப்பியிருந்தாலும் இது நிகழ்கிறது.

**காரணம்:** JD உரை, JD Agent-க்கு அடுத்த கட்டமாக அனுப்பப்படவில்லை. இதில் `context_mode="last_agent"`, `resume_executor` பயனரின் அசல் செய்தியைப் பார்க்கும் ஒரே செயலாக்கி இதுவாகும். `RESUME_PARSER_INSTRUCTIONS` அதன் வெளியீட்டில் JD உரை இல்லையெனில், JD Agent-க்கு பாகுபடுத்த JD கிடைக்காது, MatchingAgent பொருத்த மதிப்பெண்ணைக் கணக்கிட முடியாது, மேலும் GapAnalyzer-க்கு அர்த்தமற்ற உள்ளீடு கிடைக்கும்.

**கண்டறிதல்:**

சேவையகப் பதிவுகளில் MatchingAgent span-ஐத் தேடுங்கள். அதில் இவ்வாறு இருந்தால்:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
தரவு அனுப்பும் வழிமுறை விடுபட்டுள்ளது அல்லது செயலிழந்துள்ளது.

**சரி செய்தல்:** என்பதை உறுதிப்படுத்துங்கள் `RESUME_PARSER_INSTRUCTIONS` இல் `main.py` ஒரு `[JOB DESCRIPTION PASS-THROUGH]` பிரிவும் இந்த விதியும் இருப்பதை:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
என்பதையும் உறுதிப்படுத்துங்கள் `JOB_DESCRIPTION_INSTRUCTIONS` ஒரு `[PARSED RESUME PASS-THROUGH]` தரவு அனுப்பும் விதி இருப்பதை:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
ஏதேனும் ஒரு வழிமுறைத் தொகுதி scaffold wizard-இலிருந்து வந்த முழுமையற்ற மாதிரியாக இருந்தால், அதை இதிலுள்ள முழுமையான பதிப்பைக் கொண்டு மாற்றுங்கள் [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent “பொருத்த மதிப்பெண்ணைக் கணக்கிட முடியாது - JD வழங்கப்படவில்லை” என்று வெளியிடுகிறது

இதுவும் மேலே கூறிய அதே அடிப்படைக் காரணம்தான். MatchingAgent, JD Agent-இன் வெளியீட்டைப் பெற்றது; ஆனால் `[PARSED RESUME PASS-THROUGH]` பிரிவு விடுபட்டிருந்தது அல்லது காலியாக இருந்தது, எனவே இரண்டு சுயவிவரங்களையும் ஒப்பிட முடியவில்லை. இவற்றை உறுதிப்படுத்துங்கள்:
1. `JOB_DESCRIPTION_INSTRUCTIONS` தரவு அனுப்பும் விதி உள்ளடங்கியுள்ளது: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` முகவரைத் தேடுமாறு கூறுகிறது `[JD REQUIREMENTS]` மற்றும் `[PARSED RESUME PASS-THROUGH]` பிரிவுகள்.

இரண்டு வழிமுறைத் தொகுதிகளையும் இதிலுள்ள முழுமையான பதிப்புகளைக் கொண்டு மாற்றுங்கள் [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### பதில் இரண்டு முறை தோன்றுகிறது

**அறிகுறி:** GapAnalyzer வெளியீடு (அல்லது முழுப் பணிச்சூழல் வெளியீடு) Agent Inspector பதிலில் இரண்டு முறை தோன்றுகிறது.

**காரணம்:** `WorkflowBuilder` உள்வரும் இணைப்புகளுக்கு OR-தர்க்கத்தைப் பயன்படுத்துகிறது - **எந்தவொரு** முன்னோடி செயலாக்கியும் முடிந்தவுடன் அடுத்தகட்ட செயலாக்கி இயங்கும். `matching_executor` இரண்டு உள்வரும் இணைப்புகளைக் கொண்டிருந்தால் (ஒன்று இதிலிருந்து `resume_executor` மற்றொன்று இதிலிருந்து `jd_executor`), அது இரண்டு முறை இயங்கும்: ResumeParser முடிந்ததும் ஒருமுறையும் JD Agent முடிந்ததும் மீண்டும் ஒருமுறையும். அதன் பிறகு GapAnalyzer-மும் இரண்டு முறை இயங்கும்.

**சரி செய்தல்:** என்பதை உறுதிசெய்து `WorkflowBuilder` வரைபடம் இணைப்பு-ஒன்றிணைவு இல்லாத, கண்டிப்பான வரிசைப் பணிச்சூழலாக இருக்கட்டும்:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

தவறுதலாக ஒரு `.add_edge(resume_executor, matching_executor)` வரி இருந்தால், அதை நீக்குங்கள். JD Agent வெளியீட்டில் உள்ள `[PARSED RESUME PASS-THROUGH]` தரவு அனுப்பும் விதியே MatchingAgent-க்கு ரெஸ்யூமேயை அணுக உதவுகிறது.

---

## சுற்றுச்சூழல் மற்றும் உள்ளமைவுச் சிக்கல்கள்

### விடுபட்ட அல்லது தவறான `.env` மதிப்புகள்

கோப்பு `.env` அடைவு `PersonalCareerCopilot/` கோப்புறையில் இருக்க வேண்டும் (அதே நிலையில் `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

எதிர்பார்க்கப்படும் `.env` உள்ளடக்கம்:

**பாதை A - Foundry cloud:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**பாதை B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> இரண்டு பாதைகளிலும் `FOUNDRY_PROJECT_ENDPOINT`பயன்படுத்தப்படுகிறது; மதிப்பு மட்டும் மாறும்: cloud ஒரு `https://` Foundry endpoint-ஐப் பயன்படுத்துகிறது; local `http://localhost:5273/v1`ஐப் பயன்படுத்துகிறது. பாதை B-க்கான துல்லியமான மாதிரி மாற்றுப்பெயரை உறுதிப்படுத்த `foundry model list` ஐ இயக்குங்கள்.

> **உங்கள் `FOUNDRY_PROJECT_ENDPOINT`:** 
- ஐக் கண்டறிதல் **Foundry Toolkit** VS Code-இல் உள்ள பக்கப்பட்டியைத் திறக்கவும் → உங்கள் திட்டத்தில் வலது கிளிக் செய்யவும் → **திட்ட Endpoint-ஐ நகலெடு**. 
- அல்லது இங்கு செல்லவும் [Azure Portal](https://portal.azure.com) → உங்கள் Foundry திட்டம் → **மேலோட்டம்** → **திட்ட endpoint**.

> **உங்கள் `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** Foundry Toolkit பக்கப்பட்டியில், உங்கள் திட்டத்தை விரிவாக்கவும் → **மாதிரிகள்** → பயன்படுத்தப்பட்ட உங்கள் மாதிரிப் பெயரைக் கண்டறியவும் (எ.கா., `gpt-4.1-mini`).

### சுற்றுச்சூழல் மாறி முன்னுரிமை

`main.py` பயன்படுத்துவது `load_dotenv(override=True)`, அதாவது:

| முன்னுரிமை | மூலம் | இரண்டும் அமைக்கப்பட்டிருக்கும்போது எது முன்னுரிமை பெறும்? |
|----------|--------|------------------------|
| 1 (அதிகபட்சம்) | `.env` கோப்பு | ஆம் |
| 2 | Shell / கொள்கலன் சுற்றுச்சூழல் மாறி | அதே விசை இதில் இல்லாதபோது பயன்படுத்தப்படும் `.env` |

உள்ளூர் மேம்பாட்டில், இதனால் `.env` உண்மையான ஆதாரமாகிறது (திருத்துவது `.env` இயக்கங்களை உடனடியாகப் பாதிக்கும்). Hosted deployment-இல், Foundry கொள்கலன் நிலையில் சுற்றுச்சூழல் மாறிகளைச் செலுத்துகிறது; இந்த ஆய்வக அமைப்பில் `.env` பயன்படுத்தப்பட்ட படிமத்தின் பகுதியாக இல்லாததால், செலுத்தப்பட்ட கொள்கலன் மதிப்புகள் பயன்படுத்தப்படுகின்றன.

---

## பதிப்பு இணக்கத்தன்மை

### தொகுப்பு பதிப்பு அட்டவணை

பல முகவர் பணிச்சூழலுக்குக் குறிப்பிட்ட தொகுப்பு பதிப்புகள் தேவை. பொருந்தாத பதிப்புகள் இயக்கநேரப் பிழைகளை ஏற்படுத்தும்.

| தொகுப்பு | தேவையான பதிப்பு | சரிபார்ப்புக் கட்டளை |
|---------|-----------------|---------------|
| `agent-framework-foundry` | சமீபத்திய | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | சமீபத்திய | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | சமீபத்திய | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### பொதுவான பதிப்புப் பிழைகள்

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

### அனைத்துப் பதிப்புகளையும் ஒரே நேரத்தில் சரிபார்க்கவும்

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

எதிர்பார்க்கப்படும் வெளியீடு:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## பயன்படுத்தல் சிக்கல்கள்

### பயன்படுத்திய பிறகு கொள்கலன் தொடங்கவில்லை

1. **கொள்கலன் பதிவுகளைச் சரிபார்க்கவும்:**
   - திறக்கவும் **Foundry Toolkit** பக்கப்பட்டி → உங்கள் திட்டத்தின் கீழ், இதைக் கிளிக் செய்யவும் **முகவர்கள்** → **Hosted Agent** தாவல் → உங்கள் முகவரைக் கிளிக் செய்யவும். இதிலுள்ள **நிலை** ஐச் சரிபார்க்கவும் **விவரங்கள்** தாவல்; பின்னர் **விளையாட்டு மைதானம்** தாவலைத் திறந்து, இதில் உள்ள **பதிவுகள்** தாவலைப் பயன்படுத்தவும் **அமர்வு விவரங்கள்** பலகையில் கொள்கலனின் வெளியீட்டைக் காணவும்.
   - Python stack trace-கள் அல்லது விடுபட்ட தொகுதி பிழைகளைத் தேடுங்கள்.

2. **கொள்கலன் தொடக்கத்தில் ஏற்படும் பொதுவான தோல்விகள்:**

   | பதிவிலுள்ள பிழை | காரணம் | தீர்வு |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` தொகுப்பு விடுபட்டுள்ளது | தொகுப்பைச் சேர்த்து, மீண்டும் பயன்படுத்துங்கள் |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` அல்லது `.env` சுற்றுச்சூழல் மாறிகள் அமைக்கப்படவில்லை | புதுப்பிக்கவும் `agent.yaml` → `environment_variables` பிரிவு (hosted) அல்லது `.env` (local) |
   | `azure.identity.CredentialUnavailableError` | Managed Identity உள்ளமைக்கப்படவில்லை | Foundry இதைத் தானாக அமைக்கிறது - extension வழியாகப் பயன்படுத்துகிறீர்கள் என்பதை உறுதிப்படுத்தவும் |
   | `OSError: port 8088 already in use` | Dockerfile தவறான port-ஐ வெளிப்படுத்துகிறது அல்லது port முரண்பாடு உள்ளது | இதனைச் சரிபார்க்கவும் `EXPOSE 8088` Dockerfile-இல், மேலும் `CMD ["python", "main.py"]` |
   | கொள்கலன் 1 என்ற குறியீட்டுடன் வெளியேறுகிறது | கையாளப்படாத விதிவிலக்கு இதில் `main()` | முதலில் உள்ளூரில் சோதிக்கவும் ([தொகுதி 5](05-test-locally.md)) பயன்படுத்துவதற்கு முன் பிழைகளைக் கண்டறிய |

3. **சரி செய்த பிறகு மீண்டும் பயன்படுத்தவும்:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Hosted Agent-ஐ பயன்படுத்தவும்** → அதே முகவரைத் தேர்ந்தெடுக்கவும் → புதிய பதிப்பைப் பயன்படுத்தவும்.

### பயன்படுத்தல் அதிக நேரம் எடுக்கிறது

தொடக்கத்தில் 4 முகவர் நிகழ்வுகளை உருவாக்குவதால், பல முகவர் கொள்கலன்கள் தொடங்க அதிக நேரம் எடுக்கும். வழக்கமான தொடக்க நேரங்கள்:

| நிலை | எதிர்பார்க்கப்படும் கால அளவு |
|-------|------------------|
| கொள்கலன் படிம உருவாக்கம் | 1-3 நிமிடங்கள் |
| படிமத்தை ACR-க்கு தள்ளுதல் | 30-60 வினாடிகள் |
| கொள்கலன் தொடக்கம் (ஒற்றை முகவர்) | 15-30 வினாடிகள் |
| கொள்கலன் தொடக்கம் (பல முகவர்) | 30-120 வினாடிகள் |
| விளையாட்டு மைதானத்தில் முகவர் கிடைக்கும் | “Started” ஆன பிறகு 1-2 நிமிடங்கள் |

> “Pending” நிலை 5 நிமிடங்களுக்கு மேல் தொடர்ந்தால், பிழைகளுக்காகக் கொள்கலன் பதிவுகளைச் சரிபார்க்கவும்.

---

## RBAC மற்றும் அனுமதிச் சிக்கல்கள்

### `403 Forbidden` அல்லது `AuthorizationFailed`

உங்களுக்குத் தேவை **[Foundry User](https://aka.ms/foundry-ext-project-role)** உங்கள் Foundry திட்டத்தில் உள்ள பங்கு (முன்பு இதன் பெயர் **Azure AI User** - பங்கு ID மாறவில்லை):

1. இதற்குச் செல்லவும் [Azure Portal](https://portal.azure.com) → உங்கள் Foundry **திட்ட** வளத்திற்குச் செல்லவும்.
2. இதைக் கிளிக் செய்யவும் **அணுகல் கட்டுப்பாடு (IAM)** → **பங்கு ஒதுக்கீடுகள்**.
3. உங்கள் பெயரைத் தேடவும் → இதை உறுதிப்படுத்தவும் **Foundry User** (அல்லது பழைய பெயரான **Azure AI User**) பட்டியலிடப்பட்டுள்ளதா என்று பார்க்கவும்.
4. இல்லையெனில்: **சேர்க்கவும்** → **பங்கு ஒதுக்கீட்டைச் சேர்** → இதைத் தேடவும் **Foundry User** → உங்கள் கணக்கிற்கு ஒதுக்கவும்.

விவரங்களுக்கு, இதைப் பார்க்கவும் [Microsoft Foundry-க்கான RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) ஆவணங்கள்.

### மாதிரிப் பயன்பாட்டை அணுக முடியவில்லை

முகவர் மாதிரி தொடர்பான பிழைகளைத் திருப்பினால்:

1. மாதிரி பயன்படுத்தப்பட்டுள்ளதா எனச் சரிபார்க்கவும்: Foundry பக்கப்பட்டி → திட்டத்தை விரிவாக்கவும் → **மாதிரிகள்** → இதைத் தேடவும் `gpt-4.1-mini` (அல்லது உங்கள் மாதிரி) இந்த நிலையுடன் **வெற்றிகரமானது**.
2. பயன்படுத்தல் பெயர் பொருந்துகிறதா எனச் சரிபார்க்கவும்: இதை ஒப்பிடவும் `AZURE_AI_MODEL_DEPLOYMENT_NAME` இல் `.env` (அல்லது `agent.yaml`) பக்கப்பட்டியில் உள்ள உண்மையான பயன்படுத்தல் பெயருடன்.
3. பயன்படுத்தல் காலாவதியானால் (இலவச அடுக்கு): இதிலிருந்து மீண்டும் பயன்படுத்தவும் [மாதிரிப் பட்டியல்](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: மாதிரிப் பட்டியலைத் திறக்கவும்**).

---

## Foundry Local சிக்கல்கள் (பாதை B)

### Foundry Local சேவை இயங்கவில்லை

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| அறிகுறி | காரணம் | தீர்வு |
|---------|-------|-----|
| நலநிலைச் சரிபார்ப்பு இதைத் திருப்புகிறது `503` | சேவை தொடங்கப்படவில்லை | `foundry local start` அல்லது இதைக் கிளிக் செய்யவும் **தொடங்கு** Foundry Toolkit பக்கப்பட்டியில் |
| நலநிலைச் சரிபார்ப்பு நேரம் முடிந்தது | மாதிரி இன்னும் ஏற்றப்படுகிறது | தொடங்கிய பிறகு 30–60 வினாடிகள் காத்திருக்கவும்; பெரிய மாதிரிகளுக்கு அதிக நேரம் தேவைப்படும் |
| `StatusCode: 404` இல் `/v1/health` | தவறான port | இயல்புநிலை `5273`. உண்மையான port-ஐ இதன் மூலம் சரிபார்க்கவும் `foundry local status` உண்மையான port-க்கு |
| போதிய வளங்கள் இல்லை | Foundry Local-க்கு ~4 GB RAM காலியாகத் தேவை | பிற பயன்பாடுகளை மூடவும் |
| மாதிரிப் பதிவிறக்கம் தோல்வியடைந்தது | வட்டு இடம் குறைவு | மாதிரிகள் 2–8 GB அளவில் இருக்கும். இடத்தை காலி செய்து, பின்னர் `foundry model pull <name>` |

### மாதிரிப் பெயர் பொருந்தவில்லை

```powershell
# List downloaded models and their exact aliases
foundry model list
```

அமைக்கவும் `AZURE_AI_MODEL_DEPLOYMENT_NAME` இல் `.env` காட்டப்பட்டுள்ள துல்லியமான மாற்றுப்பெயருக்கு (எ.கா., `phi-4-mini`, இதுவல்ல `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` உள்ளூர் இயக்கத்தில் (பாதை B)

ஆய்வகத்தின் `main.py` பயன்படுத்துவது `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`. இந்த மாறி உள்ளூர் சேவையைக் குறிக்குமாறு Foundry Local-க்கு அமைக்கப்பட வேண்டும் - **இது அல்ல** `AZURE_AI_PROJECT_ENDPOINT`. உங்கள் `.env` இதைக் கொண்டிருப்பதை உறுதிசெய்யவும்:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP கருவி இன்னும் வெளிச்செல்லும் அழைப்பைச் செய்கிறது (பாதை B)

இது எதிர்பார்க்கப்படும் நடத்தை. `search_microsoft_learn_for_plan` கருவி கற்றல் வளங்களைப் பெறுவது `https://learn.microsoft.com/api/mcp`. **திறன்-பெயர் வினவல் மட்டுமே** வலைப்பின்னல் வழியாகச் செல்கிறது - ரெஸ்யூமே மற்றும் JD உரை உங்கள் சாதனத்திலேயே முழுமையாகச் செயலாக்கப்பட்டு, ஒருபோதும் அனுப்பப்படுவதில்லை. முழுமையாக ஆஃப்லைனில் செயல்பட வேண்டுமெனில், கருவியில் ஒரு `try/except` மாற்று வழியைச் சேர்த்து, அது நிலையான `learn.microsoft.com` endpoint அணுக முடியாதபோது URL-ஐத் திருப்புமாறு அமைக்கவும்.

---

## உதவி பெறுதல்

மேலே உள்ள தீர்வுகளை முயன்றும் சிக்கியிருந்தால்:

1. **சேவையகப் பதிவுகளைச் சரிபார்க்கவும்** - பெரும்பாலான பிழைகள் முனையத்தில் Python stack trace-ஐ உருவாக்கும். முழுப் பிழைத் தடத்தையும் படிக்கவும்.
2. **பிழைச் செய்தியைத் தேடவும்** - பிழை உரையை நகலெடுத்து, இதில் தேடவும் [Microsoft Q&A for Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **சிக்கலைப் பதிவு செய்யவும்** - இதில் ஒரு சிக்கலைப் பதிவு செய்யவும் [பயிலரங்கக் களஞ்சியம்](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) இதனுடன்:
   - பிழைச் செய்தி அல்லது திரைப்பிடிப்பு
   - உங்கள் தொகுப்புப் பதிப்புகள் (`pip list | Select-String "agent-framework"`)
   - உங்கள் Python பதிப்பு (`python --version`)
   - சிக்கல் உள்ளூரில் உள்ளதா அல்லது பயன்படுத்திய பிறகா என்பதை

---

### சரிபார்ப்புப் புள்ளி

- [ ] இதைச் சரிபார்த்துச் சரிசெய்வது எப்படி என்று உங்களுக்குத் தெரியும் `.env` உள்ளமைவுச் சிக்கல்கள்
- [ ] தொகுப்புப் பதிப்புகள் தேவையான அட்டவணையுடன் பொருந்துகின்றனவா என்பதைச் சரிபார்க்க முடியும்
- [ ] பயன்படுத்தல் தோல்விகளுக்கான கொள்கலன் பதிவுகளை எப்படிச் சரிபார்ப்பது என்று உங்களுக்குத் தெரியும்
- [ ] Azure Portal-இல் RBAC பங்குகளைச் சரிபார்க்க முடியும்

---

**முந்தையது:** [07 - விளையாட்டு மைதானத்தில் சரிபார்க்கவும்](07-verify-in-playground.md) · **அடுத்து:** [09 - சுருக்கம் →](09-summary.md) · **முகப்பு:** [ஆய்வகம் 02 README](../README.md) · [பயிலரங்க முகப்பு](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**மறுப்பு**:
இந்த ஆவணம் AI மொழிபெயர்ப்பு சேவை [Co-op Translator](https://github.com/Azure/co-op-translator) பயன்படுத்தி மொழிபெயர்க்கப்பட்டுள்ளது. நாங்கள் துல்லியத்திற்காக முயற்சி செய்துள்ளோம், ஆனால் தானாக செய்யப்படும் மொழிபெயர்ப்புகளில் பிழைகள் அல்லது தவறுகள் இருக்கலாம் என்பதை கவனத்தில் கொள்ளவும். அசல் ஆவணம் அதன் தாய்மொழியில் அதிகாரப்பூர்வ ஆதாரமாக கருதப்பட வேண்டும். முக்கியமான தகவல்களுக்கு, தொழில்நுட்பமான மனித மொழிபெயர்ப்பு பரிந்துரைக்கப்படுகிறது. இந்த மொழிபெயர்ப்பைப் பயன்படுத்துவதால் ஏற்படும் எந்த தவறான புரிதல்கள் அல்லது தவறான விளக்கத்திற்கும் நாங்கள் பொறுப்பில்வில்லை.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->