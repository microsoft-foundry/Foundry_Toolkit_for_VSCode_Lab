# Modulul 8 - Depanare

Acest modul acoperă erorile comune, remedierile și strategiile de depanare specifice fluxului de lucru multi-agent.

## Probleme la ieșirea agentului

### GapAnalyzer spune „Încă nu am raportul de potrivire”

**Simptom:** Răspunsul GapAnalyzer vă cere să lipiți un raport de potrivire cu „Abilități lipsă” și „Lacune în certificare”. Acest lucru se întâmplă chiar și atunci când ați trimis atât un CV, cât și o descriere a postului.

**Cauză:** Textul JD nu a fost transmis mai departe către Agentul JD. Cu `context_mode="last_agent"`, `resume_executor` este singurul executant care vede vreodată mesajul original al utilizatorului. Dacă `RESUME_PARSER_INSTRUCTIONS` nu include textul JD în ieșirea sa, Agentul JD nu are niciun JD de analizat, MatchingAgent nu poate calcula un scor de potrivire, iar GapAnalyzer primește o intrare fără sens.

**Diagnostic:**

În jurnalele serverului, căutați spanul MatchingAgent. Dacă conține:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
transmiterea lipsește sau este întreruptă.

**Remediere:** Confirmați că `RESUME_PARSER_INSTRUCTIONS` în `main.py` conține o secțiune `[JOB DESCRIPTION PASS-THROUGH]` și regula:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
De asemenea, confirmați că `JOB_DESCRIPTION_INSTRUCTIONS` conține o regulă de relay `[PARSED RESUME PASS-THROUGH]`:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
Dacă oricare dintre blocurile de instrucțiuni este un șablon de la asistentul scaffold, înlocuiți-l cu versiunea completă din [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent afișează „Nu se poate calcula scorul de potrivire - nu a fost furnizat JD”

Aceasta este aceeași cauză rădăcină ca mai sus. MatchingAgent a primit ieșirea Agentului JD, dar secțiunea `[PARSED RESUME PASS-THROUGH]` a lipsit sau a fost goală, deci nu a putut compara cele două profile. Confirmați:
1. `JOB_DESCRIPTION_INSTRUCTIONS` include regula de relay: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` spune agentului să caute secțiunile `[JD REQUIREMENTS]` și `[PARSED RESUME PASS-THROUGH]`.

Înlocuiți ambele blocuri de instrucțiuni cu versiunile complete din [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### Răspunsul apare de două ori

**Simptom:** Ieșirea GapAnalyzer (sau ieșirea întregului pipeline) apare de două ori în răspunsul Inspectorului Agent.

**Cauză:** `WorkflowBuilder` folosește semantică OR pentru marginile de intrare - un executant downstream pornește imediat ce **oricare** dintre predecesori se finalizează. Dacă `matching_executor` are două margini de intrare (una de la `resume_executor` și una de la `jd_executor`), acesta pornește de două ori: o dată când ResumeParser se termină și din nou când Agentul JD se termină. GapAnalyzer rulează apoi și el de două ori.

**Remediere:** Asigurați-vă că graful `WorkflowBuilder` este un pipeline strict secvențial, fără fan-in:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

Dacă aveți o linie `.add_edge(resume_executor, matching_executor)` rătăcită, eliminați-o. Relay-ul `[PARSED RESUME PASS-THROUGH]` din ieșirea Agentului JD oferă deja acces MatchingAgent la CV.

---

## Probleme de mediu și configurare

### Valori `.env` lipsă sau incorecte

Fișierul `.env` trebuie să fie în directorul `PersonalCareerCopilot/` (același nivel cu `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

Conținut așteptat `.env`:

**Calea A - Foundry cloud:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**Calea B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> Ambele căi folosesc `FOUNDRY_PROJECT_ENDPOINT`. Valoarea diferă: cloud folosește un endpoint `https://` Foundry; local folosește `http://localhost:5273/v1`. Rulați `foundry model list` pentru a confirma aliasul exact al modelului pentru Calea B.

> **Cum găsești `FOUNDRY_PROJECT_ENDPOINT`:**
- Deschide bara laterală **Foundry Toolkit** în VS Code → click dreapta pe proiectul tău → **Copy Project Endpoint**.
- Sau mergi la [Azure Portal](https://portal.azure.com) → proiectul tău Foundry → **Overview** → **Project endpoint**.

> **Cum găsești `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** În bara laterală Foundry Toolkit, extinde proiectul tău → **Models** → găsește numele modelului tău implementat (de exemplu, `gpt-4.1-mini`).

### Prioritatea variabilelor de mediu

`main.py` folosește `load_dotenv(override=True)`, ceea ce înseamnă:

| Prioritate | Sursă | Câștigă când ambele sunt setate? |
|----------|--------|------------------------------|
| 1 (cea mai înaltă) | fișier `.env` | Da |
| 2 | Variabilă de mediu Shell / container | Folosită când aceeași cheie nu este prezentă în `.env` |

În dezvoltarea locală, aceasta face ca `.env` să fie sursa adevărului (editarea `.env` afectează imediat rulările). În implementarea găzduită, Foundry injectează variabilele de mediu la nivel de container; deoarece `.env` nu face parte din imaginea implementată pentru această configurare de laborator, valorile container injectate sunt utilizate.

---

## Compatibilitatea versiunilor

### Matricea versiunilor pachetelor

Fluxul de lucru multi-agent necesită versiuni specifice de pachete. Versiunile nepotrivite provoacă erori la rulare.

| Pachet | Versiunea necesară | Comandă de verificare |
|---------|-----------------|----------------------|
| `agent-framework-foundry` | cea mai recentă | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | cea mai recentă | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | cea mai recentă | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### Erori comune de versiune

**`ImportError: cannot import name 'WorkflowBuilder' from 'agent_framework'`**

```powershell
# Fix: reinstall agent-framework-foundry
pip install agent-framework-foundry agent-framework-foundry-hosting
```

**`AttributeError: module 'mcp.client' has no attribute 'streamable_http'`**

```powershell
# Fix: upgrade mcp package
pip install mcp --upgrade
```

### Verifică toate versiunile deodată

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

Ieșire așteptată:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## Probleme de implementare

### Containerul nu porneste după implementare

1. **Verificați jurnalele containerului:**
   - Deschideți bara laterală **Foundry Toolkit** → sub proiectul dvs., click pe **Agents** → fila **Hosted Agent** → click pe agentul dvs. Verificați **Starea** pe fila **Details**, apoi deschideți fila **Playground** și folosiți fila **Logs** în panoul **Session Details** pentru a vedea ieșirea containerului.
   - Căutați urme de stivă Python sau erori de module lipsă.

2. **Cauze comune pentru eșecuri la pornirea containerului:**

   | Eroare în jurnale | Cauză | Remediere |
   |-------------------|-------|----------|
   | `ModuleNotFoundError` | `requirements.txt` lipsește un pachet | Adăugați pachetul, reimplementați |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` sau `.env` variabile de mediu neconfigurate | Actualizați `agent.yaml` → secțiunea `environment_variables` (găzduit) sau `.env` (local) |
   | `azure.identity.CredentialUnavailableError` | Identitate gestionată neconfigurată | Foundry configurează automat - asigurați-vă că implementați prin extensie |
   | `OSError: port 8088 already in use` | Dockerfile expune port greșit sau conflict de port | Verificați `EXPOSE 8088` în Dockerfile și `CMD ["python", "main.py"]` |
   | Container se închide cu cod 1 | Excepție necontrolată în `main()` | Testați local mai întâi ([Modul 5](05-test-locally.md)) pentru a prinde erorile înainte de implementare |

3. **Reimplementați după remediere:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent** → selectați același agent → implementați o versiune nouă.

### Implementarea durează prea mult

Containerele multi-agent durează mai mult să pornească deoarece creează 4 instanțe de agent la pornire. Timpurile normale de pornire:

| Etapă | Durată așteptată |
|-------|------------------|
| Construirea imaginii containerului | 1-3 minute |
| Împingerea imaginii în ACR | 30-60 secunde |
| Pornirea containerului (agent unic) | 15-30 secunde |
| Pornirea containerului (multi-agent) | 30-120 secunde |
| Agent disponibil în Playground | 1-2 minute după „Started” |

> Dacă starea „Pending” persistă peste 5 minute, verificați jurnalele containerului pentru erori.

---

## Probleme RBAC și permisiuni

### `403 Forbidden` sau `AuthorizationFailed`

Aveți nevoie de rolul **[Foundry User](https://aka.ms/foundry-ext-project-role)** pe proiectul dvs. Foundry (anterior numit **Azure AI User** - ID-ul rolului neschimbat):

1. Mergeți la [Azure Portal](https://portal.azure.com) → resursa dvs. de **proiect** Foundry.
2. Click pe **Control acces (IAM)** → **Atribuiri roluri**.
3. Căutați numele dvs. → confirmați că este listat **Foundry User** (sau eticheta veche **Azure AI User**).
4. Dacă lipsește: **Adăugați** → **Adăugați atribuirea unui rol** → căutați **Foundry User** → atribuiți contului dvs.

Consultați documentația [RBAC pentru Microsoft Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) pentru detalii.

### Implementarea modelului inaccesibilă

Dacă agentul returnează erori legate de model:

1. Verificați că modelul este implementat: bara laterală Foundry → extinde proiectul → **Models** → verificați `gpt-4.1-mini` (sau modelul dvs.) cu status **Succeeded**.
2. Verificați dacă numele implementării se potrivește: comparați `AZURE_AI_MODEL_DEPLOYMENT_NAME` în `.env` (sau `agent.yaml`) cu numele real al implementării din bara laterală.
3. Dacă implementarea a expirat (nivel gratuit): reimplementați din [Model Catalog](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog**).

---

## Probleme Foundry Local (Calea B)

### Serviciul Foundry Local nu rulează

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| Simptom | Cauză | Remediere |
|---------|-------|----------|
| Verificarea stării returnează `503` | Serviciul nu este pornit | `foundry local start` sau click pe **Start** în bara laterală Foundry Toolkit |
| Verificarea stării expiră | Model încă se încarcă | Așteptați 30–60 s după pornire; modelele mai mari durează mai mult |
| `StatusCode: 404` pe `/v1/health` | Port greșit | Implicit este `5273`. Verificați `foundry local status` pentru portul actual |
| Resurse insuficiente | Foundry Local necesită ~4 GB RAM liber | Închideți alte aplicații |
| Descărcarea modelului eșuează | Spațiu pe disc insuficient | Modelele au 2–8 GB. Eliberați spațiu, apoi `foundry model pull <name>` |

### Nume model neconform

```powershell
# List downloaded models and their exact aliases
foundry model list
```

Setați `AZURE_AI_MODEL_DEPLOYMENT_NAME` în `.env` la aliasul exact afișat (exemplu, `phi-4-mini`, nu `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` pe rulare locală (Calea B)

`main.py` din laborator folosește `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`. Foundry Local necesită ca această variabilă să pointeze la serviciul local - **nu** la `AZURE_AI_PROJECT_ENDPOINT`. Asigurați-vă că `.env` conține:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### Instrumentul MCP încă face un apel extern (Calea B)

Acest lucru este așteptat. Instrumentul `search_microsoft_learn_for_plan` preia resurse de învățare din `https://learn.microsoft.com/api/mcp`. **Doar interogarea după numele abilității** circulă prin rețea - CV-ul și textul JD sunt procesate complet pe dispozitivul dvs. și nu sunt niciodată transmise. Dacă este necesară funcționarea complet offline, adăugați un fallback `try/except` în instrument care returnează o adresă URL statică `learn.microsoft.com` când endpoint-ul nu este accesibil.

---

## Obținerea ajutorului

Dacă rămâneți blocat după ce încercați remedierile de mai sus:

1. **Verificați jurnalele serverului** - Majoritatea erorilor produc o urmă de stivă Python în terminal. Citiți întreaga urmă.
2. **Căutați mesajul de eroare** - Copiați textul erorii și căutați în [Microsoft Q&A pentru Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **Deschideți o problemă** - Raportați un issue în [repository-ul atelierului](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) cu:
   - Mesajul de eroare sau o captură de ecran
   - Versiunile pachetelor dvs. (`pip list | Select-String "agent-framework"`)
   - Versiunea dvs. Python (`python --version`)
   - Dacă problema este locală sau după implementare

---

### Punct de control

- [ ] Știi cum să verifici și să remediezi problemele de configurare `.env`
- [ ] Poți verifica dacă versiunile pachetelor corespund matricei necesare
- [ ] Știi cum să verifici jurnalele containerelor pentru eșecuri de implementare
- [ ] Poți verifica rolurile RBAC în Azure Portal

---

**Anterior:** [07 - Verificare în Playground](07-verify-in-playground.md) · **Următor:** [09 - Rezumat →](09-summary.md) · **Acasă:** [Lab 02 README](../README.md) · [Pagina principală a atelierului](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Declinare a responsabilității**:
Acest document a fost tradus folosind serviciul de traducere AI [Co-op Translator](https://github.com/Azure/co-op-translator). În timp ce ne străduim pentru acuratețe, vă rugăm să rețineți că traducerile automate pot conține erori sau inexactități. Documentul original în limba sa nativă trebuie considerat sursa autorizată. Pentru informații critice, se recomandă traducerea profesională realizată de un om. Nu ne asumăm responsabilitatea pentru eventualele neînțelegeri sau interpretări greșite care decurg din utilizarea acestei traduceri.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->