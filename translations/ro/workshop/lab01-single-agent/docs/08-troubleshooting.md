# Modulul 8 - Depanare

Acest modul este un ghid de referință pentru problemele comune. Adaugă-l la favorite și revino când ceva nu merge bine.

---

## 1. Erori de permisiune

### 1.1 `agents/write` permisiune refuzată

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Cauza principală:** Lipsa rolului `Azure AI User` la nivelul **proiectului**. Aceasta este eroarea nr. 1 a atelierului.

**Remediere:**
1. Deschide [portal.azure.com](https://portal.azure.com).
2. Caută numele **proiectului** Foundry → fă clic pe rezultatul de tip **"Microsoft Foundry project"** (NU contul părinte).
3. **Control acces (IAM)** → **+ Adaugă** → **Adaugă atribuirea unui rol**.
4. Rol: **Azure AI User** → Următorul.
5. Membri: Selectează-te pe tine → Revizuiește + atribuie → Revizuiește + atribuie.
6. **Așteaptă 1–2 minute** → încearcă din nou.

> **De ce Owner/Contributor nu sunt suficiente:** Aceste roluri acordă doar acțiuni de *management*. Operațiunile agentului necesită `agents/write` *data action*, care există doar în `Azure AI User`, `Azure AI Developer` sau `Azure AI Owner`. Vezi [documentația Foundry RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry).

### 1.2 `AuthorizationFailed` în timpul provisioning-ului

**Remediere:** Cere administratorului să-ți atribuie **Contributor** pe grupul de resurse, sau să creeze proiectul pentru tine și să-ți acorde rolul **Azure AI User** pe el.

### 1.3 `SubscriptionNotRegistered`

```bash
az provider register --namespace Microsoft.CognitiveServices
az provider show --namespace Microsoft.CognitiveServices --query "registrationState"
# Wait until: "Registered"
```

---

## 2. Erori Docker

> Docker este **opțional**. Acestea se aplică doar dacă Docker Desktop este instalat și extensia încearcă o construire locală.

### 2.1 Docker daemon nu rulează

**Remediere:** Pornește Docker Desktop → așteaptă ca statusul să fie "running" → verifică cu `docker info` → încearcă din nou.

### 2.2 Build eșuează din cauza erorilor de dependență

**Remediere:** Verifică ortografia `requirements.txt`, testează local mai întâi: `pip install -r requirements.txt`.

### 2.3 Neconcordanță platformă (Apple Silicon)

```bash
docker build --platform linux/amd64 -t myagent:v1 .
```

---

## 3. Erori autentificare

### 3.1 `DefaultAzureCredential` eșuează

**Remediere (încearcă în ordine):**
1. `az login` (reauthentifică-te)
2. `az account set --subscription "<id>"` (abonnement corect)
3. VS Code → Conturi → Deconectează-te → Conectează-te din nou
4. Verifică: `az account get-access-token --resource https://cognitiveservices.azure.com`

### 3.2 Token funcționează local, dar nu pe host

**Așteptat:** Agenții găzduiți folosesc identitate gestionată de sistem, nu acreditările tale. Dacă agentul găzduit primește erori de autentificare:
- Verifică că `AZURE_AI_MODEL_DEPLOYMENT_NAME` în `agent.yaml` se rezolvă la numele implementării modelului tău (`FOUNDRY_PROJECT_ENDPOINT` este injectat de Foundry la runtime - nu îl declara în `agent.yaml`)
- Verifică că identitatea gestionată a proiectului are acces la model

---

## 4. Erori model

### 4.1 Implementarea modelului nu găsită

**Remediere:** Numele este **sensibil la majuscule**. Compară `.env` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` cu numele exact din bara laterală Foundry → Modele.

### 4.2 Ieșire neașteptată a modelului

**Remediere:** Revizuiește `AGENT_INSTRUCTIONS` din `main.py` (nu este trunchiat?). Încearcă un alt model (`gpt-4.1` vs `gpt-4.1-mini`).

---

## 5. Erori de implementare

### 5.1 ACR pull neautorizat

**Remediere:** Portal Azure → Container Registry → Control acces (IAM) → Adaugă rolul **AcrPull** identității gestionate a proiectului Foundry.

### 5.2 Agentul nu pornește (rămâne "Pending" sau "Failed")

Verifică jurnalele containerului în bara laterală. Cauze comune:

| Mesaj jurnal | Remediere |
|-------------|----------|
| `ModuleNotFoundError` | Adaugă pachetul lipsă în `requirements.txt`, redeplasează |
| `ValueError: Missing required environment variables` | Confirmă că `AZURE_AI_MODEL_DEPLOYMENT_NAME` este declarat în `agent.yaml` sub `environment_variables` și are o valoare, apoi redeplasează. `FOUNDRY_PROJECT_ENDPOINT` este injectat de Foundry la runtime |
| `Address already in use` | Asigură-te că doar un proces leagă portul 8088 |

### 5.3 Implementarea expiră

**Remediere:** Verifică conexiunea la internet. Prima implementare trimite >100MB. Ești în spatele unui proxy? Configurează setările proxy în Docker Desktop.

---

## 6. Calea B - Foundry Local

### 6.1 Foundry Local nu pornește

| Problemă | Remediere |
|---------|----------|
| `foundry: command not found` | Reinstalează: `winget install Microsoft.FoundryLocal` |
| Resurse insuficiente | Foundry Local are nevoie de ~4GB RAM liberi. Închide alte aplicații. |
| Descărcarea modelului eșuează | Verifică spațiul pe disc (modelele sunt de 2–8 GB). Reîncearcă: `foundry local models pull <name>` |

### 6.2 Erori model Foundry Local

| Problemă | Remediere |
|---------|----------|
| Răspunsuri lente | Normal - modelele locale rulează pe CPU dacă nu ai GPU. Fii răbdător. |
| Ieșire de calitate slabă | Încearcă un model mai mare dacă hardware-ul permite. `phi-4-mini` este un echilibru bun. |
| Conexiune refuzată | Verifică dacă Foundry Local rulează: `foundry local status`. Repornește dacă este necesar. |

---

## 7. Referință rapidă: roluri RBAC

| Rol | Domeniu | Acordă |
|-----|---------|--------|
| **Azure AI User** | Proiect | Acțiuni date: `agents/write`, `agents/read` |
| **Azure AI Developer** | Proiect/Cont | Acțiuni date + creare proiect |
| **Azure AI Owner** | Cont | Acces complet + management roluri |
| **Contributor** | Abonament/GR | Doar acțiuni de management (**fără** acțiuni date) |
| **Owner** | Abonament/GR | Management + atribuire roluri (**fără** acțiuni date) |

---

## 8. Lista de verificare pentru finalizarea atelierului

| # | Element | Modul |
|---|--------|-------|
| 1 | Precondiții instalate și verificate | [00](00-prerequisites.md) |
| 2 | Extensia Foundry Toolkit instalată, proiect conectat (sau Calea B configurată) | [01](01-setup.md) |
| 3 | Agent găzduit scaffolding | [02](02-create-hosted-agent.md) |
| 4 | `.env` configurat, instrucțiuni scrise, dependențe instalate | [03](03-configure-and-code.md) |
| 5 | Agent testat local - 3 scenarii funcționale reușite | [04](04-test-locally.md) |
| 6 | Implementat în Foundry (doar Calea A) | [05](05-deploy-to-foundry.md) |
| 7 | Teste de excepție/siguranță reușite în cloud (doar Calea A) | [06](06-verify-in-playground.md) |
| 8 | Sumarele revizuite, pașii următori identificați | [07](07-summary.md) |

---

**Anterior:** [07 - Sumare](07-summary.md) · **Acasă:** [Atelier README](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Declinare a responsabilității**:
Acest document a fost tradus folosind serviciul de traducere AI [Co-op Translator](https://github.com/Azure/co-op-translator). În timp ce ne străduim pentru acuratețe, vă rugăm să rețineți că traducerile automate pot conține erori sau inexactități. Documentul original în limba sa nativă trebuie considerat sursa autorizată. Pentru informații critice, se recomandă traducerea profesională realizată de un om. Nu ne asumăm responsabilitatea pentru eventualele neînțelegeri sau interpretări greșite care decurg din utilizarea acestei traduceri.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->