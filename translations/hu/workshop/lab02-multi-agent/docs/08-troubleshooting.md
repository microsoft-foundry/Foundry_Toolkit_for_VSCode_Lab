# 8. modul – Hibaelhárítás

Ez a modul a többügynökös munkafolyamatra jellemző gyakori hibákat, megoldásokat és hibakeresési stratégiákat tárgyalja.

## Az ügynök kimenetével kapcsolatos problémák

### A GapAnalyzer azt írja: „Még mindig nincs meg a megfelelő jelentés”

**Tünet:** A GapAnalyzer válasza arra kér, hogy illesszen be egy „Hiányzó készségek” és „Tanúsítványbeli hiányosságok” részt tartalmazó megfelelő jelentést. Ez akkor is megtörténik, ha önéletrajzot és álláshirdetést is küldött.

**Ok:** A JD szövege nem jutott el a JD Agenthez. A `context_mode="last_agent"`, `resume_executor` az egyetlen végrehajtó, amely valaha is látja a felhasználó eredeti üzenetét. Ha a `RESUME_PARSER_INSTRUCTIONS` kimenete nem tartalmazza a JD szövegét, a JD Agentnek nincs feldolgozható JD-je, a MatchingAgent nem tud megfelelőségi pontszámot számítani, a GapAnalyzer pedig értelmetlen bemenetet kap.

**Diagnózis:**

A szervernaplókban keresse meg a MatchingAgent span elemét. Ha az alábbi szerepel benne:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
akkor az átadás hiányzik vagy hibás.

