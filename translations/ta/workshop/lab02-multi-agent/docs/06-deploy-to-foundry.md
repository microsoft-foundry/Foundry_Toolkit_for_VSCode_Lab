# தொகுதி 6 - Foundry Agent Service-க்கு deploy செய்தல்

⏱️ ~10 நிமிடம்

இந்தத் தொகுதியில், உள்ளூரில் சோதிக்கப்பட்ட பல-ஏஜென்ட் workflow-ஐ நீங்கள் deploy செய்கிறீர்கள் [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) ஆகியவற்றை **Hosted Agent**. Deployment செயல்முறை Docker container image-ஐ உருவாக்கி, அதை [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)க்கு push செய்து, [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Lab 01-இலிருந்து முக்கியமான வேறுபாடு:** Deployment செயல்முறை ஒன்றுதான். உங்கள் பல-ஏஜென்ட் workflow-ஐ Foundry ஒரே hosted agent-ஆகக் கருதுகிறது - அதன் சிக்கலான தன்மை container-க்குள் உள்ளது; ஆனால் deployment முறையும் அதேதான் `/responses` endpoint.

### Deployment செயல்முறை

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## முன்நிபந்தனைகளைச் சரிபார்த்தல்

Deploy செய்வதற்கு முன், கீழே உள்ள ஒவ்வொரு உருப்படியையும் சரிபார்க்கவும்:

1. **Agent உள்ளூர்ச் smoke test-களில் தேர்ச்சி பெற்றுள்ளது:**
   - இரண்டு smoke test-களையும் நீங்கள் முடித்துள்ளீர்கள் [தொகுதி 5](05-test-locally.md) மேலும் workflow, gap card-களும் Microsoft Learn URL-களும் கொண்ட முழுமையான வெளியீட்டை உருவாக்கியது.

2. **உங்களிடம் [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) பங்கு உள்ளது** (deploy செய்ய, குறைந்தபட்சம் இந்தப் பங்கு தேவை **Foundry Project Manager** project scope-இல்):

   > **குறிப்பு:** Foundry RBAC பங்குகளின் பெயர்கள் சமீபத்தில் மாற்றப்பட்டன - **Foundry User**, **Foundry Owner**, மற்றும் **Foundry Project Manager** ஆகியவை முன்பு Azure AI User, Azure AI Owner, Azure AI Project Manager என அழைக்கப்பட்டன. Role ID-களும் அனுமதிகளும் மாறவில்லை.

   - இதில் சரிபார்க்கவும் [Azure Portal](https://portal.azure.com) → உங்கள் Foundry **project** resource → **அணுகல் கட்டுப்பாடு (IAM)** → **Role assignments** → உங்கள் கணக்கில் **Foundry User** (அல்லது அதற்கு மேற்பட்ட பங்கு) பட்டியலிடப்பட்டுள்ளதா என்பதை உறுதிப்படுத்தவும்.

3. **VS Code-இல் Azure-இல் உள்நுழைந்துள்ளீர்கள்:**
   - VS Code-இன் கீழ்-இடது மூலையில் உள்ள Accounts ஐகானைப் பார்க்கவும். உங்கள் கணக்குப் பெயர் அங்கே தெரிந்திருக்க வேண்டும்.

4. **`agent.yaml` சரியான மதிப்புகளைக் கொண்டுள்ளது:**
   - திறந்து `PersonalCareerCopilot/agent.yaml` இவற்றைச் சரிபார்க்கவும்:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` என்பது **இல்லை** இங்கே பட்டியலிடப்பட்டுள்ளது - Foundry இதை இயக்க நேரத்தில் சேர்க்கிறது. இதை மட்டும் `AZURE_AI_MODEL_DEPLOYMENT_NAME` அறிவிக்க வேண்டும்.

5. **`requirements.txt` சரியான பதிப்புகளைக் கொண்டுள்ளது:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## படி 1: Deployment-ஐத் தொடங்கவும்

### விருப்பம் A: Agent Inspector-இலிருந்து deploy செய்யவும் (பரிந்துரைக்கப்படுகிறது)

Agent Inspector திறந்த நிலையில் F5 மூலம் agent இயங்கினால்:

1. Agent Inspector பேனலின் **மேல்-வலது மூலையைப்** பார்க்கவும்.
2. இந்தப் பொத்தானைக் **கிளிக் செய்யவும்: Deploy** பொத்தான் (மேல்நோக்கிய அம்புக்குறி ↑ கொண்ட மேகக்கணி ஐகான்).
3. Deployment வழிகாட்டி திறக்கும்.

![Deploy பொத்தானைக் காட்டும் Agent Inspector-இன் மேல்-வலது மூலை (மேகக்கணி ஐகான்)](../../../../../translated_images/ta/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### விருப்பம் B: Command Palette-இலிருந்து deploy செய்யவும்

1. அழுத்தி `Ctrl+Shift+P` திறக்கவும் **Command Palette-ஐ**.
2. இதைத் தட்டச்சு செய்யவும்: **Foundry Toolkit: Deploy Hosted Agent** என்பதைத் தேர்ந்தெடுக்கவும்.
3. Deployment வழிகாட்டி திறக்கும்.

---

## படி 2: Deployment-ஐ உள்ளமைக்கவும்

### 2.1 இலக்கு project-ஐத் தேர்ந்தெடுக்கவும்

1. கீழிறங்கும் பட்டியலில் உங்கள் Foundry project-கள் காட்டப்படும்.
2. பயிற்சிப் பட்டறை முழுவதும் நீங்கள் பயன்படுத்திய project-ஐத் தேர்ந்தெடுக்கவும் (எ.கா., `workshop-agents`).

### 2.2 Container agent கோப்பைத் தேர்ந்தெடுக்கவும்

1. Agent நுழைவுப் புள்ளியைத் தேர்ந்தெடுக்குமாறு கேட்கப்படும்.
2. இதற்குச் செல்லவும் `workshop/lab02-multi-agent/PersonalCareerCopilot/` பின்னர் தேர்ந்தெடுக்கவும் **`main.py`**.

### 2.3 வளங்களை உள்ளமைக்கவும்

| அமைப்பு | பரிந்துரைக்கப்படும் மதிப்பு | குறிப்புகள் |
|---------|------------------|-------|
| **Deployment முறை** | **Container** (பரிந்துரைக்கப்படுகிறது) அல்லது **Code** | Container ஒரு Docker image-ஐ உருவாக்கும்; Code மூலக் கோப்புகளை ZIP ஆகப் பதிவேற்றும் (முன்னோட்டம்) |
| **Container Registry** | **இயல்புநிலை ACR** | Foundry உங்களுக்காக ஒன்றை உருவாக்கி நிர்வகிக்கும் |
| **CPU** | `0.5` | இயல்புநிலை. மாதிரி அழைப்புகள் I/O-ஐச் சார்ந்தவை என்பதால், பல-ஏஜென்ட் workflow-களுக்கு அதிக CPU தேவையில்லை |
| **நினைவகம்** | `1.0Gi` | இயல்புநிலை. பெரிய தரவுச் செயலாக்கக் கருவிகளைச் சேர்த்தால் அதிகரிக்கவும் |

---

## படி 3: உறுதிப்படுத்தி deploy செய்யவும்

1. வழிகாட்டி deployment சுருக்கத்தைக் காட்டும்.
2. மதிப்பாய்வு செய்து இதைக் கிளிக் செய்யவும் **உறுதிப்படுத்தி deploy செய்யவும்**.
3. VS Code-இல் முன்னேற்றத்தைக் கவனிக்கவும்.

### Deployment-இன்போது என்ன நடக்கும்

VS Code-இன் **Output** பேனலைப் (பார்க்கவும் (கீழிறங்கும் பட்டியலில் "Microsoft Foundry" என்பதைத் தேர்ந்தெடுக்கவும்)):

1. **Docker உருவாக்கம்** - உங்கள் கோப்பிலிருந்து container-ஐ உருவாக்குகிறது `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker push** - Image-ஐ ACR-க்கு push செய்கிறது (முதல் deploy-இல் 1-3 நிமிடங்கள்).

3. **Agent பதிவு** - Foundry, இதைப் பயன்படுத்தி hosted agent-ஐ உருவாக்குகிறது `agent.yaml` metadata. Agent-இன் பெயர் `PersonalCareerCopilot`.

4. **Container தொடக்கம்** - Foundry-யின் நிர்வகிக்கப்படும் உள்கட்டமைப்பில், கணினியால் நிர்வகிக்கப்படும் அடையாளத்துடன் container தொடங்குகிறது.

> **முதல் deployment மெதுவாக இருக்கும்** (Docker அனைத்து layer-களையும் push செய்கிறது). அடுத்தடுத்த deployment-கள் தற்காலிகமாகச் சேமிக்கப்பட்ட layer-களை மீண்டும் பயன்படுத்துவதால் வேகமாக இருக்கும்.

### பல-ஏஜென்ட் workflow-களுக்கான குறிப்புகள்

- **நான்கு agent-களும் ஒரே container-க்குள் உள்ளன.** Foundry இதை ஒரே hosted agent-ஆகப் பார்க்கிறது. WorkflowBuilder graph உள்நாட்டில் இயங்குகிறது.
- **MCP அழைப்புகள் வெளியே செல்கின்றன.** Container-க்கு இணைய அணுகல் தேவை `https://learn.microsoft.com/api/mcp`. Foundry-யின் நிர்வகிக்கப்படும் உள்கட்டமைப்பு இயல்பாகவே இதை வழங்குகிறது.
- **[Managed Identity](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry தானாகவே உருவாக்குகிறது **ஒவ்வொரு agent-க்கும் தனித்த Entra அடையாளத்தை** ஒவ்வொரு Hosted agent-க்கும் deploy செய்யும் நேரத்தில். Hosted சூழலில், `DefaultAzureCredential` இது தானாகவே இந்த agent அடையாளத்துக்குத் தீர்மானிக்கப்படும் - managed identity-ஐ கைமுறையாக உள்ளமைக்கத் தேவையில்லை.

---

## படி 4: Deployment நிலையைச் சரிபார்க்கவும்

1. திறக்கவும் **Foundry Toolkit** பக்கப்பட்டியை ((Activity Bar-இல் உள்ள Foundry Toolkit ஐகானைக் கிளிக் செய்யவும்)).
2. உங்கள் project-இன் கீழ் உள்ள **My Resources**, என்பதைக் கிளிக் செய்து **Agents**, பின்னர் **Hosted Agent** தாவலைத் தேர்ந்தெடுக்கவும்.
3. இதைக் கிளிக் செய்யவும் **PersonalCareerCopilot** (அல்லது உங்கள் agent பெயரை).
4. Hosted agent playground **திறக்கும்** Details **தாவலில். இதைச் சரிபார்க்கவும்** Deployment Details **நிலை** → **நிலை**:

![Details தாவலில் திறந்திருக்கும் Hosted agent playground; Deployment Details பகுதியில் agent-இன் நிலை Running எனக் காட்டப்படுகிறது](../../../../../translated_images/ta/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| நிலை | பொருள் |
|--------|---------|
| **செயலில்** | Agent இயங்குகிறது; கோரிக்கைகளை ஏற்கத் தயாராக உள்ளது |
| **உருவாக்கப்படுகிறது** | Container தொடங்கிக் கொண்டிருக்கிறது (30–60 வினாடிகள் காத்திருக்கவும்) |
| **தோல்வியடைந்தது** | Container தொடங்கத் தவறியது (பதிவுகளைப் பார்க்கவும் - கீழே காண்க) |

> **குறிப்பு:** இதை **Details** தாவல், "Running" அல்லது "Started" போன்ற லேபிள்களைக் காட்டலாம்; அதே நேரத்தில் அடிப்படை API நிலை `active`/`creating`எனக் குறிப்பிடுகிறது. இரு காட்சிகளும் ஒரே நிலையையே குறிக்கின்றன.

> **பல-ஏஜென்ட் தொடக்கம் மெதுவாக இருக்கும்** ஏனெனில் container தொடங்கும்போது 4 agent நிகழ்வுகளை உருவாக்குகிறது; ஒற்றை agent-ஐவிட அதிக நேரம் எடுக்கும். `creating` 2 நிமிடங்கள் வரை இயல்பானதே.

---

## பொதுவான deployment பிழைகளும் தீர்வுகளும்

### பிழை 1: அனுமதி மறுக்கப்பட்டது - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**தீர்வு:** இந்தப் **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** பங்கை (முன்பு **Azure AI User**) என அழைக்கப்பட்டதை **project** நிலையில் ஒதுக்கவும். பார்க்கவும் [தொகுதி 8 - சிக்கல் தீர்த்தல்](08-troubleshooting.md) படிப்படியான வழிமுறைகளுக்கு.

### பிழை 2: Docker இயங்கவில்லை

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**தீர்வு:**
1. Docker Desktop-ஐத் தொடங்கவும்.
2. "Docker Desktop is running" என்று காட்டும் வரை காத்திருக்கவும்.
3. சரிபார்க்கவும்: `docker info`
4. **Windows:** Docker Desktop அமைப்புகளில் WSL 2 backend இயக்கப்பட்டிருப்பதை உறுதிசெய்யவும்.
5. மீண்டும் முயற்சிக்கவும்.

### பிழை 3: Docker உருவாக்கத்தின்போது pip install தோல்வியடைகிறது

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**தீர்வு:** சரிபார்க்கவும் `requirements.txt` ஒத்துப்போகிறதா என்பதை:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

உருவாக்கம் இன்னும் தோல்வியடைந்தால், உங்கள் Docker நெட்வொர்க் PyPI-ஐத் தடுக்கக்கூடும். இதைப் பார்க்கவும் `docker info` proxy அமைப்புகளுக்கு.

### பிழை 4: Hosted agent-இல் MCP கருவி தோல்வியடைகிறது

Deployment-க்குப் பிறகு Gap Analyzer, Microsoft Learn URL-களை உருவாக்குவதை நிறுத்தினால்:

**மூலக் காரணம்:** நெட்வொர்க் கொள்கை, container-இலிருந்து வெளியே செல்லும் HTTPS இணைப்பைத் தடுக்கக்கூடும்.

**தீர்வு:**
1. பொதுவாக Foundry-யின் இயல்புநிலை உள்ளமைவில் இது ஒரு பிரச்சினையாக இருக்காது.
2. இது நிகழ்ந்தால், Foundry project-இன் மெய்நிகர் நெட்வொர்க்கில் வெளியே செல்லும் HTTPS-ஐத் தடுக்கும் NSG உள்ளதா எனச் சரிபார்க்கவும்.
3. MCP கருவியில் உள்ளமைக்கப்பட்ட மாற்று URL-கள் இருப்பதால், agent வெளியீட்டைத் தொடர்ந்து உருவாக்கும் (நேரடி URL-கள் இல்லாமலும்).

---

### சரிபார்ப்புப் பட்டியல்

- [ ] VS Code-இல் பிழைகள் இன்றி deployment கட்டளை நிறைவடைந்தது
- [ ] Project-இன் கீழ் உள்ள **Hosted Agent** தாவலில் agent தோன்றுகிறது; நீங்கள் கிளிக் செய்யும்போது **Agents** Foundry Toolkit பக்கப்பட்டியில்
- [ ] Agent பெயர் `PersonalCareerCopilot` (அல்லது நீங்கள் தேர்ந்தெடுத்த பெயர்)
- [ ] Container நிலை **Started** அல்லது **Running**
- [ ] (பிழைகள் இருந்தால்) பிழையைக் கண்டறிந்து, தீர்வைப் பயன்படுத்தி, வெற்றிகரமாக மீண்டும் deploy செய்துள்ளீர்கள்

---

**முந்தையது:** [05 - உள்ளூரில் சோதிக்கவும்](05-test-locally.md) · **அடுத்து:** [07 - Playground-இல் சரிபார்க்கவும் →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**மறுப்பு**:
இந்த ஆவணம் AI மொழிபெயர்ப்பு சேவை [Co-op Translator](https://github.com/Azure/co-op-translator) பயன்படுத்தி மொழிபெயர்க்கப்பட்டுள்ளது. நாங்கள் துல்லியத்திற்காக முயற்சி செய்துள்ளோம், ஆனால் தானாக செய்யப்படும் மொழிபெயர்ப்புகளில் பிழைகள் அல்லது தவறுகள் இருக்கலாம் என்பதை கவனத்தில் கொள்ளவும். அசல் ஆவணம் அதன் தாய்மொழியில் அதிகாரப்பூர்வ ஆதாரமாக கருதப்பட வேண்டும். முக்கியமான தகவல்களுக்கு, தொழில்நுட்பமான மனித மொழிபெயர்ப்பு பரிந்துரைக்கப்படுகிறது. இந்த மொழிபெயர்ப்பைப் பயன்படுத்துவதால் ஏற்படும் எந்த தவறான புரிதல்கள் அல்லது தவறான விளக்கத்திற்கும் நாங்கள் பொறுப்பில்வில்லை.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->