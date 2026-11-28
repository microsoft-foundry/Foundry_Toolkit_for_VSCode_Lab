# Module 4 - Orchestratiepatronen

⏱️ ~10 min

In deze module verken je de orchestratiepatronen die worden gebruikt in de Resume Job Fit Evaluator en leer je hoe je de workflowgrafiek kunt lezen, aanpassen en uitbreiden. Het begrijpen van deze patronen is essentieel voor het debuggen van datastroomproblemen en het bouwen van je eigen [multi-agent workflows](https://learn.microsoft.com/agent-framework/workflows/).

---

## Patroon 1: Sequentiële keten

Het fundamentele patroon in de workflow is een **sequentiële keten** - de output van elke agent voedt rechtstreeks de volgende.

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

In de code creëert elke `add_edge()`-aanroep één stap in de keten:

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **Waarom sequentieel en niet fan-out/fan-in?** `WorkflowBuilder` gebruikt **OR-semantiek** voor binnenkomende verbindingen: een downstream executor start zodra **een** voorganger klaar is. Als `matching_executor` twee binnenkomende verbindingen had (van zowel `resume_executor` als `jd_executor`), dan zou deze twee keer geactiveerd worden - één keer wanneer ResumeParser klaar is en nog een keer wanneer JD Agent klaar is - waardoor GapAnalyzer ook twee keer draait en de output dubbel verschijnt. De sequentiële pijplijn vermijdt dit volledig.

## Patroon 2: Content Relay

Omdat `context_mode="last_agent"` betekent dat elke executor alleen de **output van zijn directe voorganger** ziet, moeten agenten in een sequentiële keten expliciet alle gegevens doorgeven die downstream agenten nodig hebben.

In deze workflow:
- **ResumeParser** kopieert de JD woordelijk in `[JOB DESCRIPTION PASS-THROUGH]` (zodat JD Agent het kan vinden).
- **JD Agent** kopieert de `[PARSED RESUME]` woordelijk in `[PARSED RESUME PASS-THROUGH]` (zodat MatchingAgent beide profielen kan vergelijken).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

Elke relay-sectie moet **woordelijk** worden gekopieerd - samenvatten of parafraseren breekt de downstream agent die ervan afhankelijk is.

---

## De volledige grafiek

Door de sequentiële keten en content relay-patronen te combineren, ontstaat de volledige workflow:

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

De Agent Inspector toont dezezelfde grafiekstructuur wanneer de agent lokaal draait. Zie [Module 5 - Test Locally](05-test-locally.md) voor screenshots.

---

## De WorkflowBuilder-code lezen

De workflowgrafiek wordt opgebouwd in de `main()` functie in [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py). De drie `add_edge()` aanroepen bouwen de sequentiële pijplijn:

| # | Verbinding | Effect |
|---|------------|--------|
| 1 | `resume_executor → jd_executor` | JD Agent ontvangt `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgent ontvangt `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzer ontvangt fitrapport + gaplijst |

---

## De grafiek aanpassen

### Een nieuwe agent toevoegen

Om een vijfde agent toe te voegen (bijv. een **InterviewPrepAgent** na GapAnalyzer):

1. Definieer een `INTERVIEW_PREP_INSTRUCTIONS` constant.
2. Maak `Agent` + `AgentExecutor` objecten aan (zelfde patroon als de bestaande vier).
3. Voeg `.add_edge(gap_executor, interview_exec)` toe in `WorkflowBuilder`.
4. Update `output_executors=[interview_exec]`.

> **Belangrijk:** `start_executor` is de enige agent die ruwe gebruikersinput ontvangt. Alle andere agenten ontvangen output van hun upstream edge.

---

## Veelvoorkomende fouten in de grafiek

| Fout | Symtoom | Oplossing |
|-------|----------|----------|
| Ontbrekende edge naar `output_executors` | Agent draait maar output is leeg | Zorg voor een pad van `start_executor` naar elke agent in `output_executors` |
| Circulaire afhankelijkheid | Oneindige lus of timeout | Controleer dat geen enkele agent terugvoedt naar een upstream agent |
| Agent in `output_executors` zonder inkomende edge | Lege output | Voeg minstens één `add_edge(source, that_agent)` toe |
| Meerdere `output_executors` zonder fan-in | Output bevat alleen de response van één agent | Gebruik één output agent die alles aggregeert, of accepteer meerdere outputs |
| Ontbrekende `start_executor` | `ValueError` tijdens build-tijd | Specificeer altijd `start_executor` in `WorkflowBuilder()` |

---

## Debuggen van de grafiek

### Gebruik van Agent Inspector

1. Start de agent lokaal met F5.
2. Open Agent Inspector (`Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**).
3. Verstuur een testbericht.
4. Kijk in het responsepaneel van de Inspector naar de **streaming output** - dit toont de bijdrage van elke agent op volgorde.


### Gebruik van logging

Voeg logging toe aan `main.py` om de datastroom te traceren:

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

De serverlogs tonen de uitvoeringsvolgorde van agenten en MCP tool-aanroepen:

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

### Checkpoint

- [ ] Je kunt de twee orchestratiepatronen in de workflow identificeren: sequentiële keten en content relay
- [ ] Je begrijpt waarom `context_mode="last_agent"` expliciete dataroute vereist tussen agenten
- [ ] Je kunt de `WorkflowBuilder` code lezen en elke `add_edge()`-aanroep aan de visuele grafiek koppelen
- [ ] Je weet hoe je een nieuwe agent aan het einde van de pijplijn toevoegt
- [ ] Je kunt veelvoorkomende grafiekfouten en hun symptomen identificeren

---

**Vorige:** [03 - Configure Agents & Environment](03-configure-agents.md) · **Volgende:** [05 - Test Locally →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dit document is vertaald met behulp van de AI vertaaldienst [Co-op Translator](https://github.com/Azure/co-op-translator). Hoewel we streven naar nauwkeurigheid, dient u er rekening mee te houden dat geautomatiseerde vertalingen fouten of onnauwkeurigheden kunnen bevatten. Het originele document in de oorspronkelijke taal moet worden beschouwd als de gezaghebbende bron. Voor kritieke informatie wordt professionele menselijke vertaling aanbevolen. Wij zijn niet aansprakelijk voor eventuele misverstanden of verkeerde interpretaties die voortvloeien uit het gebruik van deze vertaling.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->