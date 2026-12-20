# Kaip vesti šį užsiėmimą

Ačiū, kad vedate šį užsiėmimą!

Prieš vesdami seminarą:

1. Perskaitykite visą šį dokumentą ir visą jame pateiktą medžiagą.
2. Peržiūrėkite užsiėmimo vedimo įrašą ir visą seminaro eigą paaiškinantį vaizdo įrašą.
3. Savarankiškai atlikite abu praktinius darbus nuo pradžios iki pabaigos **bent kartą** prieš renginį.
4. Patikrinkite savo Microsoft Foundry projektą, modelių diegimus ir kvotas.
5. Jei kas nors neaišku, susisiekite su prižiūrėtoju.

---

## Failų suvestinė

| Išteklius                      | Nuoroda                                                                             | Aprašymas                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Seminaro skaidrės           | [Seminaro skaidrės](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | Šio seminaro skaidrės su pranešėjo pastabomis ir įterptais demonstracinių versijų vaizdo įrašais        |
| Užsiėmimo vedimo įrašas    | _Pateiks prižiūrėtojas_                                               | Įvadinio seminaro ir skaidrių peržiūros įrašas                                              |
| Viso seminaro įrašas | _Pateiks prižiūrėtojas_                                               | Abiejų praktinių darbų įrašas iš dalyvio perspektyvos                              |
| Seminaro dokumentacija        | [Saugykla](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | Pirminio kodo saugykla, praktinių darbų README failai ir nuoseklūs moduliai                                       |
| Praktinis darbas 01 – vienas agentas         | [Praktinis darbas 01](../workshop/lab01-single-agent/README.md)                               | Praktinis darbas: sukurkite, išbandykite ir įdiekite *Paaiškink taip, lyg kalbėtum su vadovu* priglobtą agentą     |
| Praktinis darbas 02 – kelių agentų darbo eiga | [Praktinis darbas 02](../workshop/lab02-multi-agent/README.md)                                | Praktinis darbas: sukurkite 4 agentų *CV atitikties darbo vietai vertinimo* darbo eigą                     |
| 1 demonstracija: vadovų agentas             | [Praktinio darbo 01 agentas](../../../workshop/lab01-single-agent/agent)                                              | Praktinio darbo 01 demonstracija: techninį žargoną paverskite vadovams skirta santrauka                          |
| 2 demonstracija: CV atitikties darbo vietai vertinimo priemonė | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | Praktinio darbo 02 demonstracija: 4 agentų darbo eiga, vertinanti CV atitiktį darbui ir teikianti rekomendacijas     |

> **Pastaba vedėjams:** Skaidrių ir vaizdo įrašų nuorodos bus pridėtos, kai įrašai bus paskelbti. Iki tol parašykite prižiūrėtojui (žr. [Kontaktai](#contacts)) naujausios medžiagos.

---

## Pradžia

Šiame seminare kūrėjai mokomi kurti, išbandyti ir diegti DI agentus naudojant **Microsoft Foundry Agent Service** kaip **priglobtus agentus** vien iš VS Code, naudojant **Microsoft Foundry Toolkit** plėtinį.

Seminarą sudaro keli skyriai, įskaitant skaidres, **2 tiesiogines demonstracijas**, ir **2 praktinius darbus**.

### Trukmė

#### Visa programa (apie 2 val.)

| Laikas            | Aprašymas                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | Įžanga: priglobti agentai, Foundry Agent Service ir įrankių rinkinys         |
| 10:00 - 20:00   | Demonstracija: vadovų agentas nuo pradžios iki pabaigos                                     |
| 20:00 - 60:00   | Praktinis darbas 01 – vienas agentas (sukūrimas, vietinis testavimas, diegimas ir žaidimų aikštelė)     |
| 60:00 - 110:00  | Praktinis darbas 02 – kelių agentų darbo eiga (CV atitikties darbo vietai vertinimo priemonė)         |
| 110:00 - 120:00 | Apibendrinimas, klausimai ir atsakymai bei tolesnio mokymosi ištekliai                       |

#### Trumpa programa (apie 75 min.)

| Laikas          | Aprašymas                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | Įžanga ir apžvalga                                           |
| 10:00 - 20:00 | Demonstracija: vadovų agentas                                        |
| 20:00 - 70:00 | Tik praktinis darbas 01 (nurodykite dalyviams savarankiškai atlikti praktinį darbą 02)        |
| 70:00 - 75:00 | Apibendrinimas ir klausimai bei atsakymai                                              |

### Pasiruošimas

| Išteklius                       | Nuoroda                                                                                          | Aprašymas                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| Seminaro dokumentacija         | [Saugykla](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | Seminaro dokumentacija ir pirminis kodas                 |
| Praktinio darbo 01 instrukcijos            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | Praktinis darbas: vienas priglobtas agentas                 |
| Praktinio darbo 02 instrukcijos            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | Praktinis darbas: kelių agentų darbo eiga                |
| Būtinųjų sąlygų kontrolinis sąrašas        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | Reikalingi įrankiai, paskyros ir Azure prieiga        |
| Trumpas priglobtų agentų pradžios vadovas (azd) | [Sužinoti](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | Oficialus trumpas vadovas, kaip įdiegti priglobtą agentą naudojant `azd` |
| Priglobtų agentų pasiekiamumas regionuose | [Sužinoti](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | Palaikomi priglobtų agentų regionai (peržiūra)     |

### Reikalavimai vedėjui

Prieš vesdami užsiėmimą įsitikinkite, kad turite:

- Azure **prenumeratą** ir teises kurti išteklius (Išteklių grupės savininko arba bendraautorio teises).
- Prieigą prie **Microsoft Foundry projekto** regione, [kuriame palaikomi priglobti agentai](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Kvotą modeliui **gpt-4.1** (arba **gpt-4.1-mini**) savo Foundry projekte.
- Įdiegtus šiuos įrankius:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Microsoft Foundry Toolkit plėtinį](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (Pasirinktinai)
  - Python 3.12 arba naujesnę versiją

Bent kartą paleiskite [trumpą priglobtų agentų pradžios vadovą su `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) prieš užsiėmimą, kad turėtumėte patikrintą Foundry projektą, modelio diegimą ir Azure Container Registry, kuriuos galėtumėte nurodyti, jei dalyviui kiltų sunkumų.

---

## Skaidrių peržiūra

Skaidrių eiga atitinka praktinių darbų eigą. Siūlomos kalbėjimo gairės kiekvienam skyriui:

| Skyrius                     | Pagrindinė mintis                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| Pavadinimas ir darbotvarkė            | Pristatykite seminarą kaip kelią nuo *VS Code iki Foundry* neperjungiant portalo.                                |
| Kodėl priglobti agentai?          | Valdoma vykdymo aplinka, diegimas per ACR, su OpenAI suderinama `/responses` API, apribota Foundry projektais.        |
| Architektūros diagrama        | Aptarkite [README architektūros](../README.md#architecture): karkasą, Inspector, ACR ir Agent Service.   |
| Priglobto agento sandara   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` – ką daro kiekvienas failas.                              |
| Tiesioginė demonstracija: vadovų agentas  | Pereikite į VS Code ir paleiskite [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) demonstraciją nuo pradžios iki pabaigos (žr. [1 demonstraciją](#demo-1-executive-agent)). |
| Tiesioginė demonstracija: CV atitikties darbo vietai vertinimo priemonė | Pereikite į VS Code ir paleiskite [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) 4 agentų demonstraciją (žr. [2 demonstraciją](#demo-2-resume-to-job-fit-evaluator)). |
| Praktinio darbo 01 apžvalga                | Perduokite darbą dalyviams. Nurodykite [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| kelių agentų šablonus        | Nuoseklus vykdymas, lygiagretus vykdymas ir perdavimas – trumpa apžvalga prieš pradedant praktinį darbą 02.                                           |
| Praktinio darbo 02 apžvalga                | Perduokite darbą dalyviams. Nurodykite [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| Apibendrinimas ir ištekliai       | Tolesnio mokymosi nuorodos iš skyriaus [Papildomi ištekliai](#additional-resources) .                      |

---

## Demonstracijos

Programoje numatytos dvi tiesioginės demonstracijos. Kiekvienai skirkite po 10 minučių.

| Demonstracija | Praktinis darbas | Failai | Ką parodyti |
|------|-----|-------|--------------|
| Vadovų agentas | Praktinis darbas 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | Vienas priglobtas agentas; techninio žargono vertimas į vadovams skirtą santrauką |
| CV atitikties darbo vietai vertinimo priemonė | Praktinis darbas 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | 4 agentų orkestravimas; CV atitikties darbui įvertinimas ir rekomendacijos pateikimas |

### 1 demonstracija: vadovų agentas

Atskiras agentas, esantis [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). Naudokite tai kaip 10 minučių demonstraciją prieš praktinį darbą 01.

1. Atidarykite [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) ir aptarkite agento apibrėžtį (sistemos raginimą, modelį ir karkasą).
2. Paspauskite `F5` ir paleiskite **Agent Inspector** vietoje.
3. Įklijuokite pavyzdinį raginimą iš [README](../README.md#see-it-in-action) ir parodykite vadovams skirtą atsakymo santrauką.
4. Parodykite [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) ir [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) bei paaiškinkite diegimo artefaktus.
5. Pademonstruokite diegimo eigą (Docker atvaizdo kūrimą, ACR įkėlimą ir priglobto agento sukūrimą) nelaukdami, kol procesas bus baigtas.

### 2 demonstracija: CV atitikties darbo vietai vertinimo priemonė

4 agentų darbo eiga, esanti [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). Naudokite tai kaip 10 minučių demonstraciją prieš praktinį darbą 02.

1. Atidarykite [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) ir parodykite, kaip keturi agentai sujungiami į nuoseklų orkestravimą.
2. Paspauskite `F5` ir paleiskite **Agent Inspector** kelių agentų darbo eigai.
3. Į Inspector pokalbį įklijuokite trumpą darbo aprašymą ir pavyzdinį CV.
4. Aptarkite keturių agentų grandinę: CV analizatorių, darbo reikalavimų ištraukiklį, atitikties vertintuvą ir rekomendacijų rengėją.
5. Atkreipkite dėmesį, kaip kiekvieno poagento rezultatas tampa kito agento kontekstu, ir pabrėžkite perdavimo šabloną.
6. Parodykite [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) ir palyginkite su vieno agento atitikmeniu iš 1 demonstracijos.

---

## Užsiėmimo vedimo patarimai

- **Iš anksto nustatykite lūkesčius.** Priglobti agentai yra peržiūros versijos – iš anksto paminėkite regionų apribojimus ir kvotas, kad dalyviai nesusidurtų su netikėtumais praktinio darbo metu.
- **Pirmiausia paleiskite būtinųjų sąlygų užduotį.** Abiejuose praktiniuose darbuose pateikiama `Validate prerequisites` VS Code užduotis – paprašykite dalyvių ją paleisti prieš rašant kodą.
- **Palikite Agent Inspector matomą.** Dauguma „aha“ akimirkų nutinka, kai dalyviai pamato vietinį `/responses` užklausos ir atsakymo ciklą.
- **Turėkite atsarginį projektą.** Jei dalyvio Foundry projektas pasiekia kvotos ribą, diegimo etapui bendrinkite iš anksto parengtą projektą, kad visos grupės darbas nesustotų.
- **Suskirstykite dalyvius poromis.** Praktinį darbą 02 (su keliais agentais) atlikti gerokai lengviau, kai dalyviai gali su partneriu aptarti orkestravimą.
- **Naudokite dokumentacijos modulius kaip kontrolinius taškus.** Kiekvieno praktinio darbo `docs/` aplankas suskirstytas į numeruotus modulius – naudokite juos kaip natūralius sustojimo taškus.
- **Iš anksto atsisiųskite pagrindinį Docker atvaizdą** bendro naudojimo laboratorijos kompiuteriuose, kad išvengtumėte registro greičio apribojimų.

---

## Problemų sprendimas užsiėmimo metu

| Požymis                                      | Pirmiausia pabandykite                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector nepavyksta prijungti               | Patikrinkite, ar prievadas `8088` laisvas ir ar veikia `Run Agent HTTP Server` užduotis.               |
| Derintuvo nepavyksta prijungti                     | Patikrinkite, ar prievadas `5679` laisvas; jei `debugpy` jau naudojamas, paleiskite VS Code iš naujo.                           |
| `azd up` nepavyksta dėl autentifikavimo klaidos               | Paleiskite `az login` ir `azd auth login`, įsitikinkite, kad pasirinktas tinkamas nuomotojas.                              |
| Diegimas užstringa įkeliant į ACR                 | Patikrinkite, ar veikia Docker Desktop ir ar naudotojas turi `AcrPush` teises registre.                              |
| Modelis pateikia 404 klaidą / deployment-not-found     | Modelio diegimo pavadinimas faile `agent.yaml` turi sutapti su diegimu Foundry projekte.              |
| Priglobtas agentas užstringa ties `Provisioning`         | Patikrinkite, ar projekto regione [palaikomi priglobti agentai](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) ir ar yra kvota. |
| Žaidimų aikštelė pateikia 401 klaidą                       | Iš naujo autentifikuokite Foundry plėtinį VS Code veiksmų juostoje.                                     |

Išsamesnių nurodymų ieškokite kiekvieno praktinio darbo `08-troubleshooting.md` dokumentacijoje – nukreipkite dalyvius į ją:

- Praktinis darbas 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- Praktinis darbas 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## Šio užsiėmimo pritaikymas

Galite pritaikyti seminarą savo auditorijai. Dažniausi variantai:

- **Techninės auditorijos:** skirkite daugiau laiko `agent.yaml`, Docker ir ACR; sutrumpinkite žaidimų aikštelės demonstraciją.
- **Auditorijos, kuriose daug neprofesionalių kūrėjų:** naudokite Foundry plėtinio vartotojo sąsają karkasui kurti; sumažinkite CLI veiksmų skaičių.
- **60 minučių trukmės užsiėmimas:** veskite tik įžangą, demonstraciją ir praktinį darbą 01.
- **Tik praktiniams užsiėmimams skirtas (be skaidrių) formatas:** atidarykite abiejų laboratorinių darbų README failus ir naudokite juos kaip pagrindinį scenarijų.

Jei papildysite laboratorinius darbus, pateikite pakeitimus per PR, kad jais galėtų pasinaudoti ir kiti mokymų vedėjai.

---

## Papildomi ištekliai

- [Microsoft Foundry dokumentacija](https://learn.microsoft.com/azure/ai-foundry/)
- [Priglobtų agentų apžvalga](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Trumpasis vadovas: pirmojo priglobto agento diegimas (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Priglobto agento diegimas (instrukcija)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## Kontaktai

Jei turite klausimų apie šio užsiėmimo vedimą, sukurkite problemą [dirbtuvių saugykloje](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) ir pažymėkite prižiūrėtoją.

| Pareigos                | Vardas           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Prižiūrėtojas / kontaktinis asmuo| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Atsakomybės apribojimas**:
Šis dokumentas buvo išverstas naudojant dirbtinio intelekto vertimo paslaugą [Co-op Translator](https://github.com/Azure/co-op-translator). Nors siekiame tikslumo, prašome atkreipti dėmesį, kad automatiniai vertimai gali turėti klaidų ar netikslumų. Originalus dokumentas jo gimtąja kalba laikomas autoritetingu šaltiniu. Svarbiai informacijai rekomenduojama naudoti profesionalų žmogiškąjį vertimą. Mes neatsakome už jokius nesusipratimus ar neteisingą interpretaciją, kilusią naudojantis šiuo vertimu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->