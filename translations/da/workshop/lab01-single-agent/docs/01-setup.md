# Opsætning: Udvidelse, projekt og model

⏱️ ~15 min.

I dette modul installerer og verificerer du Foundry Toolkit-udvidelsen, opretter (eller opretter forbindelse til) et Foundry-projekt og udruller en model, som din agent skal bruge.

## Trin 1: Installer Foundry Toolkit

**Foundry Toolkit til VS Code** er den primære udvidelse til denne workshop. Den giver mulighed for at oprette projekter, udrulle modeller, oprette agentstamkoder, teste lokalt (Agent Inspector), og udrulle i skyen – alt sammen fra VS Code.

1. Åbn VS Code, og tryk på `Ctrl+Shift+X` for at åbne panelet **Udvidelser** .
2. Søg efter **Foundry Toolkit**.
3. Installer **Foundry Toolkit til VS Code** (Udgiver: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Efter installationen vises ikonet for **Foundry Toolkit** i aktivitetslinjen (i venstre sidepanel).

> *Bemærk: I ældre versioner af udvidelsen kan der stå "AI TOOLKIT" på aktivitetslinjen. Funktionaliteten er identisk.*

![Ikonet for Foundry Toolkit er valgt på VS Codes aktivitetslinje, og sidepanelet viser My Resources (projekt med Models, Agents, Tools, Knowledge og Evaluations) og Developer Tools](../../../../../translated_images/da/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Trin 2: Konfigurer efter din adgang

> **Vælg din vej:** Udvid afsnittet nedenfor, der passer til din opsætning. Du behøver kun at gennemføre **én** vej.

<details>
<summary><strong>🅰️ Vej A – Azure-skyen (kræver et Azure-abonnement)</strong></summary>

### Azure CLI

1. Installer fra [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Bekræft: `az --version` (forvent 2.80.0+).
3. Log på: `az login`

### Godkendelsesmuligheder

Den [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) bruger [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) som afprøver flere godkendelsesmetoder i rækkefølge. Vælg den, der passer til dit miljø:

#### Mulighed 1: VS Code-konti (anbefales til workshops)
1. Klik på ikonet **Konti** ikonet (silhuet af en person) i nederste venstre hjørne af VS Code.
2. Vælg **Log på for at bruge Microsoft Foundry** (eller **Log på med Azure**).
3. En browser åbnes – log på med den Azure-konto, der har adgang til dit abonnement.
4. Vend tilbage til VS Code. Dit kontonavn bør vises nederst til venstre.

#### Mulighed 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Mulighed 3: Tjenesteprincipal (Virksomhed/CI)
Til låste miljøer eller CI/CD-pipelines skal du angive disse miljøvariabler i din `.env` fil:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Sådan `DefaultAzureCredential` fungerer det:** Den prøver først miljøvariabler, derefter administreret identitet, så VS Code-logon og til sidst Azure CLI – og bruger den første metode, der lykkes. Se [dokumentationen om legitimationskæden](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Installer: `winget install microsoft.azd` (Windows) eller se [installationsvejledningen](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Bekræft: `azd version`
3. Log på: `azd auth login`

### Docker Desktop (valgfrit)

Docker er kun nødvendigt, hvis du vil bygge containere lokalt. Foundry-udvidelsen håndterer automatisk builds under udrulningen.

1. Installer fra [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Bekræft: `docker info`

### Azure-abonnement og RBAC

1. Log på på [portal.azure.com](https://portal.azure.com).
2. Gå til **Abonnementer** og bekræft, at mindst ét er **Aktivt**.
3. Notér dit **abonnements-id** – du skal bruge det i modul 01.

![Azure Portal-visningen Abonnementer med et aktivt abonnement og abonnements-id](../../../../../translated_images/da/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC-scenarietabel

[Hosted Agent](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) udrulning kræver **datatilladelseshandlinger** som standard-Azure `Owner` og `Contributor` roller ikke **omfatter. Brug tabellen nedenfor til at finde ud af, hvilke roller du skal bruge:** rolle

| Scenarie | Påkrævede roller | Hvor de skal tildeles |
|----------|---------------|----------------------|
| Opret nyt Foundry-projekt | **Azure AI Owner** på Foundry-ressourcen | Foundry-ressource i Azure Portal |
| Udrul til eksisterende projekt (nye ressourcer) | **Azure AI Owner** + **Contributor** på abonnementet | Abonnement + Foundry-ressource |
| Udrul til fuldt konfigureret projekt | **Reader** på kontoen + **Azure AI User** på projektet | Konto + projekt i Azure Portal |
| Kun lokal test (ingen udrulning) | **Azure AI User** på projektet | Projekt i Azure Portal |

> **Vigtigt:** Azure `Owner` og `Contributor` roller dækker kun *administrations* tilladelser (ARM-handlinger). Du skal bruge [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (eller højere) til *datahandlinger* som f.eks. `agents/write` , hvilket er nødvendigt for at oprette og udrulle agenter.

## Opret forbindelse til, eller opret, et Foundry-projekt

![Foundry Toolkit-kommandoer i VS Codes kommandopalет](../../../../../translated_images/da/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Tryk på `Ctrl+Shift+P` → skriv **Foundry Toolkit: Create Project** → vælg den.
2. Vælg dit **Azure-abonnement** på rullelisten.
3. Vælg eller opret en **ressourcegruppe** (f.eks. `rg-hosted-agents-workshop`).
4. Vælg en **region** der understøtter hostede agenter: `East US`, `West US 2`, eller `Sweden Central`. Se [tilgængelighed efter region](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Angiv et projektnavn (f.eks. `workshop-agents`).
6. Vent 2–5 minutter, mens klargøringen gennemføres. Der vises en statusmeddelelse i VS Code.
7. Når det er færdigt, vises projektet i sidepanelet **Foundry Toolkit** under **My Resources**.

![Foundry Toolkit-sidepanelet viser projektet under My Resources med dets Models- og Agents-noder](../../../../../translated_images/da/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Udrul en model, og tildel RBAC

Din hostede agent skal bruge en AI-model til at generere svar.

#### Modelvalgsoversigt
Afhængigt af dine behov kan du vælge mellem forskellige modelniveauer:

| Model | Bedst til | Pris | Bemærkninger |
|-------|----------|------|-------|
| `gpt-4.1` | Svar af høj kvalitet med nuancer | Højere | Bedste resultater, anbefales til den afsluttende test |
| `gpt-4.1-mini/gpt-5-mini` | Hurtig iteration, lavere pris | Lavere | God til workshopudvikling og hurtig test |
| `gpt-4.1-nano` | Enkle opgaver | Lavest | Mest omkostningseffektiv, men svarene er enklere |

1. Tryk på `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (eller klik på **Model Catalog** i sidepanelet under **Developer Tools** → **Discover**).
2. Søg efter **gpt-4.1** i kataloget.
3. Find **OpenAI GPT-4.1-mini** (eller `gpt-5-mini` for bedre kvalitet) og klik på **Deploy**.

![Model Catalog viser gpt-4.1-modeller, der kan udrulles til Microsoft Foundry](../../../../../translated_images/da/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. I udrulningskonfigurationen:
   - **Udrulningsnavn:** Behold standardnavnet, eller angiv et brugerdefineret navn. **Husk dette navn.**
   - **Mål:** Vælg **Deploy to Foundry Toolkit** → vælg dit projekt.
5. Klik på **Deploy** og vent 1–3 minutter.

> **Anbefaling:** Brug `gpt-4.1-mini/gpt-5-mini` til workshoppen – hurtig, prisvenlig og giver gode resultater.

### Notér dine værdier

Når udrulningen er færdig, skal du notere disse to værdier (du skal bruge dem i modul 03):

| Værdi | Hvor du finder den |
|-------|-----------------|
| **Projektets endpoint** | Klik på projektet i sidepanelet → detaljevisningen viser URL-adressen (f.eks. `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Modeludrulningsnavn** | Udvid projektet → **Models** → navnet ud for den udrullede model (f.eks. `gpt-4.1-mini/gpt-5-mini`) |

### Tildel RBAC-rolle

> ⚠️ **Dette trin bliver oftest overset.** Uden den korrekte rolle mislykkes udrulningen i modul 05.

#### Hvilken rolle skal jeg bruge?
Afhængigt af dit scenarie skal du bruge følgende rollekombinationer:

| Scenarie | Påkrævede roller | Hvor de skal tildeles |
|----------|---------------|----------------------|
| Opret nyt Foundry-projekt | **Azure AI Owner** på Foundry-ressourcen | Foundry-ressource i Azure Portal |
| Udrul til eksisterende projekt (nye ressourcer) | **Azure AI Owner** + **Contributor** på abonnementet | Abonnement + Foundry-ressource |
| Udrul til fuldt konfigureret projekt | **Reader** på kontoen + **Azure AI User** på projektet | Konto + projekt i Azure Portal |

**Vigtigt:** Azure `Owner` og `Contributor` roller dækker kun *administrations* tilladelser. Du skal bruge **Azure AI User** (eller højere) til *datahandlinger* som f.eks. `agents/write` nødvendig for at oprette og udrulle agenter.

1. Åbn [portal.azure.com](https://portal.azure.com).
2. Søg efter dit **Foundry-projekts** navn → klik på resultatet af typen **"Foundry Toolkit project"** (IKKE den overordnede konto).
3. Klik på **Adgangskontrol (IAM)** i venstre navigationsmenu.
4. Klik på **+ Tilføj** → **Add role assignment**.
5. **fanen Rolle:** Søg efter **Azure AI User**, vælg den, og klik på **Næste**.
6. **fanen Medlemmer:** Vælg **Bruger, gruppe eller tjenesteprincipal** → klik på **+ Vælg medlemmer** → find og vælg dig selv → klik på **Vælg**.
7. Klik på **Gennemse + tildel** → **Gennemse + tildel** igen.
8. **Vent 1–2 minutter** på, at ændringen slår igennem.

> **Hvorfor denne rolle??** Azure `Owner`/`Contributor` giver kun administrationstilladelser. Rollen **Azure AI User** giver den `agents/write` datahandlingstilladelse, der kræves for at oprette og udrulle agenter. Se [dokumentationen om Foundry-RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure Portal-siden Adgangskontrol (IAM), der viser tildelingen af rollen Azure AI User](../../../../../translated_images/da/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Vej B – Lokal / gratisniveau (kræver ikke et Azure-abonnement)</strong></summary>

### Foundry Local

Med Foundry Local kan du køre AI-modeller på din egen computer – du behøver ingen cloudkonto. Du kan få adgang til Foundry Local-modeller via Foundry Toolkit gennem modelkataloget på følgende måde:

1. Gå til Foundry Toolkit-udvidelsen.
2. Gå til **Developer Tools** > i Foundry Toolkit-navigationen, og vælg **Model Catalog**
3. Vælg **local** på navigationslinjen i det nye vindue. 
4. Rul ned til **Phi 4 Mini,** og klik på **tilføj-knappen** Der vises et pop op-vindue med besked om, at modellen downloades.
5. Når modellen er downloadet, kan du fortsætte til næste trin.

</details>

### ✅ Kontrolpunkt


- [ ] `Ctrl+Shift+P` → "Foundry Toolkit" viser tilgængelige kommandoer
- [ ] Foundry Toolkit-udvidelsen er installeret, og sidepanelet indlæses uden fejl
- [ ] VS Code åbner og kører korrekt
- [ ] `python --version` viser 3.12+
- [ ] Ikonet for Foundry Toolkit er synligt på VS Codes aktivitetslinje
- [ ] **Vej A:** `az login` lykkes, abonnementet er Aktivt
- [ ] **Vej B:** Foundry Local kører (`foundry local status`)
- [ ] **Vej A:** Foundry-projektet vises i sidepanelet, modellen er udrullet, og rollen Azure AI User er tildelt
- [ ] **Vej B:** Foundry Local kører med en model
- [ ] Du har noteret dit **endpoint** og **modeludrulningsnavn**



**Forrige:** [00 – Forudsætninger](00-prerequisites.md) · **Næste:** [02 – Opret Hosted Agent →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Ansvarsfraskrivelse**:
Dette dokument er blevet oversat ved hjælp af AI-oversættelsestjenesten [Co-op Translator](https://github.com/Azure/co-op-translator). Selvom vi bestræber os på nøjagtighed, skal du være opmærksom på, at automatiserede oversættelser kan indeholde fejl eller unøjagtigheder. Det originale dokument på dets oprindelige sprog bør betragtes som den autoritative kilde. For kritisk information anbefales professionel menneskelig oversættelse. Vi påtager os intet ansvar for misforståelser eller fejltolkninger, der opstår som følge af brugen af denne oversættelse.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->