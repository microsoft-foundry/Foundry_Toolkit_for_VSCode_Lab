# Modul 8 - Riešenie problémov

Tento modul je referenčným sprievodcom pre bežné problémy. Uložte si ho do záložiek a vráťte sa, keď niečo nebude fungovať.

---

## 1. Chyby oprávnení

### 1.1 `agents/write` odmietnutý prístup

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Hlavná príčina:** Chýba rola `Azure AI User` na úrovni **projektu**. Toto je chyba číslo 1 na workshope.

**Riešenie:**
1. Otvorte [portal.azure.com](https://portal.azure.com).
2. Vyhľadajte názov vášho Foundry **projektu** → kliknite na výsledok typu **"Microsoft Foundry project"** (NIE rodičovský účet).
3. **Prístupové riadenie (IAM)** → **+ Pridať** → **Pridať priradenie role**.
4. Rola: **Azure AI User** → Ďalej.
5. Členovia: Vyberte seba → Prezrieť + priradiť → Prezrieť + priradiť.
6. **Počkajte 1–2 minúty** → skúste znova.

> **Prečo nestačí Owner/Contributor:** Tieto role povoľujú len *manažérske* akcie. Operácie agenta vyžadujú `agents/write` *operáciu nad dátami*, ktorá je len v rolách `Azure AI User`, `Azure AI Developer` alebo `Azure AI Owner`. Viac informácií nájdete v [Foundry RBAC dokumentácii](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry).

### 1.2 `AuthorizationFailed` počas provisioningu

**Riešenie:** Požiadajte svojho administrátora, aby vám priradil rolu **Contributor** na resource groupe, alebo aby vytvoril projekt za vás a priradil vám rolu **Azure AI User**.

### 1.3 `SubscriptionNotRegistered`

```bash
az provider register --namespace Microsoft.CognitiveServices
az provider show --namespace Microsoft.CognitiveServices --query "registrationState"
# Wait until: "Registered"
```

---

## 2. Chyby Dockeru

> Docker je **voliteľný**. Tieto chyby sa vzťahujú len v prípade, že je Docker Desktop nainštalovaný a rozšírenie sa snaží o lokálnu zostavu.

### 2.1 Docker daemon nie je spustený

**Riešenie:** Spustite Docker Desktop → počkajte na stav „running“ → overte pomocou `docker info` → skúste znova.

### 2.2 Zostava zlyhá kvôli závislostiam

**Riešenie:** Overte pravopis `requirements.txt`, otestujte lokálne najprv: `pip install -r requirements.txt`.

### 2.3 Nekompatibilita platformy (Apple Silicon)

```bash
docker build --platform linux/amd64 -t myagent:v1 .
```

---

## 3. Chyby autentifikácie

### 3.1 `DefaultAzureCredential` zlyhá

**Riešenie (vyskúšajte postupne):**
1. `az login` (opätovná autentifikácia)
2. `az account set --subscription "<id>"` (správne predplatné)
3. VS Code → Účty → Odhlásiť sa → Znova prihlásiť
4. Overiť: `az account get-access-token --resource https://cognitiveservices.azure.com`

### 3.2 Token funguje lokálne, ale nie na hostingu

**Očakávané:** Hostované agenti používajú systémom spravovanú identitu, nie vaše prihlasovacie údaje. Ak má hostovaný agent chyby autentifikácie:
- Overte, že `AZURE_AI_MODEL_DEPLOYMENT_NAME` v `agent.yaml` smeruje na názov vášho nasadenia modelu (`FOUNDRY_PROJECT_ENDPOINT` je injektovaný Foundry za behu - neuvádzajte ho v `agent.yaml`)
- Skontrolujte, či má spravovaná identita projektu prístup k modelu

---

## 4. Chyby modelu

### 4.1 Nasadenie modelu nenájdené

**Riešenie:** Názov je **citlivý na veľkosť písmen**. Porovnajte `.env` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` s presným názvom v Foundry paneli → Modely.

### 4.2 Neočakávaný výstup modelu

**Riešenie:** Skontrolujte `AGENT_INSTRUCTIONS` v `main.py` (nie je orezaný?). Skúste iný model (`gpt-4.1` vs `gpt-4.1-mini`).

---

## 5. Chyby nasadenia

### 5.1 Neautorizovaný ťah ACR

**Riešenie:** Azure Portal → Container Registry → Prístupové riadenie (IAM) → Pridajte rolu **AcrPull** spravovanej identite Foundry projektu.

### 5.2 Agent sa nespustí (ostáva „Čaká“ alebo „Zlyhal“)

Skontrolujte kontajnerové logy v paneli. Bežné príčiny:

| Správa v logu | Riešenie |
|-------------|----------|
| `ModuleNotFoundError` | Pridajte chýbajúci balík do `requirements.txt`, znovu nasadiť |
| `ValueError: Missing required environment variables` | Potvrďte, že `AZURE_AI_MODEL_DEPLOYMENT_NAME` je deklarované v `agent.yaml` pod `environment_variables` a má hodnotu, potom nasadiť znovu. `FOUNDRY_PROJECT_ENDPOINT` je injektované Foundry za behu |
| `Address already in use` | Uistite sa, že len jeden proces viaže port 8088 |

### 5.3 Čas nasadenia vypršal

**Riešenie:** Skontrolujte internetové pripojenie. Začiatočné nasadenie posiela >100MB. Ste za proxy? Nastavte proxy v Docker Desktop.

---

## 6. Cesta B - Foundry Local

### 6.1 Foundry Local sa nespustí

| Problém | Riešenie |
|---------|----------|
| `foundry: command not found` | Preinštalovať: `winget install Microsoft.FoundryLocal` |
| Nedostatok zdrojov | Foundry Local potrebuje ~4GB voľnej RAM. Zatvorte ostatné aplikácie. |
| Sťahovanie modelu zlyhá | Skontrolujte voľné miesto na disku (modely majú 2–8 GB). Skúste znova: `foundry local models pull <name>` |

### 6.2 Chyby modelu v Foundry Local

| Problém | Riešenie |
|---------|----------|
| Pomalé odpovede | Očakávané - lokálne modely bežia na CPU, pokiaľ nemáte GPU. Buďte trpezliví. |
| Nízka kvalita výstupu | Skúste väčší model, ak to váš hardvér umožňuje. `phi-4-mini` je dobrý kompromis. |
| Pripojenie odmietnuté | Overte, či Foundry Local beží: `foundry local status`. Ak nie, reštartujte. |

---

## 7. Rýchla referencia: RBAC role

| Rola | Rozsah | Zabezpečuje |
|-------|---------|-----------|
| **Azure AI User** | Projekt | Akcie nad dátami: `agents/write`, `agents/read` |
| **Azure AI Developer** | Projekt/Účet | Akcie nad dátami + tvorba projektov |
| **Azure AI Owner** | Účet | Plný prístup + správa rolí |
| **Contributor** | Predplatné/RG | Len manažérske akcie (**žiadne** akcie nad dátami) |
| **Owner** | Predplatné/RG | Manažérske + priradenie rolí (**žiadne** akcie nad dátami) |

---

## 8. Kontrolný zoznam dokončenia workshopu

| # | Položka | Modul |
|---|---------|--------|
| 1 | Predpoklady nainštalované a overené | [00](00-prerequisites.md) |
| 2 | Nainštalované Foundry Toolkit rozšírenie, projekt pripojený (alebo nastavená Cesta B) | [01](01-setup.md) |
| 3 | Hostovaný agent pripravený | [02](02-create-hosted-agent.md) |
| 4 | `.env` nastavené, napísané inštrukcie, nainštalované závislosti | [03](03-configure-and-code.md) |
| 5 | Agent otestovaný lokálne - 3 funkčné scenáre prešli | [04](04-test-locally.md) |
| 6 | Nasadené vo Foundry (len Cesta A) | [05](05-deploy-to-foundry.md) |
| 7 | Testy okrajových prípadov/bezpečnosti na cloud prešli (len Cesta A) | [06](06-verify-in-playground.md) |
| 8 | Prehľad zhrnutý, ďalšie kroky určené | [07](07-summary.md) |

---

**Predchádzajúce:** [07 - Zhrnutie](07-summary.md) · **Domov:** [Workshop README](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->