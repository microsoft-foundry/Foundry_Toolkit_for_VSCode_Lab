# PersonalCareerCopilot - CV → Werk Passend Evaluator

Een workflow-georiënteerde multi-agent app die evalueert hoe goed een CV overeenkomt met een functieomschrijving, en vervolgens een gepersonaliseerde leerroute genereert om de hiaten te dichten.

---

## Agenten

| Agent | Rol | Hulpmiddelen |
|-------|------|------------|
| **ResumeParser** | Extraheert gestructureerde vaardigheden, ervaring, certificeringen uit CV-tekst | - |
| **JobDescriptionAgent** | Extraheert vereiste/voorkeursvaardigheden, ervaring, certificeringen uit een functieomschrijving | - |
| **MatchingAgent** | Vergelijkt profiel vs vereisten → passendheidsscore (0-100) + overeenkomende/ontbrekende vaardigheden | - |
| **GapAnalyzer** | Bouwt een gepersonaliseerde leerroute met Microsoft Learn bronnen | `search_microsoft_learn_for_plan` (MCP) |

## Workflow

```mermaid
flowchart LR
    UserInput["User Input: Resume + Job Description"] --> ResumeParser
    ResumeParser -- "parsed resume + JD relay" --> JobDescriptionAgent
    JobDescriptionAgent -- "JD requirements + resume relay" --> MatchingAgent
    MatchingAgent -- "fit report + gaps" --> GapAnalyzerMCP["Gap Analyzer +\nMicrosoft Learn MCP"]
    GapAnalyzerMCP --> FinalOutput["Final Output:\nFit Score + Roadmap"]
```

---

## Snelstartgids

### 1. Omgeving opzetten

Deze map is de referentie-implementatie voor de workflow-gebaseerde Lab 02 scaffold. De `main.py` maakt gebruik van de bestaande promptblokken plus `WorkflowBuilder` om de vier agenten aan elkaar te koppelen.

```powershell
cd workshop\lab02-multi-agent\PersonalCareerCopilot
python -m venv .venv
.\.venv\Scripts\Activate.ps1          # Windows PowerShell
# source .venv/bin/activate            # macOS / Linux
pip install -r requirements.txt
```

### 2. Configureren van referenties

Maak een `.env` bestand aan in deze map:

```powershell
copy .env .env.bak 2>$null; echo $null > .env
```

Bewerk `.env`:

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

| Waarde | Waar te vinden |
|-------|------------------|
| `FOUNDRY_PROJECT_ENDPOINT` | Foundry Toolkit zijbalk → klik met rechter muisknop op je project → **Kopieer Project Endpoint** |
| `AZURE_AI_MODEL_DEPLOYMENT_NAME` | Foundry zijbalk → project uitvouwen → **Modellen + endpoints** → deployment naam |

### 3. Lokale uitvoering

```powershell
python -m debugpy --listen 127.0.0.1:5679 main.py --port 8088
```

Of gebruik de VS Code taak: `Ctrl+Shift+P` → **Taken: Taak uitvoeren** → **Voer Agent HTTP Server uit**.

Voor F5-debugging, gebruik **Debug Lokale Agent HTTP Server**.

### 4. Test met Agent Inspector

Open Agent Inspector: `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

Plak deze test prompt:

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

**Verwacht:** Een passendheidsscore (0-100), overeenkomende/ontbrekende vaardigheden, en een gepersonaliseerde leerroute met Microsoft Learn URLs.

### 5. Deploy naar Foundry

`Ctrl+Shift+P` → **Foundry Toolkit: Host Agent Deployen** → selecteer je project → bevestigen.

---

## Projectstructuur

```
PersonalCareerCopilot/
├── .env                ← Your credentials (git-ignored)
├── agent.yaml          ← Hosted agent definition (name, resources, env vars)
├── Dockerfile          ← Container image for Foundry deployment
├── main.py             ← 4-agent workflow (instructions, MCP tool, WorkflowBuilder)
└── requirements.txt    ← Python dependencies
```

## Belangrijke bestanden

### `agent.yaml`

Definieert de gehoste agent voor Foundry Agent Service:
- `kind: hosted` - draait als een beheerde container
- `protocols` - `responses` protocol met `version: 2.0.0`, met de `/responses` HTTP endpoint naar buiten toe
- `environment_variables` - `AZURE_AI_MODEL_DEPLOYMENT_NAME` wordt hier gedeclareerd; `FOUNDRY_PROJECT_ENDPOINT` wordt automatisch geïnjecteerd bij deployment

### `main.py`

Bevat:
- **Agent instructies** - vier `*_INSTRUCTIONS` constanten, één per agent
- **MCP tool** - `search_microsoft_learn_for_plan()` roept `https://learn.microsoft.com/api/mcp` aan via Streamable HTTP
- **Agent creatie** - vier `Agent()` + `AgentExecutor()` instanties die één `FoundryChatClient` delen
- **Workflowgrafiek** - `WorkflowBuilder` koppelt agenten als een sequentiële pijplijn: ResumeParser → JD Agent → MatchingAgent → GapAnalyzer
- **Serveropstart** - `ResponsesHostServer` draait op poort 8088

### `requirements.txt`

| Pakket | Doel |
|---------|----------|
| `agent-framework-foundry` | Kern runtime: `Agent`, `AgentExecutor`, `WorkflowBuilder`, `@tool`, `FoundryChatClient` |
| `agent-framework-foundry-hosting` | `ResponsesHostServer` + Foundry hosting integratie |
| `mcp<2,>=1.24.0` | MCP client voor GapAnalyzer (`streamable_http_client`) |
| `debugpy` | Python debugging (F5 in VS Code) |

---

## Probleemoplossing

| Probleem | Oplossing |
|---------|----------|
| `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` of `KeyError: 'AZURE_AI_MODEL_DEPLOYMENT_NAME'` | Maak `.env` aan met zowel `FOUNDRY_PROJECT_ENDPOINT` als `AZURE_AI_MODEL_DEPLOYMENT_NAME` ingesteld |
| `ModuleNotFoundError: No module named 'agent_framework'` | Activeer venv en voer `pip install -r requirements.txt` uit |
| Geen Microsoft Learn URLs in output | Controleer internetverbinding naar `https://learn.microsoft.com/api/mcp` |
| Slechts 1 gap kaart (afgekapt) | Controleer of `GAP_ANALYZER_INSTRUCTIONS` het `CRITICAL:` blok bevat |
| Poort 8088 in gebruik | Stop andere servers: `netstat -ano \| findstr :8088` |

Voor uitgebreide troubleshooting, zie [Module 8 - Probleemoplossing](../docs/08-troubleshooting.md).

---

**Volledige doorloop:** [Lab 02 Docs](../docs/README.md) · **Terug naar:** [Lab 02 README](../README.md) · [Workshop Home](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dit document is vertaald met behulp van de AI vertaaldienst [Co-op Translator](https://github.com/Azure/co-op-translator). Hoewel we streven naar nauwkeurigheid, dient u er rekening mee te houden dat geautomatiseerde vertalingen fouten of onnauwkeurigheden kunnen bevatten. Het originele document in de oorspronkelijke taal moet worden beschouwd als de gezaghebbende bron. Voor kritieke informatie wordt professionele menselijke vertaling aanbevolen. Wij zijn niet aansprakelijk voor eventuele misverstanden of verkeerde interpretaties die voortvloeien uit het gebruik van deze vertaling.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->