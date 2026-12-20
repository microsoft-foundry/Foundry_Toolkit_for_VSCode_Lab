# 0. modul – Bevezetés

⏱️ ~10 perc

> [!WARNING]
> **Előzetes verzió és korlátozások:** [Hosztolt ügynökök](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) jelenleg **nyilvános előzetes verzióban vannak** – éles környezetben való használatuk nem ajánlott. A műhelyben bemutatott funkciók némelyike változhat, amíg a szolgáltatás el nem éri az általános rendelkezésre állást.

## Amit létrehozol

Ebben a laborban az 01. laborban elsajátított együgynökös készségeket bővítve egy **többügynökös munkafolyamatot** építesz – ez az önéletrajz és az állás megfelelőségének értékelője.

Beillesztesz egy **önéletrajzot** és egy **állásleírást**. Négy specializált ügynök egymás után dolgozza fel a bemenetet, majd visszaadja a következőket:
- Megfelelőségi pontszám (0–100, pontozási bontással)
- A hiányzó készségek és képesítések listája
- Személyre szabott tanulási terv, minden hiányossághoz valós Microsoft Learn-hivatkozásokkal

**A munkafolyamat a következőket használja::**
- **Microsoft Agent Framework** - `WorkflowBuilder` szekvenciális folyamatok vezényléséhez
- **Foundry Toolkit for VS Code** – váz létrehozása, helyi tesztelés, üzembe helyezés
- **Egy AI-modell** (például: `gpt-4.1-mini`) – mind a négy ügynök ezt használja
- **Microsoft Learn MCP-kiszolgáló** – valós tanulási forrásokra mutató hivatkozásokat biztosít minden készséghiányhoz

---

## Válaszd ki az útvonalat

> ⚠️ **Folytasd ugyanazzal az útvonallal, amelyet az 01. laborban használtál.**

<details open>
<summary><strong>🅰️ A útvonal – Azure-felhő (Azure-előfizetés szükséges)</strong></summary>

| | Részletek |
|---|---|
| **Kinek szól?** | Az 01. labort Azure-előfizetéssel végezted el |
| **Modell** | Azure OpenAI a Foundryn keresztül (például: `gpt-4.1-mini`) |
| **Lefedett modulok** | Minden modul (00–09) |
| **Üzembe helyezés a felhőben?** | ✅ Igen – teljes körű, végpontok közötti üzembe helyezés |

</details>

<details open>
<summary><strong>🅱️ B útvonal – Foundry Local (nincs szükség Azure-előfizetésre)</strong></summary>

| | Részletek |
|---|---|
| **Kinek szól?** | Az 01. labort Foundry Local használatával végezted el |
| **Modell** | Foundry Local (ingyenes, a saját gépeden fut) |
| **Lefedett modulok** | 00–05. modul (hagyd ki a 06–07. modult – üzembe helyezés és felhőbeli ellenőrzés) |
| **Üzembe helyezés a felhőben?** | ❌ Nem – csak helyi tesztelés az Agent Inspectorral |

</details>

---

## Az 01. labor ellenőrzése

A 02. labor közvetlenül az 01. laborra épül. Először végezd el az 01. labort, és csak utána kezdd el ezt.

Még nem végezted el az 01. labort? Kezdd itt: [01. labor – Bevezetés](../../lab01-single-agent/docs/00-prerequisites.md)

<details open>
<summary><strong>🅰️ A útvonal – Azure-felhő</strong></summary>

```powershell
az account show --query "{name:name, id:id}" --output table
```

Ha ez nem sikerül, futtasd a következőt: `az login`. Ezután ellenőrizd a VS Code-ban:

1. `Ctrl+Shift+P` → írd be ezt: **Foundry Toolkit** → ellenőrizd, hogy megjelennek-e a parancsok.
2. Kattints a **Foundry Toolkit** ikonra → megjelenik a projekted és az üzembe helyezett modelled **Sikeres**.

![A Foundry Toolkit oldalsávja, amelyen a projekt a My Resources alatt látható, a Switch project / Create project választó megnyitva](../../../../../translated_images/hu/00-foundry-sidebar-project-model.51036e8b9386e1f4.webp)

> **RBAC:** Hozzárendelted a **Foundry User** szerepkört az 01. laborban. Ha újra hozzá kell rendelned, lásd: [01. labor, 1. modul](../../lab01-single-agent/docs/01-setup.md#deploy-a-model--assign-rbac). A szerepkör korábbi neve **Azure AI User** volt – ugyanazokkal az engedélyekkel.

</details>

<details open>
<summary><strong>🅱️ B útvonal – Foundry Local</strong></summary>

```powershell
Invoke-WebRequest -Uri "http://localhost:5273/v1/health" -UseBasicParsing | Select-Object StatusCode
```

Elvárt érték: `StatusCode: 200`. Ha nem ezt látod, indítsd újra a Foundry Local szolgáltatást a Foundry Toolkit oldalsávjából.

> Minden következtetés a saját gépeden fut. Az egyetlen kimenő hívás az MCP-eszköz hívása ide: `https://learn.microsoft.com/api/mcp`.

</details>

---

## Újdonságok a 02. laborban

| | 01. labor | 02. labor |
|--|--------|--------|
| Ügynökök | 1 | 4 (WorkflowBuilderrel összefűzve) |
| Vázsablon | Alapszintű – Agent Framework | Munkafolyamatok – Agent Framework |
| Új csomag | - | `mcp` |
| Vezénylés | Egyetlen társalgási ügynök | Szekvenciális folyamat (WorkflowBuilder) |
| Új eszköz | - | `search_microsoft_learn_for_plan` (MCP) |

---

**Következő:** [01 – Az architektúra megismerése →](01-understand-multi-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->