# 5. modul - Telepítés a Foundry Agent Service-be

⏱️ ~10 perc

> ⚠️ **B utak felhasználói:** Ehhez a modulhoz Foundry előfizetés szükséges. Ha Foundry Local-t használsz, ugorj a [7. modul - Összefoglaló](07-summary.md) ponthoz. Sikeresen befejezted a helyi fejlesztési munkafolyamatot!

Ebben a modulban telepíted a helyben tesztelt agentet a Microsoft Foundry-ba mint **Hosted Agent**. A telepítés során egy konténerkép épül, amit feltöltünk az Azure Container Registry-be, és elindítjuk az agentet a Foundry kezelt infrastruktúráján.

### Telepítési folyamat

```mermaid
flowchart LR
    A["Dockerfile
    main.py"] -->|docker build| B["Container
    Image"]
    B -->|docker push| C["Azure Container
    Registry (ACR)"]
    C -->|register agent| D["Foundry Agent
    Service"]
    D -->|start container| E["/responses
    endpoint ready"]

    style A fill:#9B59B6,color:#fff
    style B fill:#9B59B6,color:#fff
    style C fill:#E67E22,color:#fff
    style D fill:#3498DB,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## Előfeltételek ellenőrzése

A telepítés előtt ellenőrizd:

- [ ] Az ügynök teljesíti mindhárom helyi forgatókönyvet a [04. modulból](04-test-locally.md)
- [ ] Rendelkezel az **Azure AI User** szerepkörrel a projektszinten ([01. modul, RBAC hozzárendelése](01-setup.md#deploy-a-model--assign-rbac))
- [ ] Be vagy jelentkezve az Azure-ba a VS Code-ban (a Fiókok ikon a nevedet mutatja)

---

## 1. lépés: Indítsd el a telepítést

### A lehetőség: Telepítés az Agent Inspectorból (ajánlott)

Ha nyitva van az Agent Inspector (a tesztelésből):
1. Kattints a jobb felső sarokban a **Deploy** gombra (felhő ikon ↑).

### B lehetőség: Telepítés a Parancspalettából

1. Nyomd meg `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent**.

---

## 2. lépés: Konfiguráld a telepítést

A varázsló a következőket kérdezi:

![Projekt konfiguráció](../../../../../translated_images/hu/05-foundry-project-setup.ca6ad16a6484e054.webp)

| Kérés | Kiválasztás |
|--------|-----------|
| **Előfizetés** | A te Azure előfizetésed |
| **Célprojekt** | A te Foundry projekted (pl. `workshop-agents`) |

Kattints a **tovább** gombra az ügynök konfigurálásához.

![Alapbeállítások konfigurációja](../../../../../translated_images/hu/05-configure-basics.4d5f3d6b0d96f033.webp)

| Kérés | Kiválasztás |
|--------|-----------|
| **Telepítési mód** | Konténer |
| **Konténer regisztráció** | **Alapértelmezett ACR** (a Microsoft Foundry létrehoz és kezel egyet neked) |
| **Telepítés ide** | Új Ügynök (név, `executive-summary-agent`) |

Kattints a **tovább** gombra az ügynök áttekintéséhez és telepítéséhez.

![Áttekintés és telepítés](../../../../../translated_images/hu/05-review-deploy.12b449d426bff886.webp)

| Kérés | Kiválasztás |
|--------|-----------|
| **CPU és memória** | **0,5 CPU mag, 1,0 Gi memória** (az alapértelmezett - elegendő a tanfolyamhoz) |

---

## 3. lépés: Telepítés és felügyelet

1. Kattints a **Deploy** gombra.
2. Figyeld az **Output** panelt (válaszd a legördülőből a **Microsoft Foundry**-t).
3. A telepítés az alábbi szakaszokon megy keresztül:
   - **Docker build** - készíti el a konténert a Dockerfile alapján
   - **Docker push** - feltölti a képet az ACR-be (első telepítéskor 1–3 perc)
   - **Ügynök regisztráció** - létrehozza a hosztolt ügynököt a Foundry-ban
   - **Konténer indítása** - a rendszer által kezelt identitással indul

4. Amikor kész, megjelenik egy értesítés:
   > **executive-summary-agent sikeresen telepítve lett.** `View logs` `Run agent`

5. Kattints a **Run agent** gombra az Agent Playground megnyitásához.

![A telepítés sikeressége megjelenítve az Agent Playground futó státuszával](../../../../../translated_images/hu/05-deployed-asset.b59e6a5eef31c0b1.webp)

### A telepítés állapotának értékei

| Állapot | Jelentés |
|--------|---------|
| **Fut** | Konténer készen áll, az ügynök válaszol |
| **Függőben** | A konténer indul - várj 30–60 másodpercet |
| **Sikertelen** | Ellenőrizd a naplókat (lásd hibakeresés lent) |

---

## Gyakori telepítési hibák

| Hiba | Ok | Megoldás |
|-------|-----------|-----|
| `agents/write` jogosultság megtagadva | Hiányzik az **Azure AI User** szerepkör a projektszinten | [01. modul, RBAC hozzárendelése](01-setup.md#deploy-a-model--assign-rbac) |
| Docker nem fut | A Docker Desktop nincs elindítva | Indítsd el a Docker Desktopot → ellenőrizd a `docker info` |
| ACR jogosultság | A kezelt identitás nem tudja lehúzni a képet | Lásd [08. modul - hibakeresés](08-troubleshooting.md) |

---

### ✅ Ellenőrzőpont

- [ ] A telepítés hibamentesen befejeződött
- [ ] Az ügynök megjelenik a **Hosted Agent** fülön, ha a projekted alatt a Foundry Toolkit oldalsávban a **Agents**-re kattintasz
- [ ] A konténer állapota **Fut**
- [ ] Megnyílt az Agent Playground fül, és láthatók az ügynök részletei és az végpont URL-je

---

**Előző:** [04 - Teszt helyileg](04-test-locally.md) · **Következő:** [06 - Ellenőrzés a Playgroundban →](06-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->