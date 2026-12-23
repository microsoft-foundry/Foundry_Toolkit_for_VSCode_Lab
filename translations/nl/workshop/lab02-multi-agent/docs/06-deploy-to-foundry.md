# Module 6 - Implementeren naar Foundry Agent Service

⏱️ ~10 min

In deze module zet je je lokaal geteste multi-agent workflow in naar [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) als een **Hosted Agent**. Het implementatieproces bouwt een Docker-container afbeelding, pusht deze naar [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro), en maakt een gehoste agent-versie aan in [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Belangrijk verschil met Lab 01:** Het implementatieproces is identiek. Foundry behandelt je multi-agent workflow als één enkele gehoste agent - de complexiteit zit binnenin de container, maar het implementatie-oppervlak is hetzelfde `/responses` endpoint.

### Implementatie-pijplijn

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Controle Voorwaarden

Controleer vóór implementatie elk van de onderstaande punten:

1. **Agent slaagt voor lokale smoke tests:**
   - Je hebt beide smoke tests uit [Module 5](05-test-locally.md) voltooid en de workflow produceerde volledige output met gap cards en Microsoft Learn-URL's.

2. **Je hebt de [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) rol** (voor implementatie heb je minimaal **Foundry Project Manager** op projectniveau nodig):

   > **Opmerking:** De Foundry RBAC-rollen zijn onlangs hernoemd - **Foundry User**, **Foundry Owner**, en **Foundry Project Manager** heetten voorheen Azure AI User, Azure AI Owner, en Azure AI Project Manager. Rol-ID's en machtigingen zijn ongewijzigd.

   - Controleer in de [Azure Portal](https://portal.azure.com) → je Foundry **project** resource → **Toegangsbeheer (IAM)** → **Roltoewijzingen** → bevestig dat **Foundry User** (of hoger) aan jouw account is toegewezen.

3. **Je bent ingelogd in Azure in VS Code:**
   - Controleer het Accounts-icoon linksonder in VS Code. Je accountnaam zou zichtbaar moeten zijn.

4. **`agent.yaml` heeft correcte waarden:**
   - Open `PersonalCareerCopilot/agent.yaml` en controleer:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` staat **niet** hier vermeld - Foundry injecteert dit tijdens runtime. Alleen `AZURE_AI_MODEL_DEPLOYMENT_NAME` hoeft gedeclareerd te worden.

5. **`requirements.txt` heeft correcte versies:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Stap 1: Start de implementatie

### Optie A: Implementeer vanuit de Agent Inspector (aanbevolen)

Als de agent draait via F5 met de Agent Inspector geopend:

1. Kijk in de **rechterbovenhoek** van het Agent Inspector-paneel.
2. Klik op de **Deploy** knop (wolk-icoon met een pijl omhoog ↑).
3. De implementatiewizard opent.

![Agent Inspector rechterbovenhoek met de Deploy-knop (wolk-icoon)](../../../../../translated_images/nl/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Optie B: Implementeer via de Command Palette

1. Druk op `Ctrl+Shift+P` om de **Command Palette** te openen.
2. Typ: **Foundry Toolkit: Deploy Hosted Agent** en selecteer dit.
3. De implementatiewizard opent.

---

## Stap 2: Configureer de implementatie

### 2.1 Selecteer het doelproject

1. Er verschijnt een dropdown met je Foundry projecten.
2. Selecteer het project dat je gedurende de workshop hebt gebruikt (bijv. `workshop-agents`).

### 2.2 Selecteer het container agent-bestand

1. Je wordt gevraagd het ingangspunt van de agent te selecteren.
2. Navigeer naar `workshop/lab02-multi-agent/PersonalCareerCopilot/` en kies **`main.py`**.

### 2.3 Configureer resources

| Instelling | Aanbevolen waarde | Opmerkingen |
|---------|------------------|-----------|
| **Implementatiemethode** | **Container** (aanbevolen) of **Code** | Container bouwt een Docker image; Code uploadt bron als een ZIP (preview) |
| **Container Registry** | **Standaard ACR** | Foundry maakt en beheert er één voor je aan |
| **CPU** | `0.5` | Standaard. Multi-agent workflows hebben geen meer CPU nodig omdat model-aanroepen I/O-gebonden zijn |
| **Geheugen** | `1.0Gi` | Standaard. Verhoog indien je grote data-verwerkingstools toevoegt |

---

## Stap 3: Bevestig en implementeer

1. De wizard toont een samenvatting van de implementatie.
2. Controleer en klik op **Bevestigen en implementeren**.
3. Volg de voortgang in VS Code.

### Wat gebeurt er tijdens implementatie

Kijk in het VS Code **Output** paneel (selecteer de dropdown "Microsoft Foundry"):

1. **Docker build** - Bouwt de container vanaf jouw `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker push** - Pusht de image naar ACR (1-3 minuten bij de eerste implementatie).

3. **Agent registratie** - Foundry maakt een gehoste agent aan met behulp van `agent.yaml` metadata. De agentnaam is `PersonalCareerCopilot`.

4. **Container start** - De container wordt gestart in de door Foundry beheerde infrastructuur met een systeem-beheerde identiteit.

> **De eerste implementatie is langzamer** (Docker pusht alle lagen). Volgende implementaties hergebruiken gecachte lagen en gaan sneller.

### Multi-agent specifieke opmerkingen

- **Alle vier agents zitten in één container.** Foundry ziet één enkele gehoste agent. De WorkflowBuilder grafiek draait intern.
- **MCP-aanroepen gaan naar buiten.** De container heeft internettoegang nodig om `https://learn.microsoft.com/api/mcp` te bereiken. De door Foundry beheerde infrastructuur voorziet hier standaard in.
- **[Managed Identity](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry maakt automatisch een **toegewijde per-agent Entra identiteit** aan voor elke gehoste agent tijdens implementatie. In de gehoste omgeving lost `DefaultAzureCredential` automatisch op naar deze agent identiteit - geen handmatige managed identity configuratie nodig.

---

## Stap 4: Controleer de implementatiestatus

1. Open de **Foundry Toolkit** zijbalk (klik op het Foundry Toolkit-icoon in de Activiteitenbalk).
2. Klik onder je project in **Mijn Resources** op **Agents**, en selecteer vervolgens het tabblad **Hosted Agent**.
3. Klik op **PersonalCareerCopilot** (of jouw agentnaam).
4. De **Hosted agent playground** opent op het tabblad **Details**. Controleer **Implementatie Details** → **Status**:

![Hosted agent playground geopend op het tabblad Details, met Implementatie Details die de status van de agent toont als Running](../../../../../translated_images/nl/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Status | Betekenis |
|--------|----------|
| **actief** | Agent draait en is klaar om verzoeken te accepteren |
| **aan het aanmaken** | Container start (wacht 30–60 seconden) |
| **mislukt** | Container kon niet starten (controleer logs - zie hieronder) |

> **Opmerking:** Het tabblad **Details** kan labels tonen als "Running" of "Started" terwijl de onderliggende API-status `active`/`creating` gebruikt. Beide weergaven betekenen dezelfde status.

> **Multi-agent opstarten duurt langer** dan single-agent omdat de container bij het opstarten 4 agent-instanties creëert. `creating` tot 2 minuten is normaal.

---

## Veelvoorkomende implementatiefouten en oplossingen

### Fout 1: Machtiging geweigerd - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Oplossing:** Ken de **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** rol toe (voorheen **Azure AI User**) op **projectniveau**. Zie [Module 8 - Problemen oplossen](08-troubleshooting.md) voor stapsgewijze instructies.

### Fout 2: Docker draait niet

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Oplossing:**
1. Start Docker Desktop.
2. Wacht tot "Docker Desktop draait".
3. Controleer: `docker info`
4. **Windows:** Zorg dat WSL 2 backend is ingeschakeld in Docker Desktop instellingen.
5. Probeer opnieuw.

### Fout 3: pip install faalt tijdens Docker build

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Oplossing:** Controleer dat `requirements.txt` overeenkomt met:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Als de build nog steeds faalt, blokkeert je Docker-netwerk mogelijk PyPI. Controleer `docker info` voor proxy-instellingen.

### Fout 4: MCP-tool faalt in gehoste agent

Als de Gap Analyzer stopt met het produceren van Microsoft Learn-URL's na implementatie:

**Oorzaak:** Netwerkbeleid kan uitgaande HTTPS vanuit de container blokkeren.

**Oplossing:**
1. Dit is meestal geen probleem met Foundry's standaardconfiguratie.
2. Als het zich voordoet, controleer of het virtuele netwerk van het Foundry-project een NSG heeft die uitgaande HTTPS blokkeert.
3. De MCP-tool heeft ingebouwde fallback-URL's, dus de agent zal nog steeds output produceren (zonder live URL's).

---

### Controlepunt

- [ ] Implementatieopdracht voltooid zonder fouten in VS Code
- [ ] Agent verschijnt op het tabblad **Hosted Agent** wanneer je onder je project in de Foundry Toolkit zijbalk op **Agents** klikt
- [ ] Agentnaam is `PersonalCareerCopilot` (of jouw gekozen naam)
- [ ] Containerstatus toont **Started** of **Running**
- [ ] (Bij fouten) Je hebt de fout geïdentificeerd, de oplossing toegepast, en opnieuw succesvol geïmplementeerd

---

**Vorige:** [05 - Test lokaal](05-test-locally.md) · **Volgende:** [07 - Controleren in Playground →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dit document is vertaald met behulp van de AI vertaaldienst [Co-op Translator](https://github.com/Azure/co-op-translator). Hoewel we streven naar nauwkeurigheid, dient u er rekening mee te houden dat geautomatiseerde vertalingen fouten of onnauwkeurigheden kunnen bevatten. Het originele document in de oorspronkelijke taal moet worden beschouwd als de gezaghebbende bron. Voor kritieke informatie wordt professionele menselijke vertaling aanbevolen. Wij zijn niet aansprakelijk voor eventuele misverstanden of verkeerde interpretaties die voortvloeien uit het gebruik van deze vertaling.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->