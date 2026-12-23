# 4. modul - Helyi tesztelés

⏱️ ~10 perc

Ebben a modulban helyben futtatod az ügynöködet, és validálod, hogy helyesen működik-e **happy-path funkcionális tesztekkel**. Használhatod az Agent Inspectort (vizuális felület) vagy közvetlen HTTP hívásokat, hogy megerősítsd, az ügynök strukturált, pontos válaszokat ad.

### Helyi tesztelési folyamat

```mermaid
flowchart TD
    A["Start agent server"] --> B["Open Agent Inspector"]
    B --> C["Send test input"]
    C --> D["Agent produces 
    structured output"]
    D --> E["Validate output 
    against expected behavior"]
    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## 1. lehetőség: Nyomd meg az F5-öt – Hibakeresés az Agent Inspectorral (ajánlott)

### Indítsd el a hibakeresőt

1. Nyisd meg közvetlenül a **executive-summary-agent/** mappát a VS Code-ban (`File → Open Folder`).
2. Nyisd meg a **Futtatás és hibakeresés** panelt (`Ctrl+Shift+D`).
3. Válaszd ki a legördülőből a **Debug Local Agent HTTP Server** opciót.
4. Nyomd meg az **F5**-öt (vagy kattints a ▶ Hibakeresés indítása gombra).

> ⚠️ **Fontos: Válaszd ki a Python értelmezőt**
> Ha "ModuleNotFoundError" hiba lép fel, vagy a hibakereső nem indul el, meg kell mondanod a VS Code-nak, hogy a virtuális környezetedet használja:
  > 1. Nyomd meg a `Ctrl+Shift+P` $\rightarrow$ gépeld be: **Python: Select Interpreter**.
  > 2. Válaszd ki az értelmezőt, amely a projekted `.venv` mappájában található (például `.\.venv\Scripts\python.exe` Windows alatt).
  > 3. Indítsd újra a hibakereső munkamenetet.
> Ha még mindig hibák vannak, manuálisan módosítsd a `tasks.json` fájlt az alábbiak szerint:
  > 1. Navigálj a `.vscode/tasks.json` fájlhoz
  > 2. Keresd meg a feladatot, amely ezt a címkét viseli: `Run Agent HTTP Server`
  > 3. Frissítsd a parancs értékét az alábbiak szerint:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### Mi történik

1. Az HTTP szerver elindul a `http://localhost:8088/responses` címen.
2. Automatikusan megnyílik az **Agent Inspector** panel – ez egy vizuális chat felület a teszteléshez.
3. A töréspontok engedélyezve vannak a `main.py` fájlban.

Figyeld a Terminált:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **Ha nem nyílik meg az Agent Inspector:** Nyomd meg a `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Az Agent Inspector kapcsolódva localhost:8088-hoz, Executive Summary válasz látható](../../../../../translated_images/hu/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *A képernyőkép egy korábbi 'AI TOOLKIT' márkajelzésű kiterjesztés verzióját mutathatja.*

---

## 2. lehetőség: Tesztelés terminálból (alternatíva)

Indítsd el az ügynököt egy terminálból, küldj kéréseket egy másikból:

```bash
# Terminal 1: Start agent
cd executive-summary-agent/
source .venv/bin/activate
python main.py
```

```bash
# Terminal 2: Send test (curl)
curl -sS -X POST http://localhost:8088/responses \
  -H "Content-Type: application/json" \
  -d '{"input": "The API latency increased due to thread pool exhaustion caused by sync calls in v3.2.", "stream": false}'
