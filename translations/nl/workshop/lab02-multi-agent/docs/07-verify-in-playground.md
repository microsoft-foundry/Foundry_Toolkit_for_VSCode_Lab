# Module 7 - Verifiëren in Playground

⏱️ ~10 min

In deze module test je je geïmplementeerde multi-agentworkflow in VS Code en de Foundry Portal en bevestig je dat de agent zich hetzelfde gedraagt als tijdens lokale tests.

---

## Waarom opnieuw testen na het implementeren?

De gehoste omgeving verschilt op een paar belangrijke punten van de lokale omgeving:

| | Lokaal | Gehost |
|--|-------|--------|
| **Identiteit** | Je persoonlijke aanmelding (`DefaultAzureCredential`) | Een toegewezen Entra-identiteit per agent (automatisch ingericht tijdens het implementeren) |
| **Eindpunt** | `http://localhost:8088/responses` | Door Foundry Agent Service beheerde URL |
| **Netwerk** | Je computer → Azure OpenAI + MCP | Azure-backbone (lagere latentie) |

Een verkeerd geconfigureerde omgevingsvariabele, een RBAC-probleem of een geblokkeerde uitgaande MCP-aanroep wordt hier als eerste zichtbaar.

---

## Optie A: testen in VS Code Playground (eerst aanbevolen)

### Stap 1: navigeer naar je gehoste agent

1. Klik op het **Foundry Toolkit** pictogram in de activiteitenbalk.
2. Klik onder **Mijn resources**, op **Agents** selecteer onder je project het tabblad **Gehoste agent** en klik vervolgens op je agent.

