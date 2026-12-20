# Beállítás: bővítmény, projekt és modell

⏱️ ~15 perc

Ebben a modulban telepíti és ellenőrzi a Foundry Toolkit bővítményt, létrehoz (vagy csatlakozik egy) Foundry-projekthez, és telepít egy modellt, amelyet az ügynöke használni fog.

## 1. lépés: A Foundry Toolkit telepítése

**Foundry Toolkit for VS Code** az elsődleges bővítmény ehhez a workshophoz. Lehetővé teszi a projekt létrehozását, a modell telepítését, az ügynökváz létrehozását, a helyi tesztelést (Agent Inspector)és a felhőbe történő telepítést – mindezt a VS Code-ból.

1. Nyissa meg a VS Code-ot, majd nyomja meg a `Ctrl+Shift+X` billentyűt a **Bővítmények** panel megnyitásához.
2. Keressen rá erre: **Foundry Toolkit**.
3. Telepítse a **Foundry Toolkit for VS Code** (Kiadó: Microsoft, azonosító: `ms-windows-ai-studio.windows-ai-studio`).
4. A telepítés után a **Foundry Toolkit** ikonja megjelenik a tevékenységsávban (a bal oldali sávban).

> *Megjegyzés: A tevékenységsáv régebbi bővítményverziók esetén „AI TOOLKIT” feliratot jeleníthet meg. A működés ugyanaz.*

