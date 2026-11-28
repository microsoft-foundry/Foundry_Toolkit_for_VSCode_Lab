# Module 9 - Samenvatting & Volgende stappen

⏱️ ~5 min

**Gefeliciteerd!** Je hebt een multi-agent workflow gebouwd, getest en (indien op Pad A) ingezet met Microsoft Foundry en de Foundry Toolkit voor VS Code.

---

## Wat je hebt gebouwd

De **CV → Job Fit Evaluator** - een multi-agent gehoste workflow die:
- Een cv + functieomschrijving ontvangt via HTTP (`POST /responses`)
- Vier gespecialiseerde agents uitvoert in een sequentiële pijplijn - elke agent geeft de data door die de volgende nodig heeft
- Een fit-score retourneert (0–100 met een uitsplitsing), een lijst met vaardigheids- en certificeringslacunes, en een gepersonaliseerd leertraject met echte Microsoft Learn links voor elke lacune
- De Microsoft Learn MCP-server (`https://learn.microsoft.com/api/mcp`) aanroept om officiële leermaterialen op te halen voor elke geïdentificeerde vaardigheidslacune
- Draait als een enkele containerized gehoste agent in Microsoft Foundry Agent Service

---

## Belangrijke concepten geleerd

| Concept | Wat je hebt geoefend |
|---------|-------------------|
| **Multi-agent orkestratie** | `WorkflowBuilder` sequentiële pijplijn met `add_edge()` |
| **Agentspecialisatie** | Vier gerichte agents presteren beter dan één algemene agent |
| **Content Router pattern** | ResumeParser fungeert ook als router - het bewaart de JD-tekst in een `[JOB DESCRIPTION PASS-THROUGH]` sectie zodat downstream agents er bij kunnen (vereist omdat `context_mode="last_agent"` betekent dat alleen de `start_executor` het ruwe gebruikersbericht ziet) |
| **Content Relay pattern** | JD Agent geeft `[PARSED RESUME PASS-THROUGH]` door zodat MatchingAgent beide profielen krijgt; voorkomt de OR-semantiek dubbele trigger die fan-in grafen veroorzaken |
| **MCP tool integratie** | `@tool` + `streamable_http_client` die een externe MCP-server aanroepen |
| **Hosted Agent levenscyclus** | Scaffold → Configureren → Lokaal testen → Inzetten → Verifiëren in de cloud |
| **`context_mode="last_agent"`** | Elke executor ziet alleen de output van zijn directe voorganger |
| **Foundry Toolkit workflow** | Scaffold wizard, Agent Inspector, Workflow Visualizer, één-klik deploy |

---

## Wat je hebt voltooid

<details open>
<summary><strong>🅰️ Pad A - Foundry abonnement</strong></summary>

- [x] Geverifieerde Lab 01 setup: project, model en RBAC nog steeds actief
- [x] Een multi-agent project gescaffold met de Workflows template
- [x] Vier agent instructiesets geschreven (ResumeParser, JD Agent, MatchingAgent, GapAnalyzer)
- [x] Microsoft Learn MCP tool geïntegreerd met `streamable_http_client`
- [x] Workflowgrafiek gekoppeld met `WorkflowBuilder` (sequentiële pijplijn met content relay)
- [x] Lokaal getest met 2 rookproeven (Agent Inspector) - fit score, gap kaarten, en MCP URLs
- [x] Uitgezet naar Foundry Agent Service (gecontaineriseerd, beheerde identiteit)
- [x] Geverifieerd in cloud playground - structurele consistentie met lokale resultaten

</details>

<details open>
<summary><strong>🅱️ Pad B - Foundry Local</strong></summary>

- [x] Geverifieerde Lab 01 setup: Foundry Local draait met een lokaal model
- [x] Een multi-agent project gescaffold met de Workflows template
- [x] Vier agent instructiesets geschreven en workflowgrafiek gekoppeld
- [x] Microsoft Learn MCP tool geïntegreerd
- [x] Lokaal getest met 2 rookproeven
- [x] Multi-agent gedrag gevalideerd zonder cloud resources

