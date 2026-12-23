# Module 5 - Implementeren naar Foundry Agent Service

⏱️ ~10 min

> ⚠️ **Gebruikers van pad B:** Deze module vereist een Foundry-abonnement. Als je Foundry Local gebruikt, ga dan door naar [Module 07 - Samenvatting](07-summary.md). Je hebt de lokale ontwikkelworkflow succesvol afgerond!

In deze module zet je je lokaal geteste agent in op Microsoft Foundry als een **Gehoste Agent**. De implementatie bouwt een containerimage, duwt deze naar Azure Container Registry en start de agent in Foundry's beheerde infrastructuur.

### Implementatie-pijplijn

```mermaid
flowchart LR
    A["Dockerfile
    main.py"] -->|docker build| B["Container
    Image"]
    B -->|docker push| C["Azure Container
    Registry (ACR)"]
    C -->|register agent| D["Foundry Agent
    Service"]
    D -->|start container| E["/responses
    endpoint ready"]

    style A fill:#9B59B6,color:#fff
    style B fill:#9B59B6,color:#fff
    style C fill:#E67E22,color:#fff
    style D fill:#3498DB,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## Controle van de vereisten

Controleer vóór het implementeren:

- [ ] Agent slaagt voor alle 3 lokale scenario's uit [Module 04](04-test-locally.md)
- [ ] Je hebt de rol **Azure AI User** op projectniveau ([Module 01, Toewijzen RBAC](01-setup.md#deploy-a-model--assign-rbac))
- [ ] Je bent aangemeld bij Azure in VS Code (Accounts-icoon toont je naam)

---

## Stap 1: Start de implementatie

### Optie A: Implementeer vanuit Agent Inspector (aanbevolen)

Als de Agent Inspector geopend is (vanuit testen):
1. Klik op de **Deploy** knop rechtsboven (cloud-icoon ↑).

### Optie B: Implementeer vanuit Command Palette

1. Druk op `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent**.

---

## Stap 2: Configureer de implementatie

De wizard vraagt je om:

![Project Config](../../../../../translated_images/nl/05-foundry-project-setup.ca6ad16a6484e054.webp)

| Prompt | Selectie |
|--------|-----------|
| **Abonnement** | Je Azure-abonnement |
| **Doelproject** | Je Foundry-project (bijv. `workshop-agents`) |

Klik op **volgende** om je agent te configureren.

![Basisconfiguratie](../../../../../translated_images/nl/05-configure-basics.4d5f3d6b0d96f033.webp)

| Prompt | Selectie |
|--------|-----------|
| **Implementatiemethode** | Container |
| **Containerregister** | **Standaard ACR** (Microsoft Foundry maakt er een voor je aan en beheert deze) |
| **Implementeren naar** | Nieuwe Agent (naam, `executive-summary-agent`) |

Klik op **volgende** om je agent te beoordelen en te implementeren.

![Beoordelen en implementeren](../../../../../translated_images/nl/05-review-deploy.12b449d426bff886.webp)

| Prompt | Selectie |
|--------|-----------|
| **CPU en geheugen** | **0,5 CPU-kernen, 1,0 Gi geheugen** (standaard - voldoende voor workshop) |

---

## Stap 3: Implementeer en bewaak

1. Klik op **Deploy**.
2. Bekijk het **Output**-paneel (selecteer **Microsoft Foundry** in de dropdown).
3. De implementatie doorloopt deze fasen:
   - **Docker build** - bouwt container vanuit je Dockerfile
   - **Docker push** - duwt image naar ACR (1–3 min bij eerste implementatie)
   - **Agent-registratie** - maakt gehoste agent aan in Foundry
   - **Container start** - start met systeembeheerde identiteit

4. Wanneer voltooid, verschijnt een melding:
   > **executive-summary-agent is succesvol geïmplementeerd.** `View logs` `Run agent`

5. Klik op **Run agent** om de Agent Playground te openen.

![Implementatiesucces toont Agent Playground met status Running](../../../../../translated_images/nl/05-deployed-asset.b59e6a5eef31c0b1.webp)

### Waarden van implementatiestatus

| Status | Betekenis |
|--------|---------|
| **Running** | Container gereed, agent reageert |
| **Pending** | Container start - wacht 30–60 seconden |
| **Failed** | Controleer logs (zie probleemoplossing hieronder) |

---

## Veelvoorkomende implementatiefouten

| Fout | Oorzaak | Oplossing |
|-------|---------|----------|
| `agents/write` permissie geweigerd | Ontbrekende **Azure AI User**-rol op projectniveau | [Module 01, Toewijzen RBAC](01-setup.md#deploy-a-model--assign-rbac) |
| Docker niet actief | Docker Desktop niet gestart | Start Docker Desktop → verifieer `docker info` |
| ACR-autorisatie | Beheerde identiteit kan image niet ophalen | Zie [Module 08 - Probleemoplossing](08-troubleshooting.md) |

---

### ✅ Controlepunt

- [ ] Implementatie voltooid zonder fouten
- [ ] Agent verschijnt op de tab **Hosted Agent** wanneer je op **Agents** klikt onder je project in de Foundry Toolkit zijbalk
- [ ] Containerstatus toont **Running**
- [ ] Agent Playground tab is geopend en toont agentdetails en eindpunt-URL

---

**Vorige:** [04 - Test lokaal](04-test-locally.md) · **Volgende:** [06 - Verifiëren in Playground →](06-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dit document is vertaald met behulp van de AI vertaaldienst [Co-op Translator](https://github.com/Azure/co-op-translator). Hoewel we streven naar nauwkeurigheid, dient u er rekening mee te houden dat geautomatiseerde vertalingen fouten of onnauwkeurigheden kunnen bevatten. Het originele document in de oorspronkelijke taal moet worden beschouwd als de gezaghebbende bron. Voor kritieke informatie wordt professionele menselijke vertaling aanbevolen. Wij zijn niet aansprakelijk voor eventuele misverstanden of verkeerde interpretaties die voortvloeien uit het gebruik van deze vertaling.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->