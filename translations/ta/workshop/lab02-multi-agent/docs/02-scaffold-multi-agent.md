# தொகுதி 2 - பல-ஏஜென்ட் திட்டத்தின் அடிப்படை அமைப்பை உருவாக்குதல்

⏱️ ~5 நிமிடம்

இந்தத் தொகுதியில், நீங்கள் [Foundry Toolkit for VS Code](https://aka.ms/foundrytk) ஐப் பயன்படுத்தி **பல-ஏஜென்ட் திட்டத்தின் அடிப்படை அமைப்பை உருவாக்க**. வழிகாட்டி உருவாக்குவது `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`, மேலும் VS Code பிழைத்திருத்த உள்ளமைவையும் உருவாக்குகிறது — இதனால் தொகுதி 3-இல் 4-ஏஜென்ட் பணிப்பாய்வை இணைப்பதில் நீங்கள் கவனம் செலுத்தலாம்.

> **முக்கியக் கருத்து:** இந்த அடிப்படை அமைப்பு, ஒரு ஏஜென்ட் கொண்ட செயல்படும் மாதிரியாகும். ஒதுக்கிடத் தர்க்கத்தை நீங்கள் `WorkflowBuilder` தொகுதி 3-இல் உள்ள வரைபடத்தைக் கொண்டு மாற்றுவீர்கள். அடிப்படை குறியீட்டை புதிதாக எழுத வேண்டியதில்லை.

> **குறிப்பு செயலாக்கம்:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) ஒரு முழுமையாகச் செயல்படும் எடுத்துக்காட்டாகும். நீங்கள் தொடர்ந்து உருவாக்கும்போது உங்கள் பணியுடன் ஒப்பிட்டுப் பார்க்க இதைப் பயன்படுத்துங்கள்.

### அடிப்படை அமைப்பு உருவாக்கும் வழிகாட்டியின் படிகள்

```mermaid
flowchart LR
    A[Command Palette: Create New Hosted Agent] --> B[Language: Python]
    B --> C[API Type: Response API]
    C --> D[Template: Workflows]
    D --> E[Select Model]
    E --> F[Workspace Folder and Agent Name]
    F --> G[Generated Project]
```

---

## படி 1: Hosted Agent உருவாக்கும் வழிகாட்டியைத் திறக்கவும்

1. அழுத்தவும் `Ctrl+Shift+P` திறக்க **கட்டளைப் பலகையை**.
2. தட்டச்சு செய்யவும்: **Foundry Toolkit: Create new Hosted Agent** பின்னர் அதைத் தேர்ந்தெடுக்கவும்.
3. வழிகாட்டி திறக்கும்போது **Agent Details** தாவல் தோன்றும்.

> **மாற்று வழி:** கிளிக் செய்யவும் **Foundry Toolkit** செயல்பாட்டுப் பட்டியில் உள்ள ஐகானை → இதன் அருகிலுள்ள **+** ஐகானைக் கிளிக் செய்யவும் **Hosted Agents** → **Create New Hosted Agent**.

---

## படி 2: அமைப்புகளைத் தேர்ந்தெடுக்கவும்

