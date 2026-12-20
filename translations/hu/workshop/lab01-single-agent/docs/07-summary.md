# 7. modul – Összefoglalás és következő lépések

⏱️ ~5 perc

**Gratulálunk!** Létrehoztál, teszteltél és (ha az A útvonalon haladsz) üzembe helyeztél egy hosztolt AI-ügynököt a Microsoft Foundry és a Foundry Toolkit for VS Code használatával.

---

## Amit létrehoztál

Egy **"Magyarázd el úgy, mintha vezető lennék"** ügynököt, amely:
- HTTP-n keresztül fogad műszaki incidensjelentéseket vagy működési frissítéseket (`POST /responses`)
- Ezeket közérthető vezetői összefoglalókká alakítja
- Strukturált kimeneti formátumot követ (Mi történt / Üzleti hatás / Következő lépés)
- Elutasítja a témán kívüli kéréseket és a promptinjekciós kísérleteket
- Konténerizált, hosztolt ügynökként fut a Microsoft Foundry Agent Service-ben

---

## Elsajátított alapfogalmak

| Fogalom | Amit gyakoroltál |
|---------|-------------------|
| **Az Agent Framework architektúrája** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` folyamat |
| **A hosztolt ügynök életciklusa** | Váz létrehozása → Konfigurálás → Helyi tesztelés → Üzembe helyezés → Ellenőrzés a felhőben |
| **Rendszerprompt-tervezés** | Szerep, célközönség, kimeneti formátum, szabályok, biztonsági korlátozások és példák |
| **Helyi és hosztolt környezet közötti különbségek** | Identitás (személyes hitelesítő adat vagy felügyelt identitás), végpont, hálózati útvonal |
| **Biztonsági korlátok** | Védekezés a promptinjekció ellen, szerepkövetés, szélső esetek megfelelő kezelése |
| **A Foundry Toolkit munkafolyamata** | Projekt létrehozása, modell üzembe helyezése, ügynökváz létrehozása, Agent Inspector, üzembe helyezés egyetlen kattintással |

---

## Amit elvégeztél

### A útvonal (Foundry-előfizetés)

- [x] Beállítottad a Foundry Toolkitet, létrehoztál egy Foundry-projektet üzembe helyezett modellel
- [x] Létrehoztál egy hosztolt ügynökvázat automatikusan generált projektstruktúrával
- [x] Biztonsági szabályokat tartalmazó, strukturált utasításokat írtál az ügynöknek
- [x] Helyileg tesztelted 3 működési forgatókönyvvel (Agent Inspector)
- [x] Üzembe helyezted a Foundry Agent Service-ben (konténerizált)
- [x] Ellenőrizted a felhőbeli játszótéren 4 szélső esetet vizsgáló/biztonsági teszttel

### B útvonal (Foundry Local)

- [x] Beállítottad a Foundry Toolkitet egy helyi modellvégponttal
- [x] Létrehoztál egy hosztolt ügynökprojektet
- [x] Biztonsági szabályokat tartalmazó, strukturált utasításokat írtál az ügynöknek
- [x] Helyileg tesztelted 3 működési forgatókönyvvel
- [x] Ellenőrizted az ügynök viselkedését felhőerőforrások nélkül

---

## Következő lépések

### Folytasd a tanulást

| Erőforrás | Leírás |
|----------|-------------|
| **[02. labor – Többügynökös összehangolás](../../lab02-multi-agent/docs/README.md)** | Hozz létre egy 4 ügynökből álló munkafolyamatot (Önéletrajz → Álláshoz való illeszkedés értékelő) összehangolási mintákkal |
| **[Adj eszközöket az ügynöködhöz](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Kapcsolj hozzá API-kat, adatbázisokat vagy egyéni függvényeket az Eszközkatalóguson keresztül |
| **[Adj hozzá tudásanyagot (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Alapozd meg az ügynök válaszait dokumentumokkal, vektortárolókkal vagy Bing-kereséssel |
| **[A Microsoft Foundry dokumentációja](https://learn.microsoft.com/azure/foundry/)** | A platform teljes referenciája |
| **[Az Agent Framework SDK referenciája](https://learn.microsoft.com/agent-framework/)** | API-dokumentáció a `agent-framework` csomaghoz |
| **[Foundry Toolkit – Újdonságok](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Bővítménykiadások megjegyzései és változásnaplója |

### Ötletek az ügynököd továbbfejlesztéséhez

- **Adj hozzá dátumkezelő eszközt** – Az ügynök az összefoglalókban jelezheti, hogy „a mai napon” mi a helyzet
- **Kapcsold össze egy incidensadatbázissal** – Eszközfüggvényen keresztül kérhet le valós incidensadatokat
- **Adj hozzá Bing-alapú háttérinformáció-kereső eszközt** – Az ügynök további kontextusért rákereshet a friss hírekre
- **Próbálj ki különböző modelleket** – Hasonlítsd össze a `gpt-4.1` és a `gpt-4.1-mini` kimenetének minőségét
- **Értékeld a Foundry használatával** – Az Értékelések funkcióval nagy léptékben mérheted az ügynök minőségét

### B útvonalon haladóknak: áttérés felhőbeli üzembe helyezésre

Ha készen állsz a felhőbeli üzembe helyezésre:
1. Szerezz be egy Azure-előfizetést ([azure.microsoft.com/ingyenes](https://azure.microsoft.com/free/))
2. Végezd el a [01. modul – Beállítás](01-setup.md#step-2-set-up-based-on-your-access) (projekt létrehozása, modell üzembe helyezése, RBAC-hozzárendelés)
3. Frissítsd a `.env` a Foundry-projekt végpontjával és az üzembe helyezett modell nevével
4. Folytasd innen: [05. modul – Üzembe helyezés a Foundryban](05-deploy-to-foundry.md)

---

## Erőforrások törlése (nem kötelező)

Ha el szeretnéd távolítani a műhelymunka során létrehozott Azure-erőforrásokat:

### 1. lehetőség: Az erőforráscsoport törlése (mindent eltávolít)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### 2. lehetőség: Csak a hosztolt ügynök törlése

1. Nyisd meg a [ai.azure.com](https://ai.azure.com) oldalt → a projektedet → **Létrehozás** → **Ügynökök**.
2. Kattints az ügynöködre → kattints a **Törlés**.

### 3. lehetőség: A modell üzembe helyezésének törlése

1. A Foundry oldalsávján bontsd ki a projektedet → **Modellek**.
2. Kattints jobb gombbal a modell üzembe helyezésére → **Törlés**.

> **Költségekkel kapcsolatos megjegyzés:** A hosztolt ügynökök csak futás közben járnak költséggel. Ha leállítod vagy törlöd az ügynököt, nem keletkezik folyamatos díj. A modell üzembe helyezése kis díjjal járhat a lefoglalt kapacitásért – töröld, ha már nincs rá szükséged.

---

**Előző:** [06 – Ellenőrzés a játszótéren](06-verify-in-playground.md) · **Következő:** [08 – Hibaelhárítás (Referencia) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->