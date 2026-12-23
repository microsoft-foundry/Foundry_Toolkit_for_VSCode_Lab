# 4. modul – Orkesztrációs minták

⏱️ ~10 perc

Ebben a modulban felfedezed a Resume Job Fit Evaluator által használt orkesztrációs mintákat, és megtanulod, hogyan kell olvasni, módosítani és bővíteni a munkafolyamat gráfját. Ezeknek a mintáknak az ismerete elengedhetetlen az adatfolyam hibák elhárításához és saját [többügynökös munkafolyamatok](https://learn.microsoft.com/agent-framework/workflows/) építéséhez.

---

## Mintázat 1: Szekvenciális lánc

A munkafolyamat alapvető mintázata egy **szekvenciális lánc** – minden ügynök kimenete közvetlenül a következő bemenetévé válik.

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

A kódban minden egyes `add_edge()` hívás egy lépést hoz létre a láncban:

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **Miért soros, nem fan-out/fan-in?** Az `WorkflowBuilder` **VAGY-szemantikát** használ a bejövő éleknél: egy downstream végrehajtó akkor indul el, amint **bármelyik** elődje befejeződik. Ha az `matching_executor`-nek két bejövő éle lenne (mind az `resume_executor`, mind az `jd_executor` felől), akkor kétszer indítaná el - egyszer, amikor a ResumeParser befejeződik, és újra, amikor a JD Agent befejeződik - ami azt eredményezi, hogy a GapAnalyzer is kétszer fut le, és a kimenet kétszer jelenik meg. A soros csővezeték ezt teljesen elkerüli.

## 2. minta: Tartalom továbbítása

Mivel az `context_mode="last_agent"` azt jelenti, hogy minden végrehajtó csak a **közvetlen elődje kimenetét látja**, az ügynököknek egy szekvenciális láncban explicit módon tovább kell adniuk minden adatot, amire az alsóbb ügynököknek szükségük van.

Ebben a munkafolyamatban:
- A **ResumeParser** pontosan átmásolja az állásleírást `[JOB DESCRIPTION PASS-THROUGH]`-be (így a JD Agent megtalálhatja azt).
- A **JD Agent** pontosan átmásolja az `[PARSED RESUME]`-ot `[PARSED RESUME PASS-THROUGH]`-be (így a MatchingAgent összehasonlíthatja a profilokat).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

Minden átadó szakaszt **szó szerint** másolni kell - annak összefoglalása vagy átfogalmazása tönkreteszi az azt használó alsóbb ügynököt.

---

## A teljes gráf

A szekvenciális lánc és a tartalomátadási minták kombinálása adja a teljes munkafolyamatot:

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

Az Agent Inspector ugyanezt a gráfszerkezetet mutatja, amikor az ügynök helyileg fut. Tekintse meg a képernyőképeket a [5. modul - Helyi tesztelés](05-test-locally.md) pontban.

---

## A WorkflowBuilder kód olvasása

A munkafolyamat gráfot az `main()` függvény építi fel a [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) fájlban. A három `add_edge()` hívás hozza létre a szekvenciális csővezetékét:

| # | Él | Hatás |
|---|------|--------|
| 1 | `resume_executor → jd_executor` | A JD Agent megkapja `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | A MatchingAgent megkapja `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | A GapAnalyzer megkapja a illeszkedési jelentést + héjlista |

---

## A gráf módosítása

### Új ügynök hozzáadása

Egy ötödik ügynök (például egy **InterviewPrepAgent** a GapAnalyzer után) hozzáadásához:

1. Definiáljon egy `INTERVIEW_PREP_INSTRUCTIONS` konstansot.
2. Hozzon létre `Agent` + `AgentExecutor` objektumokat (ugyanaz a minta, mint a meglévő négy esetén).
3. Adja hozzá az `.add_edge(gap_executor, interview_exec)`-t az `WorkflowBuilder`-hoz.
4. Frissítse az `output_executors=[interview_exec]`-et.

> **Fontos:** Az `start_executor` az egyetlen ügynök, amely nyers felhasználói bemenetet kap. Minden más ügynök a felsőbb élről származó kimenetet kapja.

---

## Gyakori gráfhibák

| Hiba | Tünet | Javítás |
|---------|---------|-----|
| Hiányzó él az `output_executors`-hoz | Az ügynök fut, de a kimenet üres | Biztosítani kell, hogy legyen útvonal az `start_executor`-tól minden `output_executors` ügynökig |
| Ciklikus függőség | Végtelen ciklus vagy időtúllépés | Ellenőrizze, hogy egy ügynök nem táplál vissza egy felsőbb ügynökbe |
| Ügynök `output_executors`, bejövő él nélkül | Üres kimenet | Adjon hozzá legalább egy `add_edge(source, that_agent)`-t |
| Több `output_executors` ventiláció nélkül | A kimenet csak egy ügynök válaszát tartalmazza | Használjon egyetlen kimeneti ügynököt, amely összesíti, vagy fogadjon el több kimenetet |
| Hiányzó `start_executor` | `ValueError` építéskor | Mindig adjon meg `start_executor`-t az `WorkflowBuilder()`-ben |

---

## A gráf hibakeresése

### Agent Inspector használata

1. Indítsa el az ügynököt helyileg az F5-tel.
2. Nyissa meg az Agent Inspectort (`Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**).
3. Küldjön egy tesztüzenetet.
4. Az Inspector válaszpaneljében keresse a **streaming kimenetet** - ez lépésről lépésre mutatja az ügynökök hozzájárulását.


### Naplózás használata

Adjon hozzá naplózást az `main.py`-hez az adatáramlás nyomon követéséhez:

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

A szerver naplók mutatják az ügynökök végrehajtási sorrendjét és az MCP eszköz hívásokat:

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

### Ellenőrző pont

- [ ] Képes vagy azonosítani a két szervezési mintát a munkafolyamatban: a szekvenciális láncot és a tartalomátadást
- [ ] Érted, hogy miért igényel az `context_mode="last_agent"` kifejezett adatátadást az ügynökök között
- [ ] El tudod olvasni az `WorkflowBuilder` kódot és hozzárendelni minden egyes `add_edge()` hívást a vizuális gráfhoz
- [ ] Tudod, hogyan kell új ügynököt hozzáadni a csővezeték végéhez
- [ ] Felismered a gyakori gráfhibákat és azok tüneteit

---

**Előző:** [03 - Ügynökök és környezet konfigurálása](03-configure-agents.md) · **Következő:** [05 - Helyi tesztelés →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->