# 6. modul – Üzembe helyezés a Foundry Agent Service-ben

⏱️ ~10 perc

Ebben a modulban telepíti a helyben tesztelt többügynökös munkafolyamatot a [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) mint **üzemeltetett ügynököt**. A telepítési folyamat Docker-konténerképet készít, feltölti az [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)-be, és létrehoz egy üzemeltetettügynök-verziót a [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Fő különbség a Lab 01-hez képest:** A telepítési folyamat azonos. A Foundry egyetlen üzemeltetett ügynökként kezeli a többügynökös munkafolyamatot – a bonyolultság a konténeren belül van, a telepítés módja azonban ugyanaz `/responses` végpont.

### Telepítési folyamat

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Előfeltételek ellenőrzése

A telepítés előtt ellenőrizze az alábbiakat:

1. **Az ügynök sikeresen teljesíti a helyi alapteszteket:**
   - Mindkét alaptesztet elvégezte a [5. modulban](05-test-locally.md) és a munkafolyamat teljes kimenetet adott hiányosságkártyákkal és Microsoft Learn URL-ekkel.

2. **Rendelkezik a [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) szerepkörrel** (a telepítéshez legalább erre van szüksége: **Foundry Project Manager** projektszintű hatókörben):

   > **Megjegyzés:** A Foundry RBAC-szerepköreinek neve nemrég megváltozott – a **Foundry User**, **Foundry Owner**, és a **Foundry Project Manager** korábbi neve Azure AI User, Azure AI Owner, illetve Azure AI Project Manager volt. A szerepkör-azonosítók és -engedélyek változatlanok.

   - Ellenőrizze az [Azure Portalban](https://portal.azure.com) → a Foundry- **projekt** erőforrásánál → **Hozzáférés-vezérlés (IAM)** → **Szerepkör-hozzárendelések** → ellenőrizze, hogy a **Foundry User** (vagy magasabb szerepkör) szerepel-e a fiókjánál.

3. **Be van jelentkezve az Azure-ba a VS Code-ban:**
   - Ellenőrizze a VS Code bal alsó sarkában található Fiókok ikont. A fióknevének láthatónak kell lennie.

4. **`agent.yaml` megfelelő értékeket tartalmaz:**
   - Nyissa meg a `PersonalCareerCopilot/agent.yaml` fájlt, és ellenőrizze a következőket:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` nincs **feltüntetve** itt – a Foundry futásidőben injektálja. Csak a `AZURE_AI_MODEL_DEPLOYMENT_NAME` értékét kell deklarálni.

5. **`requirements.txt` megfelelő verziókat tartalmaz:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## 1. lépés: A telepítés indítása

### A lehetőség: Telepítés az Agent Inspectorból (ajánlott)

Ha az ügynök az F5 billentyűvel fut, és az Agent Inspector meg van nyitva:

1. Nézze meg az Agent Inspector panel **jobb felső sarkát** .
2. Kattintson a **Telepítés** gombra ((felhőikon felfelé mutató nyíllal ↑)).
3. Megnyílik a telepítési varázsló.

![Az Agent Inspector jobb felső sarka, a Telepítés gombbal (felhőikon)](../../../../../translated_images/hu/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### B lehetőség: Telepítés a parancskatalógusból

1. Nyomja meg a `Ctrl+Shift+P` billentyűkombinációt a **Parancskatalógus**.
2. megnyitásához. **Írja be:** Foundry Toolkit: Deploy Hosted Agent
3. majd válassza ki. Megnyílik a telepítési varázsló.

---

## 2. lépés: A telepítés konfigurálása

### 2.1 A célprojekt kiválasztása

1. Egy legördülő listában megjelennek a Foundry-projektjei.
2. Válassza ki azt a projektet, amelyet a workshop során használt (például: `workshop-agents`).

### 2.2 A konténerügynök fájljának kiválasztása

1. A rendszer felszólítja az ügynök belépési pontjának kiválasztására.
2. Keresse meg a `workshop/lab02-multi-agent/PersonalCareerCopilot/` fájlt, és válassza ki a **`main.py`**.

### 2.3 Erőforrások konfigurálása

| Beállítás | Ajánlott érték | Megjegyzések |
|---------|------------------|-------|
| **Telepítési módszer** | **Konténer** (ajánlott) vagy **Kód** | A Konténer Docker-képet készít; a Kód ZIP-fájlként tölti fel a forrásfájlokat (előzetes verzió) |
| **Konténerregisztrációs adatbázis** | **Alapértelmezett ACR** | A Foundry létrehoz és kezel egyet Önnek |
| **CPU** | `0.5` | Alapértelmezett. A többügynökös munkafolyamatoknak nincs szükségük több CPU-ra, mert a modellhívások I/O-korlátosak |
| **Memória** | `1.0Gi` | Alapértelmezett. Növelje, ha nagyméretű adatfeldolgozó eszközöket ad hozzá |

---

## 3. lépés: Megerősítés és telepítés

1. A varázsló megjeleníti a telepítés összefoglalóját.
2. Ellenőrizze, majd kattintson a **Megerősítés és telepítés**.
3. gombra. Kövesse nyomon az előrehaladást a VS Code-ban.

### Mi történik a telepítés során

Figyelje a VS Code **Kimenet** paneljét (válassza a „Microsoft Foundry” lehetőséget a legördülő listából):

1. **Docker build** – Elkészíti a konténert ebből: `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker push** – Feltölti a képet az ACR-be (az első telepítés 1–3 percet vesz igénybe).

3. **Ügynök regisztrálása** – A Foundry üzemeltetett ügynököt hoz létre a `agent.yaml` metaadatok felhasználásával. Az ügynök neve `PersonalCareerCopilot`.

4. **Konténer indítása** – A konténer a Foundry által felügyelt infrastruktúrában indul el, rendszer által kezelt identitással.

> **Az első telepítés lassabb** (A Docker az összes réteget feltölti). A későbbi telepítések újra felhasználják a gyorsítótárazott rétegeket, ezért gyorsabbak.

### Tudnivalók a többügynökös működésről

- **Mind a négy ügynök egyetlen konténerben található.** A Foundry egyetlen üzemeltetett ügynököt lát. A WorkflowBuilder gráfja belsőleg fut.
- **Az MCP-hívások kifelé irányulnak.** A konténernek internet-hozzáférésre van szüksége a következő eléréséhez: `https://learn.microsoft.com/api/mcp`. Ezt a Foundry által felügyelt infrastruktúra alapértelmezés szerint biztosítja.
- **[Felügyelt identitás](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** A Foundry automatikusan létrehoz egy **külön Entra-identitást minden egyes ügynökhöz** minden üzemeltetett ügynök számára a telepítéskor. Az üzemeltetett környezetben a `DefaultAzureCredential` automatikusan erre az ügynökidentitásra mutat – nincs szükség a felügyelt identitás kézi konfigurálására.

---

## 4. lépés: A telepítés állapotának ellenőrzése

1. Nyissa meg a **Foundry Toolkit** oldalsávot (kattintson a Foundry Toolkit ikonra a tevékenységsávon).
2. A projektje alatt, a **Saját erőforrások**, részben kattintson az **Ügynökök**, elemre, majd válassza ki az **Üzemeltetett ügynök** lapot.
3. Kattintson a **PersonalCareerCopilot** (elemre vagy az ügynök nevére).
4. Megnyílik az **Üzemeltetett ügynök játszótere** a **Részletek** lapon. Ellenőrizze a **Telepítés részletei** → **állapotát:**:

![Az üzemeltetett ügynök játszótere a Részletek lapon, ahol a Telepítés részletei az ügynök állapotát Futóként jeleníti meg](../../../../../translated_images/hu/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Állapot | Jelentés |
|--------|---------|
| **aktív** | Az ügynök fut, és készen áll a kérések fogadására |
| **létrehozás alatt** | A konténer elindul (várjon 30–60 másodpercet) |
| **sikertelen** | A konténer indítása nem sikerült (ellenőrizze a naplókat – lásd alább) |

> **Megjegyzés:** A **Részletek** lap olyan címkéket jeleníthet meg, mint a „Running” vagy a „Started”, miközben az alapul szolgáló API-állapot értéke `active`/`creating`. Mindkét megjelenítés ugyanazt az állapotot jelenti.

> **A többügynökös indítás tovább tart** az együgynökösnél, mert a konténer indításkor 4 ügynökpéldányt hoz létre. `creating` Az akár 2 percig tartó indítás normális.

---

## Gyakori telepítési hibák és megoldásuk

### 1. hiba: Hozzáférés megtagadva – `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Megoldás:** Rendelje hozzá a **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** szerepkört (korábban **Azure AI User**) néven, a **projekt** szintjén. Lásd: [8. modul – Hibaelhárítás](08-troubleshooting.md) a lépésről lépésre követhető útmutatóért.

### 2. hiba: Nem fut a Docker

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Megoldás:**
1. Indítsa el a Docker Desktopot.
2. Várja meg a „Docker Desktop is running” üzenetet.
3. Ellenőrizze: `docker info`
4. **Windows:** Győződjön meg róla, hogy a Docker Desktop beállításaiban engedélyezve van a WSL 2 háttérrendszer.
5. Próbálja újra.

### 3. hiba: A pip install nem sikerül a Docker-build során

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Megoldás:** Ellenőrizze, hogy a `requirements.txt` értéke egyezik-e:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Ha a build továbbra is sikertelen, előfordulhat, hogy a Docker-hálózat blokkolja a PyPI-t. Ellenőrizze a `docker info` proxybeállításokat.

### 4. hiba: Az MCP-eszköz nem működik az üzemeltetett ügynökben

Ha a Gap Analyzer a telepítés után nem ad többé Microsoft Learn URL-eket:

**Kiváltó ok:** A hálózati házirend blokkolhatja a konténerből induló HTTPS-kapcsolatokat.

**Megoldás:**
1. Ez általában nem probléma a Foundry alapértelmezett konfigurációjával.
2. Ha mégis előfordul, ellenőrizze, hogy a Foundry-projekt virtuális hálózatán van-e a kimenő HTTPS-forgalmat blokkoló NSG.
3. Az MCP-eszköz beépített tartalék URL-ekkel rendelkezik, így az ügynök továbbra is ad kimenetet (élő URL-ek nélkül).

---

### Ellenőrzőpont

- [ ] A telepítési parancs hiba nélkül befejeződött a VS Code-ban
- [ ] Az ügynök megjelenik az **Üzemeltetett ügynök** lapon, amikor a projektje alatti **Ügynökök** elemre kattint a Foundry Toolkit oldalsávjában
- [ ] Az ügynök neve `PersonalCareerCopilot` (vagy az Ön által választott név)
- [ ] A konténer állapota **Started** vagy **Running**
- [ ] (Hiba esetén) azonosította a hibát, alkalmazta a megoldást, és sikeresen újratelepítette az ügynököt

---

**Előző:** [05 – Helyi tesztelés](05-test-locally.md) · **Következő:** [07 – Ellenőrzés a játszótéren →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->