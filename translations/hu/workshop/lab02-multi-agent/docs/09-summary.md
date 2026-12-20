# 9. modul – összefoglaló és következő lépések

⏱️ ~5 perc

**Gratulálunk!** Felépítettél, teszteltél és (ha az A útvonalon vagy) üzembe helyeztél egy többügynökös munkafolyamatot a Microsoft Foundry és a Foundry Toolkit for VS Code használatával.

---

## Amit felépítettél

A **Önéletrajz–állásilleszkedés-értékelő** – egy többügynökös, üzemeltetett munkafolyamat, amely:
- HTTP-n keresztül fogad önéletrajzot és álláshirdetést (`POST /responses`)
- Négy specializált ügynököt futtat egymás utáni folyamatban – mindegyik továbbítja a szükséges adatokat a következő ügynöknek
- Illeszkedési pontszámot ad vissza (0–100 közötti, részletezéssel), készség- és tanúsítványhiány-listát, valamint személyre szabott tanulási útvonalat, amely minden hiányhoz valódi Microsoft Learn-hivatkozásokat tartalmaz
- Meghívja a Microsoft Learn MCP-kiszolgálót (`https://learn.microsoft.com/api/mcp`) hivatalos tananyagok lekéréséhez minden azonosított készséghiányhoz
- Egyetlen konténerizált, üzemeltetett ügynökként fut a Microsoft Foundry Agent Service-ben

---

## Elsajátított alapfogalmak

| Fogalom | Mit próbáltál ki |
|---------|-------------------|
| **Többügynökös vezénylés** | `WorkflowBuilder` egymás utáni folyamat a következővel: `add_edge()` |
| **Ügynökök specializációja** | Négy célzott ügynök többre képes, mint egy általános célú ügynök |
| **Tartalom-útválasztó minta** | A ResumeParser útválasztóként is működik – megőrzi a JD szövegét egy `[JOB DESCRIPTION PASS-THROUGH]` szakaszban, hogy a későbbi ügynökök hozzáférhessenek (szükséges, mert `context_mode="last_agent"` azt jelenti, hogy csak a `start_executor` látja a nyers felhasználói üzenetet) |
| **Tartalomtovábbítási minta** | A JD Agent továbbítja `[PARSED RESUME PASS-THROUGH]` előre, így a MatchingAgent mindkét profilt megkapja; elkerüli azt a fan-in gráfok okozta kettős aktiválást, amelyet a VAGY-szemantika vált ki |
| **MCP-eszköz integrációja** | `@tool` + `streamable_http_client` külső MCP-kiszolgáló meghívásával |
| **Üzemeltetett ügynök életciklusa** | Váz létrehozása → Konfigurálás → Helyi tesztelés → Üzembe helyezés → Ellenőrzés a felhőben |
| **`context_mode="last_agent"`** | Minden végrehajtó csak a közvetlenül előtte álló elem kimenetét látja |
| **Foundry Toolkit-munkafolyamat** | Vázlétrehozó varázsló, Agent Inspector, Workflow Visualizer, üzembe helyezés egyetlen kattintással |

---

## Amit elvégeztél

<details open>
<summary><strong>🅰️ A útvonal – Foundry-előfizetés</strong></summary>

- [x] Ellenőrizted az 01. labor beállítását: a projekt, a modell és az RBAC továbbra is aktív
- [x] Többügynökös projektet hoztál létre a Workflows-sablonnal
- [x] Megírtad négy ügynök utasításkészletét (ResumeParser, JD Agent, MatchingAgent, GapAnalyzer)
- [x] Integráltad a Microsoft Learn MCP-eszközt a következővel: `streamable_http_client`
- [x] Összekötötted a munkafolyamat gráfját a következővel: `WorkflowBuilder` (egymás utáni folyamat tartalomtovábbítással)
- [x] Helyben tesztelted 2 ellenőrző teszttel (Agent Inspector) – illeszkedési pontszám, hiánykártyák és MCP-URL-ek
- [x] Üzembe helyezted a Foundry Agent Service-ben (konténerizálva, felügyelt identitással)
- [x] Ellenőrizted a felhőbeli játszótéren – az eredmények szerkezete megegyezik a helyi eredményekével

</details>

<details open>
<summary><strong>🅱️ B útvonal – Foundry Local</strong></summary>

