# Pag-setup: Extension, Proyekto at Modelo

⏱️ ~15 minuto

Sa module na ito, ii-install at ibe-verify mo ang Foundry Toolkit extension, gagawa (o kokonekta sa) isang Foundry project, at magde-deploy ng modelong gagamitin ng iyong agent.

## Hakbang 1: I-install ang Foundry Toolkit

**Foundry Toolkit for VS Code** ang pangunahing extension para sa workshop na ito. Nagbibigay ito ng paggawa ng proyekto, pag-deploy ng modelo, scaffolding ng agent, lokal na pagsubok (Agent Inspector), at pag-deploy sa cloud—lahat mula sa VS Code.

1. Buksan ang VS Code, pagkatapos ay pindutin ang `Ctrl+Shift+X` para buksan ang panel na **Extensions** .
2. Hanapin ang **Foundry Toolkit**.
3. I-install ang **Foundry Toolkit for VS Code** (Publisher: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Pagkatapos ng pag-install, lilitaw ang icon ng **Foundry Toolkit** sa Activity Bar (kaliwang sidebar).

> *Tandaan: Maaaring "AI TOOLKIT" ang ipinapakita sa Activity Bar sa mga mas lumang bersyon ng extension. Magkapareho ang functionality ng mga ito.*

![Napili ang icon ng Foundry Toolkit sa VS Code Activity Bar, at ipinapakita ng sidebar ang My Resources (proyekto na may Models, Agents, Tools, Knowledge, at Evaluations) at Developer Tools](../../../../../translated_images/tl/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Hakbang 2: Mag-set up batay sa iyong access

> **Piliin ang iyong paraan:** Palawakin ang seksyong tumutugma sa setup mo sa ibaba. Kailangan mo lang kumpletuhin ang **isang** paraan.

<details>
<summary><strong>🅰️ Paraan A - Azure cloud (nangangailangan ng Azure subscription)</strong></summary>

### Azure CLI

1. I-install mula sa [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. I-verify: `az --version` (asahan ang 2.80.0+).
3. Mag-sign in: `az login`

### Mga Opsyon sa Pagpapatotoo

Ang [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) ay gumagamit ng [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) na sumusubok ng maraming paraan ng pagpapatotoo ayon sa pagkakasunod-sunod. Piliin ang nababagay sa iyong kapaligiran:

#### Opsyon 1: Mga Account sa VS Code (inirerekomenda para sa mga workshop)
1. I-click ang icon na **Accounts** (Mga Account) (hugis-tao) sa ibabang kaliwang sulok ng VS Code.
2. Piliin ang **Sign in to use Microsoft Foundry** (o **Sign in with Azure**).
3. Magbubukas ang browser—mag-sign in gamit ang Azure account na may access sa iyong subscription.
4. Bumalik sa VS Code. Dapat mong makita ang pangalan ng iyong account sa ibabang kaliwa.

#### Opsyon 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Opsyon 3: Service Principal (Enterprise/CI)
Para sa mga kapaligirang may mahihigpit na paghihigpit o CI/CD pipeline, itakda ang mga environment variable na ito sa iyong `.env` file:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Paano `DefaultAzureCredential` ito gumagana:** Sinusubukan muna nito ang mga environment variable, kasunod ang managed identity, pag-sign in sa VS Code, at Azure CLI—at ginagamit ang unang matagumpay. Tingnan ang [dokumentasyon ng credential chain](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. I-install: `winget install microsoft.azd` (Windows) o tingnan ang [dokumentasyon sa pag-install](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. I-verify: `azd version`
3. Mag-sign in: `azd auth login`

### Docker Desktop (opsyonal)

Kailangan lang ang Docker kung gusto mong gumawa ng mga container nang lokal. Awtomatikong pinangangasiwaan ng Foundry extension ang mga build habang nagde-deploy.

1. I-install mula sa [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. I-verify: `docker info`

### Azure subscription at RBAC

1. Mag-sign in sa [portal.azure.com](https://portal.azure.com).
2. Pumunta sa **Subscriptions** at tiyaking may kahit isang subscription na **Active**.
3. Itala ang iyong **Subscription ID** —kakailanganin mo ito sa Module 01.

![Blade ng Azure Portal Subscriptions na nagpapakita ng aktibong subscription at Subscription ID nito](../../../../../translated_images/tl/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### Talahanayan ng mga Senaryo ng RBAC

[Hosted Agent](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) ang pag-deploy ay nangangailangan ng mga pahintulot sa **data action** na hindi kasama sa karaniwang mga Azure `Owner` at `Contributor` role **na** ito. Gamitin ang talahanayan sa ibaba upang malaman kung aling mga role ang kailangan mo:

| Senaryo | Mga kinakailangang role | Kung saan itatalaga ang mga ito |
|----------|---------------|----------------------|
| Gumawa ng bagong Foundry project | **Azure AI Owner** sa Foundry resource | Foundry resource sa Azure Portal |
| Mag-deploy sa kasalukuyang proyekto (mga bagong resource) | **Azure AI Owner** + **Contributor** sa subscription | Subscription + Foundry resource |
| Mag-deploy sa proyektong ganap nang na-configure | **Reader** sa account + **Azure AI User** sa proyekto | Account + Project sa Azure Portal |
| Lokal na pagsubok lang (walang deployment) | **Azure AI User** sa proyekto | Project sa Azure Portal |

> **Pangunahing punto:** Azure `Owner` at `Contributor` saklaw lang ng mga role ang mga pahintulot sa *pamamahala* ng (mga operasyon ng ARM). Kailangan mo ang [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (o mas mataas) para sa *mga data action* gaya ng `agents/write` kinakailangan para gumawa at mag-deploy ng mga agent.

## Kumonekta o gumawa ng Foundry project

![Mga command ng Foundry Toolkit sa Command Palette ng VS Code](../../../../../translated_images/tl/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Pindutin ang `Ctrl+Shift+P` → i-type ang **Foundry Toolkit: Create Project** → piliin ito.
2. Piliin ang iyong **Azure subscription** mula sa dropdown.
3. Pumili o gumawa ng **resource group** (hal., `rg-hosted-agents-workshop`).
4. Pumili ng **rehiyon** na sumusuporta sa mga hosted agent: `East US`, `West US 2`, o `Sweden Central`. Tingnan ang [availability ng rehiyon](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Maglagay ng pangalan ng proyekto (hal., `workshop-agents`).
6. Maghintay nang 2–5 minuto para maihanda ito. May lalabas na notification sa progreso sa VS Code.
7. Kapag kumpleto na, lalabas ang proyekto mo sa sidebar ng **Foundry Toolkit** sa ilalim ng **My Resources**.

![Sidebar ng Foundry Toolkit na nagpapakita ng proyekto sa ilalim ng My Resources, kasama ang mga node nitong Models at Agents](../../../../../translated_images/tl/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Mag-deploy ng modelo at magtalaga ng RBAC

Kailangan ng AI model ang iyong hosted agent para makabuo ng mga tugon.

#### Talahanayan sa Pagpili ng Modelo
Depende sa mga pangangailangan mo, maaari kang pumili mula sa iba't ibang antas ng modelo:

| Modelo | Pinakamainam para sa | Gastos | Mga tala |
|-------|----------|------|-------|
| `gpt-4.1` | Mga de-kalidad at masusing tugon | Mas mataas | Pinakamagagandang resulta; inirerekomenda para sa panghuling pagsubok |
| `gpt-4.1-mini/gpt-5-mini` | Mabilis na pag-ulit, mas mababang gastos | Mas mababa | Mainam para sa pagbuo ng workshop at mabilis na pagsubok |
| `gpt-4.1-nano` | Mga magaang gawain | Pinakamababa | Pinakamura, ngunit mas simple ang mga tugon |

1. Pindutin ang `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (o i-click ang **Model Catalog** sa sidebar sa ilalim ng **Developer Tools** → **Tuklasin**).
2. Hanapin ang **gpt-4.1** sa catalog.
3. Hanapin ang **OpenAI GPT-4.1-mini** (o `gpt-5-mini` para sa mas magandang kalidad) at i-click ang **Deploy**.

![Model Catalog na nagpapakita ng mga modelong gpt-4.1 na maaaring i-deploy sa Microsoft Foundry](../../../../../translated_images/tl/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. Sa configuration ng deployment:
   - **Pangalan ng deployment:** Iwan ang default o maglagay ng custom na pangalan. **Tandaan ang pangalang ito.**
   - **Target:** Piliin ang **Deploy to Foundry Toolkit** → piliin ang iyong proyekto.
5. I-click ang **Deploy** at maghintay nang 1–3 minuto.

> **Rekomendasyon:** Gamitin ang `gpt-4.1-mini/gpt-5-mini` para sa workshop—mabilis, abot-kaya, at nagbibigay ng magagandang resulta.

### Itala ang iyong mga value

Pagkatapos ng deployment, itala ang dalawang value na ito (kakailanganin mo ang mga ito sa Module 03):

| Value | Kung saan ito makikita |
|-------|-----------------|
| **Project endpoint** | I-click ang proyekto mo sa sidebar → ipinapakita ng detalye ang URL (hal., `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Pangalan ng model deployment** | Palawakin ang proyekto → **Models** → ang pangalan sa tabi ng na-deploy mong modelo (hal., `gpt-4.1-mini/gpt-5-mini`) |

### Magtalaga ng RBAC role

> ⚠️ **Ito ang hakbang na pinakamadalas makaligtaan.** Kung wala ang tamang role, mabibigo ang deployment sa Module 05.

#### Aling role ang kailangan ko?
Depende sa senaryo mo, kailangan mo ang mga sumusunod na kombinasyon ng role:

| Senaryo | Mga kinakailangang role | Kung saan itatalaga ang mga ito |
|----------|---------------|----------------------|
| Gumawa ng bagong Foundry project | **Azure AI Owner** sa Foundry resource | Foundry resource sa Azure Portal |
| Mag-deploy sa kasalukuyang proyekto (mga bagong resource) | **Azure AI Owner** + **Contributor** sa subscription | Subscription + Foundry resource |
| Mag-deploy sa proyektong ganap nang na-configure | **Reader** sa account + **Azure AI User** sa proyekto | Account + Project sa Azure Portal |

**Pangunahing punto:** Azure `Owner` at `Contributor` saklaw lang ng mga role ang mga pahintulot sa *pamamahala* ng mga pahintulot. Kailangan mo ang **Azure AI User** (o mas mataas) para sa *mga data action* gaya ng `agents/write` kinakailangan para gumawa at mag-deploy ng mga agent.

1. Buksan ang [portal.azure.com](https://portal.azure.com).
2. Hanapin ang iyong **Foundry project** pangalan → i-click ang resultang may uri na **"Foundry Toolkit project"** (HINDI ang parent account).
3. I-click ang **Access control (IAM)** sa kaliwang navigation.
4. I-click ang **+ Add** → **Add role assignment**.
5. **tab na Role:** Hanapin ang **Azure AI User**, piliin ito, at i-click ang **Next**.
6. **tab na Members:** Piliin ang **User, group, or service principal** → i-click ang **+ Select members** → hanapin at piliin ang iyong sarili → i-click ang **Select**.
7. I-click ang **Review + assign** → **Review + assign** muli.
8. **Maghintay nang 1–2 minuto** para maiproseso ang pagbabago.

> **Bakit kailangan ang role na ito?** Azure `Owner`/`Contributor` ay nagbibigay lang ng mga pahintulot sa pamamahala. Ibinibigay ng role na **Azure AI User** ang `agents/write` data action na kailangan para gumawa at mag-deploy ng mga agent. Tingnan ang [dokumentasyon ng Foundry RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Pahina ng Azure Portal Access Control IAM na nagpapakita ng pagtatalaga ng Azure AI User role](../../../../../translated_images/tl/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Paraan B - Lokal / libreng antas (hindi kailangan ng Azure subscription)</strong></summary>

### Foundry Local

Nagbibigay-daan ang Foundry Local na magpatakbo ka ng mga AI model sa sarili mong makina—hindi kailangan ng cloud account. Maa-access mo ang mga modelo ng Foundry Local gamit ang Foundry Toolkit sa pamamagitan ng model catalog, gaya ng sumusunod:

1. Pumunta sa extension ng Foundry Toolkit.
2. Sa navigation ng Foundry Toolkit, pumunta sa **Developer Tools** > at piliin ang **Model Catalog**
3. Sa bagong window, piliin ang **local** mula sa navigation bar. 
4. Mag-scroll pababa sa **Phi 4 Mini,** at i-click ang **add button** may lalabas na pop-up na nagsasaad na dina-download ang modelo.
5. Kapag na-download na ang modelo, maaari kang magpatuloy sa susunod na hakbang.

</details>

### ✅ Pagsusuri


- [ ] `Ctrl+Shift+P` → ipinapakita ng "Foundry Toolkit" ang mga available na command
- [ ] Naka-install ang Foundry Toolkit extension at naglo-load ang sidebar nang walang error
- [ ] Bumubukas at gumagana nang maayos ang VS Code
- [ ] `python --version` nagpapakita ng 3.12+
- [ ] Nakikita ang icon ng Foundry Toolkit sa VS Code Activity Bar
- [ ] **Paraan A:** `az login` matagumpay, Active ang subscription
- [ ] **Paraan B:** gumagana ang Foundry Local (`foundry local status`)
- [ ] **Paraan A:** nakikita ang Foundry project sa sidebar, naka-deploy ang modelo, at nakatalaga ang Azure AI User role
- [ ] **Paraan B:** gumagana ang Foundry Local na may modelo
- [ ] Naitala mo na ang iyong **endpoint** at **pangalan ng model deployment**



**Nakaraan:** [00 - Mga Kinakailangan](00-prerequisites.md) · **Susunod:** [02 - Gumawa ng Hosted Agent →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Pagtatanggi**:
Ang dokumentong ito ay isinalin gamit ang serbisyo ng AI translation na [Co-op Translator](https://github.com/Azure/co-op-translator). Bagama't nagsusumikap kami para sa katumpakan, pakatandaan na ang awtomatikong pagsasalin ay maaaring maglaman ng mga pagkakamali o hindi pagkakatugma. Ang orihinal na dokumento sa orihinal nitong wika ang dapat ituring na pangunahing sanggunian. Para sa mahahalagang impormasyon, inirerekomenda ang propesyonal na pagsasalin ng tao. Hindi kami mananagot sa anumang maling pagkakaintindi o maling interpretasyon na nagmula sa paggamit ng pagsasaling ito.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->