![A Foundry Toolkit ikonja ki van választva a VS Code tevékenységsávjában, az oldalsávon pedig a My Resources látható (projekt, a Models, Agents, Tools, Knowledge és Evaluations elemekkel) és a Developer Tools elemmel](../../../../../translated_images/hu/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## 2. lépés: Beállítás a hozzáférésnek megfelelően

> **Válassza ki az Önre vonatkozó útvonalat:** Nyissa le az alábbi, beállításának megfelelő szakaszt. Csak **az egyik** útvonalat kell végrehajtania.

<details>
<summary><strong>🅰️ A útvonal – Azure-felhő (Azure-előfizetés szükséges)</strong></summary>

### Azure CLI

1. Telepítés innen: [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Ellenőrzés: `az --version` (2.80.0+ verzió szükséges).
3. Bejelentkezés: `az login`

### Hitelesítési lehetőségek

A [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) a [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) szolgáltatást használja, amely sorrendben több hitelesítési módszert is megpróbál. Válassza ki a környezetének megfelelőt:

#### 1. lehetőség: VS Code-fiókok (workshopokhoz ajánlott)
1. Kattintson a **Accounts** ikonra (a személy sziluettjére) a VS Code bal alsó sarkában.
2. Válassza a **Sign in to use Microsoft Foundry** (vagy a **Sign in with Azure**).
3. lehetőséget. Megnyílik egy böngésző – jelentkezzen be azzal az Azure-fiókkal, amely hozzáfér az előfizetéséhez.
4. Térjen vissza a VS Code-ba. A bal alsó sarokban meg kell jelennie a fióknevének.

#### 2. lehetőség: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### 3. lehetőség: Szolgáltatásnév (Vállalati/CI)
Korlátozott hozzáférésű környezetek vagy CI/CD-folyamatok esetén állítsa be ezeket a környezeti változókat a `.env` fájlban:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **A működése `DefaultAzureCredential` így néz ki:** Először a környezeti változókat próbálja meg, majd a felügyelt identitást, a VS Code-os bejelentkezést, végül az Azure CLI-t – és az első sikeres módszert használja. Lásd: [a hitelesítőadat-lánc dokumentációja](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Telepítés: `winget install microsoft.azd` (Windows) vagy lásd a [telepítési útmutatót](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Ellenőrzés: `azd version`
3. Bejelentkezés: `azd auth login`

### Docker Desktop (nem kötelező)

A Dockerre csak akkor van szükség, ha helyben szeretne konténereket összeállítani. A Foundry-bővítmény automatikusan elvégzi az összeállítást a telepítés során.

1. Telepítés innen: [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Ellenőrzés: `docker info`

### Azure-előfizetés és RBAC

1. Jelentkezzen be itt: [portal.azure.com](https://portal.azure.com).
2. Lépjen ide: **Subscriptions** és ellenőrizze, hogy legalább egy előfizetés **Active**.
3. Állapota aktív-e. Jegyezze fel az **előfizetés-azonosítót** – erre az 01. modulban lesz szüksége.

![Az Azure Portal Subscriptions panelje egy aktív előfizetéssel és annak Subscription ID azonosítójával](../../../../../translated_images/hu/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC-forgatókönyvek táblázata

[Üzemeltetett ügynök](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) telepítéséhez **adatelérési műveleti** jogosultságok szükségesek, amelyeket a szokásos Azure- `Owner` és `Contributor` szerepkörök **nem** tartalmaznak. Az alábbi táblázat segítségével határozza meg, mely szerepkörökre van szüksége:

| Forgatókönyv | Szükséges szerepkörök | Hozzárendelés helye |
|----------|---------------|----------------------|
| Új Foundry-projekt létrehozása | **Azure AI Owner** a Foundry-erőforráson | Foundry-erőforrás az Azure Portalon |
| Telepítés meglévő projektbe (új erőforrások) | **Azure AI Owner** + **Contributor** az előfizetésen | Előfizetés + Foundry-erőforrás |
| Telepítés teljesen konfigurált projektbe | **Reader** a fiókon + **Azure AI User** a projekten | Fiók + projekt az Azure Portalon |
| Csak helyi tesztelés (nincs telepítés) | **Azure AI User** a projekten | Projekt az Azure Portalon |

> **Fontos tudnivaló:** Az Azure `Owner` és `Contributor` szerepkörök csak a *felügyeleti* jogosultságokat ((ARM-műveleteket))fedik le. Szüksége van a [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (vagy annál magasabb szintű szerepkörre) az *adatelérési műveletekhez* például a `agents/write` szerepkörre, amely az ügynökök létrehozásához és telepítéséhez szükséges.

## Csatlakozás Foundry-projekthez vagy projekt létrehozása

![Foundry Toolkit-parancsok a VS Code parancskatalógusában](../../../../../translated_images/hu/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Nyomja meg a `Ctrl+Shift+P` billentyűt → írja be: **Foundry Toolkit: Create Project** → válassza ki.
2. Válassza ki az **Azure-előfizetését** a legördülő listából.
3. Válasszon ki vagy hozzon létre egy **erőforráscsoportot** (például: `rg-hosted-agents-workshop`).
4. Válasszon ki egy **régiót** amely támogatja az üzemeltetett ügynököket: `East US`, `West US 2`vagy `Sweden Central`További információ: [régiók elérhetősége](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Adjon meg egy projektnevet (például: `workshop-agents`).
6. Várjon 2–5 percet a kiépítésre. A VS Code-ban megjelenik egy folyamatjelző értesítés.
7. Ha befejeződött, a projekt megjelenik a **Foundry Toolkit** oldalsávjában, a **My Resources**.

![A Foundry Toolkit oldalsávján a projekt a My Resources alatt látható, a Models és Agents csomópontokkal együtt](../../../../../translated_images/hu/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Modell telepítése és RBAC-hozzárendelés

Az üzemeltetett ügynöknek egy AI-modellre van szüksége a válaszok létrehozásához.

#### Modellválasztási mátrix
Az igényeitől függően különböző modellkategóriák közül választhat:

| Modell | Ajánlott felhasználás | Költség | Megjegyzések |
|-------|----------|------|-------|
| `gpt-4.1` | Kiváló minőségű, árnyalt válaszok | Magasabb | A legjobb eredmények, végső teszteléshez ajánlott |
| `gpt-4.1-mini/gpt-5-mini` | Gyors iteráció, alacsonyabb költség | Alacsonyabb | Jó választás a workshop fejlesztéséhez és a gyors teszteléshez |
| `gpt-4.1-nano` | Egyszerű feladatok | A legalacsonyabb | A legköltséghatékonyabb, de egyszerűbb válaszokat ad |

1. Nyomja meg a `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (parancsot, vagy kattintson a **Model Catalog** elemre az oldalsáv **Developer Tools** → **szakaszában.**).
2. Keressen rá erre: **gpt-4.1** a katalógusban.
3. Keresse meg az **OpenAI GPT-4.1-mini** (vagy a `gpt-5-mini` jobb minőségű modellt,) majd kattintson a **Deploy**.

![A Model Catalogban telepítésre elérhető gpt-4.1 modellek láthatók a Microsoft Foundryhoz](../../../../../translated_images/hu/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. A telepítési konfigurációban:
   - **Telepítés neve:** Hagyja meg az alapértelmezettet, vagy adjon meg egyéni nevet. **Jegyezze meg ezt a nevet.**
   - **Cél:** Válassza a **Deploy to Foundry Toolkit** lehetőséget → válassza ki a projektet.
5. Kattintson a **Deploy** gombra, és várjon 1–3 percet.

> **Javaslat:** A workshophoz használja ezt: `gpt-4.1-mini/gpt-5-mini` – gyors, megfizethető és jó eredményeket ad.

### Jegyezze fel az értékeket

A telepítés után jegyezze fel ezt a két értéket (ezekre a 03. modulban lesz szüksége):

| Érték | Hol található |
|-------|-----------------|
| **Projektvégpont** | Kattintson a projektre az oldalsávban → a részletek nézetben megjelenik az URL (például: `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Modelltelepítés neve** | Bontsa ki a projektet → **Models** → a telepített modell melletti név (például: `gpt-4.1-mini/gpt-5-mini`) |

### RBAC-szerepkör hozzárendelése

> ⚠️ **Ez a leggyakrabban kihagyott lépés.** A megfelelő szerepkör nélkül az 05. modulban a telepítés sikertelen lesz.

#### Melyik szerepkörre van szükségem?
A forgatókönyvtől függően az alábbi szerepkör-kombinációkra van szüksége:

| Forgatókönyv | Szükséges szerepkörök | Hozzárendelés helye |
|----------|---------------|----------------------|
| Új Foundry-projekt létrehozása | **Azure AI Owner** a Foundry-erőforráson | Foundry-erőforrás az Azure Portalon |
| Telepítés meglévő projektbe (új erőforrások) | **Azure AI Owner** + **Contributor** az előfizetésen | Előfizetés + Foundry-erőforrás |
| Telepítés teljesen konfigurált projektbe | **Reader** a fiókon + **Azure AI User** a projekten | Fiók + projekt az Azure Portalon |

**Fontos tudnivaló:** Az Azure `Owner` és `Contributor` szerepkörök csak a *felügyeleti* jogosultságokat fedik le. Szüksége van a **Azure AI User** (vagy annál magasabb szintű szerepkörre) az *adatelérési műveletekhez* például azokhoz, amelyek `agents/write` az ügynökök létrehozásához és telepítéséhez szükségesek.

1. Nyissa meg ezt: [portal.azure.com](https://portal.azure.com).
2. Keressen rá a **Foundry-projekt** nevére → kattintson a **"Foundry Toolkit project"** (típusú találatra, ne a fölérendelt fiókra).
3. Kattintson a **Access control (IAM)** elemre a bal oldali navigációban.
4. Kattintson a **+ Add** → **Add role assignment**.
5. **fülére:** Keressen rá erre: **Azure AI User**, válassza ki, majd kattintson a **Next**.
6. **Members:** fülére **Válassza a** User, group, or service principal **+ lehetőséget → kattintson a** Select members **elemre → keresse meg és válassza ki saját magát → kattintson a**.
7. Select **elemre, majd kattintson a** → **Review + assign** gombra ismét.
8. **Várjon 1–2 percet** a módosítás érvénybe lépésére.

> **Miért van szükség erre a szerepkörre??** Az Azure `Owner`/`Contributor` csak felügyeleti jogosultságokat ad. Az **Azure AI User** szerepkör biztosítja az `agents/write` ügynökök létrehozásához és telepítéséhez szükséges adatelérési műveletet. Lásd: [Foundry RBAC-dokumentáció](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Az Azure Portal Access Control IAM-oldalán az Azure AI User szerepkör-hozzárendelés látható](../../../../../translated_images/hu/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ B útvonal – Helyi / ingyenes csomag (Azure-előfizetés nem szükséges)</strong></summary>

### Foundry Local

A Foundry Local lehetővé teszi, hogy AI-modelleket futtasson a saját gépén – felhőfiók nélkül. A Foundry Toolkit segítségével, a modellkatalóguson keresztül az alábbiak szerint férhet hozzá a Foundry Local modelljeihez:

1. Nyissa meg a Foundry Toolkit bővítményt.
2. A Foundry Toolkit navigációjában lépjen a **Developer Tools** > részhez, majd válassza a **Model Catalog**
3. lehetőséget. **local** lehetőséget a navigációs sávon. 
4. Görgessen le a **Phi 4 Mini,** modellhez, és kattintson a **hozzáadás gombra** Egy felugró ablak jelzi, hogy a modell letöltése folyamatban van.
5. A modell letöltése után folytathatja a következő lépéssel.

</details>

### ✅ Ellenőrzőpont


- [ ] `Ctrl+Shift+P` → A „Foundry Toolkit” elérhető parancsokat jelenít meg
- [ ] A Foundry Toolkit bővítmény telepítve van, az oldalsáv pedig hiba nélkül betöltődik
- [ ] A VS Code megnyílik és megfelelően fut
- [ ] `python --version` 3.12+ verziót jelez
- [ ] A Foundry Toolkit ikonja látható a VS Code tevékenységsávjában
- [ ] **A útvonal:** `az login` sikeres, az előfizetés állapota Active
- [ ] **B útvonal:** A Foundry Local fut (`foundry local status`)
- [ ] **A útvonal:** A Foundry-projekt látható az oldalsávban, a modell telepítve van, és az Azure AI User szerepkör hozzá van rendelve
- [ ] **B útvonal:** A Foundry Local fut egy modellel
- [ ] Feljegyezte a **végpontot** és a **modelltelepítés nevét**



**Előző:** [00 – Előfeltételek](00-prerequisites.md) · **Következő:** [02 – Üzemeltetett ügynök létrehozása →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->