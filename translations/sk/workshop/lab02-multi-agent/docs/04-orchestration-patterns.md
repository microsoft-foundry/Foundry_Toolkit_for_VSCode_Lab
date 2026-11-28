# Modul 4 - Vzory orchestrácie

⏱️ ~10 min

V tomto module preskúmate vzory orchestrácie používané v Resume Job Fit Evaluator a naučíte sa, ako čítať, upravovať a rozširovať graf workflow. Porozumenie týmto vzorom je nevyhnutné na ladenie problémov s prenosom dát a na tvorbu vlastných [workflow viacerých agentov](https://learn.microsoft.com/agent-framework/workflows/).

---

## Vzor 1: Sekvenčný reťazec

Základným vzorom vo workflow je **sekvenčný reťazec** - výstup každého agenta priamo vstupuje do ďalšieho.

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

V kóde každý `add_edge()` volanie vytvára jeden krok v reťazci:

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **Prečo sekvenčný, nie fan-out/fan-in?** `WorkflowBuilder` používa **OR-semantiku** pre prichádzajúce hrany: následný executor spustí činnosť hneď, ako dokončí **ktorýkoľvek** predchodca. Keby mal `matching_executor` dve prichádzajúce hrany (z `resume_executor` aj z `jd_executor`), spustil by sa dvakrát - raz keď skončí ResumeParser a znova keď skončí JD Agent - spôsobujúc, že GapAnalyzer pobehá tiež dvakrát a výstup by sa objavil dvakrát. Sekvenčná pipeline toto úplne eliminuje.

## Vzor 2: Prenos obsahu

Keďže `context_mode="last_agent"` znamená, že každý executor vidí len **výstup priamo predchádzajúceho kroku**, agenti v sekvenčnom reťazci musia explicitne posielať ďalej všetky údaje, ktoré downstream agenti potrebujú.

V tomto workflow:
- **ResumeParser** skopíruje JD doslovne do `[JOB DESCRIPTION PASS-THROUGH]` (aby ho JD Agent mohol nájsť).
- **JD Agent** skopíruje `[PARSED RESUME]` doslovne do `[PARSED RESUME PASS-THROUGH]` (aby MatchingAgent mohol porovnať oba profily).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

Každú časť prenosu je potrebné skopírovať **doslovne** - zhrnutie alebo parafrázovanie by pokazilo downstream agenta, ktorý na tom závisí.

---

## Kompletný graf

Kombinácia sekvenčného reťazca a vzoru prenášania obsahu vytvára celý workflow:

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

Agent Inspector zobrazuje túto istú grafovú štruktúru pri lokálnom spustení agenta. Pozrite sa na [Modul 5 - Test lokálne](05-test-locally.md) pre screenshoty.

---

## Čítanie kódu WorkflowBuilder

Graf workflow je vytváraný v funkcii `main()` v [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py). Tri volania `add_edge()` vytvárajú sekvenčnú pipeline:

| # | Hrana | Efekt |
|---|------|--------|
| 1 | `resume_executor → jd_executor` | JD Agent dostane `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgent dostane `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzer dostane report o vhodnosti + zoznam medzier |

---

## Úprava grafu

### Pridanie nového agenta

Ak chcete pridať piateho agenta (napr. **InterviewPrepAgent** za GapAnalyzer):

1. Definujte konštantu `INTERVIEW_PREP_INSTRUCTIONS`.
2. Vytvorte objekty `Agent` + `AgentExecutor` (rovnaký vzor ako existujúce štyri).
3. Pridajte `.add_edge(gap_executor, interview_exec)` v `WorkflowBuilder`.
4. Aktualizujte `output_executors=[interview_exec]`.

> **Dôležité:** `start_executor` je jediný agent, ktorý dostáva surový vstup od používateľa. Všetci ostatní agenti dostávajú výstup zo svojho upstream kroku.

---

## Bežné chyby v grafe

| Chyba | Príznak | Oprava |
|---------|---------|-----|
| Chýbajúca hrana ku `output_executors` | Agent beží, ale výstup je prázdny | Uistite sa, že existuje cesta z `start_executor` ku každému agentovi v `output_executors` |
| Cirkulárna závislosť | Nekonečná slučka alebo timeout | Skontrolujte, že žiadny agent neodzrkadľuje spätnú hranu do upstream agenta |
| Agent v `output_executors` bez prichádzajúcej hrany | Prázdny výstup | Pridajte aspoň jednu hranu `add_edge(source, that_agent)` |
| Viacero `output_executors` bez fan-in | Výstup obsahuje len odpoveď jedného agenta | Použite jediného výstupného agenta, ktorý agreguje, alebo akceptujte viacero výstupov |
| Chýbajúci `start_executor` | `ValueError` počas buildovania | Vždy špecifikujte `start_executor` v `WorkflowBuilder()` |

---

## Ladenie grafu

### Použitie Agent Inspector

1. Spustite agenta lokálne klávesou F5.
2. Otvorte Agent Inspector (`Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**).
3. Odoslite testovaciu správu.
4. V odpovednom paneli Inspectora hľadajte **streaming output** - zobrazuje príspevok každého agenta za sebou.


### Použitie logovania

Pridajte logovanie do `main.py` na sledovanie toku dát:

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

Záznamy servera zobrazujú poradie vykonávania agenta a volania MCP nástrojov:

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

### Kontrolný zoznam

- [ ] Viete identifikovať dva vzory orchestrácie vo workflow: sekvenčný reťazec a prenos obsahu
- [ ] Rozumiete, prečo `context_mode="last_agent"` vyžaduje explicitný prenos dát medzi agentmi
- [ ] Viete čítať kód `WorkflowBuilder` a priradiť každé volanie `add_edge()` k vizuálnemu grafu
- [ ] Viete, ako pridať nového agenta na koniec pipeline
- [ ] Viete identifikovať bežné chyby v grafe a ich príznaky

---

**Predchádzajúce:** [03 - Configure Agents & Environment](03-configure-agents.md) · **Ďalšie:** [05 - Test Locally →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->