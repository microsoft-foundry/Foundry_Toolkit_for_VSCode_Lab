# Module 2 - Maak een nieuwe gehoste agent

⏱️ ~5 min

In deze module gebruik je Foundry Toolkit om **een gehost agent-project op te zetten**. De opzet genereert de volledige projectstructuur - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt` en VS Code debugconfiguratie - zodat je je kunt concentreren op het aanpassen van het gedrag van de agent.

> **Belangrijk concept:** De map `agent/` in deze lab is een voorbeeld van wat Foundry Toolkit genereert. Je hoeft deze bestanden niet vanaf nul te schrijven.

### Stroomschema van de scaffold wizard

```mermaid
flowchart LR
    A["Command Palette:
    Create new Hosted Agent"] --> B["Language:
    Python"]
    B --> C["Framework:
    Agent Framework"]
    C --> D["API type:
    Response API"]
    D --> E["Template:
    Basic"]
    E --> F["Workspace folder
    & agent name"]
    F --> G["Generated project"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#7B68EE,color:#fff
    style E fill:#7B68EE,color:#fff
    style F fill:#7B68EE,color:#fff
    style G fill:#27AE60,color:#fff
```

---

## Stap 1: Open de wizard 'Create Hosted Agent'

1. Druk op `Ctrl+Shift+P` om de **Command Palette** te openen.
2. Typ: **Foundry Toolkit: Create new Hosted Agent** en selecteer dit.

> **Alternatief: Creëer via Foundry Portal**
> Als je liever de browser gebruikt, kun je je project aanmaken op [https://ai.azure.com](https://ai.azure.com). Zodra het project is aangemaakt, ga je terug naar VS Code en gebruik je de **Foundry Toolkit** zijbalk om verbinding te maken.

> **Alternatief:** Zweef in de Foundry Toolkit zijbalk over **Agents** onder je project, klik op het **+** icoon en selecteer dan **Create in Code With Template**.

## Stap 2: Kies instellingen

![Create Hosted Agent from Sample - Agent Details tab showing Language, Framework, Protocol, and Template filters](../../../../../translated_images/nl/02-hosted-agents-sample.0aabd1638936c591.webp)

1. Selecteer in het navigatie-/optiesgedeelte aan de linkerkant het volgende:

| Menu | Selectie | Notities |
|--------|-----------|-------|
| **Language** | Python | C# wordt ook ondersteund |
| **Framework** | Agent Framework | Simpel startpunt met gebruik van Agent Framework SDK |
| **API type** | Response API | `POST /responses` - conversatiegericht, met platform-beheerde geschiedenis |
| **Template** | Basic | Simpel startpunt met gebruik van Agent Framework SDK |

2. Klik na selectie op **Next**

![Create Hosted Agent - Create tab showing Workspace Folder, Folder Name, and Environment Setup options](../../../../../translated_images/nl/02-create-hosted-agents.9f10b6a566df3053.webp)

3. Selecteer in het volgende venster het volgende:

| Menu | Selectie | Notities |
|--------|-----------|-------|
| **Workspace folder** | Kies een doelmap | bv. `/workspace/Foundry_Toolkit_for_VSCode_Lab/` of een submap in deze repo |
| **Agent name** | Voer een naam in | bv. `executive-summary-agent` |
| **Environment Setup** | sla setup voorlopig over |  |

Klik op **create** om onze agent aan te maken. Er zal een nieuwe map worden gemaakt met de naam van de gehoste agent.

## Stap 3: Inspecteer het gegenereerde project

Controleer na afronding van het scaffolding of je deze bestanden ziet in de Explorer (`Ctrl+Shift+E`):

```
📂 executive-summary-agent/
├── .env                ← Environment variables (placeholders)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Agent entry point (your main code)
└── requirements.txt    ← Python dependencies
```

### Belangrijke bestanden uitgelegd

| Bestand | Doel |
|------|---------|
| `agent.yaml` | Declareert de agent als `kind: hosted`, mapt omgevingsvariabelen, definieert het `/responses` protocol |
| `main.py` | Maakt een `FoundryChatClient` → verpakt het in een `Agent` met instructies → serveert via `ResponsesHostServer` op poort 8088 |
| `Dockerfile` | Gebruikt `python:3.12-slim`, installeert dependencies, stelt poort 8088 open, draait `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **Belangrijk:** Open de gescaffolde agent map direct in VS Code (de map zelf `agent/`) zodat `.vscode/launch.json` en `tasks.json` correct werken voor F5 debugging.

---

### ✅ Checkpunt

- [ ] Scaffolded project aangemaakt met alle verwachte bestanden
- [ ] `agent.yaml` toont `kind: hosted` en `protocol: responses`
- [ ] `main.py` importeert `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] De agent map is geopend in VS Code als werkruimte root

---

**Vorige:** [01 - Setup](01-setup.md) · **Volgende:** [03 - Configure & Code →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dit document is vertaald met behulp van de AI vertaaldienst [Co-op Translator](https://github.com/Azure/co-op-translator). Hoewel we streven naar nauwkeurigheid, dient u er rekening mee te houden dat geautomatiseerde vertalingen fouten of onnauwkeurigheden kunnen bevatten. Het originele document in de oorspronkelijke taal moet worden beschouwd als de gezaghebbende bron. Voor kritieke informatie wordt professionele menselijke vertaling aanbevolen. Wij zijn niet aansprakelijk voor eventuele misverstanden of verkeerde interpretaties die voortvloeien uit het gebruik van deze vertaling.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->