# PersonalCareerCopilot - Evaluator de compatibilitate CV → Job

O aplicație multi-agent bazată pe workflow care evaluează cât de bine se potrivește un CV cu o descriere de job, apoi generează o foaie de parcurs personalizată de învățare pentru a acoperi golurile.

---

## Agenți

| Agent | Rol | Unelte |
|-------|------|-------|
| **ResumeParser** | Extrage competențe structurate, experiență, certificări din textul CV-ului | - |
| **JobDescriptionAgent** | Extrage competențe cerute/preferate, experiență, certificări dintr-o descriere de job | - |
| **MatchingAgent** | Compară profilul cu cerințele → scor de potrivire (0-100) + competențe potrivite/necesare | - |
| **GapAnalyzer** | Construiește o foaie de parcurs personalizată de învățare cu resurse Microsoft Learn | `search_microsoft_learn_for_plan` (MCP) |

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

## Pornire rapidă

### 1. Configurare mediu

Acest folder este implementarea de referință pentru scheletul Lab 02 bazat pe workflow. `main.py` folosește blocurile de prompt existente plus `WorkflowBuilder` pentru a conecta cei patru agenți.

```powershell
cd workshop\lab02-multi-agent\PersonalCareerCopilot
python -m venv .venv
.\.venv\Scripts\Activate.ps1          # Windows PowerShell
# source .venv/bin/activate            # macOS / Linux
pip install -r requirements.txt
```

### 2. Configurare credențiale

Creează un fișier `.env` în acest folder:

```powershell
copy .env .env.bak 2>$null; echo $null > .env
```

Editează `.env`:

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

| Valoare | Unde să o găsești |
|-------|------------------|
| `FOUNDRY_PROJECT_ENDPOINT` | Bara laterală Foundry Toolkit → click dreapta pe proiect → **Copy Project Endpoint** |
| `AZURE_AI_MODEL_DEPLOYMENT_NAME` | Bara laterală Foundry → extinde proiectul → **Models + endpoints** → nume de deployment |

### 3. Rulează local

```powershell
python -m debugpy --listen 127.0.0.1:5679 main.py --port 8088
```

Sau folosește task-ul VS Code: `Ctrl+Shift+P` → **Tasks: Run Task** → **Run Agent HTTP Server**.

Pentru depanare cu F5, folosește **Debug Local Agent HTTP Server**.

### 4. Testează cu Agent Inspector

Deschide Agent Inspector: `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

Lipește acest prompt de test:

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

**Așteptat:** Un scor de potrivire (0-100), competențe potrivite/necesare și o foaie de parcurs personalizată de învățare cu URL-uri Microsoft Learn.

### 5. Deploy în Foundry

`Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent** → selectează proiectul → confirmă.

---

## Structura proiectului

```
PersonalCareerCopilot/
├── .env                ← Your credentials (git-ignored)
├── agent.yaml          ← Hosted agent definition (name, resources, env vars)
├── Dockerfile          ← Container image for Foundry deployment
├── main.py             ← 4-agent workflow (instructions, MCP tool, WorkflowBuilder)
└── requirements.txt    ← Python dependencies
```

## Fișiere cheie

### `agent.yaml`

Definește agentul găzduit pentru Foundry Agent Service:
- `kind: hosted` - rulează ca container gestionat
- `protocols` - protocolul `responses` cu `version: 2.0.0`, expunând endpoint-ul HTTP `/responses`
- `environment_variables` - `AZURE_AI_MODEL_DEPLOYMENT_NAME` este declarat aici; `FOUNDRY_PROJECT_ENDPOINT` este injectat automat la timp de deploy

### `main.py`

Conține:
- **Instrucțiuni agent** - patru constante `*_INSTRUCTIONS`, câte una per agent
- **Unealtă MCP** - `search_microsoft_learn_for_plan()` apelează `https://learn.microsoft.com/api/mcp` prin HTTP Streamable
- **Creare agenți** - patru instanțe `Agent()` + `AgentExecutor()` care împart un singur `FoundryChatClient`
- **Grafic workflow** - `WorkflowBuilder` conectează agenții ca un pipeline secvențial: ResumeParser → JD Agent → MatchingAgent → GapAnalyzer
- **Pornire server** - `ResponsesHostServer` rulează pe portul 8088

### `requirements.txt`

| Pachet | Scop |
|---------|----------|
| `agent-framework-foundry` | Runtime de bază: `Agent`, `AgentExecutor`, `WorkflowBuilder`, `@tool`, `FoundryChatClient` |
| `agent-framework-foundry-hosting` | Integrare hosting `ResponsesHostServer` + Foundry |
| `mcp<2,>=1.24.0` | Client MCP pentru GapAnalyzer (`streamable_http_client`) |
| `debugpy` | Depanare Python (F5 în VS Code) |

---

## Soluționare probleme

| Problemă | Rezolvare |
|-------|-----|
| `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` sau `KeyError: 'AZURE_AI_MODEL_DEPLOYMENT_NAME'` | Creează `.env` cu atât `FOUNDRY_PROJECT_ENDPOINT` cât și `AZURE_AI_MODEL_DEPLOYMENT_NAME` setate |
| `ModuleNotFoundError: No module named 'agent_framework'` | Activează venv și rulează `pip install -r requirements.txt` |
| Lipsesc URL-uri Microsoft Learn în output | Verifică conectivitatea la internet către `https://learn.microsoft.com/api/mcp` |
| Doar 1 card gap (tăiat) | Verifică dacă `GAP_ANALYZER_INSTRUCTIONS` include blocul `CRITICAL:` |
| Portul 8088 este ocupat | Oprește alte servere: `netstat -ano \| findstr :8088` |

Pentru depanare detaliată, vezi [Modulul 8 - Soluționare probleme](../docs/08-troubleshooting.md).

---

**Parcurgere completă:** [Documentația Lab 02](../docs/README.md) · **Înapoi la:** [README Lab 02](../README.md) · [Pagina workshop-ului](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Declinare a responsabilității**:
Acest document a fost tradus folosind serviciul de traducere AI [Co-op Translator](https://github.com/Azure/co-op-translator). În timp ce ne străduim pentru acuratețe, vă rugăm să rețineți că traducerile automate pot conține erori sau inexactități. Documentul original în limba sa nativă trebuie considerat sursa autorizată. Pentru informații critice, se recomandă traducerea profesională realizată de un om. Nu ne asumăm responsabilitatea pentru eventualele neînțelegeri sau interpretări greșite care decurg din utilizarea acestei traduceri.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->