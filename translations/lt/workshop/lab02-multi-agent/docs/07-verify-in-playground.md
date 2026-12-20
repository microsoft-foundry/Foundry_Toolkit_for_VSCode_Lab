# 7 modulis – tikrinimas „Playground“ aplinkoje

⏱️ ~10 min.

Šiame modulyje išbandysite įdiegtą kelių agentų darbo eigą „VS Code“ ir „Foundry Portal“ aplinkose ir patvirtinsite, kad agentas veikia taip pat, kaip atliekant vietinį bandymą.

---

## Kodėl verta išbandyti dar kartą po įdiegimo?

Priglobta aplinka keliais svarbiais aspektais skiriasi nuo vietinės:

| | Vietinė | Priglobta |
|--|-------|--------|
| **Tapatybė** | Jūsų asmeninė prisijungimo paskyra (`DefaultAzureCredential`) | Speciali kiekvieno agento „Entra“ tapatybė (automatiškai sukuriama diegiant) |
| **Galinis punktas** | `http://localhost:8088/responses` | „Foundry Agent Service“ valdoma URL |
| **Tinklas** | Jūsų įrenginys → „Azure OpenAI“ + MCP | „Azure“ magistralinis tinklas (mažesnė delsa) |

Čia pirmiausia paaiškėtų netinkamai sukonfigūruotas aplinkos kintamasis, RBAC problema arba užblokuotas išeinantis MCP iškvietimas.

---

## A parinktis: bandymas „VS Code Playground“ aplinkoje (rekomenduojama pradėti čia)

### 1 veiksmas: pereikite prie priglobto agento

1. Spustelėkite **„Foundry Toolkit“** piktogramą veiksmų juostoje.
2. Skiltyje **„My Resources“**, spustelėkite **„Agents“** po savo projektu pasirinkite skirtuką **„Hosted Agent“** tada spustelėkite savo agentą.

