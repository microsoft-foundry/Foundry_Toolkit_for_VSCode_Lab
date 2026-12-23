# Asennus: laajennus, projekti ja malli

⏱️ ~15 min

Tässä moduulissa asennat ja tarkistat Foundry Toolkit -laajennuksen sekä luot (tai muodostat yhteyden) Foundry-projektiin ja otat käyttöön mallin, jota agenttisi käyttää.

## Vaihe 1: Asenna Foundry Toolkit

**Foundry Toolkit for VS Code** on tämän työpajan ensisijainen laajennus. Se mahdollistaa projektien luomisen, mallien käyttöönoton, agenttien rungon luomisen, paikallisen testauksen (Agent Inspector), ja pilvikäyttöönoton – kaikki VS Codessa.

1. Avaa VS Code ja avaa sitten painamalla `Ctrl+Shift+X` -näppäintä **Extensions** -paneeli.
2. Hae **Foundry Toolkit**.
3. Asenna **Foundry Toolkit for VS Code** (Julkaisija: Microsoft, tunnus: `ms-windows-ai-studio.windows-ai-studio`).
4. Asennuksen jälkeen **Foundry Toolkit** -kuvake näkyy Activity Barissa (vasemmassa sivupalkissa).

> *Huomautus: Activity Barissa voi näkyä vanhemmissa laajennusversioissa teksti ”AI TOOLKIT”. Toiminnot ovat samat.*

