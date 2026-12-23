# Modulul 2 - Pregătirea proiectului multi-agent

⏱️ ~5 min

În acest modul, folosești [Foundry Toolkit pentru VS Code](https://aka.ms/foundrytk) pentru a **pregăti un proiect multi-agent**. Asistentul generează `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`, și configurația de depanare VS Code - astfel încât să te poți concentra pe conectarea fluxului de lucru cu 4 agenți în Modulul 3.

> **Concept cheie:** Scheletul este un punct de plecare funcțional cu un singur agent. Înlocuiești logica rezervată cu graficul `WorkflowBuilder` în Modulul 3. Nu scrii codul standard de la zero.

> **Implementare de referință:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) este un exemplu complet funcțional. Folosește-l pentru a-ți compara progresul.

### Fluxul asistentului de scaffold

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

## Pasul 1: Deschide asistentul Create Hosted Agent

1. Apasă `Ctrl+Shift+P` pentru a deschide **Command Palette**.
2. Tastează: **Foundry Toolkit: Create new Hosted Agent** și selectează opțiunea.
3. Asistentul se deschide pe fila **Agent Details**.

> **Alternativ:** Apasă pe pictograma **Foundry Toolkit** din bara de activități → fă clic pe pictograma **+** de lângă **Hosted Agents** → **Create New Hosted Agent**.

---

## Pasul 2: Alege setările

![Create Hosted Agent from Sample - fila Agent Details cu șablonul Workflows selectat](../../../../../translated_images/ro/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. În secțiunea de navigare/opțiuni din stânga alege următoarele:

| Meniu | Selectare | Note |
|--------|-----------|-------|
| **Limbaj** | Python | C# (.NET) este suportat de asemenea |
| **Framework** | Agent Framework | Oferă `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **Tip API** | Response API | `POST /responses` - istoric gestionat de platformă, suport pentru streaming |
| **Șablon** | **Workflows** | Procesează cereri prin mai mulți agenți în succesiune |

2. După selecție, apasă pe **Next**

![Create Hosted Agent from Sample - fila Create arătând PersonalCareerCopilot ca nume folder](../../../../../translated_images/ro/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. În următoarea fereastră, selectează următoarele:

| Meniu | Selectare | Note |
|--------|-----------|-------|
| **Folder workspace** | Caută folderul țintă | ex., `workshop/lab02-multi-agent/` în acest repo |
| **Nume agent** | `PersonalCareerCopilot` | Devine numele directorului proiectului |
| **Model Deployment** | Selectează modelul tău implementat | ex., `gpt-4.1-mini` din Lab 01 |

4. Apasă pe **Create** pentru a pregăti proiectul. VS Code generează fișierele și deschide folderul.

> **Sfat:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) oferă un echilibru bun între viteză și calitate pentru dezvoltarea multi-agent.

---

## Pasul 3: Inspectează proiectul generat

După terminarea scaffold-ului, verifică dacă vezi aceste fișiere în Explorer (`Ctrl+Shift+E`):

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

> **Important:** Deschide acest folder scaffoldat direct în VS Code astfel încât `.vscode/launch.json` și `tasks.json` să funcționeze corect pentru depanare cu F5.

### Explicația fișierelor cheie

| Fișier | Scop |
|------|---------|
| `agent.yaml` | Declară `kind: hosted`, maparea variabilelor de mediu, definește protocolul `/responses` |
| `main.py` | Schelet: un `FoundryChatClient` → `Agent` → `ResponsesHostServer`. Înlocuiești cu 4 agenți + `WorkflowBuilder` în Modulul 3 |
| `Dockerfile` | `python:3.12-slim`, instalează `requirements.txt`, expune portul 8088, rulează `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **Referință:** Vezi [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) și [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) pentru conținutul complet generat.

---

### ✅ Punct de control

- [ ] Asistentul scaffold finalizat - noul folder de proiect este vizibil în Explorer
- [ ] Toate fișierele așteptate prezente: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` afișează `kind: hosted` și `protocol: responses`
- [ ] `main.py` importă `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] Folderul scaffoldat este deschis ca rădăcină a workspace-ului VS Code
- [ ] Înțelegi că `main.py` este un schelet - `WorkflowBuilder` va fi adăugat în Modulul 3

---

**Anterior:** [01 - Înțelege arhitectura multi-agent](01-understand-multi-agent.md) · **Următor:** [03 - Configurează agenții și mediul →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Declinare a responsabilității**:
Acest document a fost tradus folosind serviciul de traducere AI [Co-op Translator](https://github.com/Azure/co-op-translator). În timp ce ne străduim pentru acuratețe, vă rugăm să rețineți că traducerile automate pot conține erori sau inexactități. Documentul original în limba sa nativă trebuie considerat sursa autorizată. Pentru informații critice, se recomandă traducerea profesională realizată de un om. Nu ne asumăm responsabilitatea pentru eventualele neînțelegeri sau interpretări greșite care decurg din utilizarea acestei traduceri.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->