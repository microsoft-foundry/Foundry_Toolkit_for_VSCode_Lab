# 5. modul – Helyi tesztelés

⏱️ ~15 perc

Ebben a modulban helyben futtatod a többügynökös munkafolyamatot, az Agent Inspectorral teszteled, és ellenőrzöd, hogy mind a négy ügynök, valamint az MCP eszköz helyesen működnek, mielőtt telepítenéd őket.

---

## 1. lépés: Indítsd el az ügynök szervert

### A lehetőség: VS Code feladattal (ajánlott)

1. Nyisd meg `workshop/lab02-multi-agent/PersonalCareerCopilot/`-t, mint VS Code mappádat.
2. Nyomd meg `Ctrl+Shift+P` → gépeld be **Tasks: Run Task** → válaszd a **Run Agent HTTP Server**-t.
3. A feladat elindítja a szervert, debugpy csatlakoztatva a `5679` porton, és az ügynök a `8088` porton.
4. Várd meg, amíg a kimenet megjeleníti az indítási üzenetet, majd a szerver saját készenléti üzenetét (közben más napló sorok jelennek meg):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### B lehetőség: F5 használata (hibakereső mód)

1. Nyomd meg `F5` → válaszd a **Debug Local Agent HTTP Server**-t.
2. A szerver teljes töréspont támogatással indul – hasznos MCP válaszok vagy ügynök kimenetek vizsgálatához.

---

## 2. lépés: Nyisd meg az Agent Inspectort

1. Nyomd meg `Ctrl+Shift+P` → gépeld be **Foundry Toolkit: Open Agent Inspector**.
2. Az Agent Inspector megnyílik, VS Code panelként, csatlakozva `http://localhost:8088`-hoz.
3. Látni fogod, hogy az ügynök felület készen áll az üzenetek fogadására.

