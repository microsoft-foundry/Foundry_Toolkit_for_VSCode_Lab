# Az alkalom megtartása

Köszönjük, hogy megtartod ezt az alkalmat!

A workshop megtartása előtt kérjük&#58;

1. Olvasd végig ezt a dokumentumot és az összes mellékelt anyagot&#46;
2. Nézd meg az alkalom megtartásáról készült felvételt és a workshop teljes, lépésről lépésre végigvezető bemutatóját&#46;
3. Végezd el mindkét gyakorlati labort elejétől a végéig a saját gépeden **legalább egyszer** az esemény előtt&#46;
4. Ellenőrizd a Microsoft Foundry&#45;projektet, a modelltelepítéseket és a kvótákat&#46;
5. Ha bármi nem egyértelmű, fordulj a karbantartóhoz&#46;

---

## Fájlok összefoglalása

| Erőforrás                      | Hivatkozás                                                                             | Leírás                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Workshop&#45;diák           | [Workshop&#45;diák](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | A workshop bemutatódiái előadói jegyzetekkel és beágyazott demóvideókkal        |
| Az alkalom megtartásáról készült felvétel    | _A karbantartó biztosítja_                                               | A workshop bevezetőjének és a diák bemutatásának felvétele                                              |
| A workshop teljes bemutatójának felvétele | _A karbantartó biztosítja_                                               | Mindkét labor teljes felvétele egy résztvevő szemszögéből                              |
| Workshopdokumentáció        | [Adattár](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | Forrásadattár, laborok README&#45;fájljai, lépésenkénti modulok                                       |
| 1&#46; labor – egyetlen ügynök         | [1&#46; labor](../workshop/lab01-single-agent/README.md)                               | Gyakorlati labor&#58; az alábbi ügynök létrehozása, tesztelése és üzembe helyezése&#58; *Magyarázd el úgy, mintha vezető lennék* üzemeltetett ügynök     |
| 2&#46; labor – többügynökös munkafolyamat | [2&#46; labor](../workshop/lab02-multi-agent/README.md)                                | Gyakorlati labor&#58; a négyügynökös *Önéletrajz és állás megfelelőségét értékelő* munkafolyamat létrehozása                     |
| 1&#46; demó&#58; vezetői ügynök             | [Lab01&#45;ügynök](../../../workshop/lab01-single-agent/agent)                                              | 1&#46; labor demója&#58; a szakzsargon átalakítása vezetői összefoglalóvá                          |
| 2&#46; demó&#58; önéletrajz és állás megfelelőségét értékelő | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | 2&#46; labor demója&#58; négyügynökös munkafolyamat, amely pontozza az önéletrajz és az állás megfelelőségét, majd javaslatokat készít     |

> **Megjegyzés az oktatóknak:** A diák és videók hivatkozásai a felvételek közzététele után kerülnek ide&#46; Addig írj a karbantartónak (lásd [Kapcsolatok](#contacts)) a legfrissebb anyagokért&#46;

---

## Kezdés

A workshopon a fejlesztők megtanulják, hogyan hozhatnak létre, tesztelhetnek és helyezhetnek üzembe MI&#45;ügynököket a következőn&#58; **Microsoft Foundry Agent Service** , mégpedig **üzemeltetett ügynökökként** teljes egészében a VS Code&#45;ból, a **Microsoft Foundry Toolkit** bővítmény használatával&#46;

A workshop több részből áll, többek között diákból, **2 élő demóból**, és **2 gyakorlati laborból**.

### Időbeosztás

#### Teljes program (körülbelül 2 óra)

| Idő            | Leírás                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | Bevezetés&#58; üzemeltetett ügynökök, Foundry Agent Service és az eszközkészlet         |
| 10:00 - 20:00   | Demó&#58; a vezetői ügynök teljes bemutatása                                     |
| 20:00 - 60:00   | 1&#46; labor – egyetlen ügynök (létrehozás, helyi tesztelés, üzembe helyezés, játszótér)     |
| 60:00 - 110:00  | 2&#46; labor – többügynökös munkafolyamat (Önéletrajz és állás megfelelőségét értékelő)         |
| 110:00 - 120:00 | Összefoglalás, kérdések és válaszok, valamint a további tanulást segítő források                       |

#### Rövid program (körülbelül 75 perc)

| Idő          | Leírás                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | Bevezetés és áttekintés                                           |
| 10:00 - 20:00 | Demó&#58; vezetői ügynök                                        |
| 20:00 - 70:00 | Csak az 1&#46; labor (a 2&#46; laborra irányítsd a résztvevőket önállóan elvégezhető anyagként)        |
| 70:00 - 75:00 | Összefoglalás és kérdések                                              |

### Felkészülés

| Erőforrás                       | Hivatkozás                                                                                          | Leírás                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| Workshopdokumentáció         | [Adattár](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | Workshopdokumentáció és forráskód                 |
| Az 1&#46; labor útmutatója            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | Gyakorlati labor&#58; egyetlen üzemeltetett ügynök                 |
| A 2&#46; labor útmutatója            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | Gyakorlati labor&#58; többügynökös munkafolyamat                |
| Előfeltételek ellenőrzőlistája        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | Szükséges eszközök, fiókok és Azure&#45;hozzáférés        |
| Gyors útmutató az üzemeltetett ügynökökhöz (azd) | [Learn](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | Hivatalos gyors útmutató üzemeltetett ügynök üzembe helyezéséhez a következővel&#58; `azd` |
| Az üzemeltetett ügynökök régiós elérhetősége | [Learn](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | Az üzemeltetett ügynökök által támogatott régiók (előzetes verzió)     |

### Az oktató előfeltételei

A foglalkozás megtartása előtt győződj meg arról, hogy rendelkezel a következőkkel&#58;

- Egy **Azure&#45;előfizetés** erőforrások létrehozására jogosító engedéllyel (Tulajdonosi vagy közreműködői jogosultság egy erőforráscsoporton).
- Hozzáférés egy **Microsoft Foundry&#45;projekthez** egy olyan [régióban, amely támogatja az üzemeltetett ügynököket](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Kvóta a következő modellhez&#58; **gpt-4.1** (vagy **gpt-4.1-mini**) a Foundry&#45;projektedben&#46;
- A következő telepített eszközök&#58;
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Microsoft Foundry Toolkit bővítmény](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (Nem kötelező)
  - Python 3&#46;12 vagy újabb

Futtasd le a [Üzemeltetett ügynökök gyors útmutatóját a következővel&#58; `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) legalább egyszer a foglalkozás előtt, hogy legyen egy kipróbált Foundry&#45;projekted, modelltelepítésed és Azure Container Registry&#45;d, amelyekre hivatkozhatsz, ha valamelyik résztvevő elakad&#46;

---

## A diák bemutatása

A diasor a laborokkal megegyező menetet követ&#46; Javasolt mondanivaló az egyes részekhez&#58;

| Rész                     | Fő üzenet                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| Cím és napirend            | Mutasd be a workshopot úgy, mint egy *VS Code&#45;tól a Foundry&#45;ig vezető utat* amelyhez nem kell váltogatni a portálok között&#46;                                |
| Miért üzemeltetett ügynökök?          | Felügyelt futtatókörnyezet, ACR&#45;alapú üzembe helyezés, OpenAI&#45;kompatibilis `/responses` API, Foundry&#45;projektekre korlátozva&#46;        |
| Architekturális ábra        | Mutasd be a [README architektúráját](../README.md#architecture)&#58; váz létrehozása, Inspector, ACR, Agent Service&#46;   |
| Az üzemeltetett ügynök felépítése   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` – az egyes fájlok szerepe&#46;                              |
| Élő demó&#58; vezetői ügynök  | Válts át a VS Code&#45;ra, és futtasd végig a [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) demót (lásd&#58; [1&#46; demó](#demo-1-executive-agent)). |
| Élő demó&#58; önéletrajz és állás megfelelőségét értékelő | Válts át a VS Code&#45;ra, és futtasd végig a [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) négyügynökös demót (lásd&#58; [2&#46; demó](#demo-2-resume-to-job-fit-evaluator)). |
| Az 1&#46; labor bemutatása                | Add át a feladatot a résztvevőknek&#46; Irányítsd őket a [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| többügynökös mintákhoz        | Szekvenciális vagy párhuzamos működés, illetve átadás – tekintsétek át a 2&#46; labor előtt&#46;                                           |
| A 2&#46; labor bemutatása                | Add át a feladatot a résztvevőknek&#46; Irányítsd őket a [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| Összefoglalás és források       | A további tanulást segítő hivatkozások a [További források](#additional-resources) részben találhatók&#46;                      |

---

## Demók

A foglalkozás két élő demót tartalmaz&#46; Szánj mindkettőre 10 percet&#46;

| Demó | Labor | Fájlok | Bemutatandó |
|------|-----|-------|--------------|
| Vezetői ügynök | 1&#46; labor | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | Egyetlen üzemeltetett ügynök; a szakzsargon átalakítása vezetői összefoglalóvá |
| Önéletrajz és állás megfelelőségét értékelő | 2&#46; labor | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | Négyügynökös vezénylés; az önéletrajz és az állás megfelelőségének pontozása, majd javaslat készítése |

### 1&#46; demó&#58; vezetői ügynök

Önálló ügynök a következőben&#58; [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent)&#46; Ezt használd 10 perces demóként az 1&#46; labor előtt&#46;

1. Nyisd meg a következőt&#58; [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) és mutasd be az ügynök definícióját (rendszerutasítás, modell, keretrendszer).
2. Nyomd meg a `F5` gombot az **Agent Inspector** helyi elindításához&#46;
3. Illeszd be a mintautasítást a [README&#45;fájlból](../README.md#see-it-in-action) és mutasd be a vezetői összefoglaló válaszát&#46;
4. Mutasd meg a következőket&#58; [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) és [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) az üzembe helyezési összetevők bemutatásához&#46;
5. Mutasd be az üzembe helyezési folyamatot (Docker&#45;build, feltöltés az ACR&#45;be, üzemeltetett ügynök létrehozása) anélkül, hogy megvárnád a befejezést&#46;

### 2&#46; demó&#58; önéletrajz és állás megfelelőségét értékelő

Négyügynökös munkafolyamat a következőben&#58; [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)&#46; Ezt használd 10 perces demóként a 2&#46; labor előtt&#46;

1. Nyisd meg a következőt&#58; [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) és mutasd be, hogyan kapcsolódik össze a négy ügynök egy szekvenciális vezénylésben&#46;
2. Nyomd meg a `F5` gombot az **Agent Inspector** elindításához a többügynökös munkafolyamathoz&#46;
3. Illessz be egy rövid állásleírást és egy mintául szolgáló önéletrajzot az Inspector csevegőfelületére&#46;
4. Mutasd be a négyügynökös folyamatot&#58; az önéletrajz feldolgozóját, az állás követelményeinek kinyerőjét, az illeszkedés pontozóját és az ajánlás megfogalmazóját&#46;
5. Mutass rá, hogyan válik az egyes részügynökök kimenete a következő ügynök kontextusává, kiemelve az átadási mintát&#46;
6. Mutasd meg a következőt&#58; [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) az 1&#46; demó együgynökös változatával való összehasonlításhoz&#46;

---

## Tippek a foglalkozás megtartásához

- **Tisztázd az elvárásokat már az elején.** Az üzemeltetett ügynökök előzetes verzióban érhetők el – már az elején említsd meg a régiós korlátozásokat és a kvótákat, hogy a résztvevőket ne érje meglepetés a labor közben&#46;
- **Először futtasd az előfeltételek ellenőrzését.** Mindkét labor tartalmaz egy `Validate prerequisites` VS Code&#45;feladatot – kérd meg a résztvevőket, hogy még a kódírás előtt futtassák le&#46;
- **Legyen látható az Agent Inspector.** A legtöbb „aha” élmény akkor jön, amikor a tanulók látják, hogy a helyi `/responses` oda&#45;vissza folyamat működésbe lép&#46;
- **Legyen egy tartalék projekted.** Ha egy résztvevő Foundry&#45;projektje eléri a kvótakorlátot, ahelyett, hogy megakasztanád a csoportot, adj meg egy előre létrehozott projektet az üzembe helyezés lépéséhez&#46;
- **Dolgozzanak párban a résztvevők.** A 2&#46; labor (többügynökös része) jóval könnyebb, ha a tanulók egy társukkal együtt beszélik át a vezénylést&#46;
- **Használd a dokumentáció moduljait ellenőrzési pontként.** Mindegyik labor `docs/` mappája számozott modulokra van bontva – ezeket használd természetes megállókként&#46;
- **Előre töltsd le az alap Docker&#45;rendszerképet** a közös laboratóriumi gépekre, így elkerülhetők a registry sebességkorlátai&#46;

---

## Hibaelhárítás a foglalkozás közben

| Jelenség                                      | Elsőként próbáld meg                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Az Agent Inspector nem tud csatlakozni               | Ellenőrizd, hogy a port `8088` szabad&#45;e, és fut&#45;e a `Run Agent HTTP Server` feladat&#46;               |
| A hibakereső nem tud csatlakozni                     | Ellenőrizd, hogy a port `5679` szabad&#45;e; ha a `debugpy` már foglalt, indítsd újra a VS Code&#45;ot&#46;                           |
| `azd up` hitelesítési hibával leáll               | Futtasd a következőt&#58; `az login` és `azd auth login`, majd ellenőrizd, hogy a megfelelő bérlő van&#45;e kiválasztva&#46;                              |
| Az üzembe helyezés elakad az ACR&#45;be való feltöltésnél                 | Ellenőrizd, hogy fut&#45;e a Docker Desktop, és rendelkezik&#45;e a felhasználó `AcrPush` jogosultsággal a registryhez&#46;                              |
| A modell 404&#45;es hibát ad vissza / deployment-not-found     | A modelltelepítés neve a következőben&#58; `agent.yaml` meg kell egyezzen a Foundry&#45;projektben szereplő telepítéssel&#46;              |
| Az üzemeltetett ügynök elakad ebben az állapotban&#58; `Provisioning`         | Ellenőrizd, hogy a projekt régiója [támogatja&#45;e az üzemeltetett ügynököket](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) és hogy rendelkezésre áll&#45;e kvóta&#46; |
| A játszótér 401&#45;es hibát ad vissza                       | Hitelesítsd újra a Foundry&#45;bővítményt a VS Code tevékenységsávjából&#46;                                     |

A részletesebb útmutatásért minden laborhoz tartozik saját `08-troubleshooting.md` dokumentum – irányítsd oda a tanulókat&#58;

- 1&#46; labor&#58; [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- 2&#46; labor&#58; [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## A foglalkozás testreszabása

Nyugodtan igazítsd a workshopot a közönségedhez&#46; Néhány gyakori változat&#58;

- **Háttérfejlesztői közönség:** szánj több időt a következőkre&#58; `agent.yaml`, Docker és ACR; rövidítsd le a játszótér bemutatóját&#46;
- **Citizen developer közönség:** maradj a Foundry&#45;bővítmény felületén a váz létrehozásához; csökkentsd a CLI&#45;lépések számát&#46;
- **Egyetlen, 60 perces alkalom:** csak a bevezetést, a demót és az 1&#46; labort tartsd meg&#46;
- **Kizárólag workshophoz (nincsenek diák) formátum:** Nyisd meg mindkét labor README-fájlját, és használd őket elsődleges forgatókönyvként.

Ha bővíted a laborokat, kérjük, küldd be a módosításokat PR-ként, hogy más oktatók is hasznosíthassák őket.

---

## További források

- [A Microsoft Foundry dokumentációja](https://learn.microsoft.com/azure/ai-foundry/)
- [A hosztolt ügynökök áttekintése](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Gyorsútmutató: az első hosztolt ügynök üzembe helyezése (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Hosztolt ügynök üzembe helyezése (útmutató)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## Kapcsolattartók

Ha kérdésed van a foglalkozás megtartásával kapcsolatban, nyiss egy issue-t a [workshop tárházában](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) és jelöld meg a karbantartót.

| Szerepkör                | Név           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Karbantartó / kapcsolattartó| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->