![Foundry Toolkit -kuvake valittuna VS Coden Activity Barissa, sivupalkissa näkyy My Resources (-projekti, jossa on Models-, Agents-, Tools-, Knowledge- ja Evaluations-kohdat) sekä Developer Tools](../../../../../translated_images/fi/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Vaihe 2: Määritä käyttöoikeuksiesi mukaan

> **Valitse polkusi:** Avaa alla oleva osio, joka vastaa määritystäsi. Sinun tarvitsee suorittaa vain **yksi** polku.

<details>
<summary><strong>🅰️ Polku A – Azure-pilvi (edellyttää Azure-tilausta)</strong></summary>

### Azure CLI

1. Asenna osoitteesta [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Tarkista: `az --version` (odotettu versio on 2.80.0 tai uudempi).
3. Kirjaudu sisään: `az login`

### Todennusvaihtoehdot

Microsoft Agent Framework [käyttää](https://learn.microsoft.com/agent-framework/overview/) -toimintoa [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) joka kokeilee useita todennusmenetelmiä järjestyksessä. Valitse ympäristöösi sopiva vaihtoehto:

#### Vaihtoehto 1: VS Coden tilit (suositellaan työpajoihin)
1. Napsauta **Accounts** -kuvaketta (henkilösiluetti) VS Coden vasemmassa alakulmassa.
2. Valitse **Sign in to use Microsoft Foundry** (tai **Sign in with Azure**).
3. Selain avautuu – kirjaudu sisään Azure-tilillä, jolla on käyttöoikeus tilaukseesi.
4. Palaa VS Codeen. Tilisi nimen pitäisi näkyä vasemmassa alakulmassa.

#### Vaihtoehto 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Vaihtoehto 3: palvelun päänimi (Yritysympäristö/CI)
Rajoitetuissa ympäristöissä tai CI:tä varten/CD-putkissa määritä nämä ympäristömuuttujat tiedostossa `.env` :
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Miten `DefaultAzureCredential` se toimii:** Se kokeilee ensin ympäristömuuttujia, sitten hallittua identiteettiä, sitten VS Code -kirjautumista ja lopuksi Azure CLI:tä – ja käyttää ensimmäisenä onnistuvaa menetelmää. Katso [tunnistetietoketjun ohjeet](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Asenna: `winget install microsoft.azd` (Windows) tai katso [asennusohjeet](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Tarkista: `azd version`
3. Kirjaudu sisään: `azd auth login`

### Docker Desktop (valinnainen)

Dockeria tarvitaan vain, jos haluat rakentaa säilöjä paikallisesti. Foundry-laajennus hoitaa koontiversiot automaattisesti käyttöönoton aikana.

1. Asenna osoitteesta [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Tarkista: `docker info`

### Azure-tilaus ja RBAC

1. Kirjaudu sisään osoitteessa [portal.azure.com](https://portal.azure.com).
2. Siirry kohtaan **Subscriptions** ja varmista, että vähintään yksi tilaus on **Active**.
3. Merkitse muistiin **Subscription ID** – tarvitset sitä moduulissa 01.

![Azure Portalin Subscriptions-näkymä, jossa näkyy aktiivinen tilaus ja Subscription ID](../../../../../translated_images/fi/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC-skenaariotaulukko

[Isännöidyn agentin](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) käyttöönotto edellyttää **data action** -käyttöoikeuksia, joita tavalliset Azure `Owner` - ja `Contributor` -roolit eivät **sisällä** . Määritä alla olevan taulukon avulla tarvittavat roolit:

| Skenaario | Vaaditut roolit | Mihin ne määritetään |
|----------|---------------|----------------------|
| Luo uusi Foundry-projekti | **Azure AI Owner** Foundry-resurssille | Foundry-resurssi Azure Portalissa |
| Ota käyttöön aiemmin luotuun projektiin (uudet resurssit) | **Azure AI Owner** + **Contributor** tilaukselle | Tilaus ja Foundry-resurssi |
| Ota käyttöön täysin määritettyyn projektiin | **Reader** tilille ja **Azure AI User** projektille | Tili ja projekti Azure Portalissa |
| Vain paikallinen testaus (ei käyttöönottoa) | **Azure AI User** projektille | Projekti Azure Portalissa |

> **Tärkeää:** Azure `Owner` - ja `Contributor` -roolit kattavat vain hallinnan *hallinta* käyttöoikeudet (ARM-toiminnoissa). Tarvitset [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (-roolin tai sitä korkeamman) roolin *tietotoimintoihin* kuten `agents/write` jota tarvitaan agenttien luomiseen ja käyttöönottoon.

## Yhdistä Foundry-projektiin tai luo sellainen

![Foundry Toolkit -komennot VS Coden komentovalikoimassa](../../../../../translated_images/fi/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Paina `Ctrl+Shift+P` → kirjoita **Foundry Toolkit: Create Project** → valitse se.
2. Valitse **Azure-tilauksesi** pudotusvalikosta.
3. Valitse tai luo **resurssiryhmä** (esim. `rg-hosted-agents-workshop`).
4. Valitse **alue** joka tukee isännöityjä agentteja: `East US`, `West US 2`, tai `Sweden Central`. Katso [alueiden saatavuus](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Anna projektin nimi (esim. `workshop-agents`).
6. Odota 2–5 minuuttia, kun resurssit valmistellaan. VS Code näyttää edistymisilmoituksen.
7. Kun valmistelu on valmis, projekti näkyy **Foundry Toolkit** -sivupalkissa kohdassa **My Resources**.

![Foundry Toolkit -sivupalkki, jossa projekti näkyy My Resources -kohdassa ja sen alla Models- ja Agents-solmut](../../../../../translated_images/fi/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Ota malli käyttöön ja määritä RBAC

Isännöity agenttisi tarvitsee tekoälymallin vastausten luomiseen.

#### Mallin valintataulukko
Tarpeidesi mukaan voit valita eri mallitasoista:

| Malli | Sopii parhaiten | Hinta | Huomautukset |
|-------|----------|------|-------|
| `gpt-4.1` | Laadukkaat ja vivahteikkaat vastaukset | Korkeampi | Parhaat tulokset, suositellaan lopputestaukseen |
| `gpt-4.1-mini/gpt-5-mini` | Nopea iterointi, edullisempi | Alempi | Sopii työpajan kehitystyöhön ja nopeaan testaukseen |
| `gpt-4.1-nano` | Kevyet tehtävät | Edullisin | Kustannustehokkain, mutta vastaukset ovat yksinkertaisempia |

1. Paina `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (tai napsauta sivupalkissa **Model Catalog** kohdassa **Developer Tools** → **Discover**).
2. Hae **gpt-4.1** luettelosta.
3. Etsi **OpenAI GPT-4.1-mini** (tai `gpt-5-mini` paremman laadun saamiseksi) ja napsauta **Deploy**.

![Model Catalog, jossa näkyvät käyttöönotettavissa olevat gpt-4.1-mallit Microsoft Foundryssa](../../../../../translated_images/fi/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. Käyttöönoton määrityksissä:
   - **Käyttöönoton nimi:** Jätä oletusnimi tai anna mukautettu nimi. **Merkitse nimi muistiin.**
   - **Kohde:** Valitse **Deploy to Foundry Toolkit** → valitse projektisi.
5. Napsauta **Deploy** ja odota 1–3 minuuttia.

> **Suositus:** Käytä `gpt-4.1-mini/gpt-5-mini` työpajassa – se on nopea, edullinen ja tuottaa hyviä tuloksia.

### Merkitse arvot muistiin

Merkitse käyttöönoton jälkeen nämä kaksi arvoa muistiin (tarvitset niitä moduulissa 03):

| Arvo | Mistä se löytyy |
|-------|-----------------|
| **Projektin päätepiste** | Napsauta projektia sivupalkissa → URL-osoite näkyy tietonäkymässä (esim. `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Mallin käyttöönoton nimi** | Laajenna projekti → **Models** → käyttöönotetun mallin vieressä näkyvä nimi (esim. `gpt-4.1-mini/gpt-5-mini`) |

### Määritä RBAC-rooli

> ⚠️ **Tämä vaihe jää useimmiten tekemättä.** Ilman oikeaa roolia käyttöönotto moduulissa 05 epäonnistuu.

#### Mitä roolia tarvitsen?
Tarvittavat rooliyhdistelmät määräytyvät tilanteesi mukaan:

| Skenaario | Vaaditut roolit | Mihin ne määritetään |
|----------|---------------|----------------------|
| Luo uusi Foundry-projekti | **Azure AI Owner** Foundry-resurssille | Foundry-resurssi Azure Portalissa |
| Ota käyttöön aiemmin luotuun projektiin (uudet resurssit) | **Azure AI Owner** + **Contributor** tilaukselle | Tilaus ja Foundry-resurssi |
| Ota käyttöön täysin määritettyyn projektiin | **Reader** tilille ja **Azure AI User** projektille | Tili ja projekti Azure Portalissa |

**Tärkeää:** Azure `Owner` - ja `Contributor` -roolit kattavat vain hallinnan *hallinta* käyttöoikeudet. Tarvitset **Azure AI User** (-roolin tai sitä korkeamman) roolin *tietotoimintoihin* kuten `agents/write` joita tarvitaan agenttien luomiseen ja käyttöönottoon.

1. Avaa [portal.azure.com](https://portal.azure.com).
2. Hae **Foundry-projektisi** nimeä → napsauta tulosta, jonka tyyppi on **"Foundry Toolkit project"** (EI ylätason tiliä).
3. Napsauta **Access control (IAM)** vasemmassa siirtymisvalikossa.
4. Napsauta **+ Add** → **Add role assignment**.
5. **Role-välilehti:** Hae **Azure AI User**, valitse se ja napsauta **Next**.
6. **Members-välilehti:** Valitse **User, group, or service principal** → napsauta **+ Select members** → etsi ja valitse itsesi → napsauta **Select**.
7. Napsauta **Review + assign** → **Review + assign** uudelleen.
8. **Odota 1–2 minuuttia** muutoksen voimaantuloa.

> **Miksi tämä rooli?** Azure `Owner`/`Contributor` antaa vain hallinnan käyttöoikeudet. Rooli **Azure AI User** antaa `agents/write` tietotoiminnon käyttöoikeuden, jota agenttien luominen ja käyttöönotto edellyttävät. Katso [Foundryn RBAC-ohjeet](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure Portalin Access Control IAM -sivu, jossa määritetään Azure AI User -rooli](../../../../../translated_images/fi/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Polku B – paikallinen / maksuton taso (Azure-tilausta ei tarvita)</strong></summary>

### Foundry Local

Foundry Localin avulla voit suorittaa tekoälymalleja omalla koneellasi – pilvitiliä ei tarvita. Voit käyttää Foundry Local -malleja Foundry Toolkitin kautta malliluettelosta seuraavasti:

1. Siirry Foundry Toolkit -laajennukseen.
2. Siirry Foundry Toolkitin siirtymisvalikossa kohtaan **Developer Tools** > ja valitse **Model Catalog**
3. Valitse avautuvassa ikkunassa **local** siirtymispalkista. 
4. Vieritä alaspäin kohtaan **Phi 4 Mini,** ja napsauta **lisäyspainiketta** Näkyviin tulee ponnahdusikkuna, jossa ilmoitetaan mallin lataamisesta.
5. Kun malli on ladattu, voit jatkaa seuraavaan vaiheeseen.

</details>

### ✅ Tarkistuspiste


- [ ] `Ctrl+Shift+P` → ”Foundry Toolkit” näyttää käytettävissä olevat komennot
- [ ] Foundry Toolkit -laajennus on asennettu ja sivupalkki avautuu virheittä
- [ ] VS Code avautuu ja toimii oikein
- [ ] `python --version` näyttää version 3.12 tai uudemman
- [ ] Foundry Toolkit -kuvake näkyy VS Coden Activity Barissa
- [ ] **Polku A:** `az login` onnistuu, tilaus on Active-tilassa
- [ ] **Polku B:** Foundry Local on käynnissä (`foundry local status`)
- [ ] **Polku A:** Foundry-projekti näkyy sivupalkissa, malli on otettu käyttöön ja Azure AI User -rooli on määritetty
- [ ] **Polku B:** Foundry Local on käynnissä mallin kanssa
- [ ] Olet merkinnyt muistiin **päätepisteen** ja **mallin käyttöönoton nimen**



**Edellinen:** [00 – Vaatimukset](00-prerequisites.md) · **Seuraava:** [02 – Luo isännöity agentti →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vastuuvapauslauseke**:
Tämä asiakirja on käännetty käyttämällä tekoälypohjaista käännöspalvelua [Co-op Translator](https://github.com/Azure/co-op-translator). Vaikka pyrimme tarkkuuteen, otathan huomioon, että automaattiset käännökset saattavat sisältää virheitä tai epätarkkuuksia. Alkuperäinen asiakirja sen alkuperäiskielellä on virallinen lähde. Tärkeissä asioissa suositellaan ammattimaista ihmiskäännöstä. Emme ole vastuussa tämän käännöksen käytöstä aiheutuvista väärinymmärryksistä tai tulkinnoista.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->