![Agent Inspector megnyitva és készen áll – Playground a köszöntő üzenetet mutatja](../../../../../translated_images/hu/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Ha az Agent Inspector nem nyílik meg:** Győződj meg róla, hogy a szerver teljesen elindult (látod a `Running on http://0.0.0.0:8088` naplót). Ha a 5679-es port foglalt, lásd a [8. modul – Hibakeresés](08-troubleshooting.md) részt.

---

## 2b. lépés: (Opcionális) Nyisd meg a Workflow Visualizert

A Foundry Toolkit valós idejű **Workflow Visualizert** tartalmaz, amely megmutatja, hogyan lépnek kölcsönhatásba az ügynökök a gráf végrehajtása során. Ez különösen hasznos többügynökös hibakereséshez.

1. Nyomd meg `Ctrl+Shift+P` → gépeld be **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. Egy új VS Code fül nyílik meg, amely a futó végrehajtási gráfot mutatja.
3. Ahogy üzeneteket küldesz az Agent Inspectorban, a visualizer automatikusan frissül – a zöld csomópontok jelzik a befejezett ügynököket, az animált élek pedig a közötük adatfolyamokat.

> **Portütközés:** Ha a visualizer port már foglalt, változtasd meg a VS Code Beállításokban → **Extensions** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## 3. lépés: Fuss végig alapvető teszteket

Futtasd le ezt a két tesztet sorrendben. Mindegyik egyre több munkafolyamat elemet teszt.

### 1. teszt: Alapvető önéletrajz + munkaköri leírás

Illeszd be a következőt az Agent Inspectorba:

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Várt kimeneti struktúra:**

A válasznak az összes négy ügynök kimenetét kell tartalmaznia sorban:

1. **Önéletrajz elemző kimenete** – Két felcímkézett szekció: `[PARSED RESUME]` (jelölt profilja csoportosított készségekkel) és `[JOB DESCRIPTION PASS-THROUGH]` (szó szerinti munkaköri leírás, ami a JD Agentnek ad inputot)
2. **JD Agent kimenete** – Strukturált követelmények, elválasztva a kötelező és az előnyös készségekre
3. **Matching Agent kimenete** – Illeszkedési pontszám (0-100) részletezéssel, egyező készségek, hiányzó készségek, hiátusok
4. **Gap Analyzer kimenete** – Egyedi hiátuskártyák minden hiányzó készségről, mindegyik Microsoft Learn URL-ekkel

![Agent Inspector teljes választ mutat illeszkedési pontszámmal, hiátuskártyákkal és Microsoft Learn URL-ekkel](../../../../../translated_images/hu/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Agent Inspector válasz panel tanulási forrásokkal Microsoft Learn linkekkel](../../../../../translated_images/hu/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### Amit ellenőrizni kell az 1. tesztben

| Ellenőrzés | Várt eredmény | Átment? |
|-------|----------|-------|
| A válasz tartalmaz illeszkedési pontszámot | 0–100 közötti szám részletezéssel | |
| Az egyező készségek fel vannak sorolva | Python, CI/CD (részben), stb. | |
| A hiányzó készségek fel vannak sorolva | Azure, Kubernetes, Terraform, stb. | |
| Mindegyik hiányzó készségről van hiátuskártya | Egy kártya készségenként | |
| Microsoft Learn URL-ek jelen vannak | Valós `learn.microsoft.com` linkek | |
| Nincsenek hibák a válaszban | Tiszta, strukturált kimenet | |

### 2. teszt: Szélsőséges eset – magas illeszkedésű jelölt

Illessz be egy önéletrajzot, amely szoros megfelelést mutat a munkaköri leíráshoz, hogy megesdőzz a GapAnalyzer viselkedéséről:

```
Resume:
Alex Chen
Senior Cloud Engineer with 7 years of experience.
Skills: Python, Azure (AKS, Functions, DevOps), Kubernetes, Terraform, CI/CD (GitHub Actions, Azure Pipelines), Go, Prometheus, Grafana, cost optimization.
Certifications: Azure Solutions Architect Expert, Azure DevOps Engineer Expert.
Led infrastructure migration to Azure for 3 enterprise clients.
Education: M.S. Computer Science, Tech University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Várt viselkedés:**
- Az illeszkedési pontszám **80+** lesz (a legtöbb készség egyezik)
- A hiátuskártyák inkább a csiszolásra/interjúra való felkészülésre fókuszálnak majd, nem az alapvető tanulásra
- A GapAnalyzer utasítása így szól: "Ha az illeszkedés >= 80, fókuszálj a csiszolásra/interjúra való felkészülésre"

---

## 4. lépés: Teszteld saját adataiddal (opcionális)

Próbáld meg beilleszteni a saját önéletrajzodat és egy valós munkaköri leírást. Ez segít ellenőrizni:

- Az ügynökök kezelik a különböző önéletrajz-formátumokat (időrendi, funkcionális, hibrid)
- A JD Agent kezeli a különböző JD stílusokat (felsorolás, bekezdések, strukturált)
- Az MCP eszköz releváns forrásokat ad vissza valós készségekhez
- A hiátuskártyák személyre szabottak a te háttéredhez

> **Adatvédelem – A útvonal (Foundry felhő):** Az önéletrajz és JD szöveg az Azure OpenAI telepítésedre kerül az inferenciához. Nem kerül naplózásra vagy tárolásra a workshop infrastruktúrában. Ha szeretnéd, használj helyettesítő neveket (pl. „Jane Doe”).
>
> **Adatvédelem – B útvonal (Foundry helyi):** Mind a négy ügynök inferenciája teljes egészében a te eszközödön fut. Az önéletrajzod és a munkaköri leírás szövege **soha nem hagyja el a gépedet**. Az egyetlen kimenő hívás az MCP eszköz részéről történik erőforrások lekérésére a `https://learn.microsoft.com/api/mcp`-ról; ez a lekérdezés csak a készség nevét tartalmazza, nem a személyes adataidat.

---

### Ellenőrző pont

- [ ] A szerver sikeresen elindult a `8088` porton (a naplóban megjelenik `Running on http://0.0.0.0:8088`)
- [ ] Az Agent Inspector megnyílt és csatlakozott az ügynökhöz
- [ ] 1. teszt: Teljes válasz illeszkedési pontszámmal, egyező/hiányzó készségekkel, hiátuskártyákkal és Microsoft Learn URL-ekkel
- [ ] 2. teszt: Magas illeszkedésű jelölt 80+ pontszámmal és csiszolásra fókuszáló ajánlásokkal
- [ ] Minden hiátuskártya jelen van (egy kártya hiányzó készségenként, nincs levágás)
- [ ] Nincsenek hibák vagy stack tracek a szerver terminálban

---

**Előző:** [04 – Orchestration Patterns](04-orchestration-patterns.md) · **Következő:** [06 – Telepítés a Foundry-ba →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->