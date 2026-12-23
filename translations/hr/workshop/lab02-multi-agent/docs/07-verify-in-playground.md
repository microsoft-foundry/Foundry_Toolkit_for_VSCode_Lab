# Modul 7 – Provjera u Playgroundu

⏱️ ~10 min

U ovom modulu testirat ćete implementirani tijek rada s više agenata u VS Codeu i Foundry Portalu te potvrditi da se agent ponaša jednako kao pri lokalnom testiranju.

---

## Zašto ponovno testirati nakon implementacije?

Okruženje u oblaku razlikuje se od lokalnog okruženja u nekoliko važnih stvari:

| | Lokalno | U oblaku |
|--|-------|--------|
| **Identitet** | Vaša osobna prijava (`DefaultAzureCredential`) | Namjenski identitet Entra za svakog agenta (automatski dodijeljen tijekom implementacije) |
| **Krajnja točka** | `http://localhost:8088/responses` | URL kojim upravlja Foundry Agent Service |
| **Mreža** | Vaše računalo → Azure OpenAI + MCP | Azureova okosnica (manja latencija) |

Pogrešno konfigurirana varijabla okruženja, problem s RBAC-om ili blokirani odlazni poziv MCP-a ovdje bi se najprije pokazali.

---

## Opcija A: Testiranje u VS Code Playgroundu (preporučeno kao prvi korak)

### 1. korak: Otvorite svoj hostirani agent

1. Kliknite ikonu **Foundry Toolkit** na traci aktivnosti.
2. U odjeljku **My Resources**, kliknite **Agents** u sklopu svog projekta odaberite karticu **Hosted Agent** pa kliknite svojeg agenta.