- [x] Ellenőrizted az 01. labor beállítását: a Foundry Local egy helyi modellel fut
- [x] Többügynökös projektet hoztál létre a Workflows-sablonnal
- [x] Megírtad a négy ügynök utasításkészletét, és összekötötted a munkafolyamat gráfját
- [x] Integráltad a Microsoft Learn MCP-eszközt
- [x] Helyben tesztelted 2 ellenőrző teszttel
- [x] Ellenőrizted a többügynökös működést felhőerőforrások nélkül

</details>

---

## Következő lépések

### Folytasd a tanulást

| Erőforrás | Leírás |
|----------|-------------|
| **[Agent Framework SDK-referencia](https://learn.microsoft.com/agent-framework/)** | API-dokumentáció a következőhöz: `agent-framework-foundry`, `WorkflowBuilder`, `AgentExecutor` |
| **[MCP-eszközkatalógus](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)** | Ügynökök csatlakoztatása más MCP-kiszolgálókhoz (Bing, GitHub, egyéni) |
| **[Tudás hozzáadása (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Dokumentumokkal, vektortárakkal vagy Bing-kereséssel alapozd meg az ügynökök válaszait |
| **[Foundry Evaluations](https://learn.microsoft.com/azure/foundry/concepts/evaluation-overview)** | Mérd az ügynökök minőségét nagy léptékben, automatizált kiértékelőkkel |
| **[Microsoft Foundry-dokumentáció](https://learn.microsoft.com/azure/foundry/)** | A teljes platform referenciája |
| **[Foundry Toolkit – Újdonságok](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | A bővítmény kiadási megjegyzései és változásnaplója |

### Ötletek a munkafolyamat bővítésére

- **Adj hozzá egy ötödik ügynököt** – Egy interjúfelkészítő, amely a hiányjelentés alapján várható interjúkérdéseket állít össze
- **Adj hozzá egy Bing-alapú adatforrás-eszközt** – Engedd, hogy a JD Agent hasonló álláshirdetésekre keressen, és ezekkel egészítse ki a követelményeket
- **Csatlakozz egy önéletrajz-adatbázishoz** – Töltsd be a jelöltek profilját egy adatbázisból egy egyéni `@tool`
- **Próbálj ki különböző modelleket** – Hasonlítsd össze a `gpt-4.1` és a `gpt-4.1-mini` kimeneti minőségét és késleltetését
- **Értékeld a Foundry használatával** – A Foundry Evaluations funkciójával pontozd az illeszkedési jelentéseket egy arany standard adatkészlet alapján

### B útvonal felhasználóinak: áttérés felhőbeli üzembe helyezésre

Ha készen állsz a felhőbeli üzembe helyezésre:
1. Szerezz be egy Azure-előfizetést ([azure.microsoft.com/ingyenes](https://azure.microsoft.com/free/))
2. Végezd el a következőt: [01. labor, 01. modul](../../lab01-single-agent/docs/01-setup.md) (projekt létrehozása, modell üzembe helyezése, RBAC-hozzárendelés)
3. Frissítsd a következőt: `.env` a Foundry-projekt végpontjával és a modell üzembe helyezésének nevével
4. Folytasd innen: [06. modul – Üzembe helyezés a Foundryban](06-deploy-to-foundry.md)

---

## Erőforrások törlése (nem kötelező)

Ha el szeretnéd távolítani a műhelymunka során létrehozott Azure-erőforrásokat:

### 1. lehetőség: Az erőforráscsoport törlése (mindent eltávolít)

```powershell
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### 2. lehetőség: Csak az üzemeltetett ügynök törlése

1. Nyisd meg ezt: [ai.azure.com](https://ai.azure.com) → a projekted → **Build** → **Agents**.
2. Keresd meg ezt: **PersonalCareerCopilot** → kattints a **Delete gombra**.

### 3. lehetőség: A modell üzembe helyezésének törlése

1. A Foundry oldalsávján bontsd ki a projektedet → **Models**.
2. Kattints jobb gombbal a modell üzembe helyezésére → **Delete**.

> **Költségekkel kapcsolatos megjegyzés:** Az üzemeltetett ügynökök csak futás közben járnak költséggel. Ha leállítod vagy törlöd az ügynököt, nem merül fel folyamatos díj. A modell üzembe helyezése kis díjjal járhat a lefoglalt kapacitásért – ha már nincs rá szükséged, töröld.

---

**Előző:** [08 – Hibaelhárítás](08-troubleshooting.md) · **Kezdőlap:** [02. labor – README](../README.md) · [A műhelymunka kezdőlapja](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->