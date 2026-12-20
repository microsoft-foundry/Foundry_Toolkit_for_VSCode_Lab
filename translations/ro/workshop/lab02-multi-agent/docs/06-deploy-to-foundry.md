# Modulul 6 - Implementare în Foundry Agent Service

⏱️ ~10 min

În acest modul, implementați fluxul de lucru multi-agent testat local în [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) ca **agent găzduit**. Procesul de implementare creează o imagine de container Docker, o trimite în [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)și creează o versiune de agent găzduit în [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Diferența esențială față de Laboratorul 01:** Procesul de implementare este identic. Foundry tratează fluxul de lucru multi-agent ca pe un singur agent găzduit — complexitatea se află în interiorul containerului, dar suprafața de implementare este aceeași `/responses` endpoint.

### Fluxul de implementare

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Verificarea cerințelor preliminare

Înainte de implementare, verificați toate elementele de mai jos:

1. **Agentul trece testele smoke locale:**
   - Ați finalizat ambele teste smoke din [Modulul 5](05-test-locally.md) iar fluxul de lucru a produs un rezultat complet, cu carduri pentru lacune și URL-uri Microsoft Learn.

2. **Aveți rolul [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) pentru implementare** (aveți nevoie cel puțin de rolul **Foundry Project Manager** la nivelul proiectului):

   > **Notă:** Rolurile RBAC Foundry au fost redenumite recent — **Foundry User**, **Foundry Owner**, și **Foundry Project Manager** se numeau anterior Azure AI User, Azure AI Owner și Azure AI Project Manager. ID-urile rolurilor și permisiunile nu s-au schimbat.

   - Verificați în [Azure Portal](https://portal.azure.com) → resursa **proiectului** → **Controlul accesului (IAM)** → **Atribuiri de roluri** → confirmați că **Foundry User** (sau un rol superior) este listat pentru contul dvs.

3. **Sunteți conectat la Azure în VS Code:**
   - Verificați pictograma Conturi din colțul din stânga jos al VS Code. Numele contului dvs. ar trebui să fie vizibil.

4. **`agent.yaml` are valorile corecte:**
   - Deschideți `PersonalCareerCopilot/agent.yaml` și verificați:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` este **nu** listat aici — Foundry îl injectează în timpul execuției. Trebuie declarată doar `AZURE_AI_MODEL_DEPLOYMENT_NAME` .

5. **`requirements.txt` are versiunile corecte:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Pasul 1: Începeți implementarea

### Opțiunea A: Implementare din Agent Inspector (recomandat)

Dacă agentul rulează prin F5 cu Agent Inspector deschis:

1. Uitați-vă în **colțul din dreapta sus** al panoului Agent Inspector.
2. Faceți clic pe butonul **Implementare** pictograma nor cu o săgeată în sus ↑ (Se deschide expertul de implementare.).
3. Se deschide expertul de implementare.

![Colțul din dreapta sus al Agent Inspector, cu butonul Implementare (pictograma nor)](../../../../../translated_images/ro/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Opțiunea B: Implementare din paleta de comenzi

1. Apăsați `Ctrl+Shift+P` pentru a deschide **Paleta de comenzi**.
2. Tastați: **Foundry Toolkit: Deploy Hosted Agent** și selectați opțiunea.
3. Se deschide expertul de implementare.

---

## Pasul 2: Configurați implementarea

### 2.1 Selectați proiectul țintă

1. Un meniu derulant afișează proiectele Foundry.
2. Selectați proiectul folosit pe parcursul atelierului (de ex., `workshop-agents`).

### 2.2 Selectați fișierul agentului container

1. Vi se va solicita să selectați punctul de intrare al agentului.
2. Navigați la `workshop/lab02-multi-agent/PersonalCareerCopilot/` și alegeți **`main.py`**.

### 2.3 Configurați resursele

| Setare | Valoare recomandată | Note |
|---------|------------------|-------|
| **Metoda de implementare** | **Container** (recomandat) sau **Cod** | Container creează o imagine Docker; Cod încarcă sursa ca ZIP (previzualizare) |
| **Registru de containere** | **ACR implicit** | Foundry creează și gestionează unul pentru dvs. |
| **CPU** | `0.5` | Implicit. Fluxurile de lucru multi-agent nu au nevoie de mai mult CPU, deoarece apelurile către modele sunt limitate de I/O |
| **Memorie** | `1.0Gi` | Implicit. Măriți valoarea dacă adăugați instrumente de procesare a unor seturi mari de date |

---

## Pasul 3: Confirmați și implementați

1. Expertul afișează un rezumat al implementării.
2. Revizuiți și faceți clic pe **Confirmare și implementare**.
3. Urmăriți progresul în VS Code.

### Ce se întâmplă în timpul implementării

Urmăriți panoul **Output** din VS Code (selectați meniul derulant „Microsoft Foundry”):

1. **Build Docker** - Creează containerul din `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Push Docker** - Trimite imaginea în ACR (1-3 minute la prima implementare).

3. **Înregistrarea agentului** - Foundry creează un agent găzduit folosind `agent.yaml` metadatele. Numele agentului este `PersonalCareerCopilot`.

4. **Pornirea containerului** - Containerul pornește în infrastructura gestionată de Foundry, cu o identitate gestionată de sistem.

> **Prima implementare durează mai mult** (Încărcările Docker trimit toate straturile). Implementările următoare reutilizează straturile memorate în cache și sunt mai rapide.

### Note specifice fluxurilor de lucru multi-agent

- **Toți cei patru agenți se află într-un singur container.** Foundry vede un singur agent găzduit. Graful WorkflowBuilder rulează intern.
- **Apelurile MCP sunt efectuate spre exterior.** Containerul are nevoie de acces la internet pentru a ajunge la `https://learn.microsoft.com/api/mcp`. Infrastructura gestionată de Foundry oferă acest acces în mod implicit.
- **[Identitate gestionată](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry creează automat o **identitate Entra dedicată pentru fiecare agent** pentru fiecare agent găzduit la momentul implementării. În mediul găzduit, `DefaultAzureCredential` este rezolvată automat ca identitatea acestui agent — nu este necesară configurarea manuală a identității gestionate.

---

## Pasul 4: Verificați starea implementării

1. Deschideți bara laterală **Foundry Toolkit** faceți clic pe pictograma Foundry Toolkit din bara de activități (Sub proiectul dvs., în).
2. Resursele mele **faceți clic pe**, Agenți **apoi selectați fila**, Agent găzduit **.** Faceți clic pe
3. PersonalCareerCopilot **sau pe numele agentului dvs.** (Se deschide).
4. mediul de testare al agentului găzduit **în fila** Detalii **. Verificați** Detalii despre implementare **Stare** → **Mediul de testare al agentului găzduit, deschis în fila Detalii, cu secțiunea Detalii despre implementare indicând starea agentului ca Running**:

![Stare](../../../../../translated_images/ro/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Semnificație | activ |
|--------|---------|
| **Agentul rulează și este gata să accepte solicitări** | în curs de creare |
| **Containerul pornește** | așteptați 30–60 de secunde (nereușit) |
| **Containerul nu a pornit** | verificați jurnalele — vedeți mai jos (Notă) |

> **Fila:** Detalii **poate afișa etichete precum „Running” sau „Started”, în timp ce starea API-ului de bază folosește** . Ambele afișări indică aceeași stare. `active`/`creating`Pornirea unui sistem multi-agent durează mai mult

> **decât a unuia cu un singur agent, deoarece containerul creează 4 instanțe de agent la pornire.** pentru cel mult 2 minute este normal. `creating` Erori frecvente de implementare și soluții

---

## Eroarea 1: Permisiune refuzată -

### Soluție `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Atribuiți rolul:** Foundry User **[rolului](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** numit anterior (Azure AI User **la nivel de**) proiect **. Consultați** Modulul 8 - Depanare [pentru instrucțiuni pas cu pas.](08-troubleshooting.md) Eroarea 2: Docker nu rulează

### Soluție

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Porniți Docker Desktop.:**
1. Așteptați mesajul „Docker Desktop is running”.
2. Verificați:
3. Windows `docker info`
4. **Asigurați-vă că backendul WSL 2 este activat în setările Docker Desktop.:** Încercați din nou.
5. Eroarea 3: pip install eșuează în timpul buildului Docker

### Soluție

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Verificați dacă:** corespunde: `requirements.txt` Dacă buildul continuă să eșueze, este posibil ca rețeaua Docker să blocheze PyPI. Verificați
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

setările proxy. `docker info` Eroarea 4: Instrumentul MCP eșuează în agentul găzduit

### Dacă Gap Analyzer nu mai generează URL-uri Microsoft Learn după implementare:

Cauza principală

**Este posibil ca politica de rețea să blocheze traficul HTTPS de ieșire din container.:** Soluție

**De obicei, aceasta nu este o problemă cu configurația implicită Foundry.:**
1. Dacă se întâmplă, verificați dacă rețeaua virtuală a proiectului Foundry are un NSG care blochează traficul HTTPS de ieșire.
2. Instrumentul MCP are URL-uri de rezervă integrate, astfel încât agentul va produce în continuare rezultate
3. fără URL-uri active (Punct de verificare).

---

### Comanda de implementare s-a încheiat fără erori în VS Code

- [ ] Agentul apare în fila
- [ ] Agent găzduit **când faceți clic pe** Agenți **sub proiectul dvs. în bara laterală Foundry Toolkit** Numele agentului este
- [ ] sau numele ales de dvs. `PersonalCareerCopilot` (Starea containerului este)
- [ ] Started **sau** Running **Dacă apar erori**
- [ ] (Ați identificat eroarea, ați aplicat soluția și ați reușit să implementați din nou) Anterior

---

**05 - Testare locală:** [Următorul](05-test-locally.md) · **07 - Verificare în Playground →:** [07 - Verificare în Playground →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Declinare a responsabilității**:
Acest document a fost tradus folosind serviciul de traducere AI [Co-op Translator](https://github.com/Azure/co-op-translator). În timp ce ne străduim pentru acuratețe, vă rugăm să rețineți că traducerile automate pot conține erori sau inexactități. Documentul original în limba sa nativă trebuie considerat sursa autorizată. Pentru informații critice, se recomandă traducerea profesională realizată de un om. Nu ne asumăm responsabilitatea pentru eventualele neînțelegeri sau interpretări greșite care decurg din utilizarea acestei traduceri.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->