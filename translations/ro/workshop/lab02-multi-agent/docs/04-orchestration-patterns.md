# Modulul 4 - Modele de orchestrare

⏱️ ~10 min

În acest modul, explorați modelele de orchestrare utilizate în Evaluatorul de Potrivire pentru Job și învățați cum să citiți, modificați și extindeți graficul fluxului de lucru. Înțelegerea acestor modele este esențială pentru depanarea problemelor de flux de date și construirea propriilor [fluxuri de lucru multi-agent](https://learn.microsoft.com/agent-framework/workflows/).

---

## Modelul 1: Lanț secvențial

Modelul fundamental în fluxul de lucru este un **lanț secvențial** - ieșirea fiecărui agent alimentează direct următorul.

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

În cod, fiecare apel `add_edge()` creează un pas în lanț:

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **De ce secvențial, nu fan-out/fan-in?** `WorkflowBuilder` folosește **semantica OR** pentru marginile de intrare: un executant downstream pornește imediat ce **orice** predecesor se termină. Dacă `matching_executor` ar avea două margini de intrare (atât de la `resume_executor` cât și de la `jd_executor`), s-ar declanșa de două ori - o dată când ResumeParser se termină și încă o dată când JD Agent se termină - făcând ca GapAnalyzer să ruleze de asemenea de două ori și ieșirea să apară de două ori. Conducta secvențială evită complet acest lucru.

## Modelul 2: Relay de conținut

Deoarece `context_mode="last_agent"` înseamnă că fiecare executant vede doar **ieșirea directă a predecesorului său**, agenții dintr-un lanț secvențial trebuie să transmită explicit mai departe orice date de care agenții downstream au nevoie.

În acest flux de lucru:
- **ResumeParser** copiază JD-ul literalmente în `[JOB DESCRIPTION PASS-THROUGH]` (pentru ca JD Agent să îl poată găsi).
- **JD Agent** copiază `[PARSED RESUME]` literalmente în `[PARSED RESUME PASS-THROUGH]` (pentru ca MatchingAgent să poată compara ambele profiluri).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

Fiecare secțiune de relay trebuie copiată **literal** - rezumarea sau parafrazarea ei distruge agentul downstream care depinde de ea.

---

## Graficul complet

Combinarea modelelor de lanț secvențial și relay de conținut produce fluxul complet de lucru:

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

Inspectorul de Agenți arată aceeași structură a graficului când agentul rulează local. Consultați [Modulul 5 - Testare Locală](05-test-locally.md) pentru capturi de ecran.

---

## Citirea codului WorkflowBuilder

Graficul fluxului de lucru este construit în funcția `main()` din [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py). Cele trei apeluri `add_edge()` construiesc conducta secvențială:

| # | Margine | Efect |
|---|---------|--------|
| 1 | `resume_executor → jd_executor` | JD Agent primește `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgent primește `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzer primește raportul de potriveală + lista de lacune |

---

## Modificarea graficului

### Adăugarea unui agent nou

Pentru a adăuga un al cincilea agent (de exemplu, un **InterviewPrepAgent** după GapAnalyzer):

1. Definiți o constantă `INTERVIEW_PREP_INSTRUCTIONS`.
2. Creați obiectele `Agent` + `AgentExecutor` (același model ca cele patru existente).
3. Adăugați `.add_edge(gap_executor, interview_exec)` în `WorkflowBuilder`.
4. Actualizați `output_executors=[interview_exec]`.

> **Important:** `start_executor` este singurul agent care primește input brut de la utilizator. Toți ceilalți agenți primesc ieșirea de la marginea lor upstream.

---

## Greșeli comune în grafic

| Greșeală | Simptom | Remediere |
|----------|---------|----------|
| Lipsă margine către `output_executors` | Agentul rulează, dar ieșirea este goală | Asigurați-vă că există un traseu de la `start_executor` la fiecare agent din `output_executors` |
| Dependență circulară | Buclă infinită sau timeout | Verificați ca niciun agent să nu aibă feedback către un agent upstream |
| Agent în `output_executors` fără margine de intrare | Ieșirea goală | Adăugați cel puțin o `add_edge(source, that_agent)` |
| Mai mulți `output_executors` fără fan-in | Ieșirea conține doar răspunsul unui singur agent | Folosiți un singur agent de ieșire care agregă sau acceptați ieșiri multiple |
| Lipsă `start_executor` | `ValueError` în timpul construirii | Specificați întotdeauna `start_executor` în `WorkflowBuilder()` |

---

## Depanarea graficului

### Folosirea Inspectorului de Agenți

1. Porniți agentul local cu F5.
2. Deschideți Inspectorul de Agenți (`Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**).
3. Trimiteți un mesaj de test.
4. În panoul de răspuns al Inspectorului, căutați **ieșirea în flux continuu** - aceasta arată contribuția fiecărui agent în secvență.


### Folosirea logării

Adăugați logare în `main.py` pentru a urmări fluxul de date:

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

Jurnalele serverului arată ordinea execuției agenților și apelurile instrumentelor MCP:

```
INFO:agent_framework:Executing agent: ResumeParser
INFO:agent_framework:Executing agent: JobDescriptionAgent
INFO:agent_framework:Executing agent: MatchingAgent
INFO:agent_framework:Executing agent: GapAnalyzer
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Kubernetes")
POST https://learn.microsoft.com/api/mcp → 200
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Terraform")
POST https://learn.microsoft.com/api/mcp → 200
```

---

### Punct de control

- [ ] Puteți identifica cele două modele de orchestrare în fluxul de lucru: lanțul secvențial și relay-ul de conținut
- [ ] Înțelegeți de ce `context_mode="last_agent"` necesită relay explicit de date între agenți
- [ ] Puteți citi codul `WorkflowBuilder` și asocia fiecare apel `add_edge()` cu graficul vizual
- [ ] Știți cum să adăugați un nou agent la capătul conductei
- [ ] Puteți identifica greșelile comune din grafic și simptomele lor

---

**Anterior:** [03 - Configurarea Agenților și a Mediului](03-configure-agents.md) · **Următor:** [05 - Testare Locală →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Declinare a responsabilității**:
Acest document a fost tradus folosind serviciul de traducere AI [Co-op Translator](https://github.com/Azure/co-op-translator). În timp ce ne străduim pentru acuratețe, vă rugăm să rețineți că traducerile automate pot conține erori sau inexactități. Documentul original în limba sa nativă trebuie considerat sursa autorizată. Pentru informații critice, se recomandă traducerea profesională realizată de un om. Nu ne asumăm responsabilitatea pentru eventualele neînțelegeri sau interpretări greșite care decurg din utilizarea acestei traduceri.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->