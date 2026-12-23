# Nastavitev: razširitev, projekt in model

⏱️ ~15 min

V tem modulu namestite in preverite razširitev Foundry Toolkit, ustvarite (ali se povežete z) projektom Foundry in uvedete model, ki ga bo uporabljal vaš agent.

## 1. korak: Namestitev Foundry Toolkit

**Foundry Toolkit za VS Code** je glavna razširitev za to delavnico. Omogoča ustvarjanje projektov, uvajanje modelov, pripravo ogrodja agentov, lokalno testiranje (Agent Inspector)in uvajanje v oblak – vse iz VS Code.

1. Odprite VS Code in pritisnite `Ctrl+Shift+X` za odprtje **podokna z** .
2. Poiščite **Foundry Toolkit**.
3. Namestite **Foundry Toolkit za VS Code** (Založnik: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Po namestitvi se **Foundry Toolkit** ikona prikaže v vrstici dejavnosti (leva stranska vrstica).

> *Opomba: V starejših različicah razširitve je lahko v vrstici dejavnosti prikazano »AI TOOLKIT«. Funkcionalnost je enaka.*

![Izbrana ikona Foundry Toolkit v vrstici dejavnosti VS Code, stranska vrstica pa prikazuje My Resources (projekt z razdelki Models, Agents, Tools, Knowledge in Evaluations) ter Developer Tools](../../../../../translated_images/sl/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## 2. korak: Nastavitev glede na vaš dostop

> **Izberite svojo pot:** Razširite spodnji razdelek, ki ustreza vaši nastavitvi. Dokončati morate samo **eno** pot.

<details>
<summary><strong>🅰️ Pot A – Azure v oblaku (zahteva naročnino Azure)</strong></summary>

### Azure CLI

1. Namestite z [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Preverite: `az --version` (pričakujte različico 2.80.0 ali novejšo).
3. Prijavite se: `az login`

### Možnosti preverjanja pristnosti

Ogrodje [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) uporablja [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) ki poizkusi več načinov preverjanja pristnosti po vrsti. Izberite tistega, ki ustreza vašemu okolju:

#### Možnost 1: Računi VS Code (priporočeno za delavnice)
1. Kliknite ikono **Accounts** (Računi) (silhueto osebe) v spodnjem levem kotu VS Code.
2. Izberite **Sign in to use Microsoft Foundry** (ali **Sign in with Azure**).
3. Odpre se brskalnik – prijavite se z računom Azure, ki ima dostop do vaše naročnine.
4. Vrnite se v VS Code. V spodnjem levem kotu bi moralo biti prikazano ime vašega računa.

#### Možnost 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Možnost 3: Glavni službeni račun (za podjetja/in CI)
V okoljih z omejenim dostopom ali za CI/in cevovode CD v datoteki nastavite te spremenljivke okolja: `.env` datoteka:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Kako `DefaultAzureCredential` deluje:** Najprej poskusi uporabiti spremenljivke okolja, nato upravljano identiteto, prijavo v VS Code in nazadnje Azure CLI – uporabi prvi način, ki uspe. Oglejte si [dokumentacijo o verigi poverilnic](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Namestitev: `winget install microsoft.azd` (Windows) ali glejte [navodila za namestitev](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Preverite: `azd version`
3. Prijavite se: `azd auth login`

### Docker Desktop (izbirno)

Docker potrebujete samo, če želite vsebnike graditi lokalno. Razširitev Foundry samodejno poskrbi za gradnjo med uvajanjem.

1. Namestite z [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Preverite: `docker info`

### Naročnina Azure in RBAC

1. Prijavite se na [portal.azure.com](https://portal.azure.com).
2. Pomaknite se do **Subscriptions** in preverite, ali je vsaj ena naročnina **Active**.
3. Zapišite si **ID naročnine** – potrebovali ga boste v modulu 01.

![Stran Subscriptions na portalu Azure, ki prikazuje aktivno naročnino z njenim ID-jem](../../../../../translated_images/sl/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### Tabela scenarijev RBAC

[Uvedeni agent](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) zahteva dovoljenja za **podatkovna dejanja** ki jih običajne vloge Azure `Owner` in `Contributor` ne **vključujejo. V spodnji tabeli preverite, katere vloge potrebujete:** za

| Scenarij | Zahtevane vloge | Kje jih dodeliti |
|----------|---------------|----------------------|
| Ustvarjanje novega projekta Foundry | **Azure AI Owner** za vir Foundry | Vir Foundry na portalu Azure |
| Uvajanje v obstoječi projekt (novi viri) | **Azure AI Owner** + **Contributor** za naročnino | Naročnina in vir Foundry |
| Uvajanje v popolnoma konfiguriran projekt | **Reader** za račun in **Azure AI User** za projekt | Račun in projekt na portalu Azure |
| Samo lokalno testiranje (brez uvajanja) | **Azure AI User** za projekt | Projekt na portalu Azure |

> **Ključna točka:** Vlogi Azure `Owner` in `Contributor` pokrivata samo *upravljavska* dovoljenja (za operacije ARM). Za [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (ali višjo vlogo) pa potrebujete *podatkovna dejanja* na primer `agents/write` ki je potrebna za ustvarjanje in uvajanje agentov.

## Povežite se z obstoječim projektom Foundry ali ustvarite novega

![Ukazi Foundry Toolkit v ukazni paleti VS Code](../../../../../translated_images/sl/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Pritisnite `Ctrl+Shift+P` → vnesite **Foundry Toolkit: Create Project** → izberite ukaz.
2. Izberite svojo **naročnino Azure** na spustnem seznamu.
3. Izberite ali ustvarite **skupino virov** (npr. `rg-hosted-agents-workshop`).
4. Izberite **regijo** ki podpira gostovane agente: `East US`, `West US 2`, ali `Sweden Central`. Oglejte si [razpoložljivost regij](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Vnesite ime projekta (npr. `workshop-agents`).
6. Počakajte 2–5 minut, da se zagotavljanje dokonča. V VS Code se prikaže obvestilo o napredku.
7. Ko je projekt pripravljen, se prikaže v stranski vrstici **Foundry Toolkit** pod razdelkom **My Resources**.

![Stranska vrstica Foundry Toolkit, ki prikazuje projekt pod My Resources z vozlišči Models in Agents](../../../../../translated_images/sl/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Uvedite model in dodelite RBAC

Gostovani agent za ustvarjanje odgovorov potrebuje model umetne inteligence.

#### Matrika za izbiro modela
Glede na svoje potrebe lahko izbirate med različnimi ravnmi modelov:

| Model | Najprimernejši za | Stroški | Opombe |
|-------|----------|------|-------|
| `gpt-4.1` | Kakovostne, niansirane odgovore | Višji | Najboljši rezultati, priporočeno za končno testiranje |
| `gpt-4.1-mini/gpt-5-mini` | Hitro ponavljanje z nižjimi stroški | Nižji | Primerno za razvoj v okviru delavnice in hitro testiranje |
| `gpt-4.1-nano` | Preprosta opravila | Najnižji | Najstroškovno učinkovitejši, vendar daje preprostejše odgovore |

1. Pritisnite `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (ali kliknite **Model Catalog** v stranski vrstici pod **Developer Tools** → **Discover**).
2. Poiščite **gpt-4.1** v katalogu.
3. Poiščite **OpenAI GPT-4.1-mini** (ali `gpt-5-mini` za boljšo kakovost) in kliknite **Deploy**.

![Katalog modelov z modeli gpt-4.1, ki so na voljo za uvedbo v Microsoft Foundry](../../../../../translated_images/sl/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. V konfiguraciji uvedbe:
   - **Ime uvedbe:** Ohranite privzeto ime ali vnesite ime po meri. **Zapomnite si to ime.**
   - **Cilj:** Izberite **Deploy to Foundry Toolkit** → izberite svoj projekt.
5. Kliknite **Deploy** in počakajte 1–3 minute.

> **Priporočilo:** Uporabite `gpt-4.1-mini/gpt-5-mini` za delavnico – je hiter, cenovno ugoden in daje dobre rezultate.

### Zapišite si vrednosti

Po uvedbi si zapišite ti dve vrednosti (potrebovali ju boste v modulu 03):

| Vrednost | Kje jo najdete |
|-------|-----------------|
| **Končna točka projekta** | Kliknite svoj projekt v stranski vrstici → v pogledu podrobnosti je prikazan URL (npr. `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Ime uvedenega modela** | Razširite projekt → **Models** → ime ob uvedenem modelu (npr. `gpt-4.1-mini/gpt-5-mini`) |

### Dodelite vlogo RBAC

> ⚠️ **Ta korak se najpogosteje spregleda.** Brez ustrezne vloge bo uvajanje v modulu 05 spodletelo.

#### Katero vlogo potrebujem?
Glede na scenarij potrebujete naslednje kombinacije vlog:

| Scenarij | Zahtevane vloge | Kje jih dodeliti |
|----------|---------------|----------------------|
| Ustvarjanje novega projekta Foundry | **Azure AI Owner** za vir Foundry | Vir Foundry na portalu Azure |
| Uvajanje v obstoječi projekt (novi viri) | **Azure AI Owner** + **Contributor** za naročnino | Naročnina in vir Foundry |
| Uvajanje v popolnoma konfiguriran projekt | **Reader** za račun in **Azure AI User** za projekt | Račun in projekt na portalu Azure |

**Ključna točka:** Vlogi Azure `Owner` in `Contributor` pokrivata samo *upravljavska* dovoljenja. Potrebujete **Azure AI User** (ali višjo vlogo) za *podatkovna dejanja* kot je `agents/write` potrebna za ustvarjanje in uvajanje agentov.

1. Odprite [portal.azure.com](https://portal.azure.com).
2. Poiščite svoj **projekt Foundry** in kliknite rezultat vrste **"Foundry Toolkit project"** (NE nadrejenega računa).
3. Kliknite **Access control (IAM)** v levem podoknu za krmarjenje.
4. Kliknite **+ Add** → **Add role assignment**.
5. **zavihek Role:** Poiščite **Azure AI User**, ga izberite in kliknite **Next**.
6. **zavihek Members:** Izberite **User, group, or service principal** → kliknite **+ Select members** → poiščite in izberite sebe → kliknite **Select**.
7. Kliknite **Review + assign** → **Review + assign** še enkrat.
8. **Počakajte 1–2 minuti** na uveljavitev sprememb.

> **Zakaj ta vloga?** Vlogi Azure `Owner`/`Contributor` dodelita samo upravljavska dovoljenja. Vloga **Azure AI User** dodeli `agents/write` podatkovno dejanje, potrebno za ustvarjanje in uvajanje agentov. Oglejte si [dokumentacijo RBAC za Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Stran Access Control (IAM) na portalu Azure s prikazano dodelitvijo vloge Azure AI User](../../../../../translated_images/sl/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Pot B – Lokalno / brezplačna raven (naročnina Azure ni potrebna)</strong></summary>

### Foundry Local

Foundry Local omogoča izvajanje modelov umetne inteligence v vašem računalniku – brez računa v oblaku. Do modelov Foundry Local lahko dostopate prek Foundry Toolkit, in sicer prek kataloga modelov:

1. Odprite razširitev Foundry Toolkit.
2. V podoknu za krmarjenje Foundry Toolkit pojdite na **Developer Tools** > in izberite **Model Catalog**
3. V novem oknu izberite **local** v vrstici za krmarjenje. 
4. Pomaknite se navzdol do **Phi 4 Mini,** in kliknite **gumb za dodajanje** prikaže se pojavno okno z obvestilom, da se model prenaša.
5. Ko se model prenese, lahko nadaljujete z naslednjim korakom.

</details>

### ✅ Kontrolna točka


- [ ] `Ctrl+Shift+P` → »Foundry Toolkit« prikazuje razpoložljive ukaze
- [ ] Razširitev Foundry Toolkit je nameščena, stranska vrstica pa se naloži brez napak
- [ ] VS Code se odpre in deluje pravilno
- [ ] `python --version` prikazuje različico 3.12 ali novejšo
- [ ] Ikona Foundry Toolkit je vidna v vrstici dejavnosti VS Code
- [ ] **Pot A:** `az login` uspešna, naročnina je aktivna
- [ ] **Pot B:** Foundry Local se izvaja (`foundry local status`)
- [ ] **Pot A:** Projekt Foundry je viden v stranski vrstici, model je uveden, vloga Azure AI User pa je dodeljena
- [ ] **Pot B:** Foundry Local se izvaja z modelom
- [ ] Zapisali ste si **končno točko** in **ime uvedenega modela**



**Nazaj:** [00 – Predpogoji](00-prerequisites.md) · **Naprej:** [02 – Ustvarjanje gostovanega agenta →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Omejitev odgovornosti**:
Ta dokument je bil preveden z uporabo AI prevajalske storitve [Co-op Translator](https://github.com/Azure/co-op-translator). Čeprav si prizadevamo za natančnost, vas prosimo, da upoštevate, da avtomatizirani prevodi lahko vsebujejo napake ali netočnosti. Izvirni dokument v njegovem izvirnem jeziku je treba obravnavati kot avtoritativni vir. Za kritične informacije je priporočljiv strokovni človeški prevod. Ne odgovarjamo za morebitna nesporazume ali napačne interpretacije, ki izhajajo iz uporabe tega prevoda.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->