![De Playground voor de gehoste agent is geopend op het tabblad Details, met Deployment Details waarin de status van de agent als Running wordt weergegeven](../../../../../translated_images/nl/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Stap 2: controleer de status

1. De **Playground voor de gehoste agent** wordt geopend op het tabblad **Details** .
2. Controleer of **Deployment Details** → **Status** de status **actief** (is. VS Code kan "Running" of "Started" weergeven - beide geven dezelfde gereedstatus aan).

### Stap 3: open Playground

1. Klik op het tabblad **Playground** .
2. Er wordt een chatvenster geopend in een VS Code-tabblad.

### Stap 4: voer je rooktests uit

Voer de drie rooktests hieronder uit - Test 1 gebruikt opnieuw de prompt uit [Module 5](05-test-locally.md). Typ elk bericht in het invoervak van Playground en druk op **Verzenden** (of **Enter**).

#### Test 1 - Volledig cv + vacatureomschrijving (standaardstroom)

Plak de prompt voor het volledige cv + de vacatureomschrijving uit Module 5, Test 1 (Jane Doe + Senior Cloud Engineer bij Contoso Ltd).

**Verwacht:**
- Passendheidsscore met uitsplitsing van de berekening (schaal van 100 punten)
- gedeelte met overeenkomende vaardigheden
- gedeelte met ontbrekende vaardigheden
- **Eén vaardigheidskaart per ontbrekende vaardigheid** met Microsoft Learn-URL's
- Leertraject met tijdlijn

#### Test 2 - Korte snelle test (minimale invoer)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Verwacht:**
- Lagere passendheidsscore (< 40)
- Eerlijke beoordeling met een gefaseerd leertraject
- Meerdere vaardigheidskaarten (AWS, Kubernetes, Terraform, CI/CD, ervaringstekort)

#### Test 3 - Kandidaat met hoge passendheid

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Verwacht:**
- Hoge passendheidsscore (≥ 80)
- Focus op voorbereiding op het sollicitatiegesprek en bijschaven
- Weinig of geen vaardigheidskaarten
- Korte tijdlijn gericht op voorbereiding

### Stap 5: vergelijk met lokale resultaten

Open je notities of browsertabblad uit Module 5 waarin je de lokale antwoorden hebt opgeslagen. Controleer voor elke test het volgende:

- Heeft het antwoord **dezelfde structuur** (passendheidsscore, vaardigheidskaarten, leertraject)?
- Volgt het **dezelfde beoordelingsnorm** (uitsplitsing van 100 punten)?
- Zijn de **Microsoft Learn-URL's** nog steeds aanwezig op de vaardigheidskaarten?
- Is er **één vaardigheidskaart per ontbrekende vaardigheid** (zonder afkapping?)?

> **Kleine verschillen in formulering zijn normaal** - het model is niet-deterministisch. Let op de structuur, consistentie van de scores en het gebruik van MCP-hulpmiddelen.

---

## Optie B: testen in de Foundry Portal

De [Foundry Portal](https://ai.azure.com) biedt een webgebaseerde Playground die handig is om te delen met teamleden of belanghebbenden.

### Stap 1: open de Foundry Portal

1. Open je browser en ga naar [https://ai.azure.com](https://ai.azure.com).
2. Meld je aan met hetzelfde Azure-account dat je tijdens de hele workshop hebt gebruikt.

### Stap 2: navigeer naar je project

1. Zoek op de startpagina naar **Recente projecten** in de linkerzijbalk.
2. Klik op de naam van je project (bijvoorbeeld `workshop-agents`).
3. Als je het niet ziet, klik je op **Alle projecten** en zoek je ernaar.

### Stap 3: zoek je geïmplementeerde agent

1. Klik in de linkernavigatie van het project op **Bouwen** → **Agents** (of zoek naar het gedeelte **Agents** .).
2. Je ziet een lijst met agents. Zoek je geïmplementeerde agent (bijvoorbeeld `PersonalCareerCopilot`).
3. Klik op de naam van de agent om de detailpagina te openen.

### Stap 4: open Playground

1. De agentpagina wordt geopend op het tabblad **Playground** . Als een ander tabblad is geselecteerd, klik je op **Playground**.
2. Controleer of de **Versie** selector rechtsboven de versie weergeeft die je zojuist hebt geïmplementeerd.
3. Er wordt een chatinterface geopend.

### Stap 5: voer dezelfde rooktests uit

Herhaal alle 3 tests uit het bovenstaande gedeelte VS Code Playground. Vergelijk elk antwoord met zowel de lokale resultaten (Module 5) als de resultaten van VS Code Playground (uit Optie A).

---

## Specifieke verificatie voor meerdere agents

Controleer naast de algemene juistheid ook het volgende gedrag dat specifiek is voor meerdere agents:

### Uitvoering van MCP-hulpmiddelen

| Controle | Zo verifieer je dit | Voorwaarde voor slagen |
|-------|---------------|----------------|
| MCP-aanroepen slagen | De vaardigheidskaarten bevatten `learn.microsoft.com` URL's | Echte URL's, geen terugvalberichten |
| Meerdere MCP-aanroepen | Elke vaardigheid met prioriteit Hoog/of Gemiddeld heeft bronnen | Niet alleen de eerste vaardigheidskaart |
| MCP-terugval werkt | Als URL's ontbreken, controleer dan op terugvaltekst | De agent genereert nog steeds vaardigheidskaarten (met of zonder URL's) |

### Coördinatie tussen agents

| Controle | Zo verifieer je dit | Voorwaarde voor slagen |
|-------|---------------|----------------|
| Alle 4 agents zijn uitgevoerd | De uitvoer bevat zowel een passendheidsscore ALS vaardigheidskaarten | De score komt van MatchingAgent, de kaarten van GapAnalyzer |
| Sequentiële uitvoering | De responstijd is redelijk (< 2 min) | Als > 3 min, controleer dan het terminallogboek op fouten |
| Integriteit van de gegevensstroom | Vaardigheidskaarten verwijzen naar vaardigheden uit het matchingrapport | Geen verzonnen vaardigheden die niet in de vacatureomschrijving staan |

---

## Beoordelingsrubriek

Gebruik deze rubriek om het gedrag van je gehoste multi-agentworkflow te beoordelen:

| # | Criteria | Voorwaarde voor slagen | Geslaagd? |
|---|----------|---------------|-------|
| 1 | **Functionele juistheid** | De agent reageert op het cv + de vacatureomschrijving met een passendheidsscore en een analyse van vaardigheidstekorten | |
| 2 | **Consistentie van scores** | De passendheidsscore gebruikt een schaal van 100 punten met een uitsplitsing van de berekening | |
| 3 | **Volledigheid van vaardigheidskaarten** | Eén kaart per ontbrekende vaardigheid (niet afgekapt of samengevoegd) | |
| 4 | **Integratie van MCP-hulpmiddelen** | Vaardigheidskaarten bevatten echte Microsoft Learn-URL's | |
| 5 | **Structurele consistentie** | De uitvoerstructuur komt overeen tussen lokale en gehoste uitvoeringen | |
| 6 | **Responstijd** | De gehoste agent reageert binnen 2 minuten op een volledige beoordeling | |
| 7 | **Geen fouten** | Geen HTTP 500-fouten, time-outs of lege antwoorden | |

> Een "geslaagd" betekent dat aan alle 7 criteria is voldaan voor alle 3 rooktests in ten minste één Playground (VS Code of Portal).

---

## Problemen met Playground oplossen

| Symptoom | Waarschijnlijke oorzaak | Oplossing |
|---------|-------------|-----|
| Playground wordt niet geladen | Container heeft niet de status `active` de juiste | Ga terug naar [Module 6](06-deploy-to-foundry.md), controleer de implementatiestatus. Wacht als `creating` |
| Agent geeft een leeg antwoord | Naam van modelimplementatie komt niet overeen | Controleer of `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` overeenkomt met je geïmplementeerde model |
| Agent geeft een foutmelding | [RBAC-](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) machtiging ontbreekt | Wijs de rol **[Foundry User](https://aka.ms/foundry-ext-project-role)** (voorheen Azure AI User) toe op projectniveau |
| Geen Microsoft Learn-URL's op vaardigheidskaarten | Uitgaande MCP-verbinding geblokkeerd of MCP-server niet beschikbaar | Controleer of de container verbinding kan maken met `learn.microsoft.com`. Zie [Module 8](08-troubleshooting.md) |
| Slechts 1 vaardigheidskaart (afgekapt) | Instructies voor GapAnalyzer missen het blok "CRITICAL" | Raadpleeg [Module 3, stap 2.4](03-configure-agents.md) |
| Passendheidsscore wijkt sterk af van lokaal | Ander model of andere instructies geïmplementeerd | Vergelijk de `agent.yaml` omgevingsvariabelen met lokaal `.env`. Implementeer zo nodig opnieuw |
| "Agent niet gevonden" in Portal | Implementatie wordt nog doorgevoerd of is mislukt | Wacht 2 minuten en vernieuw de pagina. Ontbreekt de agent nog steeds, implementeer dan opnieuw vanuit [Module 6](06-deploy-to-foundry.md) |

---

### Controlepunt

- [ ] Agent getest in VS Code Playground - alle 3 rooktests geslaagd
- [ ] Agent getest in [Foundry Portal](https://ai.azure.com) Playground - alle 3 rooktests geslaagd
- [ ] Antwoorden zijn structureel consistent met lokale tests (passendheidsscore, vaardigheidskaarten, leertraject)
- [ ] Microsoft Learn-URL's zijn aanwezig op vaardigheidskaarten (MCP-hulpmiddel werkt in de gehoste omgeving)
- [ ] Eén vaardigheidskaart per ontbrekende vaardigheid (geen afkapping)
- [ ] Geen fouten of time-outs tijdens het testen
- [ ] Beoordelingsrubriek ingevuld (alle 7 criteria geslaagd)

---

**Vorige:** [06 - Implementeren in Foundry](06-deploy-to-foundry.md) · **Volgende:** [08 - Problemen oplossen →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dit document is vertaald met behulp van de AI vertaaldienst [Co-op Translator](https://github.com/Azure/co-op-translator). Hoewel we streven naar nauwkeurigheid, dient u er rekening mee te houden dat geautomatiseerde vertalingen fouten of onnauwkeurigheden kunnen bevatten. Het originele document in de oorspronkelijke taal moet worden beschouwd als de gezaghebbende bron. Voor kritieke informatie wordt professionele menselijke vertaling aanbevolen. Wij zijn niet aansprakelijk voor eventuele misverstanden of verkeerde interpretaties die voortvloeien uit het gebruik van deze vertaling.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->