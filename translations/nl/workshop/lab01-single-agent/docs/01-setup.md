# Installatie: Extensie, Project & Model

⏱️ ~15 min

In deze module installeer je de Foundry Toolkit-extensie, verifieer je deze, maak je een Foundry-project aan (of maak je verbinding met een bestaand project) en deploy je een model dat je agent zal gebruiken.

## Stap 1: Installeer Foundry Toolkit

**Foundry Toolkit voor VS Code** is de belangrijkste extensie voor deze workshop. Hiermee kun je projecten aanmaken, modellen deployen, agent scaffolding uitvoeren, lokaal testen (Agent Inspector), en cloud deployment doen - allemaal vanuit VS Code.

1. Open VS Code en druk op `Ctrl+Shift+X` om het **Extensies**-paneel te openen.
2. Zoek naar **Foundry Toolkit**.
3. Installeer **Foundry Toolkit voor VS Code** (Uitgever: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Na installatie verschijnt het **Foundry Toolkit**-icoon in de Activiteitenbalk (linkerzijbalk).

> *Opmerking: De Activiteitenbalk kan in oudere extensieversies "AI TOOLKIT" weergeven. De functionaliteit is identiek.*

![Foundry Toolkit-pictogram geselecteerd in de VS Code-activiteitenbalk, met de zijbalk die Mijn bronnen (project met Modellen, Agenten, Hulpmiddelen, Kennis en Evaluaties) en Ontwikkelaarshulpmiddelen toont](../../../../../translated_images/nl/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Stap 2: Instellen op basis van je toegang

> **Kies je pad:** Vouw de sectie hieronder uit die overeenkomt met jouw setup. Je hoeft maar **één** pad te voltooien.

<details>
<summary><strong>🅰️ Pad A - Azure cloud (vereist Azure-abonnement)</strong></summary>

### Azure CLI

1. Installeer vanaf [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Controleer: `az --version` (verwacht 2.80.0+).
3. Meld je aan: `az login`

### Authenticatie-opties

Het [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) gebruikt [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) die meerdere authenticatiemethoden achtereenvolgens probeert. Kies degene die past bij jouw omgeving:

#### Optie 1: VS Code-accounts (aanbevolen voor workshops)
1. Klik op het **Accounts**-pictogram (persoonssilhouet) linksonder in VS Code.
2. Selecteer **Aanmelden om Microsoft Foundry te gebruiken** (of **Aanmelden met Azure**).
3. Er opent een browser – meld je aan met het Azure-account dat toegang heeft tot je abonnement.
4. Ga terug naar VS Code. Je zou je accountnaam linksonder moeten zien.

#### Optie 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Optie 3: Service Principal (Enterprise/CI)
Voor afgesloten omgevingen of CI/CD-pijplijnen, stel deze omgevingsvariabelen in je `.env` bestand in:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Hoe `DefaultAzureCredential` werkt:** Het probeert eerst omgevingsvariabelen, dan beheerde identiteit, vervolgens VS Code aanmelding, daarna Azure CLI - en gebruikt degene die als eerste lukt. Zie [credential chain docs](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Installeren: `winget install microsoft.azd` (Windows) of zie [installatiedocs](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Verifiëren: `azd version`
3. Aanmelden: `azd auth login`

### Docker Desktop (optioneel)

Docker is alleen nodig als je lokaal containers wilt bouwen. De Foundry-extensie regelt automatisch builds tijdens de uitrol.

1. Installeren vanaf [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Verifiëren: `docker info`

### Azure-abonnement & RBAC

1. Meld je aan op [portal.azure.com](https://portal.azure.com).
2. Navigeer naar **Abonnementen** en bevestig dat er ten minste één **Actief** is.
3. Noteer je **Abonnements-ID** - die heb je nodig in Module 01.

![Azure Portal Abonnementen scherm dat een actief abonnement toont met Abonnements-ID](../../../../../translated_images/nl/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC Scenariotabel

[Hosted Agent](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) uitrol vereist **data action** permissies die standaard Azure `Owner` en `Contributor` rollen **niet** bevatten. Gebruik onderstaande tabel om te bepalen welke rollen je nodig hebt:

| Scenario | Vereiste rollen | Waar toe te wijzen |
|----------|---------------|----------------------|
| Nieuwe Foundry-project aanmaken | **Azure AI-eigenaar** op Foundry-resource | Foundry-resource in Azure Portal |
| Uitrollen naar bestaand project (nieuwe resources) | **Azure AI-eigenaar** + **Contributor** op abonnement | Abonnement + Foundry-resource |
| Uitrollen naar volledig geconfigureerd project | **Lezer** op account + **Azure AI-gebruiker** op project | Account + Project in Azure Portal |
| Alleen lokaal testen (geen uitrol) | **Azure AI-gebruiker** op project | Project in Azure Portal |

> **Belangrijk punt:** Azure `Owner` en `Contributor` rollen dekken alleen *beheer* rechten (ARM-bewerkingen). Je hebt [**Azure AI-gebruiker**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (of hoger) nodig voor *data-acties* zoals `agents/write` wat vereist is om agenten te maken en uit te rollen.

## Verbind of maak een Foundry-project aan

![Foundry Toolkit-commando’s in de VS Code Command Palette](../../../../../translated_images/nl/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Druk op `Ctrl+Shift+P` → typ **Foundry Toolkit: Create Project** → selecteer het.
2. Selecteer je **Azure-abonnement** uit de dropdown.
3. Selecteer of maak een **resourcegroep** (bijv. `rg-hosted-agents-workshop`).
4. Selecteer een **regio** die gehoste agents ondersteunt: `East US`, `West US 2`, of `Sweden Central`. Zie [regio beschikbaarheid](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Voer een projectnaam in (bijv. `workshop-agents`).
6. Wacht 2–5 minuten voor provisioning. Er verschijnt een voortgangsbericht in VS Code.
7. Wanneer voltooid, verschijnt je project in de **Foundry Toolkit** zijbalk onder **Mijn Resources**.

![Foundry Toolkit zijbalk toont het project onder Mijn Resources met de knooppunten Modellen en Agents](../../../../../translated_images/nl/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Implementeer een model & wijs RBAC toe

Je gehoste agent heeft een AI-model nodig om antwoorden te genereren.

#### Modelselectiematrix
Afhankelijk van je behoeften kun je kiezen uit verschillende modelniveaus:

| Model | Beste voor | Kosten | Notities |
|-------|------------|--------|----------|
| `gpt-4.1` | Hoogwaardige, genuanceerde antwoorden | Hoger | Beste resultaten, aanbevolen voor laatste tests |
| `gpt-4.1-mini/gpt-5-mini` | Snelle iteratie, lagere kosten | Lager | Goed voor workshopontwikkeling en snel testen |
| `gpt-4.1-nano` | Lichtgewicht taken | Laagste | Meest kosteneffectief, maar eenvoudigere antwoorden |

1. Druk op `Ctrl+Shift+P` → **Foundry Toolkit: Open modelcatalogus** (of klik op **Modelcatalogus** in de zijbalk onder **Ontwikkelaarstools** → **Ontdekken**).
2. Zoek naar **gpt-4.1** in de catalogus.
3. Vind **OpenAI GPT-4.1-mini** (of `gpt-5-mini` voor betere kwaliteit) en klik op **Implementeren**.

![Modelcatalogus toont gpt-4.1 modellen beschikbaar voor implementatie in Microsoft Foundry](../../../../../translated_images/nl/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. In de implementatieconfiguratie:
   - **Implementatienaam:** Laat de standaard of voer een aangepaste naam in. **Onthoud deze naam.**
   - **Doel:** Selecteer **Implementeer in Foundry Toolkit** → kies je project.
5. Klik op **Implementeren** en wacht 1–3 minuten.

> **Aanbeveling:** Gebruik `gpt-4.1-mini/gpt-5-mini` voor de workshop - snel, betaalbaar en levert goede resultaten.

### Noteer je waarden

Noteer na implementatie deze twee waarden (je hebt ze nodig in Module 03):

| Waarde | Waar te vinden |
|--------|---------------|
| **Projectendpoint** | Klik op je project in de zijbalk → detailweergave toont de URL (bijv. `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Model implementatienaam** | Vouw project uit → **Modellen** → de naam naast je geïmplementeerde model (bijv. `gpt-4.1-mini/gpt-5-mini`) |

### Wijs RBAC-rol toe

> ⚠️ **Dit is de meest gemiste stap.** Zonder de juiste rol faalt implementatie in Module 05.

#### Welke rol heb ik nodig?
Afhankelijk van je scenario heb je de volgende rolcombinaties nodig:

| Scenario | Vereiste rollen | Waar toe te wijzen |
|----------|---------------|-------------------|
| Nieuw Foundry-project maken | **Azure AI-eigenaar** op Foundry-resource | Foundry-resource in Azure Portal |
| Implementeren naar bestaand project (nieuwe resources) | **Azure AI-eigenaar** + **Mederwerker** op abonnement | Abonnement + Foundry-resource |
| Implementeren naar volledig geconfigureerd project | **Lezer** op account + **Azure AI-gebruiker** op project | Account + Project in Azure Portal |

**Belangrijk punt:** Azure `Owner` en `Contributor` rollen dekken alleen *beheer*rechten. Je hebt **Azure AI-gebruiker** (of hoger) nodig voor *data-acties* zoals `agents/write` die vereist zijn om agents te maken en te implementeren.

1. Open [portal.azure.com](https://portal.azure.com).
2. Zoek je **Foundry-project** naam → klik het resultaat van het type **"Foundry Toolkit-project"** (NIET het bovenliggende account).
3. Klik op **Toegangsbeheer (IAM)** in de linker navigatie.
4. Klik op **+ Toevoegen** → **Roltoewijzing toevoegen**.
5. **Rol-tab:** Zoek naar **Azure AI-gebruiker**, selecteer deze, klik op **Volgende**.
6. **Leden-tab:** Selecteer **Gebruiker, groep of serviceprincipal** → klik op **+ Leden selecteren** → vind en selecteer jezelf → klik op **Selecteren**.
7. Klik op **Controleren + toewijzen** → nogmaals **Controleren + toewijzen**.
8. **Wacht 1–2 minuten** voor propagatie.

> **Waarom deze rol?** Azure `Owner`/`Contributor` verlenen alleen beheerrechten. De rol **Azure AI-gebruiker** verleent de `agents/write` data-actie die nodig is om agents te maken en implementeren. Zie [Foundry RBAC-docs](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure Portal Access Control IAM-pagina toont toewijzing van Azure AI-gebruiker rol](../../../../../translated_images/nl/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Pad B - Lokaal / gratis laag (geen Azure-abonnement nodig)</strong></summary>

### Foundry Local

Foundry Local laat je AI-modellen op je eigen machine draaien - geen cloudaccount nodig. Je kunt Foundry Local-modellen benaderen via Foundry Toolkit door de modelcatalogus als volgt te gebruiken:

1. Ga naar de Foundry Toolkit-extensie.
2. Ga in de Foundry Toolkit-navigatie naar **Ontwikkelaarstools** > en selecteer **Modelcatalogus**
3. Selecteer in het nieuwe venster **lokaal** in de navigatiebalk.
4. Scroll naar beneden naar **Phi 4 Mini,** en klik op de **toevoegknop**; er verschijnt een pop-up die aangeeft dat het model wordt gedownload.
5. Zodra het model is gedownload, kun je doorgaan naar de volgende stap.

</details>

### ✅ Controlestap


- [ ] `Ctrl+Shift+P` → "Foundry Toolkit" toont beschikbare opdrachten
- [ ] Foundry Toolkit-extensie geïnstalleerd en zijbalk laadt zonder fouten
- [ ] VS Code opent en werkt correct
- [ ] `python --version` toont 3.12+
- [ ] Foundry Toolkit-icoon zichtbaar in VS Code Activiteitenbalk
- [ ] **Pad A:** `az login` slaagt, abonnement is Actief
- [ ] **Pad B:** Foundry Local draait (`foundry local status`)
- [ ] **Pad A:** Foundry-project zichtbaar in zijbalk, model geïmplementeerd, Azure AI-gebruiker rol toegewezen
- [ ] **Pad B:** Foundry Local draait met een model
- [ ] Je hebt je **endpoint** en **model implementatienaam** genoteerd



**Vorige:** [00 - Vereisten](00-prerequisites.md) · **Volgende:** [02 - Maak gehoste agent →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dit document is vertaald met behulp van de AI vertaaldienst [Co-op Translator](https://github.com/Azure/co-op-translator). Hoewel we streven naar nauwkeurigheid, dient u er rekening mee te houden dat geautomatiseerde vertalingen fouten of onnauwkeurigheden kunnen bevatten. Het originele document in de oorspronkelijke taal moet worden beschouwd als de gezaghebbende bron. Voor kritieke informatie wordt professionele menselijke vertaling aanbevolen. Wij zijn niet aansprakelijk voor eventuele misverstanden of verkeerde interpretaties die voortvloeien uit het gebruik van deze vertaling.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->