**Megoldás:** Ellenőrizze, hogy a `RESUME_PARSER_INSTRUCTIONS` fájlban, a `main.py` szakasz tartalmaz-e egy `[JOB DESCRIPTION PASS-THROUGH]` részt és a következő szabályt:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
Azt is ellenőrizze, hogy a `JOB_DESCRIPTION_INSTRUCTIONS` tartalmaz-e egy `[PARSED RESUME PASS-THROUGH]` továbbítási szabályt:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
Ha bármelyik utasításblokk csak egy vázlat a scaffold varázslóból, cserélje le a teljes verzióra innen: [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### A MatchingAgent kimenete: „Nem számítható ki a megfelelőségi pontszám – nincs megadva JD”

Ez ugyanaz az alapvető ok, mint fent. A MatchingAgent megkapta a JD Agent kimenetét, de a `[PARSED RESUME PASS-THROUGH]` szakasz hiányzott vagy üres volt, ezért nem tudta összehasonlítani a két profilt. Ellenőrizze, hogy:
1. `JOB_DESCRIPTION_INSTRUCTIONS` tartalmazza-e az átadási szabályt: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` utasítja-e az ügynököt, hogy keresse meg a `[JD REQUIREMENTS]` és a `[PARSED RESUME PASS-THROUGH]` szakaszokat.

Cserélje le mindkét utasításblokkot a teljes verziókra innen: [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### A válasz kétszer jelenik meg

**Tünet:** A GapAnalyzer kimenete (vagy a teljes folyamat kimenete) kétszer jelenik meg az Agent Inspector válaszában.

**Ok:** `WorkflowBuilder` az élek esetén VAGY szemantikát használ – egy későbbi végrehajtó azonnal elindul, amint **bármelyik** előd végrehajtása befejeződik. Ha a `matching_executor` két bejövő éllel rendelkezik, (az egyik a(z) `resume_executor` a másik pedig a(z) `jd_executor`)felől érkezik, akkor kétszer fut le: egyszer, amikor a ResumeParser befejeződik, majd ismét, amikor a JD Agent befejeződik. Így a GapAnalyzer is kétszer fut le.

**Megoldás:** Gondoskodjon arról, hogy a `WorkflowBuilder` gráf szigorúan soros folyamat legyen, elágazások nélkül:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

Ha van egy oda nem illő `.add_edge(resume_executor, matching_executor)` sor, távolítsa el. A `[PARSED RESUME PASS-THROUGH]` a JD Agent kimenetében már hozzáférést biztosít a MatchingAgent számára az önéletrajzhoz.

---

## Környezeti és konfigurációs problémák

### Hiányzó vagy hibás `.env` értékek

A `.env` fájlnak a `PersonalCareerCopilot/` könyvtárban kell lennie (ugyanazon a szinten, mint a(z) `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

Elvárt `.env` tartalom:

**A útvonal – Foundry felhő:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**B útvonal – Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> Mindkét útvonal a(z) `FOUNDRY_PROJECT_ENDPOINT`értéket használja. Az érték eltér: a felhő egy `https://` Foundry-végpontot használ, a helyi verzió pedig egy `http://localhost:5273/v1`értéket használ. Futtassa a(z) `foundry model list` parancsot a B útvonal pontos modellaliasának ellenőrzéséhez.

> **A(z) `FOUNDRY_PROJECT_ENDPOINT`:** 
- megkeresése **Nyissa meg a** Foundry Toolkit oldalsávját a VS Code-ban → kattintson a jobb gombbal a projektre → **Projektvégpont másolása**. 
- Vagy lépjen az [Azure Portalra](https://portal.azure.com) → a Foundry-projektjére → **Áttekintés** → **Projektvégpont**.

> **A(z) `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** megkeresése **A Foundry Toolkit oldalsávján bontsa ki a projektet →** Modellek (→ keresse meg az üzembe helyezett modell nevét `gpt-4.1-mini`).

### például

`main.py` A környezeti változók elsőbbsége `load_dotenv(override=True)`a(z)

| értéket használja, ami azt jelenti, hogy: | Prioritás | Forrás |
|----------|--------|------------------------|
| 1 (Melyik érvényesül, ha mindkettő be van állítva?) | `.env` legmagasabb | fájl |
| 2 | Igen / Rendszerhéj | konténer környezeti változója `.env` |

Akkor használatos, ha ugyanaz a kulcs nem szerepel a(z) `.env` Helyi fejlesztés során ez azt jelenti, hogy a(z) (az elsődleges forrás `.env` módosítása azonnal hatással van a futtatásokra). Üzemeltetett környezetben a Foundry környezeti változókat injektál a konténer szintjén; mivel a(z) `.env` nem része az ehhez a laborfeladathoz használt üzembe helyezett lemezképnek, az injektált konténerértékek használatosak.

---

## Verziókompatibilitás

### Csomagverziók mátrixa

A többügynökös munkafolyamathoz meghatározott csomagverziók szükségesek. Az eltérő verziók futásidejű hibákat okoznak.

| Csomag | Szükséges verzió | Ellenőrző parancs |
|---------|-----------------|---------------|
| `agent-framework-foundry` | latest | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | latest | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | latest | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### Gyakori verzióhibák

**`ImportError: cannot import name 'WorkflowBuilder' from 'agent_framework'`**

```powershell
# Fix: reinstall agent-framework-foundry
pip install agent-framework-foundry agent-framework-foundry-hosting
```

**`AttributeError: module 'mcp.client' has no attribute 'streamable_http'`**

```powershell
# Fix: upgrade mcp package
pip install mcp --upgrade
```

### Az összes verzió egyidejű ellenőrzése

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

Elvárt kimenet:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## Üzembe helyezési problémák

### A konténer nem indul el az üzembe helyezés után

1. **A konténernaplók ellenőrzése:**
   - Nyissa meg a **Foundry Toolkit** oldalsávját → a projekt alatt kattintson az **Ügynökök** → **Üzemeltetett ügynök** lapra → kattintson az ügynökre. Ellenőrizze az **Állapot** mezőt a(z) **Részletek** lapon, majd nyissa meg a **Játszótér** lapot, és használja a(z) **Naplók** lapot a(z) **Munkamenet részletei** panelen a konténer kimenetének megtekintéséhez.
   - Keressen Python-veremkivonatokat vagy hiányzó modulokra utaló hibákat.

2. **Gyakori konténerindítási hibák:**

   | Hiba a naplókban | Ok | Megoldás |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` hiányzik egy csomag | Adja hozzá a csomagot, majd helyezze üzembe újra |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` vagy `.env` nincsenek beállítva a környezeti változók | Frissítse a(z) `agent.yaml` → `environment_variables` szakaszt (üzemeltetett) vagy `.env` (helyi) |
   | `azure.identity.CredentialUnavailableError` | A Managed Identity nincs konfigurálva | A Foundry ezt automatikusan beállítja – ügyeljen arra, hogy a bővítményen keresztül helyezze üzembe |
   | `OSError: port 8088 already in use` | A Dockerfile rossz portot tesz elérhetővé, vagy portütközés van | Ellenőrizze a(z) `EXPOSE 8088` értékét a Dockerfile-ban, valamint a(z) `CMD ["python", "main.py"]` |
   | A konténer 1-es kóddal leáll | Kezeletlen kivétel a következőben: `main()` | Először helyben tesztelje ([5. modul](05-test-locally.md)) a hibák üzembe helyezés előtti kiszűréséhez |

3. **Újbóli üzembe helyezés a javítás után:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Üzemeltetett ügynök üzembe helyezése** → válassza ki ugyanazt az ügynököt → helyezzen üzembe új verziót.

### Az üzembe helyezés túl sokáig tart

A többügynökös konténerek indítása tovább tart, mert indításkor 4 ügynökpéldányt hoznak létre. A szokásos indítási idők:

| Szakasz | Várható időtartam |
|-------|------------------|
| Konténerlemezkép összeállítása | 1–3 perc |
| Lemezkép feltöltése az ACR-be | 30–60 másodperc |
| Konténer indítása (egyetlen ügynök) | 15–30 másodperc |
| Konténer indítása (többügynökös) | 30–120 másodperc |
| Az ügynök elérhető a Playgroundban | 1–2 perccel az „Started” állapot után |

> Ha a „Pending” állapot 5 percnél tovább tart, ellenőrizze a konténernaplókat hibák után kutatva.

---

## RBAC- és jogosultsági problémák

### `403 Forbidden` vagy `AuthorizationFailed`

A Foundry-projekthez rendelkeznie kell a(z) **[Foundry User](https://aka.ms/foundry-ext-project-role)** szerepkörrel (korábbi neve **Azure AI User** – a szerepkör-azonosító nem változott):

1. Lépjen az [Azure Portalra](https://portal.azure.com) → a Foundry **projekt** erőforrásához.
2. Kattintson a(z) **Hozzáférés-vezérlés (IAM)** → **Szerepkör-hozzárendelések**.
3. Keressen rá a nevére → ellenőrizze, hogy a(z) **Foundry User** (vagy a régi megnevezés, a(z) **Azure AI User**) szerepel-e a listán.
4. Ha hiányzik: **Adja hozzá a következőt:** → **Szerepkör-hozzárendelés hozzáadása** → keressen rá a(z) **Foundry User** értékre → rendelje hozzá a fiókjához.

További részletekért tekintse meg a(z) [RBAC a Microsoft Foundryhoz](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) dokumentációját.

### A modell üzembe helyezése nem érhető el

Ha az ügynök modellel kapcsolatos hibákat jelez:

1. Ellenőrizze, hogy a modellt üzembe helyezték-e: Foundry oldalsáv → bontsa ki a projektet → **Modellek** → keresse a(z) `gpt-4.1-mini` (elemet vagy az Ön modelljét) a következő állapottal: **Succeeded**.
2. Ellenőrizze, hogy az üzembe helyezés neve megegyezik-e: hasonlítsa össze a(z) `AZURE_AI_MODEL_DEPLOYMENT_NAME` értéket a következőben: `.env` (vagy `agent.yaml`) a tényleges üzembe helyezési névvel az oldalsávon.
3. Ha az üzembe helyezés lejárt (ingyenes csomag)esetén: helyezze ismét üzembe innen: [Model Catalog](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: A Model Catalog megnyitása**).

---

## Foundry Local-problémák (B útvonal)

### A Foundry Local szolgáltatás nem fut

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| Tünet | Ok | Megoldás |
|---------|-------|-----|
| Az állapotellenőrzés eredménye: `503` | A szolgáltatás nem indult el | `foundry local start` vagy kattintson a(z) **Indítás** gombra a Foundry Toolkit oldalsávján |
| Az állapotellenőrzés időtúllépéssel zárul | A modell még töltődik | Indítás után várjon 30–60 másodpercet; a nagyobb modelleknek több időre van szükségük |
| `StatusCode: 404` a(z) `/v1/health` | Hibás port | Az alapértelmezett érték `5273`. Ellenőrizze a(z) `foundry local status` értékét a tényleges port megállapításához |
| Nincs elegendő erőforrás | A Foundry Localnak legalább ~4 GB szabad RAM-ra van szüksége | Zárjon be más alkalmazásokat |
| A modell letöltése sikertelen | Kevés a szabad lemezterület | A modellek mérete 2–8 GB. Szabadítson fel lemezterületet, majd `foundry model pull <name>` |

### A modell neve nem egyezik

```powershell
# List downloaded models and their exact aliases
foundry model list
```

Állítsa be a(z) `AZURE_AI_MODEL_DEPLOYMENT_NAME` értékét a(z) `.env` pontosan megadott aliasra (például `phi-4-mini`értékre, ne a(z) `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` helyi futtatás esetén (B útvonal)

A laborfeladat `main.py` értéke a(z) `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`értéket használja. A Foundry Local esetén ennek a változónak a helyi szolgáltatásra kell mutatnia – **nem pedig a(z)** `AZURE_AI_PROJECT_ENDPOINT`értékre. Ellenőrizze, hogy a(z) `.env` tartalmazza-e a következőt:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### Az MCP-eszköz továbbra is külső hívást kezdeményez (B útvonal)

Ez várható. A(z) `search_microsoft_learn_for_plan` eszköz tananyagokat tölt le innen: `https://learn.microsoft.com/api/mcp`. **Csak a készségnév lekérdezése** történik a hálózaton keresztül – az önéletrajz és a JD szövegének feldolgozása teljes egészében az eszközön történik, és az adatok soha nem kerülnek továbbításra. Ha teljesen offline működésre van szükség, adjon hozzá egy `try/except` tartalékmegoldást az eszközhöz, amely statikus `learn.microsoft.com` URL-t ad vissza, ha a végpont nem érhető el.

---

## Segítség kérése

Ha a fenti megoldások kipróbálása után is elakad:

1. **Ellenőrizze a szervernaplókat** – A legtöbb hiba Python-veremkivonatot eredményez a terminálban. Olvassa el a teljes veremkivonatot.
2. **Keressen rá a hibaüzenetre** – Másolja ki a hiba szövegét, és keressen rá itt: [Microsoft Q&A for Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **Jelentsen be egy problémát** – Jelentsen be egy hibát a(z) [workshop adattárában](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) az alábbiakkal együtt:
   - A hibaüzenet vagy képernyőkép
   - A csomagverziói (`pip list | Select-String "agent-framework"`)
   - A Python-verziója (`python --version`)
   - Hogy a probléma helyben vagy az üzembe helyezés után jelentkezik-e

---

### Ellenőrzőpont

- [ ] Tudja, hogyan ellenőrizze és javítsa a(z) `.env` konfigurációs problémákat
- [ ] Ellenőrizni tudja, hogy a csomagverziók megfelelnek-e az előírt mátrixnak
- [ ] Tudja, hogyan ellenőrizze a konténernaplókat az üzembe helyezési hibák felderítéséhez
- [ ] Ellenőrizni tudja az RBAC-szerepköröket az Azure Portalon

---

**Előző:** [07 – Ellenőrzés a Playgroundban](07-verify-in-playground.md) · **Következő:** [09 – Összefoglaló →](09-summary.md) · **Kezdőlap:** [02. labor – README](../README.md) · [A workshop kezdőlapja](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->