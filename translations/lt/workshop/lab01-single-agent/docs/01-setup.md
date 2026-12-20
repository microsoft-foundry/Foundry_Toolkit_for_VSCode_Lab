# Paruošimas: plėtinys, projektas ir modelis

⏱️ ~15 min.

Šiame modulyje įdiegsite ir patikrinsite Foundry Toolkit plėtinį, sukursite (arba prisijungsite prie) Foundry projekto ir įdiegtite modelį, kurį naudos jūsų agentas.

## 1 veiksmas: įdiekite Foundry Toolkit

**Foundry Toolkit for VS Code** yra pagrindinis šio praktinio užsiėmimo plėtinys. Jis leidžia kurti projektus, diegti modelius, kurti agentų pagrindus, atlikti vietinius bandymus naudojant (Agent Inspector)ir diegti debesijoje – visa tai iš VS Code.

1. Atidarykite VS Code, tada paspauskite `Ctrl+Shift+X` ir atidarykite **Plėtinių** skydelį.
2. Ieškokite **Foundry Toolkit**.
3. Įdiekite **Foundry Toolkit for VS Code** (Leidėjas: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Įdiegus **Foundry Toolkit** piktograma atsiras veiksmų juostoje (kairiajame šoniniame skydelyje).

> *Pastaba: senesnėse plėtinio versijose veiksmų juostoje gali būti rodoma „AI TOOLKIT“. Funkcijos yra tokios pačios.*

![Pasirinkta Foundry Toolkit piktograma VS Code veiksmų juostoje, o šoniniame skydelyje rodoma „My Resources“ (projektas su „Models“, „Agents“, „Tools“, „Knowledge“ ir „Evaluations“) bei „Developer Tools“](../../../../../translated_images/lt/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## 2 veiksmas: nustatykite pagal savo prieigos būdą

> **Pasirinkite savo kelią:** Išskleiskite toliau pateiktą skiltį, atitinkančią jūsų sąranką. Jums tereikia atlikti **vieną** kelią.

<details>
<summary><strong>🅰️ A kelias – Azure debesis (reikalinga Azure prenumerata)</strong></summary>

### Azure CLI

1. Įdiekite iš [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Patikrinkite: `az --version` (turi būti 2.80.0 arba naujesnė versija).
3. Prisijunkite: `az login`

### Autentifikavimo parinktys

Sistema [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) naudoja [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) ir paeiliui išbando kelis autentifikavimo būdus. Pasirinkite jūsų aplinkai tinkamą būdą:

#### 1 parinktis: VS Code paskyros (rekomenduojama praktiniams užsiėmimams)
1. Spustelėkite **Paskyros** piktogramą (žmogaus siluetą) apatiniame kairiajame VS Code kampe.
2. Pasirinkite **Prisijungti, kad galėtumėte naudoti Microsoft Foundry** (arba **Prisijungti naudojant Azure**).
3. Atidaroma naršyklė – prisijunkite naudodami Azure paskyrą, turinčią prieigą prie jūsų prenumeratos.
4. Grįžkite į VS Code. Apatiniame kairiajame kampe turėtumėte matyti savo paskyros pavadinimą.

#### 2 parinktis: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### 3 parinktis: paslaugos pagrindinė paskyra (Įmonės/CI)
Ribotos prieigos aplinkose arba CI/CD konvejeriuose faile nustatykite šiuos aplinkos kintamuosius: `.env` failą:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Kaip `DefaultAzureCredential` veikia:** Pirmiausia tikrinami aplinkos kintamieji, tada valdoma tapatybė, po jos prisijungimas per VS Code, o tada Azure CLI – naudojamas pirmasis sėkmingas būdas. Žr. [kredencialų grandinės dokumentaciją](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Įdiekite: `winget install microsoft.azd` (Windows) arba žr. [diegimo dokumentaciją](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Patikrinkite: `azd version`
3. Prisijunkite: `azd auth login`

### Docker Desktop (pasirenkama)

Docker reikia tik tuo atveju, jei norite kurti konteinerius vietoje. Diegimo metu Foundry plėtinys automatiškai pasirūpina jų kūrimu.

1. Įdiekite iš [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Patikrinkite: `docker info`

### Azure prenumerata ir RBAC

1. Prisijunkite adresu [portal.azure.com](https://portal.azure.com).
2. Eikite į **Prenumeratos** ir patikrinkite, ar bent viena jų yra **Aktyvi**.
3. Užsirašykite savo **prenumeratos ID** – jo reikės 01 modulyje.

![Azure portalo „Subscriptions“ sritis, kurioje rodoma aktyvi prenumerata ir jos ID](../../../../../translated_images/lt/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC scenarijų lentelė

[Priglobto agento](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) diegimui reikalingos **duomenų veiksmų** teisės, kurių įprasti Azure `Owner` ir `Contributor` vaidmenys **neturi** įtraukti. Pagal toliau pateiktą lentelę nustatykite, kokių vaidmenų jums reikia:

| Scenarijus | Reikalingi vaidmenys | Kur priskirti |
|----------|---------------|----------------------|
| Sukurti naują Foundry projektą | **Azure AI Owner** Foundry ištekliui | Foundry išteklius Azure portale |
| Diegti į esamą projektą (naujus išteklius) | **Azure AI Owner** + **Contributor** prenumeratai | Prenumerata ir Foundry išteklius |
| Diegti į visiškai sukonfigūruotą projektą | **Reader** paskyrai ir **Azure AI User** projektui | Paskyra ir projektas Azure portale |
| Tik vietinis testavimas (nediegiama) | **Azure AI User** projektui | Projektas Azure portale |

> **Svarbiausia:** Azure `Owner` ir `Contributor` vaidmenys apima tik *valdymo* teises (ARM operacijoms). Jums reikia [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (arba aukštesnio vaidmens) kad galėtumėte atlikti *duomenų veiksmus* tokius kaip `agents/write` tai būtina agentams kurti ir diegti.

## Prisijunkite prie Foundry projekto arba jį sukurkite

![Foundry Toolkit komandos VS Code komandų paletėje](../../../../../translated_images/lt/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Paspauskite `Ctrl+Shift+P` → įveskite **Foundry Toolkit: Create Project** → pasirinkite šią parinktį.
2. Pasirinkite savo **Azure prenumeratą** išskleidžiamajame sąraše.
3. Pasirinkite arba sukurkite **išteklių grupę** (pvz., `rg-hosted-agents-workshop`).
4. Pasirinkite **regioną** kuriame palaikomi priglobti agentai: `East US`, `West US 2`, arba `Sweden Central`. Žr. [regionų pasiekiamumą](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Įveskite projekto pavadinimą (pvz., `workshop-agents`).
6. Palaukite 2–5 minutes, kol bus parengta. VS Code bus rodomas eigos pranešimas.
7. Baigus, jūsų projektas bus rodomas **Foundry Toolkit** šoniniame skydelyje, po skiltimi **My Resources**.

![Foundry Toolkit šoninis skydelis, kuriame projektas rodomas po „My Resources“ su „Models“ ir „Agents“ mazgais](../../../../../translated_images/lt/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Įdiekite modelį ir priskirkite RBAC vaidmenį

Priglobtam agentui reikia DI modelio atsakymams generuoti.

#### Modelio pasirinkimo lentelė
Atsižvelgdami į savo poreikius, galite rinktis iš skirtingų modelių lygių:

| Modelis | Geriausiai tinka | Kaina | Pastabos |
|-------|----------|------|-------|
| `gpt-4.1` | Aukštos kokybės, niuansuoti atsakymai | Didesnė | Geriausi rezultatai, rekomenduojamas galutiniam testavimui |
| `gpt-4.1-mini/gpt-5-mini` | Greitas iteravimas, mažesnė kaina | Mažesnė | Tinka praktinio užsiėmimo kūrimui ir greitam testavimui |
| `gpt-4.1-nano` | Paprastos užduotys | Mažiausia | Ekonomiškiausias, bet atsakymai paprastesni |

1. Paspauskite `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (arba šoniniame skydelyje spustelėkite **Model Catalog** po skiltimi **Developer Tools** → **Discover**).
2. Ieškokite kataloge **gpt-4.1** .
3. Raskite **OpenAI GPT-4.1-mini** (arba `gpt-5-mini` jei reikia geresnės kokybės) ir spustelėkite **Deploy**.

![Modelių katalogas, kuriame rodomi diegti galimi gpt-4.1 modeliai Microsoft Foundry aplinkoje](../../../../../translated_images/lt/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. Diegimo konfigūracijoje:
   - **Diegimo pavadinimas:** Palikite numatytąjį pavadinimą arba įveskite pasirinktinį. **Įsidėmėkite šį pavadinimą.**
   - **Tikslas:** Pasirinkite **Deploy to Foundry Toolkit** → pasirinkite savo projektą.
5. Spustelėkite **Deploy** ir palaukite 1–3 minutes.

> **Rekomendacija:** Praktiniam užsiėmimui naudokite `gpt-4.1-mini/gpt-5-mini` – jis greitas, nebrangus ir pateikia gerus rezultatus.

### Užsirašykite reikšmes

Įdiegę užsirašykite šias dvi reikšmes (jų reikės 03 modulyje):

| Reikšmė | Kur ją rasti |
|-------|-----------------|
| **Projekto galinis punktas** | Spustelėkite projektą šoniniame skydelyje → išsamios informacijos rodinyje pateikiamas URL (pvz., `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Modelio diegimo pavadinimas** | Išskleiskite projektą → **Models** → šalia įdiegto modelio rodomas pavadinimas (pvz., `gpt-4.1-mini/gpt-5-mini`) |

### Priskirkite RBAC vaidmenį

> ⚠️ **Šį veiksmą dažniausiai pamirštama atlikti.** Neturint tinkamo vaidmens, 05 modulio diegimas nepavyks.

#### Kokio vaidmens man reikia?
Atsižvelgiant į jūsų scenarijų, reikia šių vaidmenų derinių:

| Scenarijus | Reikalingi vaidmenys | Kur priskirti |
|----------|---------------|----------------------|
| Sukurti naują Foundry projektą | **Azure AI Owner** Foundry ištekliui | Foundry išteklius Azure portale |
| Diegti į esamą projektą (naujus išteklius) | **Azure AI Owner** + **Contributor** prenumeratai | Prenumerata ir Foundry išteklius |
| Diegti į visiškai sukonfigūruotą projektą | **Reader** paskyrai ir **Azure AI User** projektui | Paskyra ir projektas Azure portale |

**Svarbiausia:** Azure `Owner` ir `Contributor` vaidmenys apima tik *valdymo* teises. Jums reikia **Azure AI User** (arba aukštesnio vaidmens) kad galėtumėte atlikti *duomenų veiksmus* tokius kaip `agents/write` tai būtina agentams kurti ir diegti.

1. Atidarykite [portal.azure.com](https://portal.azure.com).
2. Ieškokite savo **Foundry projekto** pavadinimo → spustelėkite rezultatą, kurio tipas **"Foundry Toolkit project"** (NE pagrindinė paskyra).
3. Spustelėkite **Prieigos valdymas (IAM)** kairiajame naršymo skydelyje.
4. Spustelėkite **+ Add** → **Add role assignment**.
5. **„Role“ skirtukas:** Ieškokite **Azure AI User**, pasirinkite jį, tada spustelėkite **Next**.
6. **„Members“ skirtukas:** Pasirinkite **User, group, or service principal** → spustelėkite **+ Select members** → suraskite ir pasirinkite save → spustelėkite **Select**.
7. Spustelėkite **Review + assign** → **Review + assign** dar kartą.
8. **Palaukite 1–2 minutes** kol pakeitimai įsigalios.

> **Kodėl reikalingas šis vaidmuo?** Azure `Owner`/`Contributor` suteikia tik valdymo teises. Vaidmuo **Azure AI User** suteikia `agents/write` duomenų veiksmų teises, reikalingas agentams kurti ir diegti. Žr. [Foundry RBAC dokumentaciją](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure portalo prieigos valdymo IAM puslapis, kuriame rodomas Azure AI User vaidmens priskyrimas](../../../../../translated_images/lt/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ B kelias – vietinis / nemokamas planas (Azure prenumeratos nereikia)</strong></summary>

### Foundry Local

Naudodami Foundry Local galite vykdyti DI modelius savo kompiuteryje – debesijos paskyros nereikia. Foundry Local modelius per Foundry Toolkit galite pasiekti taip:

1. Eikite į Foundry Toolkit plėtinį.
2. Foundry Toolkit naršymo srityje eikite į **Developer Tools** > ir pasirinkite **Model Catalog**
3. Naujame lange pasirinkite **local** naršymo juostoje. 
4. Slinkite žemyn iki **Phi 4 Mini,** ir spustelėkite **pridėjimo mygtuką** Pasirodys iššokantis langas, rodantis, kad modelis atsisiunčiamas.
5. Kai modelis bus atsisiųstas, galėsite pereiti prie kito veiksmo.

</details>

### ✅ Kontrolinis taškas


- [ ] `Ctrl+Shift+P` → „Foundry Toolkit“ rodo pasiekiamas komandas
- [ ] Foundry Toolkit plėtinys įdiegtas, o šoninis skydelis atidaromas be klaidų
- [ ] VS Code atidaromas ir veikia tinkamai
- [ ] `python --version` rodoma 3.12 arba naujesnė versija
- [ ] Foundry Toolkit piktograma matoma VS Code veiksmų juostoje
- [ ] **A kelias:** `az login` sėkmingas, prenumerata yra aktyvi
- [ ] **B kelias:** Foundry Local veikia (`foundry local status`)
- [ ] **A kelias:** Foundry projektas matomas šoniniame skydelyje, modelis įdiegtas, priskirtas Azure AI User vaidmuo
- [ ] **B kelias:** Foundry Local veikia su modeliu
- [ ] Užsirašėte savo **galinį punktą** ir **modelio diegimo pavadinimą**



**Ankstesnis:** [00 – Būtinosios sąlygos](00-prerequisites.md) · **Kitas:** [02 – Priglobto agento kūrimas →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Atsakomybės apribojimas**:
Šis dokumentas buvo išverstas naudojant dirbtinio intelekto vertimo paslaugą [Co-op Translator](https://github.com/Azure/co-op-translator). Nors siekiame tikslumo, prašome atkreipti dėmesį, kad automatiniai vertimai gali turėti klaidų ar netikslumų. Originalus dokumentas jo gimtąja kalba laikomas autoritetingu šaltiniu. Svarbiai informacijai rekomenduojama naudoti profesionalų žmogiškąjį vertimą. Mes neatsakome už jokius nesusipratimus ar neteisingą interpretaciją, kilusią naudojantis šiuo vertimu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->