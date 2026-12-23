# Oppsett: Utvidelse, prosjekt og modell

⏱️ ~15 min

I denne modulen installerer og verifiserer du Foundry Toolkit-utvidelsen, oppretter (eller kobler til) et Foundry-prosjekt og distribuerer en modell som agenten skal bruke.

## Trinn 1: Installer Foundry Toolkit

**Foundry Toolkit for VS Code** er hovedutvidelsen for denne workshopen. Den tilbyr oppretting av prosjekter, modelldistribusjon, agentoppsett, lokal testing (Agent Inspector), og distribusjon til skyen – alt fra VS Code.

1. Åpne VS Code, og trykk deretter `Ctrl+Shift+X` for å åpne **Extensions** -panelet.
2. Søk etter **Foundry Toolkit**.
3. Installer **Foundry Toolkit for VS Code** (Utgiver: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Etter installasjonen vises **Foundry Toolkit** -ikonet på aktivitetslinjen (i venstre sidefelt).

> *Merk: I eldre versjoner av utvidelsen kan aktivitetslinjen vise «AI TOOLKIT». Funksjonaliteten er identisk.*

![Foundry Toolkit-ikonet er valgt på aktivitetslinjen i VS Code, og sidefeltet viser My Resources (prosjekt med Models, Agents, Tools, Knowledge og Evaluations) og Developer Tools](../../../../../translated_images/no/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Trinn 2: Konfigurer ut fra tilgangen din

> **Velg fremgangsmåte:** Utvid delen nedenfor som passer til oppsettet ditt. Du trenger bare å fullføre **én** fremgangsmåte.

<details>
<summary><strong>🅰️ Fremgangsmåte A – Azure-skyen (krever et Azure-abonnement)</strong></summary>

### Azure CLI

1. Installer fra [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Bekreft: `az --version` (forvent 2.80.0 eller nyere).
3. Logg på: `az login`

### Autentiseringsalternativer

Microsoft Agent Framework [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) bruker [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) som prøver flere autentiseringsmetoder i rekkefølge. Velg den som passer miljøet ditt:

#### Alternativ 1: VS Code-kontoer (anbefales for workshoper)
1. Klikk på **Accounts** -ikonet (silhuett av en person) nederst til venstre i VS Code.
2. Velg **Sign in to use Microsoft Foundry** (eller **Sign in with Azure**).
3. En nettleser åpnes – logg på med Azure-kontoen som har tilgang til abonnementet ditt.
4. Gå tilbake til VS Code. Du skal se kontonavnet ditt nederst til venstre.

#### Alternativ 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Alternativ 3: Tjenestekontohaver (for bedrifter/CI)
For låste miljøer eller CI/CD-pipelines angir du disse miljøvariablene i `.env` filen:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Slik `DefaultAzureCredential` fungerer det:** Den prøver først miljøvariabler, deretter administrert identitet, så pålogging via VS Code og til slutt Azure CLI – og bruker den første metoden som fungerer. Se [dokumentasjonen for legitimasjonskjeden](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Installer: `winget install microsoft.azd` (Windows) eller se [installasjonsveiledningen](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Bekreft: `azd version`
3. Logg på: `azd auth login`

### Docker Desktop (valgfritt)

Docker trengs bare hvis du vil bygge containere lokalt. Foundry-utvidelsen håndterer byggingen automatisk under distribusjonen.

1. Installer fra [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Bekreft: `docker info`

### Azure-abonnement og RBAC

1. Logg på på [portal.azure.com](https://portal.azure.com).
2. Gå til **Subscriptions** og bekreft at minst ett abonnement har statusen **Active**.
3. Noter deg **Subscription ID** – du trenger den i modul 01.

![Azure Portal-abonnementssiden som viser et aktivt abonnement med Subscription ID](../../../../../translated_images/no/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC-scenariotabell

[agent som driftes](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) distribusjon krever **datatilgangsrettigheter** som vanlige Azure-roller `Owner` og `Contributor` har **ikke** med. Bruk tabellen nedenfor for å finne ut hvilke roller du trenger:

| Scenario | Nødvendige roller | Hvor de skal tilordnes |
|----------|---------------|----------------------|
| Opprett et nytt Foundry-prosjekt | **Azure AI Owner** på Foundry-ressursen | Foundry-ressurs i Azure Portal |
| Distribuer til et eksisterende prosjekt (nye ressurser) | **Azure AI Owner** + **Contributor** på abonnementet | Abonnement + Foundry-ressurs |
| Distribuer til et ferdig konfigurert prosjekt | **Reader** på kontoen + **Azure AI User** på prosjektet | Konto + prosjekt i Azure Portal |
| Bare lokal testing (ingen distribusjon) | **Azure AI User** på prosjektet | Prosjekt i Azure Portal |

> **Viktig:** Azure `Owner` og `Contributor` -roller dekker bare *administrative* tilganger (ARM-operasjoner). Du trenger [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (eller høyere) for *datahandlinger* som `agents/write` som kreves for å opprette og distribuere agenter.

## Koble til eller opprett et Foundry-prosjekt

![Foundry Toolkit-kommandoer i kommandopaletten i VS Code](../../../../../translated_images/no/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Trykk `Ctrl+Shift+P` → skriv **Foundry Toolkit: Create Project** → velg kommandoen.
2. Velg **Azure-abonnementet ditt** fra rullegardinmenyen.
3. Velg eller opprett en **ressursgruppe** (f.eks. `rg-hosted-agents-workshop`).
4. Velg en **region** som støtter agenter som driftes: `East US`, `West US 2`, eller `Sweden Central`. Se [tilgjengelige regioner](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Skriv inn et prosjektnavn (f.eks. `workshop-agents`).
6. Vent 2–5 minutter mens klargjøringen fullføres. Et fremdriftsvarsel vises i VS Code.
7. Når prosessen er fullført, vises prosjektet i **Foundry Toolkit** -sidefeltet under **My Resources**.

![Foundry Toolkit-sidefeltet viser prosjektet under My Resources, med nodene Models og Agents](../../../../../translated_images/no/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Distribuer en modell og tilordne RBAC

Agenten som driftes, trenger en AI-modell for å generere svar.

#### Matrisen for modellvalg
Du kan velge mellom ulike modellnivåer ut fra behovene dine:

| Modell | Best egnet for | Kostnad | Merknader |
|-------|----------|------|-------|
| `gpt-4.1` | Svar av høy kvalitet med nyanser | Høyere | Best resultat, anbefales for den endelige testingen |
| `gpt-4.1-mini/gpt-5-mini` | Rask iterasjon til lavere kostnad | Lavere | God til utvikling og rask testing i workshopen |
| `gpt-4.1-nano` | Enkle oppgaver | Lavest | Mest kostnadseffektiv, men gir enklere svar |

1. Trykk `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (eller klikk på **Model Catalog** i sidefeltet under **Developer Tools** → **Discover**).
2. Søk etter **gpt-4.1** i katalogen.
3. Finn **OpenAI GPT-4.1-mini** (eller `gpt-5-mini` for bedre kvalitet) og klikk på **Deploy**.

![Model Catalog viser gpt-4.1-modeller som er tilgjengelige for distribusjon til Microsoft Foundry](../../../../../translated_images/no/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. I konfigurasjonen for distribusjonen:
   - **Distribusjonsnavn:** Behold standardnavnet eller skriv inn et egendefinert navn. **Husk dette navnet.**
   - **Mål:** Velg **Deploy to Foundry Toolkit** → velg prosjektet ditt.
5. Klikk på **Deploy** og vent 1–3 minutter.

> **Anbefaling:** Bruk `gpt-4.1-mini/gpt-5-mini` til workshopen – den er rask, rimelig og gir gode resultater.

### Noter verdiene dine

Noter deg disse to verdiene etter distribusjonen (du trenger dem i modul 03):

| Verdi | Hvor du finner den |
|-------|-----------------|
| **Prosjektendepunkt** | Klikk på prosjektet i sidefeltet → detaljvisningen viser URL-adressen (f.eks. `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Modellens distribusjonsnavn** | Utvid prosjektet → **Models** → navnet ved siden av den distribuerte modellen (f.eks. `gpt-4.1-mini/gpt-5-mini`) |

### Tilordne RBAC-rolle

> ⚠️ **Dette trinnet blir oftest glemt.** Uten riktig rolle vil distribusjonen i modul 05 mislykkes.

#### Hvilken rolle trenger jeg?
Hvilke rollekombinasjoner du trenger, avhenger av scenarioet:

| Scenario | Nødvendige roller | Hvor de skal tilordnes |
|----------|---------------|----------------------|
| Opprett et nytt Foundry-prosjekt | **Azure AI Owner** på Foundry-ressursen | Foundry-ressurs i Azure Portal |
| Distribuer til et eksisterende prosjekt (nye ressurser) | **Azure AI Owner** + **Contributor** på abonnementet | Abonnement + Foundry-ressurs |
| Distribuer til et ferdig konfigurert prosjekt | **Reader** på kontoen + **Azure AI User** på prosjektet | Konto + prosjekt i Azure Portal |

**Viktig:** Azure `Owner` og `Contributor` -roller dekker bare *administrative* tilganger. Du trenger **Azure AI User** (eller høyere) for *datahandlinger* som `agents/write` kreves for å opprette og distribuere agenter.

1. Åpne [portal.azure.com](https://portal.azure.com).
2. Søk etter **Foundry-prosjektet** ditt → klikk på treffet av typen **"Foundry Toolkit project"** (IKKE overordnet konto).
3. Klikk på **Access control (IAM)** i navigasjonsmenyen til venstre.
4. Klikk på **+ Add** → **Add role assignment**.
5. **Role-fanen:** Søk etter **Azure AI User**, velg den, og klikk på **Next**.
6. **Members-fanen:** Velg **User, group, or service principal** → klikk på **+ Select members** → finn og velg deg selv → klikk på **Select**.
7. Klikk på **Review + assign** → **Review + assign** en gang til.
8. **Vent 1–2 minutter** mens endringen trer i kraft.

> **Hvorfor denne rollen?** Azure `Owner`/`Contributor` gir bare administrative tilganger. Rollen **Azure AI User** gir `agents/write` datatilgangen som trengs for å opprette og distribuere agenter. Se [dokumentasjonen for Foundry RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure Portal-siden Access Control IAM som viser tilordning av rollen Azure AI User](../../../../../translated_images/no/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Fremgangsmåte B – lokalt / gratisnivå (du trenger ikke Azure-abonnement)</strong></summary>

### Foundry Local

Med Foundry Local kan du kjøre AI-modeller på din egen maskin – du trenger ingen skykonto. Du får tilgang til Foundry Local-modeller via Foundry Toolkit gjennom modellkatalogen slik:

1. Gå til Foundry Toolkit-utvidelsen.
2. Gå til **Developer Tools** > i Foundry Toolkit-navigasjonen, og velg **Model Catalog**
3. Velg **local** fra navigasjonslinjen i det nye vinduet. 
4. Rull ned til **Phi 4 Mini,** og klikk på **add-knappen** Et popup-vindu vises og angir at modellen lastes ned.
5. Når modellen er lastet ned, kan du gå videre til neste trinn.

</details>

### ✅ Kontrollpunkt


- [ ] `Ctrl+Shift+P` → «Foundry Toolkit» viser tilgjengelige kommandoer
- [ ] Foundry Toolkit-utvidelsen er installert, og sidefeltet åpnes uten feil
- [ ] VS Code åpnes og kjører som den skal
- [ ] `python --version` viser 3.12 eller nyere
- [ ] Foundry Toolkit-ikonet vises på aktivitetslinjen i VS Code
- [ ] **Fremgangsmåte A:** `az login` lykkes, og abonnementet har statusen Active
- [ ] **Fremgangsmåte B:** Foundry Local kjører (`foundry local status`)
- [ ] **Fremgangsmåte A:** Foundry-prosjektet vises i sidefeltet, modellen er distribuert, og rollen Azure AI User er tilordnet
- [ ] **Fremgangsmåte B:** Foundry Local kjører med en modell
- [ ] Du har notert **endepunktet** og **modellens distribusjonsnavn**



**Forrige:** [00 – Forutsetninger](00-prerequisites.md) · **Neste:** [02 – Opprett en agent som driftes →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Ansvarsfraskrivelse**:
Dette dokumentet er oversatt ved hjelp av AI-oversettelsestjenesten [Co-op Translator](https://github.com/Azure/co-op-translator). Selv om vi streber etter nøyaktighet, vær oppmerksom på at automatiske oversettelser kan inneholde feil eller unøyaktigheter. Det opprinnelige dokumentet på originalspråket skal betraktes som den autoritative kilden. For kritisk informasjon anbefales profesjonell menneskelig oversettelse. Vi er ikke ansvarlige for eventuelle misforståelser eller feiltolkninger som oppstår ved bruk av denne oversettelsen.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->