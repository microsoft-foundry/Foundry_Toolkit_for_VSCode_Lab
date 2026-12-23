# Postavljanje: proširenje, projekt i model

⏱️ ~15 min

U ovom ćete modulu instalirati i provjeriti proširenje Foundry Toolkit, izraditi (ili se povezati s) projektom Foundry te implementirati model koji će upotrebljavati vaš agent.

## 1. korak: instalacija proširenja Foundry Toolkit

**Foundry Toolkit za VS Code** glavno je proširenje za ovu radionicu. Omogućuje stvaranje projekata, implementaciju modela, postavljanje kostura agenta, lokalno testiranje (Agent Inspector)i implementaciju u oblaku – sve iz VS Codea.

1. Otvorite VS Code, a zatim pritisnite `Ctrl+Shift+X` kako biste otvorili ploču **Proširenja** .
2. Potražite **Foundry Toolkit**.
3. Instalirajte **Foundry Toolkit za VS Code** (Izdavač: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Nakon instalacije, ikona **Foundry Toolkit** pojavljuje se na traci aktivnosti (lijeva bočna traka).

> *Napomena: U starijim verzijama proširenja na traci aktivnosti može pisati „AI TOOLKIT”. Funkcionalnost je jednaka.*

![Ikona Foundry Toolkit odabrana na traci aktivnosti VS Codea, a na bočnoj traci prikazuje se My Resources (projekt s odjeljcima Models, Agents, Tools, Knowledge i Evaluations) i Developer Tools](../../../../../translated_images/hr/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## 2. korak: postavljanje ovisno o vašem pristupu

> **Odaberite svoj put:** Proširite odjeljak u nastavku koji odgovara vašem postavljanju. Trebate dovršiti samo **jedan** put.

<details>
<summary><strong>🅰️ Put A – Azure u oblaku (zahtijeva pretplatu na Azure)</strong></summary>

### Azure CLI

1. Instalirajte s [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Provjerite: `az --version` (očekuje se 2.80.0+).
3. Prijavite se: `az login`

### Mogućnosti provjere autentičnosti

Okvir [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) upotrebljava [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) koji redom isprobava više načina provjere autentičnosti. Odaberite onaj koji odgovara vašem okruženju:

#### 1. mogućnost: računi za VS Code (preporučeno za radionice)
1. Kliknite ikonu **Računi** (silueta osobe) (silueta osobe) u donjem lijevom kutu VS Codea.
2. Odaberite **Prijavite se da biste koristili Microsoft Foundry** (ili **Prijavite se putem Azurea**).
3. Otvorit će se preglednik – prijavite se Azure računom koji ima pristup vašoj pretplati.
4. Vratite se u VS Code. U donjem lijevom kutu trebali biste vidjeti naziv svojeg računa.

#### 2. mogućnost: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### 3. mogućnost: glavni korisnički račun usluge (za poduzeća/CI)
Za zaključana okruženja ili CI/CD kanale, postavite ove varijable okruženja u svojoj `.env` datoteci:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Kako `DefaultAzureCredential` funkcionira:** Najprije provjerava varijable okruženja, zatim upravljani identitet, potom prijavu u VS Code i na kraju Azure CLI – upotrijebit će prvu uspješnu mogućnost. Pogledajte [dokumentaciju o lancu vjerodajnica](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Instalirajte: `winget install microsoft.azd` (Windows) ili pogledajte [upute za instalaciju](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Provjerite: `azd version`
3. Prijavite se: `azd auth login`

### Docker Desktop (neobavezno)

Docker je potreban samo ako želite lokalno izraditi spremnike. Proširenje Foundry automatski izrađuje spremnike tijekom implementacije.

1. Instalirajte s [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Provjerite: `docker info`

### Pretplata na Azure i RBAC

1. Prijavite se na [portal.azure.com](https://portal.azure.com).
2. Otvorite **Pretplate** i potvrdite da je barem jedna pretplata **Aktivna**.
3. Zabilježite svoj **ID pretplate** – trebat će vam u 01. modulu.

![Odsječak Pretplate na portalu Azure s aktivnom pretplatom i njezinim ID-jem](../../../../../translated_images/hr/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### Tablica scenarija RBAC-a

[Agent ugošćen na platformi](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) implementacija zahtijeva dozvole za **podatkovne radnje** koje standardne Azure `Owner` i `Contributor` uloge nemaju. U tablici u nastavku utvrdite koje su vam uloge potrebne: **ne** sadrže. U tablici u nastavku utvrdite koje su vam uloge potrebne:

| Scenarij | Potrebne uloge | Mjesto dodjele |
|----------|---------------|----------------------|
| Stvaranje novog projekta Foundry | **Azure AI Owner** za resurs Foundry | Resurs Foundry na portalu Azure |
| Implementacija u postojeći projekt (novi resursi) | **Azure AI Owner** + **Contributor** za pretplatu | Pretplata i resurs Foundry |
| Implementacija u potpuno konfigurirani projekt | **Reader** za račun i **Azure AI User** za projekt | Račun i projekt na portalu Azure |
| Samo lokalno testiranje (bez implementacije) | **Azure AI User** za projekt | Projekt na portalu Azure |

> **Važno:** Azure `Owner` i `Contributor` uloge obuhvaćaju samo *upravljanje* dozvole (za ARM operacije). Potrebna vam je uloga [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (ili viša) za *podatkovne radnje* kao što je `agents/write` koja je nužna za stvaranje i implementaciju agenata.

## Povezivanje s projektom Foundry ili stvaranje projekta

![Naredbe Foundry Toolkit u paleti naredbi VS Codea](../../../../../translated_images/hr/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Pritisnite `Ctrl+Shift+P` → upišite **Foundry Toolkit: Create Project** → odaberite je.
2. Odaberite svoju **pretplatu na Azure** s padajućeg izbornika.
3. Odaberite grupu resursa ili je izradite **grupu resursa** (npr. `rg-hosted-agents-workshop`).
4. Odaberite **regiju** koja podržava ugošćene agente: `East US`, `West US 2`, ili `Sweden Central`. Pogledajte [dostupnost regija](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Unesite naziv projekta (npr. `workshop-agents`).
6. Pričekajte 2–5 minuta da se dodjela resursa dovrši. U VS Codeu će se prikazati obavijest o napretku.
7. Po dovršetku će se projekt prikazati na bočnoj traci **Foundry Toolkit** u odjeljku **My Resources**.

![Bočna traka Foundry Toolkit prikazuje projekt u odjeljku My Resources s čvorovima Models i Agents](../../../../../translated_images/hr/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Implementacija modela i dodjela RBAC-a

Vašem ugošćenom agentu potreban je model umjetne inteligencije za generiranje odgovora.

#### Matrica za odabir modela
Ovisno o svojim potrebama, možete birati između različitih razina modela:

| Model | Najprikladniji za | Trošak | Napomene |
|-------|----------|------|-------|
| `gpt-4.1` | Kvalitetne i nijansirane odgovore | Viši | Najbolji rezultati, preporučeno za završno testiranje |
| `gpt-4.1-mini/gpt-5-mini` | Brzo isprobavanje uz niži trošak | Niži | Prikladan za razvoj tijekom radionice i brzo testiranje |
| `gpt-4.1-nano` | Jednostavne zadatke | Najniži | Najisplativiji, ali daje jednostavnije odgovore |

1. Pritisnite `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (ili kliknite **Model Catalog** na bočnoj traci u odjeljku **Developer Tools** → **Discover**).
2. Potražite **gpt-4.1** u katalogu.
3. Pronađite **OpenAI GPT-4.1-mini** (ili `gpt-5-mini` za bolju kvalitetu) i kliknite **Deploy**.

![Katalog modela prikazuje modele gpt-4.1 dostupne za implementaciju u Microsoft Foundry](../../../../../translated_images/hr/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. U konfiguraciji implementacije:
   - **Naziv implementacije:** Ostavite zadani naziv ili unesite prilagođeni naziv. **Zapamtite ovaj naziv.**
   - **Cilj:** Odaberite **Deploy to Foundry Toolkit** → odaberite svoj projekt.
5. Kliknite **Deploy** i pričekajte 1–3 minute.

> **Preporuka:** Upotrijebite `gpt-4.1-mini/gpt-5-mini` za radionicu – brz je, pristupačan i daje dobre rezultate.

### Zabilježite svoje vrijednosti

Nakon implementacije zabilježite ove dvije vrijednosti (trebat će vam u 03. modulu):

| Vrijednost | Gdje je pronaći |
|-------|-----------------|
| **Krajnja točka projekta** | Kliknite projekt na bočnoj traci → u prikazu pojedinosti prikazuje se URL (npr. `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Naziv implementacije modela** | Proširite projekt → **Models** → naziv pokraj implementiranog modela (npr. `gpt-4.1-mini/gpt-5-mini`) |

### Dodijelite ulogu RBAC-a

> ⚠️ **Ovaj se korak najčešće propušta.** Bez odgovarajuće uloge implementacija u 05. modulu neće uspjeti.

#### Koja mi je uloga potrebna?
Ovisno o scenariju, potrebne su vam sljedeće kombinacije uloga:

| Scenarij | Potrebne uloge | Mjesto dodjele |
|----------|---------------|----------------------|
| Stvaranje novog projekta Foundry | **Azure AI Owner** za resurs Foundry | Resurs Foundry na portalu Azure |
| Implementacija u postojeći projekt (novi resursi) | **Azure AI Owner** + **Contributor** za pretplatu | Pretplata i resurs Foundry |
| Implementacija u potpuno konfigurirani projekt | **Reader** za račun i **Azure AI User** za projekt | Račun i projekt na portalu Azure |

**Važno:** Azure `Owner` i `Contributor` uloge obuhvaćaju samo *upravljanje* dozvole. Potrebna vam je uloga **Azure AI User** (ili viša) za *podatkovne radnje* kao što je `agents/write` potrebna za stvaranje i implementaciju agenata.

1. Otvorite [portal.azure.com](https://portal.azure.com).
2. Potražite naziv svojeg **projekta Foundry** → kliknite rezultat vrste **"Foundry Toolkit project"** (a NE nadređeni račun).
3. Kliknite **Access control (IAM)** u lijevom navigacijskom izborniku.
4. Kliknite **+ Add** → **Add role assignment**.
5. **karticu Role:** Potražite **Azure AI User**, odaberite je, kliknite **Next**.
6. **karticu Members:** Odaberite **User, group, or service principal** → kliknite **+ Select members** → pronađite i odaberite sebe → kliknite **Select**.
7. Kliknite **Review + assign** → **Review + assign** još jednom.
8. **Pričekajte 1–2 minute** da se promjene primijene.

> **Zašto ova uloga?** Azure `Owner`/`Contributor` dodjeljuje samo dozvole za upravljanje. Uloga **Azure AI User** dodjeljuje `agents/write` podatkovnu radnju potrebnu za stvaranje i implementaciju agenata. Pogledajte [dokumentaciju o RBAC-u za Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Stranica Access Control (IAM) na portalu Azure koja prikazuje dodjelu uloge Azure AI User](../../../../../translated_images/hr/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Put B – lokalno / besplatna razina (pretplata na Azure nije potrebna)</strong></summary>

### Foundry Local

Foundry Local omogućuje pokretanje modela umjetne inteligencije na vlastitom računalu – bez računa u oblaku. Modelima Foundry Local možete pristupiti putem Foundry Toolkit kroz katalog modela ovako:

1. Otvorite proširenje Foundry Toolkit.
2. U navigaciji Foundry Toolkit otvorite **Developer Tools** > i odaberite **Model Catalog**
3. U novom prozoru odaberite **local** na navigacijskoj traci. 
4. Pomaknite se prema dolje do **Phi 4 Mini,** i kliknite **gumb za dodavanje** pojavit će se skočni prozor s obavijesti da se model preuzima.
5. Nakon preuzimanja modela možete prijeći na sljedeći korak.

</details>

### ✅ Kontrolna točka


- [ ] `Ctrl+Shift+P` → „Foundry Toolkit” prikazuje dostupne naredbe
- [ ] Proširenje Foundry Toolkit instalirano je i bočna se traka učitava bez pogrešaka
- [ ] VS Code se otvara i ispravno radi
- [ ] `python --version` prikazuje 3.12+
- [ ] Ikona Foundry Toolkit vidljiva je na traci aktivnosti VS Codea
- [ ] **Put A:** `az login` uspješan je, pretplata je aktivna
- [ ] **Put B:** Foundry Local je pokrenut (`foundry local status`)
- [ ] **Put A:** Projekt Foundry vidljiv je na bočnoj traci, model je implementiran, a uloga Azure AI User dodijeljena
- [ ] **Put B:** Foundry Local radi s modelom
- [ ] Zabilježili ste svoju **krajnju točku** i **naziv implementacije modela**



**Prethodno:** [00 – Preduvjeti](00-prerequisites.md) · **Dalje:** [02 – Stvaranje ugošćenog agenta →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Napomena**:
Ovaj dokument je preveden korištenjem AI prevoditeljskog servisa [Co-op Translator](https://github.com/Azure/co-op-translator). Iako težimo točnosti, imajte na umu da automatski prijevodi mogu sadržavati greške ili netočnosti. Izvorni dokument na izvornom jeziku treba smatrati autoritativnim izvorom. Za važne informacije preporuča se profesionalni ljudski prijevod. Nismo odgovorni za bilo kakva nesporazumevanja ili pogrešne interpretacije koje proizlaze iz korištenja ovog prijevoda.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->