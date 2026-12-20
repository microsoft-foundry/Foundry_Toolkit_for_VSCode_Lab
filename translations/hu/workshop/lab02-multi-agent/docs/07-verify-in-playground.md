# 7. modul – Ellenőrzés a Playgroundban

⏱️ ~10 perc

Ebben a modulban a telepített többügynökös munkafolyamatot teszteled a VS Code-ban és a Foundry Portalon, és meggyőződsz arról, hogy az ügynök ugyanúgy viselkedik, mint a helyi tesztelés során.

---

## Miért teszteljünk újra a telepítés után?

A hosztolt környezet néhány fontos szempontból eltér a helyitől:

| | Helyi | Hosztolt |
|--|-------|--------|
| **Identitás** | Saját bejelentkezés (`DefaultAzureCredential`) | Ügynökönként dedikált Entra-identitás (a telepítéskor automatikusan létrehozva) |
| **Végpont** | `http://localhost:8088/responses` | A Foundry Agent Service által felügyelt URL |
| **Hálózat** | Saját gép → Azure OpenAI + MCP | Azure gerinchálózat (kisebb késleltetés) |

A hibásan beállított környezeti változók, az RBAC-problémák vagy a blokkolt MCP-kimenő hívások itt jelentkeznek először.

---

## A lehetőség: Tesztelés a VS Code Playgroundban (elsőként ajánlott)

### 1. lépés: Navigálj a hosztolt ügynökhöz

1. Kattints a **Foundry Toolkit** ikonra a Tevékenységsávon.
2. A **Saját erőforrások**, alatt kattints az **Ügynökök** elemre a projekted alatt, válaszd ki a **Hosztolt ügynök** lapot, majd kattints az ügynöködre.

