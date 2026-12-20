# Seadistamine: laiendus, projekt ja mudel

⏱️ ~15 min

Selles moodulis installite ja kontrollite Foundry Toolkiti laiendust, loote (või loote ühenduse) Foundry projektiga ning juurutate mudeli, mida teie agent kasutab.

## 1. samm: Foundry Toolkiti installimine

**Foundry Toolkit for VS Code** on selle töötoa peamine laiendus. See võimaldab luua projekte ja juurutada mudeleid, luua agentide põhistruktuure, neid kohapeal testida (Agent Inspector)ning juurutada pilve – kõike seda VS Code’ist.

1. Avage VS Code ja vajutage klahve `Ctrl+Shift+X` et avada **Laienduste** paan.
2. Otsige **Foundry Toolkit**.
3. Installige **Foundry Toolkit for VS Code** (Väljaandja: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Pärast installimist ilmub **Foundry Toolkiti** ikoon tegevusribale (vasakusse külgribasse).

> *Märkus: vanemates laienduse versioonides võib tegevusribal olla tekst „AI TOOLKIT“. Funktsioonid on samad.*

![VS Code’i tegevusribal valitud Foundry Toolkiti ikoon ja külgribal kuvatud My Resources (projekt koos jaotistega Models, Agents, Tools, Knowledge ja Evaluations) ning Developer Tools](../../../../../translated_images/et/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## 2. samm: seadistamine vastavalt teie juurdepääsule

> **Valige oma töövoog:** Avage allpool jaotis, mis vastab teie seadistusele. Peate läbima ainult **ühe** töövoo.

<details>
<summary><strong>🅰️ Töövoog A – Azure’i pilv (vajab Azure’i tellimust)</strong></summary>

### Azure CLI

1. Installige siit: [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Kontrollige: `az --version` (oodatav versioon 2.80.0 või uuem).
3. Logige sisse: `az login`

### Autentimisvalikud

Microsofti [Agent Framework](https://learn.microsoft.com/agent-framework/overview/) kasutab [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) mis proovib mitut autentimismeetodit kindlas järjekorras. Valige oma keskkonnale sobiv meetod:

#### Valik 1: VS Code’i kontod (töötubade jaoks soovitatav)
1. Klõpsake **Accounts** ikooni (inimese siluett) VS Code’i vasakus allnurgas.
2. Valige **Sign in to use Microsoft Foundry** (või **Sign in with Azure**).
3. Avaneb brauser – logige sisse Azure’i kontoga, millel on juurdepääs teie tellimusele.
4. Naaske VS Code’i. Vasakus allnurgas peaks olema näha teie konto nimi.

#### Valik 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Valik 3: teenuse põhisubjekt (ettevõttekeskkonnad/CI)
Piiratud juurdepääsuga keskkondades või CI-/CD konveierites määrake need keskkonnamuutujad oma `.env` failis:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Kuidas `DefaultAzureCredential` see toimib:** Esmalt proovib see keskkonnamuutujaid, seejärel hallatavat identiteeti, siis VS Code’i sisselogimist ja lõpuks Azure CLI-d – kasutusele võetakse esimene edukas meetod. Vt [mandaadijada dokumentatsiooni](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Installimine: `winget install microsoft.azd` (Windows) või vaadake [installimisjuhendit](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Kontrollige: `azd version`
3. Logige sisse: `azd auth login`

### Docker Desktop (valikuline)

Dockerit on vaja ainult siis, kui soovite konteinereid kohapeal luua. Foundry laiendus tegeleb järgu loomisega juurutamise ajal automaatselt.

1. Installige siit: [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Kontrollige: `docker info`

### Azure’i tellimus ja RBAC

1. Logige sisse aadressil [portal.azure.com](https://portal.azure.com).
2. Liikuge jaotisse **Subscriptions** ja veenduge, et vähemalt üks tellimus oleks olekus **Active**.
3. Märkige üles oma **Subscription ID** – seda läheb vaja moodulis 01.

![Azure’i portaali tellimuste vaade, kus on aktiivne tellimus ja selle Subscription ID](../../../../../translated_images/et/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC-i stsenaariumitabel

[Majutatud agent](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) juurutamiseks on vaja **andmetoimingu** õigusi, mida tavalised Azure’i `Owner` ja `Contributor` rollid ei **sisalda. Kasutage allolevat tabelit vajalike rollide määramiseks:** ei

| Stsenaarium | Vajalikud rollid | Kus need määrata |
|----------|---------------|----------------------|
| Uue Foundry projekti loomine | **Azure AI Owner** Foundry ressursile | Foundry ressurss Azure’i portaalis |
| Olemasolevasse projekti juurutamine (uued ressursid) | **Azure AI Owner** + **Contributor** tellimusele | Tellimus + Foundry ressurss |
| Täielikult seadistatud projekti juurutamine | **Reader** kontole + **Azure AI User** projektile | Konto + projekt Azure’i portaalis |
| Ainult kohapealne testimine (juurutamiseta) | **Azure AI User** projektile | Projekt Azure’i portaalis |

> **Põhipunkt:** Azure’i `Owner` ja `Contributor` rollid hõlmavad ainult *halduse* õigusi (ARM-i toimingud). Teil on vaja rolli [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (või kõrgemat) jaoks *andmetoimingute* näiteks `agents/write` mis on vajalik agentide loomiseks ja juurutamiseks.

## Ühenduse loomine Foundry projektiga või projekti loomine

![Foundry Toolkiti käsud VS Code’i käsupaletis](../../../../../translated_images/et/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Vajutage `Ctrl+Shift+P` → tippige **Foundry Toolkit: Create Project** → valige see.
2. Valige rippmenüüst oma **Azure’i tellimus** .
3. Valige või looge **ressursirühm** (nt `rg-hosted-agents-workshop`).
4. Valige **regioon** , mis toetab majutatud agente: `East US`, `West US 2`, või `Sweden Central`. Vt [regioonide saadavust](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Sisestage projekti nimi (nt `workshop-agents`).
6. Oodake eraldamise lõpuleviimist 2–5 minutit. VS Code’is kuvatakse edenemisteatis.
7. Kui see on valmis, ilmub projekt **Foundry Toolkiti** külgribal jaotise **My Resources**.

![alla](../../../../../translated_images/et/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Foundry Toolkiti külgriba, kus projekt on jaotises My Resources ning selle all kuvatakse sõlmed Models ja Agents

Majutatud agent vajab vastuste genereerimiseks tehisintellekti mudelit.

#### Mudeli valimise maatriks
Vastavalt oma vajadustele saate valida eri mudelitasemete vahel:

| Mudel | Sobib kõige paremini | Maksumus | Märkused |
|-------|----------|------|-------|
| `gpt-4.1` | Kvaliteetsed ja nüansirikkad vastused | Kõrgem | Parimad tulemused, soovitatav lõplikuks testimiseks |
| `gpt-4.1-mini/gpt-5-mini` | Kiire arendus, väiksem kulu | Madalam | Sobib hästi töötoa arenduseks ja kiireks testimiseks |
| `gpt-4.1-nano` | Lihtsad ülesanded | Madalaim | Kõige kulutõhusam, kuid vastused on lihtsamad |

1. Vajutage `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (või klõpsake külgriba jaotises **Model Catalog** üksusel **Developer Tools** → **Discover**).
2. Otsige kataloogist **gpt-4.1** .
3. Leidke **OpenAI GPT-4.1-mini** (või `gpt-5-mini` parema kvaliteedi jaoks) ja klõpsake **Deploy**.

![Mudelikataloog, kus on näha Microsoft Foundrys juurutamiseks saadaolevad gpt-4.1 mudelid](../../../../../translated_images/et/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. Juurutuse konfiguratsioonis:
   - **Juurutuse nimi:** Jätke vaikenimi või sisestage kohandatud nimi. **Jätke see nimi meelde.**
   - **Sihtkoht:** Valige **Deploy to Foundry Toolkit** → valige oma projekt.
5. Klõpsake **Deploy** ja oodake 1–3 minutit.

> **Soovitus:** Kasutage `gpt-4.1-mini/gpt-5-mini` töötoa jaoks – see on kiire, taskukohane ja annab häid tulemusi.

### Märkige väärtused üles

Pärast juurutamist märkige üles need kaks väärtust (neid läheb vaja moodulis 03):

| Väärtus | Kust leida |
|-------|-----------------|
| **Projekti lõpp-punkt** | Klõpsake külgribal oma projektil → üksikasjavaates kuvatakse URL (nt `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Mudeli juurutuse nimi** | Laiendage projekti → **Models** → juurutatud mudeli kõrval olev nimi (nt `gpt-4.1-mini/gpt-5-mini`) |

### RBAC-rolli määramine

> ⚠️ **See samm jääb kõige sagedamini tegemata.** Ilma õige rollita nurjub moodulis 05 juurutamine.

#### Millist rolli ma vajan?
Olenevalt stsenaariumist vajate järgmisi rollikombinatsioone:

| Stsenaarium | Vajalikud rollid | Kus need määrata |
|----------|---------------|----------------------|
| Uue Foundry projekti loomine | **Azure AI Owner** Foundry ressursile | Foundry ressurss Azure’i portaalis |
| Olemasolevasse projekti juurutamine (uued ressursid) | **Azure AI Owner** + **Contributor** tellimusele | Tellimus + Foundry ressurss |
| Täielikult seadistatud projekti juurutamine | **Reader** kontole + **Azure AI User** projektile | Konto + projekt Azure’i portaalis |

**Põhipunkt:** Azure’i `Owner` ja `Contributor` rollid hõlmavad ainult *halduse* õigusi. Teil on vaja rolli **Azure AI User** (või kõrgemat) jaoks *andmetoimingute* näiteks `agents/write` agentide loomiseks ja juurutamiseks.

1. Avage [portal.azure.com](https://portal.azure.com).
2. Otsige oma **Foundry projekti** nime järgi → klõpsake kirjel, mille tüüp on **"Foundry Toolkit project"** (MITTE ülemkonto).
3. Klõpsake **Access control (IAM)** vasakpoolses navigeerimismenüüs.
4. Klõpsake **+ Add** → **Add role assignment**.
5. **vahekaarti Role:** Otsige **Azure AI User**, valige see ja klõpsake **Next**.
6. **vahekaarti Members:** Valige **User, group, or service principal** → klõpsake **+ Select members** → leidke ja valige iseennast → klõpsake **Select**.
7. Klõpsake **Review + assign** → **Review + assign** uuesti.
8. **Oodake 1–2 minutit** muudatuse rakendumist.

> **Miks seda rolli vaja on?** Azure’i `Owner`/`Contributor` rollid annavad ainult haldusõigused. Roll **Azure AI User** annab `agents/write` andmetoimingu õiguse, mida on vaja agentide loomiseks ja juurutamiseks. Vt [Foundry RBAC-i dokumentatsiooni](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure’i portaali Access Control IAM-i leht, kus on näha Azure AI User rolli määramine](../../../../../translated_images/et/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Töövoog B – kohalik / tasuta pakett (Azure’i tellimust pole vaja)</strong></summary>

### Foundry Local

Foundry Local võimaldab käitada tehisintellekti mudeleid teie enda arvutis – pilvekontot pole vaja. Foundry Locali mudelitele pääseb Foundry Toolkiti kaudu juurde mudelikataloogist järgmiselt:

1. Avage Foundry Toolkiti laiendus.
2. Liikuge Foundry Toolkiti navigeerimismenüüs jaotisse **Developer Tools** > ja valige **Model Catalog**
3. Valige avanevas aknas **local** navigeerimisribalt. 
4. Kerige alla jaotiseni **Phi 4 Mini,** ja klõpsake **lisamisnuppu** ilmub hüpikaken, mis näitab, et mudelit laaditakse alla.
5. Kui mudel on alla laaditud, saate järgmise sammuga jätkata.

</details>

### ✅ Kontrollpunkt


- [ ] `Ctrl+Shift+P` → „Foundry Toolkit“ kuvab saadaolevad käsud
- [ ] Foundry Toolkiti laiendus on installitud ja külgriba avaneb tõrgeteta
- [ ] VS Code avaneb ja töötab korrektselt
- [ ] `python --version` kuvab versiooni 3.12 või uuem
- [ ] Foundry Toolkiti ikoon on VS Code’i tegevusribal nähtaval
- [ ] **Töövoog A:** `az login` õnnestus, tellimuse olek on Active
- [ ] **Töövoog B:** Foundry Local töötab (`foundry local status`)
- [ ] **Töövoog A:** Foundry projekt on külgribal nähtaval, mudel juurutatud ja Azure AI User roll määratud
- [ ] **Töövoog B:** Foundry Local töötab koos mudeliga
- [ ] Olete märkinud üles oma **lõpp-punkti** ja **mudeli juurutuse nime**



**Eelmine:** [00 – Eeltingimused](00-prerequisites.md) · **Järgmine:** [02 – Majutatud agendi loomine →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Lahtiütlus**:
See dokument on tõlgitud kasutades AI tõlketeenust [Co-op Translator](https://github.com/Azure/co-op-translator). Kuigi me püüdleme täpsuse poole, palun pange tähele, et automatiseeritud tõlgetes võib esineda vigu või ebatäpsusi. Originaaldokument selle emakeeles tuleks pidada autoriteetseks allikaks. Olulise teabe puhul soovitatakse kasutada professionaalset inimtõlget. Me ei vastuta selle tõlkega seotud eksimustest või valesti mõistmistest.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->