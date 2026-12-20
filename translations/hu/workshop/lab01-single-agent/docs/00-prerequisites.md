# 0. modul – Bevezetés

⏱️ ~10 perc

> [!WARNING]
> **Előzetes verzió és korlátozások:** [Hosted Agents](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) jelenleg **nyilvános előzetes verzióban érhető el** – éles munkaterhelésekhez nem ajánlott. Tartsa szem előtt a következőket:
> - **A támogatott régiók száma korlátozott** – erőforrások létrehozása előtt ellenőrizze [a régiókban való elérhetőséget](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) . Ha nem támogatott régiót választ, az üzembe helyezés sikertelen lesz.
> - A `agent-framework-foundry-hosting` csomag kiadás előtti verzió – az API-k verziónként változhatnak.
> - Skálázási korlátok: a hosztolt ügynökök 0–5 replikát támogatnak (beleértve a nullára skálázást is).
> - A gyakorlatban bemutatott egyes funkciók változhatnak, amíg a szolgáltatás eléri az általános rendelkezésre állást.

## Mit fog létrehozni?

Ebben a gyakorlatban egy **"Magyarázd el úgy, mintha vezető lennék"** ügynököt hoz létre – egy hosztolt AI-ügynököt, amely összetett technikai beszámolókat alakít át közérthető angol nyelvű vezetői összefoglalókká.

```mermaid
flowchart LR
    A["🧑‍💻 You send a\ntechnical update"] --> B["🤖 Executive Summary\nAgent"]
    B --> C["📝 Plain-English\nexecutive summary"]
```

**Az ügynök az alábbiakat használja:**
- **Microsoft Agent Framework** – az ügynök logikájához és szerkezetéhez
- **Foundry Toolkit for VS Code** – a váz létrehozásához, a helyi teszteléshez és az üzembe helyezéshez
- **Egy AI-modell** (például `gpt-4.1-mini/gpt-5-mini`) – az összefoglalók létrehozásához

A gyakorlat végére egy működő ügynöke lesz, amelyet helyben tesztelhet az Agent Inspector segítségével, és igény szerint a felhőben is üzembe helyezhet.

---

## Mik azok a hosztolt ügynökök?

A **hosztolt ügynök** egy olyan AI-ügynök, amely felügyelt szolgáltatásként fut a Microsoft Foundryban. Ahelyett, hogy saját infrastruktúrát kezelne, az ügynök kódját egy konténerbe csomagolja, a Foundry pedig gondoskodik a skálázásról, a hosztolásról és a szabványos HTTP-végponton keresztüli elérhetővé tételről.

| Fogalom | Jelentése |
|---------|--------------|
| **Ügynök** | Az Ön Python-kódja, amely fogadja a felhasználói üzenetet, meghív egy AI-modellt, és strukturált választ ad vissza |
| **Hosztolt** | A Foundry futtatja a konténert – nem kell virtuális gépeket, Kubernetest vagy infrastruktúrát kezelnie |
| **Responses protokoll** | Szabványos HTTP API (`POST /responses`) amelyet bármely kliens meghívhat az ügynökkel való kommunikációhoz |
| **Agent Inspector** | Helyi tesztelőfelület (a Foundry Toolkit része) amely lehetővé teszi, hogy az üzembe helyezés előtt csevegjen az ügynökkel |

Ebben a gyakorlatban a nulláról indulva egy teljesen hosztolt ügynököt hoz létre – vagy megállhat a helyi tesztelésnél, ha úgy szeretné.

---

## Válasszon útvonalat

> ⚠️ **A folytatás előtt válasszon egy útvonalat.** A választása határozza meg, hogy mely eszközöket kell telepítenie, és mely modulok vonatkoznak Önre. Ha később előfizetéshez jut, átválthat a B útvonalról az A útvonalra.

<details open>
<summary><strong>🅰️ A útvonal – Azure-felhő (Azure-előfizetés szükséges)</strong></summary>

| | Részletek |
|---|---|
| **Kinek ajánlott?** | Aktív Azure-előfizetéssel rendelkezik, és létre tud hozni Foundry-erőforrásokat |
| **Modell** | Azure OpenAI a Foundryn keresztül (például `gpt-4.1-mini/gpt-5-mini`) |
| **Érintett modulok** | Minden modul (00–07) |
| **Üzembe helyezés a felhőben?** | ✅ Igen – teljes körű üzembe helyezés |

</details>

<details open>
<summary><strong>🅱️ B útvonal – Helyi / ingyenes szint (nem szükséges Azure-előfizetés)</strong></summary>

| | Részletek |
|---|---|
| **Kinek ajánlott?** | MVP-knek, diákoknak vagy bárkinek, aki nem fér hozzá az Azure-hoz |
| **Modell** | **Foundry Local** (ingyenes, az Ön gépén fut) |
| **Érintett modulok** | 00–04. modul (az üzembe helyezés és a felhőbeli ellenőrzés kihagyásával) |
| **Üzembe helyezés a felhőben?** | ❌ Nem – csak helyi tesztelés az Agent Inspector segítségével |

</details>

---

## Minden útvonalhoz szükséges eszközök

Telepítse az alábbi eszközök mindegyikét. Telepítés után az ellenőrző parancs futtatásával győződjön meg a működésükről.

| # | Eszköz | Verzió | Telepítés | Ellenőrzés (Elvárt eredmény) |
|---|------|---------|---------|---------------------------|
| 1 | **Visual Studio Code** | Legújabb | [code.visualstudio.com](https://code.visualstudio.com/) | Hiba nélkül megnyílik |
| 2 | **Python** | 3.12 vagy újabb| [python.org/downloads](https://www.python.org/downloads/) | `python --version` $\rightarrow$ `Python 3.12.x` |
| 3 | **Foundry Toolkit for VS Code** | Legújabb | Bővítmény azonosítója: `ms-windows-ai-studio.windows-ai-studio` | Foundry ikon a tevékenységsávon |
| 4 | **Python-bővítmény a VS Code-hoz** | Legújabb | Bővítmény azonosítója: `ms-python.python` | Telepítve látható a Bővítmények panelen |

> [!TIP]
> **Hasznos telepítési tippek:**
> - **Python PATH (Windows):** A Python telepítőjének első képernyőjén mindig jelölje be az **"Add Python to PATH"** lehetőséget. Enélkül a `python` parancsot nem ismeri fel a terminál.
> - **Több Python-verzió:** Ha a Python 3.10 és 3.12 is telepítve van, használja a `python3.12 -m venv .venv` parancsot, hogy a megfelelő verziót használja a virtuális környezethez.
> - **Docker WSL 2 (Windows):** A Docker Desktop telepítésekor ellenőrizze, hogy a **WSL 2 háttérrendszer** van-e kiválasztva. A Docker Hyper-V-vel lassabb, és problémákat okozhat a Foundry-konténerek összeállításakor.
> - **Nem indul a Docker?** A Docker Desktop indítása után várjon 30–60 másodpercet. Futtassa a `docker info` parancsot – ha a „Cannot connect to the Docker daemon” üzenetet látja, a Docker még inicializálódik.
> - **Nem töltődnek be a VS Code-bővítmények?** A bővítmények telepítése után töltse újra az ablakot: `Ctrl+Shift+P` → `Developer: Reload Window`.

> **Windows-felhasználóknak:** A Python telepítésekor jelölje be az **"Add Python to PATH"** lehetőséget.



**Következő:** [01 – Beállítás →](01-setup.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->