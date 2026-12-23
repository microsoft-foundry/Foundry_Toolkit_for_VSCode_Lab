# Konfiguration: tillägg, projekt och modell

⏱️ ~15 min

I den här modulen installerar och verifierar du Foundry Toolkit-tillägget, skapar (eller ansluter till) ett Foundry-projekt och distribuerar en modell som din agent ska använda.

## Steg 1: Installera Foundry Toolkit

**Foundry Toolkit för VS Code** är det primära tillägget för den här workshopen. Det innehåller funktioner för att skapa projekt, distribuera modeller, skapa agentstommar, testa lokalt (Agent Inspector), och distribuera till molnet – allt från VS Code.

1. Öppna VS Code och tryck sedan på `Ctrl+Shift+X` för att öppna panelen **Tillägg** .
2. Sök efter **Foundry Toolkit**.
3. Installera **Foundry Toolkit för VS Code** (Utgivare: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Efter installationen visas ikonen för **Foundry Toolkit** i aktivitetsfältet (vänstra sidofältet).

> *Obs! I äldre versioner av tillägget kan aktivitetsfältet visa ”AI TOOLKIT”. Funktionerna är identiska.*

![Ikonen för Foundry Toolkit är markerad i VS Code-aktivitetsfältet och sidofältet visar My Resources (projekt med Models, Agents, Tools, Knowledge och Evaluations) och Developer Tools](../../../../../translated_images/sv/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Steg 2: Konfigurera utifrån din åtkomst

> **Välj din väg:** Fäll ut avsnittet nedan som motsvarar din konfiguration. Du behöver bara slutföra **en** väg.

<details>
<summary><strong>🅰️ Väg A – Azure-molnet (kräver en Azure-prenumeration)</strong></summary>

### Azure CLI

1. Installera från [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Verifiera: `az --version` (förvänta dig 2.80.0+).
3. Logga in: `az login`

### Autentiseringsalternativ

Microsoft Agent Framework [använder](https://learn.microsoft.com/agent-framework/overview/) som provar flera autentiseringsmetoder i ordning. Välj den som passar din miljö: [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) Vilken metod som fungerar först används:

#### Alternativ 1: VS Code-konton (rekommenderas för workshops)
1. Klicka på ikonen **Konton** ikonen (personens silhuett) i det nedre vänstra hörnet av VS Code.
2. Välj **Logga in för att använda Microsoft Foundry** (eller **Logga in med Azure**).
3. En webbläsare öppnas – logga in med Azure-kontot som har åtkomst till din prenumeration.
4. Gå tillbaka till VS Code. Ditt kontonamn bör visas längst ned till vänster.

#### Alternativ 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Alternativ 3: Tjänstehuvudnamn (Företagsmiljö/CI)
För låsta miljöer eller CI/CD-pipelines anger du dessa miljövariabler i din `.env` fil:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Så här `DefaultAzureCredential` fungerar det:** Först kontrolleras miljövariabler, sedan hanterad identitet, därefter inloggning i VS Code och till sist Azure CLI. Den metod som lyckas först används. Se [dokumentationen om autentiseringskedjan](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Installera: `winget install microsoft.azd` (Windows) eller se [installationsdokumentationen](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Verifiera: `azd version`
3. Logga in: `azd auth login`

### Docker Desktop (valfritt)

Docker behövs bara om du vill skapa containrar lokalt. Foundry-tillägget hanterar byggen automatiskt under distributionen.

1. Installera från [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Verifiera: `docker info`

### Azure-prenumeration och RBAC

1. Logga in på [portal.azure.com](https://portal.azure.com).
2. Gå till **Prenumerationer** och bekräfta att minst en har statusen **Aktiv**.
3. Anteckna ditt **prenumerations-ID** – du behöver det i modul 01.

![Azure Portal-vyn Prenumerationer med en aktiv prenumeration och dess prenumerations-ID](../../../../../translated_images/sv/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC-scenariotabell

[Värdbaserad agent](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) distributionen kräver **dataåtgärds-** behörigheter som vanliga Azure- `Owner` och `Contributor` roller inte **har** med. Använd tabellen nedan för att avgöra vilka roller du behöver:

| Scenario | Obligatoriska roller | Var de ska tilldelas |
|----------|---------------|----------------------|
| Skapa nytt Foundry-projekt | **Azure AI Owner** för Foundry-resursen | Foundry-resurs i Azure Portal |
| Distribuera till befintligt projekt (nya resurser) | **Azure AI Owner** + **Contributor** för prenumerationen | Prenumeration + Foundry-resurs |
| Distribuera till ett fullständigt konfigurerat projekt | **Reader** för kontot + **Azure AI User** för projektet | Konto + projekt i Azure Portal |
| Endast lokal testning (ingen distribution) | **Azure AI User** för projektet | Projekt i Azure Portal |

> **Viktig punkt:** Azure `Owner` och `Contributor` roller omfattar bara *hanterings-* behörigheter (ARM-åtgärder). Du behöver [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (eller högre) för *dataåtgärder* som `agents/write` krävs för att skapa och distribuera agenter.

## Anslut till eller skapa ett Foundry-projekt

![Foundry Toolkit-kommandon i VS Codes kommandopalett](../../../../../translated_images/sv/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Tryck på `Ctrl+Shift+P` → skriv **Foundry Toolkit: Create Project** → välj det.
2. Välj din **Azure-prenumeration** i listrutan.
3. Välj eller skapa en **resursgrupp** (t.ex. `rg-hosted-agents-workshop`).
4. Välj en **region** som stöder värdbaserade agenter: `East US`, `West US 2`, eller `Sweden Central`. Se [regional tillgänglighet](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Ange ett projektnamn (t.ex. `workshop-agents`).
6. Vänta 2–5 minuter medan etableringen slutförs. En förloppsavisering visas i VS Code.
7. När projektet är klart visas det i sidofältet **Foundry Toolkit** under **My Resources**.

![Foundry Toolkit-sidofältet visar projektet under My Resources med noderna Models och Agents](../../../../../translated_images/sv/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Distribuera en modell och tilldela RBAC

Din värdbaserade agent behöver en AI-modell för att generera svar.

#### Matris för modellval
Utifrån dina behov kan du välja mellan olika modellnivåer:

| Modell | Bäst för | Kostnad | Kommentarer |
|-------|----------|------|-------|
| `gpt-4.1` | Svar av hög kvalitet med nyanser | Högre | Bästa resultat, rekommenderas för slutlig testning |
| `gpt-4.1-mini/gpt-5-mini` | Snabb iteration till lägre kostnad | Lägre | Bra för workshoputveckling och snabb testning |
| `gpt-4.1-nano` | Enklare uppgifter | Lägst | Mest kostnadseffektiv, men ger enklare svar |

1. Tryck på `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (eller klicka på **Model Catalog** i sidofältet under **Developer Tools** → **Upptäck**).
2. Sök efter **gpt-4.1** i katalogen.
3. Leta reda på **OpenAI GPT-4.1-mini** (eller `gpt-5-mini` för högre kvalitet) och klicka på **Distribuera**.

![Model Catalog visar gpt-4.1-modeller som är tillgängliga för distribution till Microsoft Foundry](../../../../../translated_images/sv/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. I distributionskonfigurationen:
   - **Distributionsnamn:** Behåll standardnamnet eller ange ett eget namn. **Kom ihåg det här namnet.**
   - **Mål:** Välj **Distribuera till Foundry Toolkit** → välj ditt projekt.
5. Klicka på **Distribuera** och vänta 1–3 minuter.

> **Rekommendation:** Använd `gpt-4.1-mini/gpt-5-mini` för workshopen – snabb, prisvärd och ger bra resultat.

### Anteckna dina värden

Anteckna de här två värdena efter distributionen (du behöver dem i modul 03):

| Värde | Var du hittar det |
|-------|-----------------|
| **Projektslutpunkt** | Klicka på projektet i sidofältet → detaljvyn visar URL:en (t.ex. `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Modellens distributionsnamn** | Fäll ut projektet → **Models** → namnet bredvid den distribuerade modellen (t.ex. `gpt-4.1-mini/gpt-5-mini`) |

### Tilldela RBAC-roll

> ⚠️ **Det här steget missas oftast.** Om rätt roll saknas misslyckas distributionen i modul 05.

#### Vilken roll behöver jag?
Beroende på ditt scenario behöver du följande rollkombinationer:

| Scenario | Obligatoriska roller | Var de ska tilldelas |
|----------|---------------|----------------------|
| Skapa nytt Foundry-projekt | **Azure AI Owner** för Foundry-resursen | Foundry-resurs i Azure Portal |
| Distribuera till befintligt projekt (nya resurser) | **Azure AI Owner** + **Contributor** för prenumerationen | Prenumeration + Foundry-resurs |
| Distribuera till ett fullständigt konfigurerat projekt | **Reader** för kontot + **Azure AI User** för projektet | Konto + projekt i Azure Portal |

**Viktig punkt:** Azure `Owner` och `Contributor` roller omfattar bara *hanterings-* behörigheter. Du behöver **Azure AI User** (eller högre) för *dataåtgärder* som `agents/write` krävs för att skapa och distribuera agenter.

1. Öppna [portal.azure.com](https://portal.azure.com).
2. Sök efter ditt **Foundry-projekts** namn → klicka på resultatet av typen **"Foundry Toolkit-projekt"** (INTE det överordnade kontot).
3. Klicka på **Åtkomstkontroll (IAM)** i navigeringsmenyn till vänster.
4. Klicka på **+ Lägg till** → **Lägg till rolltilldelning**.
5. **Fliken Roll:** Sök efter **Azure AI User**, markera den och klicka på **Nästa**.
6. **Fliken Medlemmar:** Välj **Användare, grupp eller tjänstehuvudnamn** → klicka på **+ Välj medlemmar** → sök efter och välj dig själv → klicka på **Välj**.
7. Klicka på **Granska + tilldela** → **Granska + tilldela** igen.
8. **Vänta 1–2 minuter** på att ändringen ska börja gälla.

> **Varför den här rollen??** Azure `Owner`/`Contributor` ger bara hanteringsbehörigheter. Rollen **Azure AI User** ger den `agents/write` dataåtgärdsbehörighet som krävs för att skapa och distribuera agenter. Se [Foundry RBAC-dokumentationen](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure Portal-sidan Åtkomstkontroll (IAM) som visar tilldelningen av rollen Azure AI User](../../../../../translated_images/sv/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Väg B – Lokalt / kostnadsfri nivå (Azure-prenumeration behövs inte)</strong></summary>

### Foundry Local

Med Foundry Local kan du köra AI-modeller på din egen dator – inget molnkonto behövs. Du kan komma åt Foundry Local-modeller via Foundry Toolkit och modellkatalogen så här:

1. Gå till Foundry Toolkit-tillägget.
2. Gå till **Developer Tools** > i Foundry Toolkits navigering och välj **Model Catalog**
3. Välj **local** i navigeringsfältet i det nya fönstret. 
4. Rulla ned till **Phi 4 Mini,** och klicka på **knappen Lägg till** ett popup-fönster visas som anger att modellen laddas ned.
5. När modellen har laddats ned kan du fortsätta till nästa steg.

</details>

### ✅ Kontrollpunkt


- [ ] `Ctrl+Shift+P` → ”Foundry Toolkit” visar tillgängliga kommandon
- [ ] Foundry Toolkit-tillägget är installerat och sidofältet öppnas utan fel
- [ ] VS Code öppnas och fungerar som det ska
- [ ] `python --version` visar 3.12+
- [ ] Ikonen för Foundry Toolkit visas i VS Code-aktivitetsfältet
- [ ] **Väg A:** `az login` fungerar, prenumerationen har statusen Aktiv
- [ ] **Väg B:** Foundry Local körs (`foundry local status`)
- [ ] **Väg A:** Foundry-projektet visas i sidofältet, modellen är distribuerad och rollen Azure AI User är tilldelad
- [ ] **Väg B:** Foundry Local körs med en modell
- [ ] Du har antecknat din **slutpunkt** och **modellens distributionsnamn**



**Föregående:** [00 – Förutsättningar](00-prerequisites.md) · **Nästa:** [02 – Skapa värdbaserad agent →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Ansvarsfriskrivning**:
Detta dokument har översatts med hjälp av AI-översättningstjänsten [Co-op Translator](https://github.com/Azure/co-op-translator). Även om vi strävar efter noggrannhet, var vänlig notera att automatiska översättningar kan innehålla fel eller brister. Det ursprungliga dokumentet på dess modersmål bör betraktas som den auktoritativa källan. För kritisk information rekommenderas professionell mänsklig översättning. Vi ansvarar inte för några missförstånd eller feltolkningar som uppstår till följd av användningen av denna översättning.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->