# Module 2 - Scaffold het Multi-Agent Project

⏱️ ~5 min

In deze module gebruik je [Foundry Toolkit for VS Code](https://aka.ms/foundrytk) om **een multi-agent project te scaffolden**. De wizard genereert `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`, en VS Code debugconfiguratie - zodat je je kunt richten op het aan elkaar koppelen van de 4-agent workflow in Module 3.

> **Belangrijk concept:** De scaffold is een werkende stub met één agent. Je vervangt de tijdelijke logica door de `WorkflowBuilder` graph in Module 3. Je hoeft de boilerplate niet van nul af aan te schrijven.

> **Referentie-implementatie:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) is een volledig werkend voorbeeld. Gebruik dit om je werk mee te vergelijken terwijl je vordert.

### Scaffold wizard flow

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

## Stap 1: Open de Create Hosted Agent wizard

1. Druk op `Ctrl+Shift+P` om de **Command Palette** te openen.
2. Typ: **Foundry Toolkit: Create new Hosted Agent** en selecteer het.
3. De wizard opent op het tabblad **Agent Details**.

> **Alternatief:** Klik op het **Foundry Toolkit**-pictogram in de Activiteitenbalk → klik op het **+**-pictogram naast **Hosted Agents** → **Create New Hosted Agent**.

---

## Stap 2: Kies instellingen

![Create Hosted Agent from Sample - Agent Details tab with Workflows template selected](../../../../../translated_images/nl/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. Selecteer in het navigatie-/optiesgedeelte links het volgende:

| Menu | Selectie | Notities |
|--------|-----------|-------|
| **Taal** | Python | C# (.NET) wordt ook ondersteund |
| **Framework** | Agent Framework | Biedt `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **API-type** | Response API | `POST /responses` - platform-beheerde geschiedenis, streaming ondersteuning |
| **Sjabloon** | **Workflows** | Verwerkt verzoeken door meerdere agents in serie |

2. Klik op **Volgende** zodra je de selectie hebt gemaakt

![Create Hosted Agent from Sample - Create tab showing PersonalCareerCopilot as the folder name](../../../../../translated_images/nl/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. Selecteer in het volgende venster het volgende:

| Menu | Selectie | Notities |
|--------|-----------|-------|
| **Workspace folder** | Blader naar doelmap | bijvoorbeeld `workshop/lab02-multi-agent/` in deze repo |
| **Agent-naam** | `PersonalCareerCopilot` | Dit wordt de projectdirectorynaam |
| **Model Deployment** | Selecteer je gedeployde model | bijvoorbeeld `gpt-4.1-mini` uit Lab 01 |

4. Klik op **Create** om het project te scaffolden. VS Code genereert de bestanden en opent de map.

> **Tip:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) biedt een goede balans tussen snelheid en kwaliteit voor multi-agent ontwikkeling.

---

## Stap 3: Inspecteer het gegenereerde project

Controleer na het afronden van het scaffolden of je deze bestanden ziet in de Verkenner (`Ctrl+Shift+E`):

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

> **Belangrijk:** Open deze gescaffolde map rechtstreeks in VS Code zodat `.vscode/launch.json` en `tasks.json` correct van toepassing zijn voor F5 debugging.

### Belangrijke bestanden uitgelegd

| Bestand | Doel |
|------|---------|
| `agent.yaml` | Declareert `kind: hosted`, koppelt omgevingsvariabelen, definieert het `/responses` protocol |
| `main.py` | Stub: een `FoundryChatClient` → `Agent` → `ResponsesHostServer`. Dit vervang je door 4 agents + `WorkflowBuilder` in Module 3 |
| `Dockerfile` | `python:3.12-slim`, installeert `requirements.txt`, stelt poort 8088 open, draait `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **Referentie:** Zie [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) en [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) voor de volledige gegenereerde inhoud.

---

### ✅ Controlepunt

- [ ] Scaffold wizard voltooid - nieuwe projectmap zichtbaar in Verkenner
- [ ] Alle verwachte bestanden aanwezig: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` toont `kind: hosted` en `protocol: responses`
- [ ] `main.py` importeert `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] Gescaffolde map is geopend als de root van de VS Code workspace
- [ ] Je begrijpt dat `main.py` een stub is - `WorkflowBuilder` wordt toegevoegd in Module 3

---

**Vorige:** [01 - Begrijp Multi-Agent Architectuur](01-understand-multi-agent.md) · **Volgende:** [03 - Configureer Agents & Omgeving →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dit document is vertaald met behulp van de AI vertaaldienst [Co-op Translator](https://github.com/Azure/co-op-translator). Hoewel we streven naar nauwkeurigheid, dient u er rekening mee te houden dat geautomatiseerde vertalingen fouten of onnauwkeurigheden kunnen bevatten. Het originele document in de oorspronkelijke taal moet worden beschouwd als de gezaghebbende bron. Voor kritieke informatie wordt professionele menselijke vertaling aanbevolen. Wij zijn niet aansprakelijk voor eventuele misverstanden of verkeerde interpretaties die voortvloeien uit het gebruik van deze vertaling.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->