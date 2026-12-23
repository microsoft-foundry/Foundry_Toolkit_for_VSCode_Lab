# Module 0 - Introductie

⏱️ ~10 min

> [!WARNING]
> **Preview & Beperkingen:** [Hosted Agents](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) bevinden zich momenteel in **publieke preview** - niet aanbevolen voor productieomgevingen. Sommige functies die in deze workshop worden getoond, kunnen veranderen naarmate de service naar GA beweegt.

## Wat je gaat bouwen

In deze lab breid je de single-agent vaardigheden van Lab 01 uit naar een **multi-agent workflow** - de Resume → Job Fit Evaluator.

Je plakt een **cv** en een **functiebeschrijving** in. Vier gespecialiseerde agenten verwerken de input achtereenvolgens, en geven dan terug:
- Een fit score (0–100 met een scoreonderverdeling)
- Een lijst van vaardigheids- en certificeringslacunes
- Een gepersonaliseerde leerroute met echte Microsoft Learn-links voor elke lacune

**De workflow gebruikt:**
- **Microsoft Agent Framework** - `WorkflowBuilder` voor sequentiële pijplijnorkestratie
- **Foundry Toolkit voor VS Code** - scaffolden, lokaal testen, uitrollen
- **Een AI-model** (bijv. `gpt-4.1-mini`) - gebruikt door alle vier agenten
- **Microsoft Learn MCP server** - levert echte leerbronnenlinks voor elke vaardigheidslacune

---

## Kies jouw pad

> ⚠️ **Ga door met hetzelfde pad als je in Lab 01 gebruikte.**

<details open>
<summary><strong>🅰️ Pad A - Azure cloud (vereist Azure-abonnement)</strong></summary>

| | Details |
|---|---|
| **Voor wie is dit?** | Je hebt Lab 01 voltooid met een Azure-abonnement |
| **Model** | Azure OpenAI via Foundry (bijv. `gpt-4.1-mini`) |
| **Behandelde modules** | Alle modules (00–09) |
| **Uitrollen naar cloud?** | ✅ Ja - volledige end-to-end uitrol |

</details>

<details open>
<summary><strong>🅱️ Pad B - Foundry Local (geen Azure-abonnement nodig)</strong></summary>

| | Details |
|---|---|
| **Voor wie is dit?** | Je hebt Lab 01 voltooid met Foundry Local |
| **Model** | Foundry Local (gratis, draait op jouw machine) |
| **Behandelde modules** | Modules 00–05 (sla 06–07 over - uitrol & cloud verificatie) |
| **Uitrollen naar cloud?** | ❌ Nee - alleen lokaal testen via Agent Inspector |

</details>

---

## Lab 01 controle

Lab 02 bouwt direct voort op Lab 01. Voltooi Lab 01 eerst voordat je hier begint.

Heb je Lab 01 nog niet gedaan? Begin hier: [Lab 01 - Introductie](../../lab01-single-agent/docs/00-prerequisites.md)

<details open>
<summary><strong>🅰️ Pad A - Azure cloud</strong></summary>

```powershell
az account show --query "{name:name, id:id}" --output table
```

Als dit mislukt, voer dan `az login` uit. Controleer daarna in VS Code:

1. `Ctrl+Shift+P` → typ **Foundry Toolkit** → bevestig dat de commando's verschijnen.
2. Klik op het **Foundry Toolkit**-icoon → je project en uitgerold model tonen **Geslaagd**.

![Foundry Toolkit zijbalk toont het project onder Mijn Resources, met het Switch project / Create project keuzevenster open](../../../../../translated_images/nl/00-foundry-sidebar-project-model.51036e8b9386e1f4.webp)

> **RBAC:** Je hebt **Foundry User** toegewezen in Lab 01. Als je dit opnieuw moet toewijzen, zie [Lab 01, Module 1](../../lab01-single-agent/docs/01-setup.md#deploy-a-model--assign-rbac). De rol heette eerst **Azure AI User** - dezelfde permissies.

</details>

<details open>
<summary><strong>🅱️ Pad B - Foundry Local</strong></summary>

```powershell
Invoke-WebRequest -Uri "http://localhost:5273/v1/health" -UseBasicParsing | Select-Object StatusCode
```

Verwacht: `StatusCode: 200`. Zo niet, herstart Foundry Local vanuit de Foundry Toolkit zijbalk.

> Alle inferentie draait op jouw machine. De enige uitgaande oproep is het MCP-hulpmiddel naar `https://learn.microsoft.com/api/mcp`.

</details>

---

## Wat is er nieuw in Lab 02

| | Lab 01 | Lab 02 |
|--|--------|--------|
| Agenten | 1 | 4 (aaneengeschakeld met WorkflowBuilder) |
| Scaffold template | Basic - Agent Framework | Workflows - Agent Framework |
| Nieuw pakket | - | `mcp` |
| Orkestratie | Single conversationele agent | Sequentiële pijplijn (WorkflowBuilder) |
| Nieuwe tool | - | `search_microsoft_learn_for_plan` (MCP) |

---

**Volgende:** [01 - Begrijp de Architectuur →](01-understand-multi-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dit document is vertaald met behulp van de AI vertaaldienst [Co-op Translator](https://github.com/Azure/co-op-translator). Hoewel we streven naar nauwkeurigheid, dient u er rekening mee te houden dat geautomatiseerde vertalingen fouten of onnauwkeurigheden kunnen bevatten. Het originele document in de oorspronkelijke taal moet worden beschouwd als de gezaghebbende bron. Voor kritieke informatie wordt professionele menselijke vertaling aanbevolen. Wij zijn niet aansprakelijk voor eventuele misverstanden of verkeerde interpretaties die voortvloeien uit het gebruik van deze vertaling.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->