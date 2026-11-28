# Modul 4 - Vzory orchestrace

⏱️ ~10 min

V tomto modulu prozkoumáte vzory orchestrace používané v Resume Job Fit Evaluator a naučíte se číst, upravovat a rozšiřovat graf workflow. Pochopení těchto vzorů je nezbytné pro ladění problémů s tokem dat a tvorbu vlastních [workflow s více agenty](https://learn.microsoft.com/agent-framework/workflows/).

---

## Vzor 1: Sekvenční řetězec

Základním vzorem v workflow je **sekvenční řetězec** - výstup každého agenta přímo přechází do dalšího.

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

V kódu každý `add_edge()` volání vytvoří jeden krok v řetězci:

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **Proč sekvenční, ne fan-out/fan-in?** `WorkflowBuilder` používá **OR-semantiku** pro příchozí hrany: downstream executor spustí, jakmile **jakýkoli** předchůdce dokončí. Pokud by `matching_executor` měl dvě příchozí hrany (od `resume_executor` i `jd_executor`), spustil by se dvakrát - jednou, když ResumeParser skončí, a podruhé, když JD Agent skončí - což by způsobilo, že GapAnalyzer by běžel dvakrát a výstup by se objevil dvakrát. Sekvenční pipeline tomu zcela předchází.

## Vzor 2: Přenos obsahu

Protože `context_mode="last_agent"` znamená, že každý executor vidí jen výstup svého **přímého předchůdce**, agenti v sekvenčním řetězci musí explicitně předávat jakákoli data, která downstream agenti potřebují.

V tomto workflow:
- **ResumeParser** kopíruje JD doslovně do `[JOB DESCRIPTION PASS-THROUGH]` (aby ho mohl najít JD Agent).
- **JD Agent** kopíruje `[PARSED RESUME]` doslovně do `[PARSED RESUME PASS-THROUGH]` (aby MatchingAgent mohl porovnat oba profily).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

Každá přenosová sekce musí být zkopírována **doslovně** - shrnování nebo přepisování by poškodilo downstream agenta, který na tom závisí.

---

## Kompletní graf

Kombinací sekvenčního řetězce a vzoru přenosu obsahu vznikne celé workflow:

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

Agent Inspector zobrazuje stejnou strukturu grafu, když agent běží lokálně. Pro screenshoty se podívejte do [Modul 5 - Test Lokálně](05-test-locally.md).

---

## Čtení kódu WorkflowBuilder

Graf workflow je sestaven ve funkci `main()` v [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py). Tři volání `add_edge()` sestavují sekvenční pipeline:

| # | Hrana | Efekt |
|---|-------|--------|
| 1 | `resume_executor → jd_executor` | JD Agent přijímá `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgent přijímá `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzer přijímá fit report + seznam mezer |

---

## Úprava grafu

### Přidání nového agenta

Chcete-li přidat pátého agenta (např. **InterviewPrepAgent** po GapAnalyzer):

1. Definujte konstantu `INTERVIEW_PREP_INSTRUCTIONS`.
2. Vytvořte objekty `Agent` + `AgentExecutor` (stejný vzor jako u existujících čtyř).
3. Přidejte `.add_edge(gap_executor, interview_exec)` do `WorkflowBuilder`.
4. Aktualizujte `output_executors=[interview_exec]`.

> **Důležité:** `start_executor` je jediný agent, který přijímá surový vstup od uživatele. Všichni ostatní agenti přijímají výstup ze svého upstream toku.

---

## Běžné chyby v grafu

| Chyba | Příznak | Oprava |
|-------|---------|--------|
| Chybějící hrana k `output_executors` | Agent běží, ale výstup je prázdný | Ujistěte se, že existuje cesta od `start_executor` ke každému agentovi v `output_executors` |
| Kruhová závislost | Nekonečná smyčka nebo timeout | Zkontrolujte, že žádný agent se nevrací zpět k upstream agentovi |
| Agent v `output_executors` bez příchozí hrany | Prázdný výstup | Přidejte alespoň jednu `add_edge(source, that_agent)` |
| Více `output_executors` bez fan-in | Výstup obsahuje odpověď jen jednoho agenta | Použijte jediný výstupní agent, který agreguje, nebo přijměte více výstupů |
| Chybějící `start_executor` | `ValueError` při sestavení | Vždy specifikujte `start_executor` v `WorkflowBuilder()` |

---

## Ladění grafu

### Použití Agent Inspector

1. Spusťte agenta lokálně pomocí F5.
2. Otevřete Agent Inspector (`Ctrl+Shift+P` → **Foundry Toolkit: Otevřít Agent Inspector**).
3. Pošlete testovací zprávu.
4. V panelu odpovědí Inspektora hledejte **streamovaný výstup** - ukazuje příspěvek každého agenta sekvenčně.


### Použití logování

Přidejte logování do `main.py`, abyste sledovali tok dat:

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

Serverové logy ukazují pořadí spouštění agentů a volání MCP nástrojů:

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

### Kontrolní bod

- [ ] Umíte identifikovat dva vzory orchestrace ve workflow: sekvenční řetězec a přenos obsahu
- [ ] Rozumíte, proč `context_mode="last_agent"` vyžaduje explicitní přenos dat mezi agenty
- [ ] Umíte číst kód `WorkflowBuilder` a přiřadit každé volání `add_edge()` ke vizuálnímu grafu
- [ ] Víte, jak přidat nového agenta na konec pipeline
- [ ] Umíte identifikovat běžné chyby grafu a jejich příznaky

---

**Předchozí:** [03 - Konfigurace agentů & prostředí](03-configure-agents.md) · **Další:** [05 - Test Lokálně →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->