# Modul 8 - Řešení problémů

Tento modul je referenční příručka pro běžné problémy. Přidejte si jej do záložek a vraťte se, když něco selže.

---

## 1. Chyby oprávnění

### 1.1 `agents/write` odmítnut přístup

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Hlavní příčina:** Chybějící `Azure AI User` role na úrovni **projektu**. Toto je chyba č. 1 v workshopu.

**Oprava:**
1. Otevřete [portal.azure.com](https://portal.azure.com).
2. Vyhledejte název vašeho Foundry **projektu** → klikněte na výsledek typu **"Microsoft Foundry project"** (NE rodičovský účet).
3. **Řízení přístupu (IAM)** → **+ Přidat** → **Přidat přiřazení role**.
4. Role: **Azure AI User** → Další.
5. Členové: Vyberte sebe → Zkontrolovat + přiřadit → Zkontrolovat + přiřadit.
6. **Počkejte 1–2 minuty** → zkuste to znovu.

> **Proč Owner/Contributor nestačí:** Tyto role poskytují pouze *správní* akce. Operace agentů vyžadují `agents/write` *data action*, která je dostupná pouze v `Azure AI User`, `Azure AI Developer` nebo `Azure AI Owner`. Viz [Foundry RBAC docs](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry).

### 1.2 `AuthorizationFailed` během nasazování

**Oprava:** Požádejte svého správce, aby přiřadil **Contributor** na skupinu prostředků, nebo aby za vás projekt vytvořil a přidělil vám **Azure AI User**.

### 1.3 `SubscriptionNotRegistered`

```bash
az provider register --namespace Microsoft.CognitiveServices
az provider show --namespace Microsoft.CognitiveServices --query "registrationState"
# Wait until: "Registered"
```

---

## 2. Chyby Dockeru

> Docker je **volitelný**. Tyto chyby se týkají pouze, pokud je nainstalován Docker Desktop a rozšíření se pokouší o lokální sestavení.

### 2.1 Docker daemon neběží

**Oprava:** Spusťte Docker Desktop → počkejte na stav "běží" → ověřte pomocí `docker info` → zkuste znovu.

### 2.2 Sestavení selže s chybami závislostí

**Oprava:** Zkontrolujte pravopis `requirements.txt`, nejdříve otestujte lokálně: `pip install -r requirements.txt`.

### 2.3 Nesoulad platformy (Apple Silicon)

```bash
docker build --platform linux/amd64 -t myagent:v1 .
```

---

## 3. Chyby autentizace

### 3.1 Selhání `DefaultAzureCredential`

**Oprava (zkuste v tomto pořadí):**
1. `az login` (znovu přihlásit)
2. `az account set --subscription "<id>"` (správné předplatné)
3. VS Code → Účty → Odhlásit se → Znovu přihlásit
4. Ověřte: `az account get-access-token --resource https://cognitiveservices.azure.com`

### 3.2 Token funguje lokálně, ale ne na hostovaném

**Očekáváno:** Hostovaní agenti používají identitu spravovanou systémem, nikoli vaše přihlašovací údaje. Pokud hostovaný agent obdrží chyby autentizace:
- Ověřte, že `AZURE_AI_MODEL_DEPLOYMENT_NAME` v `agent.yaml` směřuje na název vámi nasazeného modelu (`FOUNDRY_PROJECT_ENDPOINT` je injektován Foundrym za běhu – nehlašte jej v `agent.yaml`)
- Zkontrolujte, že spravovaná identita projektu má přístup k modelu

---

## 4. Chyby modelu

### 4.1 Nasazení modelu nenalezeno

**Oprava:** Název je **citlivý na velikost písmen**. Porovnejte `.env` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` s přesným názvem v bočním panelu Foundry → Modely.

### 4.2 Neočekávaný výstup modelu

**Oprava:** Prohlédněte `AGENT_INSTRUCTIONS` v `main.py` (není zkrácen?). Zkuste jiný model (`gpt-4.1` vs `gpt-4.1-mini`).

---

## 5. Chyby nasazení

### 5.1 ACR pull není autorizován

**Oprava:** Azure Portal → Container Registry → Řízení přístupu (IAM) → Přidejte roli **AcrPull** spravované identitě Foundry projektu.

### 5.2 Agent se nespustí (zůstává v "Čekající" nebo "Selhalo")

Zkontrolujte logy kontejneru v bočním panelu. Běžné příčiny:

| Zpráva v logu | Oprava |
|-------------|--------|
| `ModuleNotFoundError` | Přidejte chybějící balíček do `requirements.txt`, znovu nasaďte |
| `ValueError: Missing required environment variables` | Potvrďte, že `AZURE_AI_MODEL_DEPLOYMENT_NAME` je deklarováno v `agent.yaml` pod `environment_variables` a má hodnotu, poté znovu nasaďte. `FOUNDRY_PROJECT_ENDPOINT` je injektován Foundrym za běhu |
| `Address already in use` | Zajistěte, aby na portu 8088 běžel pouze jeden proces |

### 5.3 Nasazení vyprší časový limit

**Oprava:** Zkontrolujte připojení k internetu. První nasazení tlačí >100 MB dat. Jsou za proxy? Nastavte proxy v Docker Desktop.

---

## 6. Cesta B - Foundry Local

### 6.1 Foundry Local se nespustí

| Problém | Oprava |
|---------|--------|
| `foundry: command not found` | Přeinstalujte: `winget install Microsoft.FoundryLocal` |
| Nedostatek zdrojů | Foundry Local vyžaduje ~4GB volné RAM. Zavřete ostatní aplikace. |
| Selhání stahování modelu | Zkontrolujte volné místo na disku (modely mají 2–8 GB). Zkuste znovu: `foundry local models pull <name>` |

### 6.2 Chyby modelu ve Foundry Local

| Problém | Oprava |
|---------|--------|
| Pomalé odpovědi | Očekávané – lokální modely běží na CPU, pokud nemáte GPU. Buďte trpěliví. |
| Špatná kvalita výstupu | Zkuste větší model, pokud to váš hardware umožňuje. `phi-4-mini` je dobrý kompromis. |
| Připojení odmítnuto | Ověřte, že Foundry Local běží: `foundry local status`. V případě potřeby restartujte. |

---

## 7. Rychlá reference: RBAC role

| Role | Rozsah | Umožňuje |
|------|--------|----------|
| **Azure AI User** | Projekt | Datové akce: `agents/write`, `agents/read` |
| **Azure AI Developer** | Projekt/Účet | Datové akce + vytvoření projektu |
| **Azure AI Owner** | Účet | Plný přístup + správa rolí |
| **Contributor** | Předplatné/RG | Pouze správní akce (**žádné** datové akce) |
| **Owner** | Předplatné/RG | Správní + přiřazování rolí (**žádné** datové akce) |

---

## 8. Kontrolní seznam dokončení workshopu

| # | Položka | Modul |
|---|--------|-------|
| 1 | Připravené předpoklady nainstalovány a ověřeny | [00](00-prerequisites.md) |
| 2 | Rozšíření Foundry Toolkit nainstalováno, projekt připojen (nebo cesta B nakonfigurována) | [01](01-setup.md) |
| 3 | Hostovaný agent připraven | [02](02-create-hosted-agent.md) |
| 4 | `.env` nakonfigurován, instrukce napsány, závislosti nainstalovány | [03](03-configure-and-code.md) |
| 5 | Agent otestován lokálně - 3 funkční scénáře prošly | [04](04-test-locally.md) |
| 6 | Nasazeno do Foundry (pouze Cesta A) | [05](05-deploy-to-foundry.md) |
| 7 | Testy okrajových případů/bezpečnosti v cloudu prošly (pouze Cesta A) | [06](06-verify-in-playground.md) |
| 8 | Resumé projito, identifikovány další kroky | [07](07-summary.md) |

---

**Předchozí:** [07 - Resumé](07-summary.md) · **Domů:** [Workshop README](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->