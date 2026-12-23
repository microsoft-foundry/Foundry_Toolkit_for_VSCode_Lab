# Module 7 - Samenvatting & Volgende stappen

⏱️ ~5 min

**Gefeliciteerd!** Je hebt een gehoste AI-agent gebouwd, getest en (indien je Path A hebt gekozen) ingezet met Microsoft Foundry en de Foundry Toolkit voor VS Code.

---

## Wat je hebt gebouwd

Een **"Leg uit alsof ik een executive ben"** agent die:
- Technische incidentrapporten of operationele updates ontvangen via HTTP (`POST /responses`)
- Deze vertaalt naar samenvattingen in eenvoudige taal voor executives
- Een gestructureerd uitvoerformaat volgt (Wat is er gebeurd / Zakelijke impact / Volgende stap)
- Off-topic verzoeken en pogingen tot promptinjectie weigert
- Draait als een gecontaineriseerde gehoste agent in Microsoft Foundry Agent Service

---

## Belangrijke concepten geleerd

| Concept | Wat je geoefend hebt |
|---------|-------------------|
| **Agent Framework architectuur** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` pijplijn |
| **Levenscyclus van gehoste agent** | Scaffold → Configureren → Lokaal testen → Uitrollen → Verifiëren in de cloud |
| **System prompt engineering** | Rol, doelgroep, uitvoerformaat, regels, veiligheidsbeperkingen en voorbeelden |
| **Verschillen lokaal versus gehost** | Identiteit (persoonlijke referentie versus managed identity), endpoint, netwerkpad |
| **Veiligheidsgrenzen** | Verdediging tegen promptinjectie, rol naleving, nette afhandeling van randgevallen |
| **Foundry Toolkit workflow** | Projectaanmaak, modeluitrol, agent scaffolding, Agent Inspector, eenmalige uitrol |

---

## Wat je hebt afgerond

### Path A (Foundry abonnement)

- [x] Foundry Toolkit geïnstalleerd en een Foundry-project gemaakt met een uitgerold model
- [x] Een gehoste agent gescaffold met automatisch gegenereerde projectstructuur
- [x] Gestructureerde agentinstructies geschreven met veiligheidsregels
- [x] Lokaal getest met 3 functionele scenario's (Agent Inspector)
- [x] Uitgerold naar Foundry Agent Service (gecontaineriseerd)
- [x] Gecontroleerd in cloud playground met 4 randgeval-/veiligheidstests

### Path B (Foundry Lokaal)

- [x] Foundry Toolkit ingesteld met een lokaal modelendpoint
- [x] Een gehoste agent project gescaffold
- [x] Gestructureerde agentinstructies geschreven met veiligheidsregels
- [x] Lokaal getest met 3 functionele scenario's
- [x] Gedrag van agent gevalideerd zonder cloud resources te gebruiken

---

## Volgende stappen

### Blijf leren

| Bronnen | Beschrijving |
|----------|-------------|
| **[Lab 02 - Multi-Agent Orchestratie](../../lab02-multi-agent/docs/README.md)** | Bouw een 4-agent workflow (Resume → Job Fit Evaluator) met orkestratiepatronen |
| **[Voeg tools toe aan je agent](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Verbind API’s, databases of aangepaste functies via de Tool Catalogus |
| **[Voeg kennis toe (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Ondersteun je agent met documenten, vectorstores of Bing-zoekopdrachten |
| **[Microsoft Foundry documentatie](https://learn.microsoft.com/azure/foundry/)** | Volledige platformreferentie |
| **[Agent Framework SDK referentie](https://learn.microsoft.com/agent-framework/)** | API-documentatie voor de `agent-framework`-package |
| **[Foundry Toolkit - Wat is nieuw](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Extensie release notes en changelog |

### Ideeën om je agent uit te breiden

- **Voeg een datumtool toe** - Laat de agent "vanaf vandaag" context opnemen in samenvattingen
- **Verbind met een incidentendatabase** - Haal echte incidentdetails op via een toolfunctie
- **Voeg een Bing grounding tool toe** - Laat de agent recente nieuwsberichten opzoeken voor extra context
- **Probeer verschillende modellen** - Vergelijk de uitvoerkwaliteit van `gpt-4.1` vs. `gpt-4.1-mini`
- **Evalueer met Foundry** - Gebruik de Evaluatie-functie om agentkwaliteit op schaal te meten

### Voor Path B-gebruikers: Upgrade naar cloud uitrol

Wanneer je klaar bent om in de cloud uit te rollen:
1. Verkrijg een Azure-abonnement ([azure.microsoft.com/free](https://azure.microsoft.com/free/))
2. Voltooi [Module 01, Setup](01-setup.md#step-2-set-up-based-on-your-access) (maak project aan, rol model uit, wijs RBAC toe)
3. Werk jouw `.env` bij met het Foundry-projectendpoint en de naam van de modeluitrol
4. Ga verder vanaf [Module 05 - Uitrollen naar Foundry](05-deploy-to-foundry.md)

---

## Ruim resources op (optioneel)

Als je de tijdens deze workshop aangemaakte Azure-resources wilt verwijderen:

### Optie 1: Verwijder de resourcegroep (verwijdert alles)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Optie 2: Verwijder alleen de gehoste agent

1. Open [ai.azure.com](https://ai.azure.com) → jouw project → **Build** → **Agents**.
2. Klik op je agent → klik op **Verwijderen**.

### Optie 3: Verwijder de modeluitrol

1. Breid in de Foundry zijbalk je project uit → **Modellen**.
2. Klik met de rechtermuisknop op de modeluitrol → **Verwijderen**.

> **Kostenopmerking:** Gehoste agents veroorzaken alleen kosten tijdens het draaien. Als je de agent stopt of verwijdert, zijn er geen doorlopende kosten. De modeluitrol kan een kleine vergoeding voor gereserveerde capaciteit opleveren - verwijder deze als je klaar bent.

---

**Vorige:** [06 - Verifiëren in Playground](06-verify-in-playground.md) · **Volgende:** [08 - Problemen oplossen (Referentie) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dit document is vertaald met behulp van de AI vertaaldienst [Co-op Translator](https://github.com/Azure/co-op-translator). Hoewel we streven naar nauwkeurigheid, dient u er rekening mee te houden dat geautomatiseerde vertalingen fouten of onnauwkeurigheden kunnen bevatten. Het originele document in de oorspronkelijke taal moet worden beschouwd als de gezaghebbende bron. Voor kritieke informatie wordt professionele menselijke vertaling aanbevolen. Wij zijn niet aansprakelijk voor eventuele misverstanden of verkeerde interpretaties die voortvloeien uit het gebruik van deze vertaling.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->