![மாதிரியிலிருந்து Hosted Agent உருவாக்கு - Workflows வார்ப்புரு தேர்ந்தெடுக்கப்பட்டுள்ள Agent Details தாவல்](../../../../../translated_images/ta/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. இடது வழிசெலுத்தல் பகுதியில் உள்ள/விருப்பங்கள் பிரிவில் பின்வருவனவற்றைத் தேர்ந்தெடுக்கவும்:

| பட்டி | தேர்வு | குறிப்புகள் |
|--------|-----------|-------|
| **மொழி** | Python | C# (.NET) இதுவும் ஆதரிக்கப்படுகிறது |
| **கட்டமைப்பு** | Agent Framework | வழங்குவது `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **API வகை** | Response API | `POST /responses` - தளத்தால் நிர்வகிக்கப்படும் வரலாறு, ஸ்ட்ரீமிங் ஆதரவு |
| **வார்ப்புரு** | **Workflows** | பல ஏஜென்ட்கள் வழியாக வரிசையாகக் கோரிக்கைகளைச் செயலாக்குகிறது |

2. தேர்ந்தெடுத்ததும், கிளிக் செய்யவும் **அடுத்து**

![மாதிரியிலிருந்து Hosted Agent உருவாக்கு - கோப்புறைப் பெயராக PersonalCareerCopilot காட்டும் Create தாவல்](../../../../../translated_images/ta/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. அடுத்த சாளரத்தில், பின்வருவனவற்றைத் தேர்ந்தெடுக்கவும்:

| பட்டி | தேர்வு | குறிப்புகள் |
|--------|-----------|-------|
| **பணியிடக் கோப்புறை** | இலக்கு கோப்புறைக்குச் செல்லவும் | எ.கா., `workshop/lab02-multi-agent/` இந்தக் களஞ்சியத்தில் |
| **ஏஜென்ட் பெயர்** | `PersonalCareerCopilot` | இது திட்டக் கோப்பகத்தின் பெயராக அமையும் |
| **மாதிரி வரிசைப்படுத்தல்** | நீங்கள் வரிசைப்படுத்திய மாதிரியைத் தேர்ந்தெடுக்கவும் | எ.கா., `gpt-4.1-mini` Lab 01-இலிருந்து |

4. கிளிக் செய்யவும் **உருவாக்கு** திட்டத்தின் அடிப்படை அமைப்பை உருவாக்க. VS Code கோப்புகளை உருவாக்கி, கோப்புறையைத் திறக்கும்.

> **உதவிக்குறிப்பு:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) பல-ஏஜென்ட் உருவாக்கத்துக்கு வேகத்தையும் தரத்தையும் நன்றாகச் சமநிலைப்படுத்துகிறது.

---

## படி 3: உருவாக்கப்பட்ட திட்டத்தை ஆய்வு செய்யவும்

அடிப்படை அமைப்பு உருவாக்கம் முடிந்ததும், Explorer-இல் இந்தக் கோப்புகள் இருப்பதை உறுதிப்படுத்தவும் (`Ctrl+Shift+E`):

```
📂 <your-agent-name>/
├── .azdignore          ← Files excluded from Azure Developer CLI deployments
├── .dockerignore       ← Files excluded from Docker builds
├── .env                ← Environment variables (placeholders - fill in Module 3)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted, protocol: responses)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Stub agent entry point (replace with WorkflowBuilder in Module 3)
└── requirements.txt    ← Python dependencies
```

> **முக்கியம்:** உருவாக்கப்பட்ட இந்தக் கோப்புறையை VS Code-இல் நேரடியாகத் திறக்கவும்; அப்போதுதான் `.vscode/launch.json` மற்றும் `tasks.json` F5 பிழைத்திருத்தத்திற்குச் சரியாகப் பொருந்தும்.

### முக்கியக் கோப்புகளின் விளக்கம்

| கோப்பு | பயன் |
|------|---------|
| `agent.yaml` | அறிவிக்கிறது `kind: hosted`, சூழல் மாறிகளைப் பொருத்துகிறது, மேலும் `/responses` நெறிமுறையை வரையறுக்கிறது |
| `main.py` | மாதிரி: ஒரு `FoundryChatClient` → `Agent` → `ResponsesHostServer`. இதை 4 ஏஜென்ட்கள் மற்றும் `WorkflowBuilder` கொண்டு தொகுதி 3-இல் மாற்றுவீர்கள் |
| `Dockerfile` | `python:3.12-slim`, நிறுவுகிறது `requirements.txt`, போர்ட் 8088-ஐ வெளிப்படுத்துகிறது, மேலும் இயக்குகிறது `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **குறிப்பு:** பார்க்கவும் [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) மற்றும் [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) முழுமையாக உருவாக்கப்பட்ட உள்ளடக்கத்திற்கு.

---

### ✅ சரிபார்ப்புப் புள்ளி

- [ ] வழிகாட்டி மூலம் அடிப்படை அமைப்பு உருவாக்கம் முடிந்தது - புதிய திட்டக் கோப்புறை Explorer-இல் தெரிகிறது
- [ ] எதிர்பார்க்கப்பட்ட அனைத்து கோப்புகளும் உள்ளன: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` காட்டுகிறது `kind: hosted` மற்றும் `protocol: responses`
- [ ] `main.py` இறக்குமதி செய்கிறது `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] அடிப்படை அமைப்பு உருவாக்கப்பட்ட கோப்புறை VS Code பணியிடத்தின் மூலக் கோப்புறையாகத் திறக்கப்பட்டுள்ளது
- [ ] நீங்கள் புரிந்துகொண்டுள்ளீர்கள் `main.py` ஒரு மாதிரி மட்டுமே - `WorkflowBuilder` தொகுதி 3-இல் சேர்க்கப்படும்

---

**முந்தையது:** [01 - பல-ஏஜென்ட் கட்டமைப்பைப் புரிந்துகொள்ளுதல்](01-understand-multi-agent.md) · **அடுத்து:** [03 - ஏஜென்ட்கள் மற்றும் சூழலை உள்ளமைத்தல் →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**மறுப்பு**:
இந்த ஆவணம் AI மொழிபெயர்ப்பு சேவை [Co-op Translator](https://github.com/Azure/co-op-translator) பயன்படுத்தி மொழிபெயர்க்கப்பட்டுள்ளது. நாங்கள் துல்லியத்திற்காக முயற்சி செய்துள்ளோம், ஆனால் தானாக செய்யப்படும் மொழிபெயர்ப்புகளில் பிழைகள் அல்லது தவறுகள் இருக்கலாம் என்பதை கவனத்தில் கொள்ளவும். அசல் ஆவணம் அதன் தாய்மொழியில் அதிகாரப்பூர்வ ஆதாரமாக கருதப்பட வேண்டும். முக்கியமான தகவல்களுக்கு, தொழில்நுட்பமான மனித மொழிபெயர்ப்பு பரிந்துரைக்கப்படுகிறது. இந்த மொழிபெயர்ப்பைப் பயன்படுத்துவதால் ஏற்படும் எந்த தவறான புரிதல்கள் அல்லது தவறான விளக்கத்திற்கும் நாங்கள் பொறுப்பில்வில்லை.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->