</details>

---

## Volgende stappen

### Blijf leren

| Bron | Beschrijving |
|----------|-------------|
| **[Agent Framework SDK referentie](https://learn.microsoft.com/agent-framework/)** | API docs voor `agent-framework-foundry`, `WorkflowBuilder`, `AgentExecutor` |
| **[MCP tool catalogus](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)** | Verbind agents met andere MCP-servers (Bing, GitHub, custom) |
| **[Kennis toevoegen (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Ground agents met documenten, vector stores, of Bing-zoekopdrachten |
| **[Foundry Evaluations](https://learn.microsoft.com/azure/foundry/concepts/evaluation-overview)** | Meet agent kwaliteit op schaal met geautomatiseerde evaluators |
| **[Microsoft Foundry documentatie](https://learn.microsoft.com/azure/foundry/)** | Volledige platformreferentie |
| **[Foundry Toolkit - Wat is nieuw](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Uitgave-opmerkingen en changelog van de extensie |

### Ideeën om deze workflow uit te breiden

- **Voeg een 5e agent toe** - Een interviewcoach die waarschijnlijke interviewvragen produceert op basis van het lacune-rapport
- **Voeg een Bing-grondingstool toe** - Laat de JD Agent zoeken naar soortgelijke vacatures om vereisten aan te vullen
- **Verbind met een cv-database** - Haal kandidaatprofielen uit een database via een custom `@tool`
- **Probeer verschillende modellen** - Vergelijk `gpt-4.1` vs. `gpt-4.1-mini` outputkwaliteit en latentie
- **Evalueer met Foundry** - Gebruik de Evaluations functie om fit-rapporten te scoren tegen een gouden dataset

### Voor Pad B gebruikers: Upgrade naar cloud deployment

Wanneer je klaar bent om in te zetten naar de cloud:
1. Verkrijg een Azure-abonnement ([azure.microsoft.com/free](https://azure.microsoft.com/free/))
2. Voltooi [Lab 01, Module 01](../../lab01-single-agent/docs/01-setup.md) (maak project, zet model in, wijs RBAC toe)
3. Update je `.env` met het Foundry projectendpoint en model deployment naam
4. Ga door bij [Module 06 - Deploy naar Foundry](06-deploy-to-foundry.md)

---

## Opruimen van resources (optioneel)

Als je de Azure-resources die tijdens deze workshop zijn gemaakt wilt verwijderen:

### Optie 1: Verwijder de resourcegroep (verwijdert alles)

```powershell
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Optie 2: Verwijder alleen de gehoste agent

1. Open [ai.azure.com](https://ai.azure.com) → je project → **Build** → **Agents**.
2. Zoek **PersonalCareerCopilot** → klik op **Delete**.

### Optie 3: Verwijder de model deployment

1. Vouw in de Foundry zijbalk je project uit → **Models**.
2. Rechtsklik op de model deployment → **Delete**.

> **Kosten opmerking:** Gehoste agents veroorzaken alleen kosten als ze draaien. Als je de agent stopt of verwijdert, zijn er geen doorlopende kosten. De model deployment kan een kleine kost voor gereserveerde capaciteit veroorzaken - verwijder deze als je klaar bent.

---

**Vorige:** [08 - Problemen oplossen](08-troubleshooting.md) · **Home:** [Lab 02 README](../README.md) · [Workshop Home](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dit document is vertaald met behulp van de AI vertaaldienst [Co-op Translator](https://github.com/Azure/co-op-translator). Hoewel we streven naar nauwkeurigheid, dient u er rekening mee te houden dat geautomatiseerde vertalingen fouten of onnauwkeurigheden kunnen bevatten. Het originele document in de oorspronkelijke taal moet worden beschouwd als de gezaghebbende bron. Voor kritieke informatie wordt professionele menselijke vertaling aanbevolen. Wij zijn niet aansprakelijk voor eventuele misverstanden of verkeerde interpretaties die voortvloeien uit het gebruik van deze vertaling.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->