# Modul 8 - Hibaelhárítás

Ez a modul egy referencia útmutató a gyakori problémákhoz. Kövesd könyvjelzővel, és térj vissza, ha valami nem működik.

---

## 1. Jogosultsági hibák

### 1.1 `agents/write` engedély megtagadva

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Ok:** Hiányzó `Azure AI User` szerepkör a **projekt** szinten. Ez a leggyakoribb workshop hiba.

**Megoldás:**
1. Nyisd meg a [portal.azure.com](https://portal.azure.com) oldalt.
2. Keresd meg a Foundry **projekt** neved → kattints a **"Microsoft Foundry project"** típusú találatra (NEM a szülő fiókot).
3. **Hozzáférés-vezérlés (IAM)** → **+ Hozzáadás** → **Szerepkör-hozzárendelés hozzáadása**.
4. Szerepkör: **Azure AI User** → Tovább.
5. Tagok: Válaszd ki saját magadat → Áttekintés + hozzárendelés → Áttekintés + hozzárendelés.
6. **Várj 1–2 percet** → próbáld újra.

> **Miért nem elég az Owner/Contributor:** Ezek a szerepkörök csak *kezelési* műveleteket engedélyeznek. Az agent műveletekhez szükség van a `agents/write` *adat műveletre*, ami csak a `Azure AI User`, `Azure AI Developer` vagy `Azure AI Owner` szerepkörben érhető el. Lásd [Foundry RBAC dokumentációt](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry).

### 1.2 `AuthorizationFailed` a folyamat során

**Megoldás:** Kérd meg az adminodat, hogy rendeljen hozzád **Contributor** szerepkört az erőforráscsoport szinten, vagy hozza létre helyetted a projektet, és adja meg neked az **Azure AI User** szerepkört.

### 1.3 `SubscriptionNotRegistered`

```bash
az provider register --namespace Microsoft.CognitiveServices
az provider show --namespace Microsoft.CognitiveServices --query "registrationState"
# Wait until: "Registered"
```

---

## 2. Docker hibák

> A Docker **opcionális**. Ezek csak akkor érvényesek, ha a Docker Desktop telepítve van, és a bővítmény helyi buildet próbál végrehajtani.

### 2.1 Docker daemon nem fut

**Megoldás:** Indítsd el a Docker Desktopot → várd meg, amíg a "fut" állapotot eléri → ellenőrizd `docker info` paranccsal → próbáld újra.

### 2.2 A build függőségi hibák miatt hibázik

**Megoldás:** Ellenőrizd a `requirements.txt` helyesírását, először teszteld helyben: `pip install -r requirements.txt`.

### 2.3 Platform eltérés (Apple Silicon)

```bash
docker build --platform linux/amd64 -t myagent:v1 .
```

---

## 3. Hitelesítési hibák

### 3.1 `DefaultAzureCredential` hibát jelez

**Megoldás (próbáld ebben a sorrendben):**
1. `az login` (újrahitelesítés)
2. `az account set --subscription "<id>"` (helyes előfizetés)
3. VS Code → Fiókok → Kijelentkezés → Újra bejelentkezés
4. Ellenőrizd: `az account get-access-token --resource https://cognitiveservices.azure.com`

### 3.2 A token helyileg működik, de a hosztolt környezetben nem

**Elvárás:** A hosztolt agentek rendszerkezelte identitást használnak, nem a hitelesítő adataidat. Ha a hosztolt agent hitelesítési hibákat jelez:
- Ellenőrizd, hogy a `AZURE_AI_MODEL_DEPLOYMENT_NAME` a `agent.yaml` -ben a modell telepítés nevére mutat-e (`FOUNDRY_PROJECT_ENDPOINT` a Foundry által futás közben kerül befecskendezésre - ne deklaráld `agent.yaml`-ban)
- Ellenőrizd, hogy a projekt kezelt identitása hozzáfér a modellhez

---

## 4. Modellhibák

### 4.1 Modell telepítés nem található

**Megoldás:** A név **kis- és nagybetűérzékeny**. Hasonlítsd össze `.env` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` értékét a Foundry oldalsávban a Models alatt pontosan azonos névvel.

### 4.2 Váratlan modellkimenet

**Megoldás:** Ellenőrizd `AGENT_INSTRUCTIONS` -t `main.py`-ban (nem töredékes?). Próbálj ki egy másik modellt (`gpt-4.1` vs `gpt-4.1-mini`).

---

## 5. Telepítési hibák

### 5.1 ACR pull jogosultság megtagadva

**Megoldás:** Azure Portal → Container Registry → Hozzáférés-vezérlés (IAM) → Add hozzá az **AcrPull** szerepkört a Foundry projekt kezelt identitásához.

### 5.2 Az agent nem indul el (marad "Függőben" vagy "Sikertelen")

Ellenőrizd a konténer naplókat az oldalsávban. Gyakori okok:

| Naplóüzenet | Megoldás |
|-------------|----------|
| `ModuleNotFoundError` | Add hozzá a hiányzó csomagot `requirements.txt`-hoz, majd telepítsd újra |
| `ValueError: Missing required environment variables` | Győződj meg róla, hogy `AZURE_AI_MODEL_DEPLOYMENT_NAME` deklarálva van `agent.yaml`-ban a `environment_variables` alatt és van értéke, majd telepítsd újra. `FOUNDRY_PROJECT_ENDPOINT` a Foundry által kerül befecskendezésre futás közben |
| `Address already in use` | Győződj meg róla, hogy csak egy folyamat használja a 8088-as portot |

### 5.3 A telepítés időtúllépés miatt meghiúsul

**Megoldás:** Ellenőrizd az internetkapcsolatot. Az első telepítés több mint 100 MB adatot tol. Proxy mögött vagy? Állítsd be a Docker Desktop proxy beállításait.

---

## 6. B útvonal - Foundry Local

### 6.1 A Foundry Local nem indul el

| Probléma | Megoldás |
|---------|----------|
| `foundry: command not found` | Újratelepítés: `winget install Microsoft.FoundryLocal` |
| Nem elegendő erőforrás | A Foundry Local-nak körülbelül 4 GB szabad RAM-ra van szüksége. Zárd be a többi alkalmazást. |
| Modell letöltés hibás | Ellenőrizd a tárhelyet (a modellek 2–8 GB méretűek). Próbáld újra: `foundry local models pull <name>` |

### 6.2 Foundry Local modellhibák

| Probléma | Megoldás |
|---------|----------|
| Lassú válaszok | Várható - a helyi modellek CPU-n futnak, hacsak nincs GPU-d. Légy türelmes. |
| Gyenge minőségű kimenet | Próbálj nagyobb modellt, ha a hardvered engedi. `phi-4-mini` jó kompromisszum. |
| Kapcsolat megtagadva | Ellenőrizd, hogy a Foundry Local fut-e: `foundry local status`. Indítsd újra, ha szükséges. |

---

## 7. Gyors áttekintés: RBAC szerepkörök

| Szerepkör | Hatókör | Jogosultságok |
|----------|---------|-------------|
| **Azure AI User** | Projekt | Adat műveletek: `agents/write`, `agents/read` |
| **Azure AI Developer** | Projekt/Fiók | Adat műveletek + projekt létrehozása |
| **Azure AI Owner** | Fiók | Teljes hozzáférés + szerepkör-kezelés |
| **Contributor** | Előfizetés/ER | Csak kezelési műveletek (**nincs** adat művelet) |
| **Owner** | Előfizetés/ER | Kezelés + szerepkör-hozzárendelés (**nincs** adat művelet) |

---

## 8. Workshop teljesítési ellenőrző lista

| # | Elem | Modul |
|---|-------|--------|
| 1 | Előfeltételek telepítve és ellenőrizve | [00](00-prerequisites.md) |
| 2 | Foundry Toolkit bővítmény telepítve, projekt csatlakoztatva (vagy B útvonal konfigurálva) | [01](01-setup.md) |
| 3 | Hosztolt agent előkészítve | [02](02-create-hosted-agent.md) |
| 4 | `.env` beállítva, utasítások megírva, függőségek telepítve | [03](03-configure-and-code.md) |
| 5 | Agent helyben tesztelve - 3 működő forgatókönyv sikeres | [04](04-test-locally.md) |
| 6 | Telepítve a Foundry-ba (csak A útvonal) | [05](05-deploy-to-foundry.md) |
| 7 | Edge-case/biztonsági tesztek sikeresek a felhőben (csak A útvonal) | [06](06-verify-in-playground.md) |
| 8 | Összefoglaló átnézve, következő lépések meghatározva | [07](07-summary.md) |

---

**Előző:** [07 - Összefoglaló](07-summary.md) · **Kezdőlap:** [Workshop README](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->