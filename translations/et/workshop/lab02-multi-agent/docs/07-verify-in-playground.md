# Moodul 7 – kontrollimine Playgroundis

⏱️ ~10 min

Selles moodulis testite juurutatud mitmeagendilist töövoogu VS Code'is ja Foundry portaalis, kinnitades, et agent käitub samamoodi nagu kohalikul testimisel.

---

## Miks pärast juurutamist uuesti testida?

Hostitud keskkond erineb kohalikust mõnel olulisel viisil:

| | Kohalik | Hostitud |
|--|-------|--------|
| **Identiteet** | Teie isiklik sisselogimine (`DefaultAzureCredential`) | Iga agendi jaoks eraldi Entra identiteet (juurutamise ajal automaatselt ette valmistatud) |
| **Lõpp-punkt** | `http://localhost:8088/responses` | Foundry Agent Service'i hallatav URL |
| **Võrk** | Teie arvuti → Azure OpenAI + MCP | Azure'i magistraalvõrk (väiksem latentsus) |

Valesti seadistatud keskkonnamuutuja, RBAC-probleem või blokeeritud MCP väljaminev kõne ilmneks siin esimesena.

---

## Valik A: testimine VS Code Playgroundis (esmalt soovitatav)

### 1. samm: liikuge hostitud agendi juurde

1. Klõpsake **Foundry Toolkit** ikooni tegevusribal.
2. jaotises **Minu ressursid**, klõpsake **Agendid** oma projekti all valige **Hostitud agent** vahekaart ja klõpsake seejärel oma agenti.

