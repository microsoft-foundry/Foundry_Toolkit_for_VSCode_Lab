# Moduli 4 - Mifumo ya Uendeshaji

⏱️ ~10 dakika

Katika moduli hii, unachunguza mifumo ya uendeshaji inayotumika katika Resume Job Fit Evaluator na kujifunza jinsi ya kusoma, kubadilisha, na kupanua mchoro wa mtiririko wa kazi. Kuelewa mifumo hii ni muhimu kwa kusuluhisha matatizo ya mtiririko wa data na kujenga [miradi ya wakala wengi](https://learn.microsoft.com/agent-framework/workflows/).

---

## Mfumo 1: Mnyororo mfululizo

Mfumo msingi katika mtiririko wa kazi ni **mnyororo mfululizo** - matokeo ya kila wakala huwaingiza moja kwa moja kwa mwengine.

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

Katika msimbo, kila simu ya `add_edge()` huunda hatua moja katika mnyororo:

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **Kwa nini mfululizo, si fan-out/fan-in?** `WorkflowBuilder` hutumia **OR-semantics** kwa pembejeo zinazoingia: mtekelezaji wa chini huwa anafanya kazi mara moja **yoyote** mlangoni hapo anapomaliza. Ikiwa `matching_executor` ingekuwa na pembejeo mbili zinazoingia (kutoka kwa zote `resume_executor` na `jd_executor`), ingeanzisha kazi mara mbili - mara moja wakati ResumeParser anakamilisha na tena wakati JD Agent anakamilisha - na kusababisha GapAnalyzer pia kufanya kazi mara mbili na matokeo kuonekana mara mbili. Mnyororo wa mfululizo unazuia hili kabisa.

## Mfumo 2: Uhamishaji wa Maudhui

Kwa sababu `context_mode="last_agent"` inamaanisha kila mtekelezaji anaona tu matokeo ya **mwendelezo wake wa moja kwa moja**, mawakala katika mnyororo mfululizo lazima wapitishie waziwazi data yoyote ambayo mawakala wa chini yanahitaji.

Katika mtiririko huu wa kazi:
- **ResumeParser** nakili moja kwa moja JD katika `[JOB DESCRIPTION PASS-THROUGH]` (ili JD Agent aweze kuipata).
- **JD Agent** nakili verbatim ya `[PARSED RESUME]` ndani ya `[PARSED RESUME PASS-THROUGH]` (ili MatchingAgent aweze kulinganisha profaili zote mbili).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

Kila sehemu ya uhamishaji lazima ikopi **bila kubadilisha** - kufupisha au kuifuata kwa maneno mengine kunavunja wakala wa chini anayeitegemea.

---

## Mchoro kamili

Kuunganisha mfumo wa mnyororo mfululizo na uhamisho wa maudhui hutoa mtiririko kamili wa kazi:

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

Kichunguzi cha Wakala kinaonyesha muundo huu wa mchoro wakati wakala anaendesha kwa ndani. Angalia [Moduli 5 - Jaribu Kwenye Kompyuta](05-test-locally.md) kwa picha za skrini.

---

## Kusoma Msimbo wa WorkflowBuilder

Mchoro wa mtiririko wa kazi umejengwa katika kazi `main()` katika [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py). Simu tatu za `add_edge()` hutengeneza mnyororo wa mfululizo:

| # | Kivuko | Athari |
|---|--------|--------|
| 1 | `resume_executor → jd_executor` | JD Agent hupokea `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgent hupokea `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzer hupokea ripoti ya fit + orodha ya nafasi |

---

## Kubadilisha mchoro

### Kuongeza wakala mpya

Kuongeza wakala wa tano (mfano, **InterviewPrepAgent** baada ya GapAnalyzer):

1. Tafsiri thabiti ya `INTERVIEW_PREP_INSTRUCTIONS`.
2. Unda vitu vya `Agent` + `AgentExecutor` (mfumo uleule wa walikuwepo wanne).
3. Ongeza `.add_edge(gap_executor, interview_exec)` katika `WorkflowBuilder`.
4. Sasisha `output_executors=[interview_exec]`.

> **Muhimu:** `start_executor` ndiye wakala pekee anayepokea data ya mtumiaji ghafi. Wakala wengine wote hupokea matokeo kutoka pembejeo zao za juu.

---

## Makosa ya kawaida katika mchoro

| Kosa | Dalili | Marekebisho |
|-------|---------|-----------|
| Kushayikwa kwa kivuko kwa `output_executors` | Wakala anafanya kazi lakini matokeo ni tupu | Hakikisha kuna njia kutoka `start_executor` kwa kila wakala katika `output_executors` |
| Kutegemeana mviringo | Mzunguko usio na mwisho au kuchelewa | Angalia hakuna wakala anayetumia matokeo ya wake asubuhi kushauriana na wakala wa juu |
| Wakala katika `output_executors` bila kivuko cha kuingia | Matokeo ni tupu | Ongeza angalau kivuko kimoja cha `add_edge(source, that_agent)` |
| `output_executors` nyingi bila fan-in | Matokeo yamo tu ya jibu la wakala mmoja | Tumia wakala mmoja wa matokeo mwenye kujumlisha, au pokua matokeo mengi |
| Kushayikwa kwa `start_executor` | `ValueError` wakati wa kujenga | Kila mara bainisha `start_executor` katika `WorkflowBuilder()` |

---

## Kusuluhisha matatizo ya mchoro

### Kutumia Kichunguzi cha Wakala

1. Anzisha wakala kwa ndani kwa F5.
2. Fungua Kichunguzi cha Wakala (`Ctrl+Shift+P` → **Foundry Toolkit: Fungua Kichunguzi cha Wakala**).
3. Tuma ujumbe wa jaribio.
4. Katika jopo la majibu la Kichunguzi, angalia **matokeo ya mtiririko** - yanaonyesha mchango wa kila wakala mfululizo.


### Kutumia uandikishaji wa kumbukumbu (logging)

Ongeza uandikishaji kwa `main.py` kufuatilia mtiririko wa data:

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

Kumbukumbu za seva zinaonyesha mpangilio wa utekelezaji wa wakala na simu za zana ya MCP:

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

### Angalizo muhimu

- [ ] Unaweza kubainisha mifumo miwili ya uendeshaji katika mtiririko wa kazi: mnyororo mfululizo na uhamishaji wa maudhui
- [ ] Unaelewa kwa nini `context_mode="last_agent"` inahitaji uhamishaji wazi wa data kati ya mawakala
- [ ] Unaweza kusoma msimbo wa `WorkflowBuilder` na kuoanisha kila simu ya `add_edge()` na mchoro wa kuona
- [ ] Unajua jinsi ya kuongeza wakala mpya mwishoni mwa mnyororo
- [ ] Unaweza kubainisha makosa ya kawaida ya mchoro na dalili zake

---

**Iliyotangulia:** [03 - Sanidia Wakala & Mazingira](03-configure-agents.md) · **Ifuatayo:** [05 - Jaribu Kwenye Kompyuta →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->