![Priglobto agento „Playground“ atidaryta skirtuke „Details“; skiltyje „Deployment Details“ rodoma, kad agento būsena yra „Running“](../../../../../translated_images/lt/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### 2 veiksmas: patikrinkite būseną

1. Atidaroma **priglobto agento „Playground“** skirtuke **„Details“** .
2. Patikrinkite, ar skiltyje **„Deployment Details“** → **būsena** yra **aktyvi** („VS Code“ gali rodyti „Running“ arba „Started“ – abu variantai reiškia, kad agentas parengtas).

### 3 veiksmas: atidarykite „Playground“

1. Spustelėkite skirtuką **„Playground“** .
2. Pokalbio langas atidaromas „VS Code“ skirtuke.

### 4 veiksmas: atlikite trumpuosius bandymus

Atlikite tris toliau pateiktus trumpuosius bandymus – 1-ajame bandyme pakartotinai naudojama užklausa iš [5 modulio](05-test-locally.md). Įveskite kiekvieną pranešimą į „Playground“ įvesties lauką ir paspauskite **„Send“** (arba **„Enter“.**).

#### 1 bandymas – visas gyvenimo aprašymas + darbo aprašymas (standartinė eiga)

Įklijuokite viso gyvenimo aprašymo + darbo aprašymo užklausą iš 5 modulio, 1 bandymo (Jane Doe + „Senior Cloud Engineer“ įmonėje „Contoso Ltd“).

**Tikėtinas rezultatas:**
- Tinkamumo balas su skaičiavimo paaiškinimu (100 balų skalė)
- atitinkamų įgūdžių skiltis
- trūkstamų įgūdžių skiltis
- **po vieną spragų kortelę kiekvienam trūkstamam įgūdžiui** su „Microsoft Learn“ URL
- mokymosi planas su tvarkaraščiu

#### 2 bandymas – trumpas patikrinimas (minimalūs įvesties duomenys)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Tikėtinas rezultatas:**
- žemesnis tinkamumo balas (< 40)
- sąžiningas įvertinimas su etapais suskirstytu mokymosi planu
- kelios spragų kortelės (AWS, Kubernetes, Terraform, CI/CD, patirties trūkumas)

#### 3 bandymas – labai tinkamas kandidatas

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Tikėtinas rezultatas:**
- aukštas tinkamumo balas (≥ 80)
- dėmesys pasirengimui pokalbiui ir žinių tobulinimui
- nedaug spragų kortelių arba jų nėra
- trumpas pasirengimui skirtas tvarkaraštis

### 5 veiksmas: palyginkite su vietiniais rezultatais

Atidarykite pastabas arba naršyklės skirtuką iš 5 modulio, kuriame išsaugojote vietinius atsakymus. Kiekvienam bandymui patikrinkite:

- Ar atsakymo **struktūra tokia pati** (tinkamumo balas, spragų kortelės, planas)?
- Ar taikoma **ta pati vertinimo sistema** (100 balų išskaidymas)?
- Ar **„Microsoft Learn“ URL** vis dar pateikiami spragų kortelėse?
- Ar pateikiama **po vieną spragų kortelę kiekvienam trūkstamam įgūdžiui** (ir ji nesutrumpinta)?

> **Nedideli formuluočių skirtumai yra normalu** – modelio rezultatai nėra deterministiniai. Daugiausia dėmesio skirkite struktūrai, vertinimo nuoseklumui ir MCP įrankių naudojimui.

---

## B parinktis: bandymas „Foundry Portal“ aplinkoje

„Foundry Portal“ [„Foundry Portal“](https://ai.azure.com) suteikia žiniatinklio „Playground“ aplinką, kurią patogu naudoti bendrinant su komandos nariais ar suinteresuotosiomis šalimis.

### 1 veiksmas: atidarykite „Foundry Portal“

1. Atidarykite naršyklę ir eikite į [https://ai.azure.com](https://ai.azure.com).
2. Prisijunkite naudodami tą pačią „Azure“ paskyrą, kurią naudojote viso praktinio užsiėmimo metu.

### 2 veiksmas: pereikite prie savo projekto

1. Pagrindiniame puslapyje ieškokite skilties **„Recent projects“** kairiojoje šoninėje juostoje.
2. Spustelėkite savo projekto pavadinimą (pvz., `workshop-agents`).
3. Jei jo nematote, spustelėkite **„All projects“** ir atlikite paiešką.

### 3 veiksmas: raskite įdiegtą agentą

1. Kairiajame projekto naršymo skydelyje spustelėkite **„Build“** → **„Agents“** (arba ieškokite skilties **„Agents“** .).
2. Turėtumėte matyti agentų sąrašą. Raskite įdiegtą agentą (pvz., `PersonalCareerCopilot`).
3. Spustelėkite agento pavadinimą, kad atidarytumėte jo išsamios informacijos puslapį.

### 4 veiksmas: atidarykite „Playground“

1. Agento puslapis atidaromas skirtuke **„Playground“** . Jei pasirinktas kitas skirtukas, spustelėkite **„Playground“**.
2. Patikrinkite, ar viršuje dešinėje esančiame **„Version“** parinkiklyje rodoma ką tik įdiegta versija.
3. Atidaroma pokalbio sąsaja.

### 5 veiksmas: atlikite tuos pačius trumpuosius bandymus

Pakartokite visus 3 bandymus, aprašytus aukščiau esančiame „VS Code Playground“ skyriuje. Palyginkite kiekvieną atsakymą su vietiniais rezultatais iš (5 modulio) ir „VS Code Playground“ rezultatais iš (A parinkties).

---

## Specialus kelių agentų tikrinimas

Be pagrindinio funkcionalumo, patikrinkite ir šias konkrečias kelių agentų veikimo ypatybes:

### MCP įrankių vykdymas

| Tikrinimas | Kaip patikrinti | Sėkmės sąlyga |
|-------|---------------|----------------|
| MCP iškvietimai sėkmingi | Spragų kortelėse yra `learn.microsoft.com` URL | tikri URL, o ne atsarginiai pranešimai |
| Keli MCP iškvietimai | Kiekviena didelio/arba vidutinio prioriteto spraga turi išteklių | ne tik pirmoji spragų kortelė |
| Veikia MCP atsarginis variantas | Jei trūksta URL, patikrinkite, ar pateikiamas atsarginis tekstas | Agentas vis tiek pateikia spragų korteles (su URL arba be jų) |

### Agentų koordinavimas

| Tikrinimas | Kaip patikrinti | Sėkmės sąlyga |
|-------|---------------|----------------|
| Veikė visi 4 agentai | Išvestyje yra TINKAMUMO BALAS ir spragų kortelės | Balą pateikia „MatchingAgent“, korteles – „GapAnalyzer“ |
| Nuoseklus vykdymas | Atsakymo laikas pagrįstas (< 2 min.) | Jei > 3 min., patikrinkite, ar terminalo žurnale nėra klaidų |
| Duomenų srauto vientisumas | Spragų kortelėse nurodomi įgūdžiai iš atitikties ataskaitos | Nėra išgalvotų įgūdžių, kurių nėra darbo aprašyme |

---

## Vertinimo kriterijai

Naudokite šiuos kriterijus priglobtos kelių agentų darbo eigos veikimui įvertinti:

| # | Kriterijus | Sėkmės sąlyga | Atitinka? |
|---|----------|---------------|-------|
| 1 | **Funkcinis teisingumas** | Agentas, gavęs gyvenimo aprašymą ir darbo aprašymą, pateikia tinkamumo balą ir spragų analizę | |
| 2 | **Vertinimo nuoseklumas** | Tinkamumo balas apskaičiuojamas pagal 100 balų skalę, pateikiant skaičiavimo išskaidymą | |
| 3 | **Spragų kortelių išsamumas** | Po vieną kortelę kiekvienam trūkstamam įgūdžiui (kortelės nesutrumpintos ir nesujungtos) | |
| 4 | **MCP įrankių integravimas** | Spragų kortelėse yra tikri „Microsoft Learn“ URL | |
| 5 | **Struktūros nuoseklumas** | Vietinių ir priglobtų vykdymų išvesties struktūra sutampa | |
| 6 | **Atsakymo laikas** | Priglobtas agentas visą įvertinimą pateikia per 2 minutes | |
| 7 | **Klaidų nėra** | Nėra HTTP 500 klaidų, skirtųjų laikų viršijimo ar tuščių atsakymų | |

> „Atitinka“ reiškia, kad visi 7 kriterijai įvykdyti atliekant visus 3 trumpuosius bandymus bent vienoje „Playground“ aplinkoje („VS Code“ arba „Portal“).

---

## „Playground“ trikčių šalinimas

| Požymis | Tikėtina priežastis | Sprendimas |
|---------|-------------|-----|
| „Playground“ neįkeliama | Konteinerio būsena nėra `active` būsena | Grįžkite į [6 modulį](06-deploy-to-foundry.md), patikrinkite diegimo būseną. Palaukite, jei `creating` |
| Agentas pateikia tuščią atsakymą | Modelio diegimo pavadinimas nesutampa | Patikrinkite, ar `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` sutampa su įdiegtu modeliu |
| Agentas pateikia klaidos pranešimą | [RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) trūksta teisių | Priskirkite vaidmenį **[„Foundry User“](https://aka.ms/foundry-ext-project-role)** (anksčiau vadintas „Azure AI User“) projekto aprėpties lygiu |
| Spragų kortelėse nėra „Microsoft Learn“ URL | Užblokuotas išeinantis MCP ryšys arba MCP serveris nepasiekiamas | Patikrinkite, ar konteineris gali pasiekti `learn.microsoft.com`. Žr. [8 modulį](08-troubleshooting.md) |
| Pateikiama tik 1 spragų kortelė (kortelė sutrumpinta) | „GapAnalyzer“ instrukcijose trūksta bloko „CRITICAL“ | Peržiūrėkite [3 modulio 2.4 veiksmą](03-configure-agents.md) |
| Tinkamumo balas labai skiriasi nuo vietinio | Įdiegtas kitas modelis arba instrukcijos | Palyginkite `agent.yaml` aplinkos kintamuosius su vietiniais `.env`. Jei reikia, įdiekite iš naujo |
| „Portal“ rodoma „Agent not found“ | Diegimas vis dar platinamas arba nepavyko | Palaukite 2 minutes ir atnaujinkite puslapį. Jei agento vis dar nėra, įdiekite iš naujo iš [6 modulio](06-deploy-to-foundry.md) |

---

### Kontrolinis punktas

- [ ] Išbandėte agentą „VS Code Playground“ aplinkoje – visi 3 trumpieji bandymai sėkmingi
- [ ] Išbandėte agentą aplinkoje [„Foundry Portal“](https://ai.azure.com) „Playground“ – visi 3 trumpieji bandymai sėkmingi
- [ ] Atsakymų struktūra atitinka vietinių bandymų rezultatus (tinkamumo balas, spragų kortelės, planas)
- [ ] Spragų kortelėse yra „Microsoft Learn“ URL (MCP įrankis veikia priglobtoje aplinkoje)
- [ ] Po vieną spragų kortelę kiekvienam trūkstamam įgūdžiui (kortelės nesutrumpintos)
- [ ] Bandymo metu nebuvo klaidų ar skirtųjų laikų viršijimo
- [ ] Užpildėte vertinimo kriterijus (atitinka visi 7 kriterijai)

---

**Ankstesnis:** [06 – Diegimas į „Foundry“](06-deploy-to-foundry.md) · **Kitas:** [08 – Trikčių šalinimas →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Atsakomybės apribojimas**:
Šis dokumentas buvo išverstas naudojant dirbtinio intelekto vertimo paslaugą [Co-op Translator](https://github.com/Azure/co-op-translator). Nors siekiame tikslumo, prašome atkreipti dėmesį, kad automatiniai vertimai gali turėti klaidų ar netikslumų. Originalus dokumentas jo gimtąja kalba laikomas autoritetingu šaltiniu. Svarbiai informacijai rekomenduojama naudoti profesionalų žmogiškąjį vertimą. Mes neatsakome už jokius nesusipratimus ar neteisingą interpretaciją, kilusią naudojantis šiuo vertimu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->