![Hostitud agendi mänguväljak on avatud vahekaardil Details ning jaotises Deployment Details on agendi olek Running](../../../../../translated_images/et/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### 2. samm: kontrollige olekut

1. Hostitud agendi mänguväljak **avaneb vahekaardil** Details **vahekaardil** .
2. Veenduge, et **Deployment Details** → **jaotises oleks olek** on **aktiivne** (VS Code võib kuvada „Running” või „Started” – mõlemad tähistavad sama valmisolekuolekut).

### 3. samm: avage Playground

1. Klõpsake vahekaarti **Playground** .
2. VS Code'i vahekaardil avaneb vestlusaken.

### 4. samm: käivitage suitsutestid

Käivitage allpool kolm suitsutesti – testis 1 kasutatakse uuesti viipa moodulist [Moodul 5](05-test-locally.md). Sisestage iga sõnum Playgroundi sisestusväljale ja vajutage **Saada** (või **Enter**).

#### Test 1 – täielik CV + ametikirjeldus (standardvoog)

Kleepige mooduli 5 testi 1 täieliku CV + ametikirjelduse viip (Jane Doe + Senior Cloud Engineer ettevõttes Contoso Ltd).

**Oodatav tulemus:**
- Sobivusskoor koos arvutuskäiguga (100-punktine skaala)
- Sobitatud oskuste jaotis
- Puuduvate oskuste jaotis
- **Üks lüngakaart iga puuduva oskuse kohta** Microsoft Learn URL-idega
- Õpiteekond ajakavaga

#### Test 2 – kiire lühike test (minimaalne sisend)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Oodatav tulemus:**
- Madalam sobivusskoor (< 40)
- Aus hinnang koos etapiviisilise õpiteekonnaga
- Mitu lüngakaarti (AWS, Kubernetes, Terraform, CI/CD, kogemuste puudujääk)

#### Test 3 – väga sobiv kandidaat

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Oodatav tulemus:**
- Kõrge sobivusskoor (≥ 80)
- Keskendu intervjuuks valmisolekule ja viimistle oskusi
- Vähe lüngakaarte või pole neid üldse
- Lühike ettevalmistusele keskenduv ajakava

### 5. samm: võrrelge kohalike tulemustega

Avage märkmed või brauseri vahekaart moodulist 5, kuhu salvestasite kohalikud vastused. Kontrollige iga testi puhul järgmist:

- Kas vastusel on **sama struktuur** (sobivusskoor, lüngakaardid, teekond)?
- Kas järgitakse **sama hindamisskaalat** (100-punktiline jaotus)?
- Kas **Microsoft Learn URL-id** on lüngakaartidel endiselt olemas?
- Kas on **üks lüngakaart iga puuduva oskuse kohta** (ja see pole kärbitud)?

> **Väikesed sõnastuserinevused on tavalised** – mudel pole deterministlik. Keskenduge struktuurile, skoorimise järjepidevusele ja MCP-tööriistade kasutamisele.

---

## Valik B: testimine Foundry portaalis

Portaal [Foundry portaal](https://ai.azure.com) pakub veebipõhist mänguväljakut, mis on kasulik meeskonnakaaslaste või sidusrühmadega jagamiseks.

### 1. samm: avage Foundry portaal

1. Avage brauser ja minge aadressile [https://ai.azure.com](https://ai.azure.com).
2. Logige sisse sama Azure'i kontoga, mida olete kogu töötoa jooksul kasutanud.

### 2. samm: liikuge oma projekti juurde

1. Avalehel otsige **Viimatised projektid** vasakult külgribalt.
2. Klõpsake oma projekti nimel (nt `workshop-agents`).
3. Kui te seda ei näe, klõpsake valikul **Kõik projektid** ja otsige seda.

### 3. samm: leidke juurutatud agent

1. Klõpsake projekti vasakpoolses navigeerimismenüüs **Koosta** → **Agendid** (või otsige jaotist **Agendid** jaotisest).
2. Peaksite nägema agentide loendit. Leidke juurutatud agent (nt `PersonalCareerCopilot`).
3. Klõpsake agendi nimel, et avada selle üksikasjade leht.

### 4. samm: avage Playground

1. Agendi leht avaneb vahekaardil **Playground** . Kui valitud on mõni muu vahekaart, klõpsake **Playground**.
2. Kontrollige, et **Versioon** valija paremas ülanurgas kuvaks äsja juurutatud versiooni.
3. Avaneb vestlusliides.

### 5. samm: käivitage samad suitsutestid

Korrake kõiki kolme ülaltoodud VS Code Playgroundi jaotise testi. Võrrelge iga vastust nii kohalike tulemustega (Moodul 5) kui ka VS Code Playgroundi tulemustega (eespool valikus A).

---

## Mitmeagendilise lahenduse spetsiifiline kontrollimine

Lisaks põhifunktsionaalsuse õigsusele kontrollige järgmisi mitmeagendilise lahenduse spetsiifilisi käitumisi:

### MCP-tööriistade käivitamine

| Kontroll | Kuidas kontrollida | Läbimise tingimus |
|-------|---------------|----------------|
| MCP-kutsed õnnestuvad | Lüngakaardid sisaldavad `learn.microsoft.com` URL-e | Päris URL-id, mitte varuteated |
| Mitu MCP-kutset | Igal suure/ja keskmise prioriteediga lüngal on ressursid | Mitte ainult esimesel lüngakaardil |
| MCP varumehhanism töötab | Kui URL-id puuduvad, kontrollige varuteksti olemasolu | Agent loob endiselt lüngakaarte (URL-idega või ilma) |

### Agentide koordineerimine

| Kontroll | Kuidas kontrollida | Läbimise tingimus |
|-------|---------------|----------------|
| Kõik 4 agenti käivitusid | Väljund sisaldab sobivusskoori JA lüngakaarte | Skoor pärineb MatchingAgentilt, kaardid GapAnalyzerilt |
| Järjestikune käivitamine | Reaktsiooniaeg on mõistlik (< 2 min) | Kui > 3 min, kontrollige terminalilogist vigu |
| Andmevoo terviklus | Lüngakaardid viitavad sobivusaruandes toodud oskustele | Välja pole mõeldud oskusi, mida ametikirjelduses pole |

---

## Valideerimise hindamisskaala

Kasutage seda hindamisskaalat mitmeagendilise töövoo hostitud käitumise hindamiseks:

| # | Kriteeriumid | Läbimise tingimus | Läbitud? |
|---|----------|---------------|-------|
| 1 | **Funktsionaalne õigsus** | Agent vastab CV-le + ametikirjeldusele sobivusskoori ja lünkade analüüsiga | |
| 2 | **Skoorimise järjepidevus** | Sobivusskoor kasutab 100-punktist skaalat koos arvutuskäiguga | |
| 3 | **Lüngakaartide täielikkus** | Üks kaart iga puuduva oskuse kohta (pole kärbitud ega ühendatud) | |
| 4 | **MCP-tööriista integreerimine** | Lüngakaardid sisaldavad päris Microsoft Learn URL-e | |
| 5 | **Struktuuri järjepidevus** | Väljundi struktuur on kohaliku ja hostitud käivituse puhul sama | |
| 6 | **Reaktsiooniaeg** | Hostitud agent vastab täielikule hindamisele 2 minuti jooksul | |
| 7 | **Vigu pole** | Pole HTTP 500 vigu, aegumisi ega tühje vastuseid | |

> „Läbitud” tähendab, et kõik 7 kriteeriumi on täidetud kõigi 3 suitsutesti puhul vähemalt ühes mänguväljakus (VS Code'is või portaalis).

---

## Mänguväljaku probleemide tõrkeotsing

| Sümptom | Tõenäoline põhjus | Lahendus |
|---------|-------------|-----|
| Playground ei laadi | Konteineri olek ei ole `active` olek | Minge tagasi [Moodul 6](06-deploy-to-foundry.md), kontrollige juurutamise olekut. Oodake, kui `creating` |
| Agent tagastab tühja vastuse | Mudeli juurutuse nime mittevastavus | Kontrollige, kas `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` vastab teie juurutatud mudelile |
| Agent tagastab veateate | [RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) õigus puudub | Määrake roll **[Foundry User](https://aka.ms/foundry-ext-project-role)** (varem Azure AI User) projekti tasemel |
| Lüngakaartidel pole Microsoft Learn URL-e | MCP väljaminev liiklus on blokeeritud või MCP-server pole saadaval | Kontrollige, kas konteiner pääseb juurde `learn.microsoft.com`. Vaadake [Moodul 8](08-troubleshooting.md) |
| Ainult 1 lüngakaart (kärbitud) | GapAnalyzeri juhistest puudub plokk „CRITICAL” | Vaadake üle [Moodul 3, samm 2.4](03-configure-agents.md) |
| Sobivusskoor erineb kohalikust tulemusest väga palju | Juurutatud on teine mudel või teistsugused juhised | Võrrelge `agent.yaml` keskkonnamuutujaid kohalikega `.env`. Vajaduse korral juurutage uuesti |
| Portaalis kuvatakse „Agent not found” | Juurutamine on veel levimas või ebaõnnestus | Oodake 2 minutit ja värskendage. Kui agenti ikka ei leita, juurutage uuesti moodulist [Moodul 6](06-deploy-to-foundry.md) |

---

### Kontrollpunkt

- [ ] Testisin agenti VS Code Playgroundis – kõik 3 suitsutesti läbitud
- [ ] Testisin agenti [Foundry portaalis](https://ai.azure.com) Playgroundis – kõik 3 suitsutesti läbitud
- [ ] Vastused on struktuurilt kohaliku testimisega kooskõlas (sobivusskoor, lüngakaardid, teekond)
- [ ] Lüngakaartidel on Microsoft Learn URL-id (MCP-tööriist töötab hostitud keskkonnas)
- [ ] Üks lüngakaart iga puuduva oskuse kohta (kärpimata)
- [ ] Testimise ajal ei esinenud vigu ega aegumisi
- [ ] Valideerimise hindamisskaala täidetud (kõik 7 kriteeriumi läbitud)

---

**Eelmine:** [06 – juurutamine Foundrysse](06-deploy-to-foundry.md) · **Järgmine:** [08 – tõrkeotsing →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Lahtiütlus**:
See dokument on tõlgitud kasutades AI tõlketeenust [Co-op Translator](https://github.com/Azure/co-op-translator). Kuigi me püüdleme täpsuse poole, palun pange tähele, et automatiseeritud tõlgetes võib esineda vigu või ebatäpsusi. Originaaldokument selle emakeeles tuleks pidada autoriteetseks allikaks. Olulise teabe puhul soovitatakse kasutada professionaalset inimtõlget. Me ei vastuta selle tõlkega seotud eksimustest või valesti mõistmistest.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->