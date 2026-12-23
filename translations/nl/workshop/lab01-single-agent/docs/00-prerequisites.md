# Module 0 - Introductie

⏱️ ~10 min

> [!WARNING]
> **Voorvertoning & beperkingen:** [Gehoste agenten](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) bevinden zich momenteel in **publieke preview** - niet aanbevolen voor productieomgevingen. Wees bewust van het volgende:
> - **Ondersteunde regio's zijn beperkt** - controleer [regio-beschikbaarheid](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) voordat je resources aanmaakt. Als je een niet-ondersteunde regio kiest, mislukt de implementatie.
> - Het `agent-framework-foundry-hosting` pakket is een pre-release - API's kunnen tussen versies veranderen.
> - Schaalbeperkingen: gehoste agenten ondersteunen 0–5 replica's (inclusief schaal naar nul).
> - Sommige functies die in deze workshop worden getoond, kunnen veranderen terwijl de dienst naar GA beweegt.

## Wat je gaat bouwen

In deze workshop bouw je een **"Explain Like I'm an Executive"** agent - een gehoste AI-agent die complexe technische updates neemt en herschrijft als eenvoudige Engelse samenvattingen voor leidinggevenden.

```mermaid
flowchart LR
    A["🧑‍💻 You send a\ntechnical update"] --> B["🤖 Executive Summary\nAgent"]
    B --> C["📝 Plain-English\nexecutive summary"]
```

**De agent gebruikt:**
- **Microsoft Agent Framework** - voor agentlogica en structuur
- **Foundry Toolkit voor VS Code** - om te scaffolden, lokaal te testen, en implementeren
- **Een AI-model** (bijv. `gpt-4.1-mini/gpt-5-mini`) - om de samenvattingen te genereren

Aan het einde van deze lab heb je een werkende agent die je lokaal kunt testen via de Agent Inspector, en optioneel kunt implementeren in de cloud.

---

## Wat zijn gehoste agenten?

Een **gehoste agent** is een AI-agent die draait als een beheerde dienst in Microsoft Foundry. In plaats van je eigen infrastructuur te beheren, pak je je agentcode in een container en regelt Foundry schaalvergroting, hosting, en het beschikbaar maken via een standaard HTTP-endpoint.

| Concept | Wat het betekent |
|---------|--------------|
| **Agent** | Je Python-code die een gebruikersbericht ontvangt, een AI-model aanroept, en een gestructureerde respons teruggeeft |
| **Gehost** | Foundry draait je container voor je - geen VM's, geen Kubernetes, geen infrastructuur om te beheren |
| **Responsprotocol** | Een standaard HTTP API (`POST /responses`) die elke client kan aanroepen om met je agent te communiceren |
| **Agent Inspector** | Een lokale test-UI (ingebouwd in Foundry Toolkit) waarmee je met je agent kunt chatten voordat je implementeert |

In deze workshop ga je van nul naar een volledig gehoste agent - of stop je bij lokaal testen als je dat wenst.

---

## Kies je pad

> ⚠️ **Kies één pad voordat je verder gaat.** Je keuze bepaalt welke tools je moet installeren en welke modules van toepassing zijn. Je kunt later switchen van Pad B → Pad A als je een abonnement krijgt.

<details open>
<summary><strong>🅰️ Pad A - Azure cloud (vereist Azure-abonnement)</strong></summary>

| | Details |
|---|---|
| **Voor wie is dit?** | Je hebt een actief Azure-abonnement en kunt Foundry-resources aanmaken |
| **Model** | Azure OpenAI via Foundry (bijv. `gpt-4.1-mini/gpt-5-mini`) |
| **Behandelde modules** | Alle modules (00–07) |
| **Implementeren in cloud?** | ✅ Ja - volledige end-to-end implementatie |

</details>

<details open>
<summary><strong>🅱️ Pad B - Lokaal / gratis tier (geen Azure-abonnement nodig)</strong></summary>

| | Details |
|---|---|
| **Voor wie is dit?** | MVP's, studenten, of iedereen zonder Azure-toegang |
| **Model** | **Foundry Local** (gratis, draait op jouw machine) |
| **Behandelde modules** | Modules 00–04 (sla implementatie & cloudverificatie over) |
| **Implementeren in cloud?** | ❌ Nee - alleen lokaal testen via Agent Inspector |

</details>

---

## Alle paden: Vereiste tools

Installeer elk onderstaande tool. Controleer na installatie of het werkt door het controle-commando te draaien.

| # | Tool | Versie | Installeren | Controleren (Verwachte Output) |
|---|------|---------|---------|---------------------------|
| 1 | **Visual Studio Code** | Laatste | [code.visualstudio.com](https://code.visualstudio.com/) | Opent zonder fouten |
| 2 | **Python** | 3.12 of hoger| [python.org/downloads](https://www.python.org/downloads/) | `python --version` $\rightarrow$ `Python 3.12.x` |
| 3 | **Foundry Toolkit voor VS Code** | Laatste | Extensie ID: `ms-windows-ai-studio.windows-ai-studio` | Foundry-icoon in Activiteitenbalk |
| 4 | **Python-extensie voor VS Code** | Laatste | Extensie ID: `ms-python.python` | Geïnstalleerd in extensie-paneel |

> [!TIP]
> **Pro-tips voor installatie:**
> - **Python PATH (Windows):** Vink altijd **"Add Python to PATH"** aan op het eerste scherm van de Python-installatie. Zonder dit wordt `python` niet herkend in je terminal.
> - **Meerdere Python-versies:** Als je zowel Python 3.10 als 3.12 hebt geïnstalleerd, gebruik dan `python3.12 -m venv .venv` om de juiste versie te garanderen voor je virtuele omgeving.
> - **Docker WSL 2 (Windows):** Zorg er tijdens de Docker Desktop-installatie voor dat de **WSL 2 backend** geselecteerd is. Docker met Hyper-V is trager en kan problemen veroorzaken bij Foundry-container builds.
> - **Start Docker niet?** Wacht 30–60 seconden na het starten van Docker Desktop. Voer `docker info` uit - als je "Cannot connect to the Docker daemon" ziet, initialiseert Docker nog.
> - **VS Code-extensies laden niet?** Herlaad het venster na installatie van extensies: `Ctrl+Shift+P` → `Developer: Reload Window`.

> **Windows-gebruikers:** Vink **"Add Python to PATH"** aan tijdens Python-installatie.



**Vervolgens:** [01 - Setup →](01-setup.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dit document is vertaald met behulp van de AI vertaaldienst [Co-op Translator](https://github.com/Azure/co-op-translator). Hoewel we streven naar nauwkeurigheid, dient u er rekening mee te houden dat geautomatiseerde vertalingen fouten of onnauwkeurigheden kunnen bevatten. Het originele document in de oorspronkelijke taal moet worden beschouwd als de gezaghebbende bron. Voor kritieke informatie wordt professionele menselijke vertaling aanbevolen. Wij zijn niet aansprakelijk voor eventuele misverstanden of verkeerde interpretaties die voortvloeien uit het gebruik van deze vertaling.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->