![Playground hostiranog agenta otvoren je na kartici Details, a u odjeljku Deployment Details status agenta prikazan je kao Running](../../../../../translated_images/hr/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### 2. korak: Provjerite status

1. Otvara se **Playground hostiranog agenta** na kartici **Details** .
2. Provjerite prikazuje li **Deployment Details** → **Status** kao **aktivan** (VS Code može prikazivati „Running” ili „Started” – oboje označava isto stanje spremnosti).

### 3. korak: Otvorite Playground

1. Kliknite karticu **Playground** .
2. Prozor za čavrljanje otvara se na kartici u VS Codeu.

### 4. korak: Pokrenite testove osnovne funkcionalnosti

Pokrenite tri testa u nastavku – Test 1 ponovno koristi upit iz [Modula 5](05-test-locally.md). Upišite svaku poruku u polje za unos u Playgroundu i pritisnite **Send** (ili **Enter**).

#### Test 1 – Cijeli životopis + JD (standardni tijek)

Zalijepite cijeli upit za životopis + JD iz Modula 5, Test 1 (Jane Doe + Senior Cloud Engineer u Contoso Ltd).

**Očekivano:**
- Ocjena podudaranja s razradom izračuna (ljestvica od 100 bodova)
- Odjeljak Matched Skills
- Odjeljak Missing Skills
- **Jedna kartica nedostatka za svaku vještinu koja nedostaje** s URL-ovima za Microsoft Learn
- Plan učenja s vremenskim okvirom

#### Test 2 – Kratki brzi test (minimalni unos)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Očekivano:**
- Niža ocjena podudaranja (< 40)
- Iskrena procjena sa strukturiranim putem učenja
- Više kartica nedostataka (AWS, Kubernetes, Terraform, CI/CD, nedostatak iskustva)

#### Test 3 – Kandidat s visokom podudarnošću

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Očekivano:**
- Visoka ocjena podudaranja (≥ 80)
- Usredotočenost na spremnost za razgovor i usavršavanje
- Malo kartica nedostataka ili nijedna
- Kratak vremenski okvir usmjeren na pripremu

### 5. korak: Usporedite s lokalnim rezultatima

Otvorite bilješke ili karticu preglednika iz Modula 5 u koju ste spremili lokalne odgovore. Za svaki test provjerite:

- Ima li odgovor **istu strukturu** (ocjenu podudaranja, kartice nedostataka i plan)?
- Slijedi li **istu rubriku za bodovanje** (razradu na ljestvici od 100 bodova)?
- Jesu li **URL-ovi za Microsoft Learn** i dalje prisutni na karticama nedostataka?
- Postoji li **jedna kartica nedostatka za svaku vještinu koja nedostaje** (bez skraćivanja?)?

> **Manje razlike u formulaciji su uobičajene** – model nije deterministički. Usredotočite se na strukturu, dosljednost bodovanja i korištenje MCP alata.

---

## Opcija B: Testiranje u Foundry Portalu

U [Foundry Portalu](https://ai.azure.com) dostupan je web-preglednik koji je koristan za dijeljenje s kolegama ili dionicima.

### 1. korak: Otvorite Foundry Portal

1. Otvorite preglednik i idite na [https://ai.azure.com](https://ai.azure.com).
2. Prijavite se istim Azure računom koji ste koristili tijekom radionice.

### 2. korak: Otvorite svoj projekt

1. Na početnoj stranici potražite odjeljak **Recent projects** na lijevoj bočnoj traci.
2. Kliknite naziv svojeg projekta (npr. `workshop-agents`).
3. Ako ga ne vidite, kliknite **All projects** i potražite ga.

### 3. korak: Pronađite implementiranog agenta

1. U lijevoj navigaciji projekta kliknite **Build** → **Agents** (ili potražite odjeljak **Agents** .).
2. Trebali biste vidjeti popis agenata. Pronađite svojeg implementiranog agenta (npr. `PersonalCareerCopilot`).
3. Kliknite naziv agenta da biste otvorili njegovu stranicu s pojedinostima.

### 4. korak: Otvorite Playground

1. Stranica agenta otvara se na kartici **Playground** . Ako je odabrana neka druga kartica, kliknite **Playground**.
2. Provjerite prikazuje li izbornik **Version** u gornjem desnom kutu verziju koju ste upravo implementirali.
3. Otvara se sučelje za čavrljanje.

### 5. korak: Pokrenite iste testove osnovne funkcionalnosti

Ponovite sva 3 testa iz prethodnog odjeljka VS Code Playground. Usporedite svaki odgovor s lokalnim rezultatima (Modula 5) i rezultatima iz VS Code Playgrounda (iz prethodne opcije A).

---

## Provjera specifična za agente s više agenata

Osim osnovne ispravnosti, provjerite i sljedeća ponašanja specifična za agente s više agenata:

### Izvršavanje MCP alata

| Provjera | Kako provjeriti | Uvjet prolaska |
|-------|---------------|----------------|
| MCP pozivi uspješni | Kartice nedostataka sadrže `learn.microsoft.com` URL-ove | Stvarni URL-ovi, a ne zamjenske poruke |
| Više MCP poziva | Svaki nedostatak visokog/ili srednjeg prioriteta ima resurse | Ne samo prva kartica nedostatka |
| MCP zamjenski postupak funkcionira | Ako URL-ovi nedostaju, provjerite postoji li zamjenski tekst | Agent i dalje stvara kartice nedostataka (s URL-ovima ili bez njih) |

### Koordinacija agenata

| Provjera | Kako provjeriti | Uvjet prolaska |
|-------|---------------|----------------|
| Pokrenuta su sva 4 agenta | Izlaz sadrži ocjenu podudaranja I kartice nedostataka | Ocjenu dobiva od MatchingAgent, a kartice od GapAnalyzer |
| Sekvencijalno izvršavanje | Vrijeme odziva je razumno (< 2 min) | Ako traje > 3 min, provjerite ima li pogrešaka u zapisniku terminala |
| Cjelovitost protoka podataka | Kartice nedostataka upućuju na vještine iz izvješća o podudaranju | Nema izmišljenih vještina koje nisu navedene u JD-u |

---

## Rubrika za provjeru valjanosti

Ovom rubrikom procijenite ponašanje implementiranog tijeka rada s više agenata:

| # | Kriterij | Uvjet prolaska | Prolaz? |
|---|----------|---------------|-------|
| 1 | **Funkcionalna ispravnost** | Agent odgovara na životopis + JD ocjenom podudaranja i analizom nedostataka | |
| 2 | **Dosljednost bodovanja** | Ocjena podudaranja koristi ljestvicu od 100 bodova s razradom izračuna | |
| 3 | **Potpunost kartica nedostataka** | Jedna kartica za svaku vještinu koja nedostaje (bez skraćivanja ili objedinjavanja) | |
| 4 | **Integracija MCP alata** | Kartice nedostataka sadrže stvarne URL-ove za Microsoft Learn | |
| 5 | **Strukturna dosljednost** | Struktura izlaza podudara se u lokalnim i hostiranim pokretanjima | |
| 6 | **Vrijeme odziva** | Hostirani agent odgovara u roku od 2 minute za potpunu procjenu | |
| 7 | **Nema pogrešaka** | Nema HTTP pogrešaka 500, vremenskih ograničenja ni praznih odgovora | |

> „Prolaz” znači da su zadovoljena sva 7 kriterija za sva 3 testa osnovne funkcionalnosti u barem jednom okruženju Playground (VS Code ili Portal).

---

## Otklanjanje poteškoća s Playgroundom

| Simptom | Vjerojatan uzrok | Rješenje |
|---------|-------------|-----|
| Playground se ne učitava | Spremnik nije u stanju `active` stanja | Vratite se na [Modul 6](06-deploy-to-foundry.md), provjerite status implementacije. Pričekajte ako je `creating` |
| Agent vraća prazan odgovor | Naziv implementacije modela ne podudara se | Provjerite `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` podudara li se s implementiranim modelom |
| Agent vraća poruku o pogrešci | [Nedostaje dopuštenje](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) RBAC | Dodijelite ulogu **[Foundry User](https://aka.ms/foundry-ext-project-role)** (prije se zvala Azure AI User) na razini projekta |
| Na karticama nedostataka nema URL-ova za Microsoft Learn | Odlazni MCP promet je blokiran ili MCP poslužitelj nije dostupan | Provjerite može li spremnik pristupiti `learn.microsoft.com`. Pogledajte [Modul 8](08-troubleshooting.md) |
| Samo 1 kartica nedostatka (skraćena) | U uputama za GapAnalyzer nedostaje blok „CRITICAL” | Pogledajte [Modul 3, korak 2.4](03-configure-agents.md) |
| Ocjena podudaranja znatno se razlikuje od lokalne | Implementiran je drugi model ili druge upute | Usporedite `agent.yaml` varijable okruženja s lokalnima `.env`. Po potrebi ponovno implementirajte |
| U Portalu se prikazuje „Agent not found” | Implementacija se još propagira ili nije uspjela | Pričekajte 2 minute pa osvježite. Ako se i dalje ne prikazuje, ponovno implementirajte iz [Modula 6](06-deploy-to-foundry.md) |

---

### Kontrolna točka

- [ ] Testirali ste agenta u VS Code Playgroundu – sva 3 testa osnovne funkcionalnosti prošla su
- [ ] Testirali ste agenta u [Foundry Portalu](https://ai.azure.com) Playground – sva 3 testa osnovne funkcionalnosti prošla su
- [ ] Odgovori su strukturno dosljedni lokalnim rezultatima (ocjena podudaranja, kartice nedostataka, plan)
- [ ] Na karticama nedostataka prisutni su URL-ovi za Microsoft Learn (MCP alat radi u hostiranom okruženju)
- [ ] Jedna kartica nedostatka za svaku vještinu koja nedostaje (bez skraćivanja)
- [ ] Tijekom testiranja nije bilo pogrešaka ni vremenskih ograničenja
- [ ] Dovršili ste rubriku za provjeru valjanosti (svih 7 kriterija je zadovoljeno)

---

**Prethodno:** [06 – Implementacija u Foundry](06-deploy-to-foundry.md) · **Sljedeće:** [08 – Otklanjanje poteškoća →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Napomena**:
Ovaj dokument je preveden korištenjem AI prevoditeljskog servisa [Co-op Translator](https://github.com/Azure/co-op-translator). Iako težimo točnosti, imajte na umu da automatski prijevodi mogu sadržavati greške ili netočnosti. Izvorni dokument na izvornom jeziku treba smatrati autoritativnim izvorom. Za važne informacije preporuča se profesionalni ljudski prijevod. Nismo odgovorni za bilo kakva nesporazumevanja ili pogrešne interpretacije koje proizlaze iz korištenja ovog prijevoda.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->