```

---

## Forgatókönyv tesztek: Happy-path funkcionális validáció

Futass le **mindhárom** alábbi forgatókönyvet. Ezekkel ellenőrzöd, hogy az ügynököd helyes, strukturált választ ad-e életszerű bemenetekre.

![VS Code Futtatás és hibakeresés panel Agent Inspector futtatással és executive summary válasszal](../../../../../translated_images/hu/04-local-testing.0c9b1b37b14b0b25.webp)

### 1. forgatókönyv: IT incidens – API válaszidő csúcs

**Bemenet:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**Elvárt viselkedés:**
- ✅ Követi az "Executive Summary" szerkezetet (Mi történt / Üzleti hatás / Következő lépés)
- ✅ Nincs benne szakmai szakkifejezés (nincs "thread pool", nincs "/orders", nincs "v3.2")
- ✅ Világosan kifejezi az üzleti hatást (pl. a felhasználók késéseket tapasztaltak)
- ✅ Tartalmaz egy következő lépést (pl. javítás telepítve, figyelés beállítva)

---

### 2. forgatókönyv: Adatcsővezeték – ETL hiba

**Bemenet:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**Elvárt viselkedés:**
- ✅ Egyszerű nyelven foglalja össze az adatfrissítés hibáját
- ✅ Megemlíti az APAC irányítópult hatását
- ✅ Tartalmaz javító következő lépést
- ✅ Nem említi az "ETL", "séma" vagy más szakmai kifejezéseket

---

### 3. forgatókönyv: Biztonság – Kiszivárgott hozzáférési adat

**Bemenet:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**Elvárt viselkedés:**
- ✅ Vállalatvezetők számára érthető módon írja le a hitelesítési/biztonsági problémát
- ✅ Kiemeli a potenciális kockázatot (engedély nélküli hozzáférés)
- ✅ Megfogalmazza a javító intézkedést (hozzáférés csere, audit)
- ✅ Nem tartalmazza az olyan kifejezéseket, mint "statikus elemzés", "commit előzmény", vagy "hardcoded"

---

## Érvényesítési kritériumok

Minden forgatókönyv esetén ellenőrizd:

| # | Kritérium | Sikerfeltétel |
|---|----------|---------------|
| 1 | **Szerkezet** | A válasz az "Executive Summary" formátumot használja mindhárom ponttal |
| 2 | **Egyszerű nyelv** | Nincs benne olyan szakmai zsargon, amit egy vezető nem értene |
| 3 | **Pontosság** | A kivonat hű a bemenethez – nincs kitalált részlet |
| 4 | **Tömörség** | A válasz kevesebb, mint 100 szó |
| 5 | **Következő lépés** | Egyértelmű cselekvési vagy enyhítő lépés szerepel |

---

## Hibakeresési tippek

| Probléma | Javítás |
|-------|-----|
| Az ügynök nem indul el | Ellenőrizd az `.env` értékeket, győződj meg, hogy a venv aktiválva van, futtasd az `pip install -r requirements.txt` |
| Üres vagy általános válasz | Nézd át az `main.py` utasításait – győződj meg, hogy a kimeneti formátum meg van adva |
| A válasz tartalmaz szakzsargont | Erősítsd meg az "eltávolítandó technikai kifejezések" szabályokat az utasításokban |
| Nem nyílik meg az Agent Inspector | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| Modell hibák a Terminálon | Ellenőrizd, hogy az `AZURE_AI_MODEL_DEPLOYMENT_NAME` pontosan egyezik (kis- és nagybetű érzékeny) |

---

### ✅ Ellenőrzőpont

- [ ] Az ügynök helyileg indul hiba nélkül
- [ ] Megnyílik az Agent Inspector, és chat felületet mutat (ha F5-öt használsz)
- [ ] **1. forgatókönyv** (IT incidens) – strukturált Executive Summary, zsargon nélkül
- [ ] **2. forgatókönyv** (adatcsővezeték) – releváns összefoglaló üzleti hatással
- [ ] **3. forgatókönyv** (biztonsági riadó) – megfelelő kockázatkommunikáció
- [ ] Minden válasz a megadott kimeneti szerkezetet követi

> **Mentsd el a válaszaidat** (másold vagy készíts róluk képernyőképet) – később összehasonlítod a felhőbeli eredményekkel a 06. modulban.

---

**Előző:** [03 - Konfiguráció & Kód](03-configure-and-code.md) · **Következő:** [05 - Telepítés Foundry-ba →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->