![A hosztolt ügynök Playgroundja megnyitva a Részletek lapon; a Telepítés részletei az ügynök állapotát Futóként mutatják](../../../../../translated_images/hu/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### 2. lépés: Ellenőrizd az állapotot

1. A **hosztolt ügynök Playgroundja** a **Részletek** lapon nyílik meg.
2. Ellenőrizd, hogy a **Telepítés részletei** → **Állapot** mezője **aktív** (értéket mutat-e. A VS Code „Futó” vagy „Elindítva” állapotot jeleníthet meg – mindkettő ugyanazt, az üzemkész állapotot jelenti.).

### 3. lépés: Nyisd meg a Playgroundot

1. Kattints a **Playground** lapra.
2. Egy csevegőablak nyílik meg a VS Code egyik lapján.

### 4. lépés: Futtasd a füstteszteket

Futtasd le az alábbi három füsttesztet – az 1. teszt az [5. modulból](05-test-locally.md)származó promptot használja újra. Írd be az egyes üzeneteket a Playground beviteli mezőjébe, majd nyomd meg a **Küldés** (vagy az **Enter**).

#### 1. teszt – Teljes önéletrajz + álláshirdetés (szokásos folyamat)

Illeszd be az 5. modul 1. tesztjéből a teljes önéletrajz + álláshirdetés promptot (Jane Doe + vezető felhőmérnök a Contoso Ltd.-nél).

**Elvárt eredmény:**
- Illeszkedési pontszám részletes számítással (100 pontos skála)
- Illeszkedő készségek szakasz
- Hiányzó készségek szakasz
- **Külön hiánykártya minden hiányzó készséghez** Microsoft Learn URL-ekkel
- Tanulási ütemterv idővonallal

#### 2. teszt – Rövid, gyors teszt (minimális bemenet)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Elvárt eredmény:**
- Alacsonyabb illeszkedési pontszám (< 40)
- Őszinte értékelés szakaszos tanulási tervvel
- Több hiánykártya (AWS, Kubernetes, Terraform, CI/CD, tapasztalati hiány)

#### 3. teszt – Nagyfokú illeszkedésű jelölt

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Elvárt eredmény:**
- Magas illeszkedési pontszám (≥ 80)
- A hangsúly az interjúra való felkészültségen és a finomhangoláson van
- Kevés vagy egyetlen hiánykártya sem
- Rövid, a felkészülésre összpontosító ütemterv

### 5. lépés: Hasonlítsd össze a helyi eredményekkel

Nyisd meg az 5. modulból származó jegyzeteidet vagy böngészőlapodat, ahová elmentetted a helyi válaszokat. Minden tesztnél ellenőrizd:

- A válasznak ugyanaz a **felépítése** (illeszkedési pontszám, hiánykártyák, ütemterv)?
- Ugyanazt a **pontozási szempontsort** (követi-e (100 pontos bontás)?)?
- Továbbra is szerepelnek a **Microsoft Learn URL-ek** a hiánykártyákban?
- Van-e **külön hiánykártya minden hiányzó készséghez** (csonkolás nélkül?)?

> **Az apró megfogalmazásbeli eltérések normálisak** – a modell nem determinisztikus. A felépítésre, a pontozás következetességére és az MCP-eszközök használatára összpontosíts.

---

## B lehetőség: Tesztelés a Foundry Portalon

A [Foundry Portal](https://ai.azure.com) webalapú Playgroundot kínál, amely hasznos lehet a csapattagokkal vagy érdekelt felekkel való megosztáshoz.

### 1. lépés: Nyisd meg a Foundry Portalt

1. Nyisd meg a böngészőt, és navigálj ide: [https://ai.azure.com](https://ai.azure.com).
2. Jelentkezz be ugyanazzal az Azure-fiókkal, amelyet a műhelymunka során végig használtál.

### 2. lépés: Navigálj a projektedhez

1. A kezdőlapon keresd meg a **Legutóbbi projektek** elemet a bal oldali oldalsávon.
2. Kattints a projekted nevére (például `workshop-agents`).
3. Ha nem látod, kattints az **Összes projekt** elemre, majd keress rá.

### 3. lépés: Keresd meg a telepített ügynököt

1. A projekt bal oldali navigációs sávján kattints a **Létrehozás** → **Ügynökök** (elemre, vagy keresd meg az **Ügynökök** szakaszt.).
2. Megjelenik az ügynökök listája. Keresd meg a telepített ügynöködet (például `PersonalCareerCopilot`).
3. Kattints az ügynök nevére a részleteket tartalmazó oldal megnyitásához.

### 4. lépés: Nyisd meg a Playgroundot

1. Az ügynök oldala a **Playground** lapon nyílik meg. Ha egy másik lap van kiválasztva, kattints a **Playground**.
2. Ellenőrizd, hogy a jobb felső sarokban lévő **Verzió** választóban az imént telepített verzió látható-e.
3. Megnyílik egy csevegőfelület.

### 5. lépés: Futtasd le ugyanazokat a füstteszteket

Ismételd meg a fenti, a VS Code Playgroundról szóló szakasz mindhárom tesztjét. Hasonlítsd össze az egyes válaszokat a helyi eredményekkel ( (5. modul) ), valamint a VS Code Playground eredményeivel ( (a fenti A lehetőség).).

---

## A többügynökös működés sajátos ellenőrzése

Az alapvető helyesség mellett ellenőrizd ezeket a többügynökös működésre jellemző viselkedéseket is:

### MCP-eszközök végrehajtása

| Ellenőrzés | Ellenőrzés módja | Sikerfeltétel |
|-------|---------------|----------------|
| Az MCP-hívások sikeresek | A hiánykártyák tartalmaznak `learn.microsoft.com` URL-eket | Valódi URL-eket, nem tartalék üzeneteket |
| Több MCP-hívás | Minden magas/vagy közepes prioritású hiányhoz tartozik erőforrás | Nem csak az első hiánykártyához |
| Az MCP tartalék működése | Ha hiányoznak az URL-ek, ellenőrizd, hogy megjelenik-e tartalék szöveg | Az ügynök továbbra is létrehoz hiánykártyákat (URL-ekkel vagy azok nélkül) |

### Ügynökök összehangolása

| Ellenőrzés | Ellenőrzés módja | Sikerfeltétel |
|-------|---------------|----------------|
| Mind a 4 ügynök lefutott | A kimenetben szerepel az illeszkedési pontszám ÉS a hiánykártyák | A pontszám a MatchingAgenttől, a kártyák a GapAnalyzertől származnak |
| Szekvenciális végrehajtás | Ésszerű válaszidő (< 2 perc) | Ha > 3 perc, ellenőrizd a terminálnaplót a hibákért |
| Az adatáramlás integritása | A hiánykártyák az illesztési jelentésben szereplő készségekre hivatkoznak | Nincsenek az álláshirdetésben nem szereplő, hallucinált készségek |

---

## Értékelési szempontsor

Ezzel a szempontrendszerrel értékeld a többügynökös munkafolyamat hosztolt működését:

| # | Kritériumok | Sikerfeltétel | Megfelelt? |
|---|----------|---------------|-------|
| 1 | **Funkcionális helyesség** | Az ügynök az önéletrajz és az álláshirdetés alapján illeszkedési pontszámot és hiányelemzést ad | |
| 2 | **A pontozás következetessége** | Az illeszkedési pontszám 100 pontos skálát és részletes számítást használ | |
| 3 | **A hiánykártyák teljessége** | Külön kártya minden hiányzó készséghez (nincs csonkolva és összevonva) | |
| 4 | **MCP-eszközök integrációja** | A hiánykártyák valódi Microsoft Learn URL-eket tartalmaznak | |
| 5 | **A struktúra következetessége** | A kimenet felépítése megegyezik a helyi és a hosztolt futtatások között | |
| 6 | **Válaszidő** | A hosztolt ügynök teljes értékelés esetén 2 percen belül válaszol | |
| 7 | **Nincsenek hibák** | Nincsenek HTTP 500-as hibák, időtúllépések vagy üres válaszok | |

> A „megfelelt” eredmény azt jelenti, hogy mindhárom füstteszt mind a 7 kritériumnak megfelel legalább egy Playgroundban (VS Code vagy Portal).

---

## A Playground hibáinak elhárítása

| Jelenség | Valószínű ok | Megoldás |
|---------|-------------|-----|
| A Playground nem töltődik be | A tároló nincs `active` állapotban | Térj vissza ide: [6. modul](06-deploy-to-foundry.md)és ellenőrizd a telepítés állapotát. Várj, ha `creating` |
| Az ügynök üres választ ad | A modelltelepítés neve nem egyezik | Ellenőrizd, hogy a `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` megegyezik-e a telepített modellel |
| Az ügynök hibaüzenetet ad | [Hiányzik az RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) engedély | Rendeld hozzá a **[Foundry User](https://aka.ms/foundry-ext-project-role)** ((korábban Azure AI User) szerepkört) a projekt hatókörében |
| Nincsenek Microsoft Learn URL-ek a hiánykártyákban | Az MCP kimenő forgalma blokkolva van, vagy az MCP-kiszolgáló nem érhető el | Ellenőrizd, hogy a tároló eléri-e a `learn.microsoft.com`címet. Lásd: [8. modul](08-troubleshooting.md) |
| Csak 1 hiánykártya (csonkolva) | A GapAnalyzer utasításaiból hiányzik a „CRITICAL” blokk | Tekintsd át a következőt: [3. modul, 2.4. lépés](03-configure-agents.md) |
| Az illeszkedési pontszám jelentősen eltér a helyitől | Másik modellt vagy utasításokat telepítettek | Hasonlítsd össze a `agent.yaml` környezeti változókat a helyiekkel `.env`. Szükség esetén telepítsd újra |
| A Portalon „Az ügynök nem található” hiba jelenik meg | A telepítés még folyamatban van, vagy nem sikerült | Várj 2 percet, majd frissítsd az oldalt. Ha továbbra sem jelenik meg, telepítsd újra innen: [6. modul](06-deploy-to-foundry.md) |

---

### Ellenőrzőpont

- [ ] Tesztelted az ügynököt a VS Code Playgroundban – mindhárom füstteszt sikeres
- [ ] Tesztelted az ügynököt a [Foundry Portal](https://ai.azure.com) Playgroundjában – mindhárom füstteszt sikeres
- [ ] A válaszok felépítése következetes a helyi tesztelés eredményeivel (illeszkedési pontszám, hiánykártyák, ütemterv)
- [ ] A hiánykártyákban szerepelnek Microsoft Learn URL-ek (Az MCP-eszköz működik a hosztolt környezetben)
- [ ] Külön hiánykártya minden hiányzó készséghez (nincs csonkolás)
- [ ] A tesztelés során nincsenek hibák vagy időtúllépések
- [ ] Kitöltötted az értékelési szempontrendszert (mind a 7 kritérium megfelelt)

---

**Előző:** [06 – Telepítés a Foundryba](06-deploy-to-foundry.md) · **Következő:** [08 – Hibaelhárítás →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->