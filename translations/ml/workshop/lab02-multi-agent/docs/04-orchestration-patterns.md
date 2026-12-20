# മൊഡ്യൂൾ 4 - ഓർക്കസ്‌ട്രേഷൻ മാതൃകകൾ

⏱️ ~10 മിനിറ്റ്

ഈ മൊഡ്യൂളിൽ, Resume Job Fit Evaluator-ൽ ഉപയോഗിക്കുന്ന ഓർക്കസ്‌ട്രേഷൻ മാതൃകകൾ നിങ്ങൾ പരിശോധിക്കുകയും വർക്ക്‌ഫ്ലോ ഗ്രാഫ് എങ്ങനെ വായിക്കാം, പരിഷ്‌കരിക്കാം, വിപുലീകരിക്കാം എന്നിവ പഠിക്കുകയും ചെയ്യുന്നു. ഡാറ്റാ പ്രവാഹത്തിലെ പ്രശ്നങ്ങൾ ഡീബഗ് ചെയ്യുന്നതിനും നിങ്ങളുടെ സ്വന്തം [മൾട്ടി-ഏജന്റ് വർക്ക്‌ഫ്ലോകൾ](https://learn.microsoft.com/agent-framework/workflows/).

---

## മാതൃക 1: തുടർച്ചയായ ശൃംഖല

വർക്ക്‌ഫ്ലോയിലെ അടിസ്ഥാന മാതൃക ഒരു **തുടർച്ചയായ ശൃംഖല** യാണ് — ഓരോ ഏജന്റിന്റെയും ഔട്ട്‌പുട്ട് നേരിട്ട് അടുത്തതിലേക്ക് കൈമാറുന്നു.

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

കോഡിൽ, ഓരോ `add_edge()` കോളും ശൃംഖലയിൽ ഒരു ഘട്ടം സൃഷ്ടിക്കുന്നു:

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **ഫാൻ-ഔട്ട് ഫാൻ-ഇൻ അല്ല, തുടർച്ചയായതെന്തിന്/ഫാൻ-ഇൻ?** `WorkflowBuilder` ഉപയോഗിക്കുന്നത് **OR-സെമാന്റിക്സ്** ആണ്, ഇൻകമിംഗ് എഡ്ജുകൾക്കായി: ഒരു ഡൗൺസ്ട്രീം എക്സിക്യൂട്ടർ പ്രവർത്തനം തുടങ്ങുന്നത് **ഏതെങ്കിലും** മുൻഗാമി പൂർത്തിയാകുമ്പോഴാണ്. എങ്കിൽ `matching_executor` രണ്ട് ഇൻകമിംഗ് എഡ്ജുകൾ ഉണ്ടായിരുന്നെങ്കിൽ (ഇരുവശത്തുനിന്നും `resume_executor` യും `jd_executor`)യും, ResumeParser പൂർത്തിയാകുമ്പോഴും JD Agent പൂർത്തിയാകുമ്പോഴും — അതായത് രണ്ടുതവണ — അത് പ്രവർത്തിക്കും. ഇതോടെ GapAnalyzer-ഉം രണ്ടുതവണ പ്രവർത്തിക്കുകയും ഔട്ട്‌പുട്ട് രണ്ടുതവണ പ്രത്യക്ഷപ്പെടുകയും ചെയ്യും. തുടർച്ചയായ പൈപ്പ്‌ലൈൻ ഇതെല്ലാം പൂർണമായി ഒഴിവാക്കുന്നു.

## മാതൃക 2: ഉള്ളടക്ക കൈമാറ്റം

കാരണം `context_mode="last_agent"` എന്നാൽ ഓരോ എക്സിക്യൂട്ടറും കാണുന്നത് അതിന്റെ **നേരിട്ടുള്ള മുൻഗാമിയുടെ ഔട്ട്‌പുട്ട്**, മാത്രമാണ്; തുടർച്ചയായ ശൃംഖലയിലെ ഏജന്റുകൾ ഡൗൺസ്ട്രീം ഏജന്റുകൾക്ക് ആവശ്യമായ ഡാറ്റ വ്യക്തമായി മുന്നോട്ടു കൈമാറണം.

ഈ വർക്ക്‌ഫ്ലോയിൽ:
- **ResumeParser** JD-യെ അതേപടി പകർത്തുന്നു `[JOB DESCRIPTION PASS-THROUGH]` (അതുവഴി JD Agent-ന് അത് കണ്ടെത്താനാകും).
- **JD Agent** അതേപടി പകർത്തുന്നു `[PARSED RESUME]` നെരത്തെപടി `[PARSED RESUME PASS-THROUGH]` (അതുവഴി MatchingAgent-ന് രണ്ട് പ്രൊഫൈലുകളും താരതമ്യം ചെയ്യാനാകും).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

ഓരോ കൈമാറ്റ വിഭാഗവും പകർത്തേണ്ടത് **അതേപടി** ആണ് — അതിനെ സംഗ്രഹിക്കുകയോ സ്വന്തം വാക്കുകളിൽ പറയുകയോ ചെയ്യുന്നത് അതിനെ ആശ്രയിക്കുന്ന ഡൗൺസ്ട്രീം ഏജന്റിനെ പ്രവർത്തനരഹിതമാക്കും.

---

## പൂർണമായ ഗ്രാഫ്

തുടർച്ചയായ ശൃംഖലയും ഉള്ളടക്ക കൈമാറ്റവും ചേർന്നാണ് പൂർണമായ വർക്ക്‌ഫ്ലോ രൂപപ്പെടുന്നത്:

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

ഏജന്റ് പ്രാദേശികമായി പ്രവർത്തിക്കുമ്പോൾ Agent Inspector ഇതേ ഗ്രാഫ് ഘടന കാണിക്കുന്നു. കാണുക: [മൊഡ്യൂൾ 5 - പ്രാദേശികമായി പരീക്ഷിക്കുക](05-test-locally.md) സ്ക്രീൻഷോട്ടുകൾക്കായി.

---

## WorkflowBuilder കോഡ് വായിക്കൽ

വർക്ക്‌ഫ്ലോ ഗ്രാഫ് നിർമ്മിച്ചിരിക്കുന്നത് `main()` ഫങ്ഷനിലാണ് [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py)ലെ മൂന്ന് `add_edge()` കോളുകളാണ് തുടർച്ചയായ പൈപ്പ്‌ലൈൻ നിർമ്മിക്കുന്നത്:

| # | എഡ്ജ് | ഫലം |
|---|------|--------|
| 1 | `resume_executor → jd_executor` | JD Agent-ന് ലഭിക്കുന്നത് `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgent-ന് ലഭിക്കുന്നത് `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzer-ന് ലഭിക്കുന്നത് ഫിറ്റ് റിപ്പോർട്ടും വിടവുകളുടെ പട്ടികയും |

---

## ഗ്രാഫ് പരിഷ്‌കരിക്കൽ

### ഒരു പുതിയ ഏജന്റിനെ ചേർക്കൽ

അഞ്ചാമത്തെ ഏജന്റിനെ ചേർക്കാൻ (ഉദാഹരണത്തിന്, ഒരു **InterviewPrepAgent-നെ** GapAnalyzer-നുശേഷം):

1. ഒരു `INTERVIEW_PREP_INSTRUCTIONS` സ്ഥിരാങ്കം നിർവചിക്കുക.
2. സൃഷ്ടിക്കുക `Agent` + `AgentExecutor` ഒബ്ജക്റ്റുകൾ (നിലവിലുള്ള നാലെണ്ണത്തിന്റെ അതേ മാതൃകയിൽ).
3. ചേർക്കുക `.add_edge(gap_executor, interview_exec)` ൽ `WorkflowBuilder`.
4. അപ്‌ഡേറ്റ് ചെയ്യുക `output_executors=[interview_exec]`.

> **പ്രധാനപ്പെട്ടത്:** `start_executor` അസംസ്കൃത ഉപയോക്തൃ ഇൻപുട്ട് ലഭിക്കുന്ന ഏക ഏജന്റാണ് ഇത്. മറ്റെല്ലാ ഏജന്റുകൾക്കും അവയുടെ അപ്‌സ്ട്രീം എഡ്ജിൽ നിന്നുള്ള ഔട്ട്‌പുട്ടാണ് ലഭിക്കുന്നത്.

---

## ഗ്രാഫിലെ സാധാരണ പിഴവുകൾ

| പിഴവ് | ലക്ഷണം | പരിഹാരം |
|---------|---------|-----|
| എഡ്ജ് ഇല്ല `output_executors` | ഏജന്റ് പ്രവർത്തിക്കുന്നു, പക്ഷേ ഔട്ട്‌പുട്ട് ശൂന്യമാണ് | ഇതിൽ നിന്ന് ഒരു പാത ഉണ്ടെന്ന് ഉറപ്പാക്കുക `start_executor` യിലെ എല്ലാ ഏജന്റുകളിലേക്കും `output_executors` |
| ചാക്രിക ആശ്രിതത്വം | അനന്തമായ ലൂപ്പ് അല്ലെങ്കിൽ സമയപരിധി കഴിഞ്ഞുപോകൽ | ഒരു ഏജന്റും അപ്‌സ്ട്രീം ഏജന്റിലേക്ക് തിരിച്ചുള്ള ഫീഡ്‌ബാക്ക് നൽകുന്നില്ലെന്ന് പരിശോധിക്കുക |
| ഏജന്റ് `output_executors` ഇൻകമിംഗ് എഡ്ജ് ഇല്ലാതെ | ശൂന്യമായ ഔട്ട്‌പുട്ട് | കുറഞ്ഞത് ഒരു എഡ്ജെങ്കിലും ചേർക്കുക `add_edge(source, that_agent)` |
| ഒന്നിലധികം ഔട്ട്‌പുട്ടുകൾ `output_executors` ഫാൻ-ഇൻ ഇല്ലാതെ | ഔട്ട്‌പുട്ടിൽ ഒരു ഏജന്റിന്റെ പ്രതികരണം മാത്രമേയുള്ളൂ | ഫലങ്ങൾ സമാഹരിക്കുന്ന ഒരൊറ്റ ഔട്ട്‌പുട്ട് ഏജന്റ് ഉപയോഗിക്കുക, അല്ലെങ്കിൽ ഒന്നിലധികം ഔട്ട്‌പുട്ടുകൾ സ്വീകരിക്കുക |
| നിർദേശിച്ചിട്ടില്ല `start_executor` | `ValueError` ബിൽഡ് സമയത്ത് | എപ്പോഴും നിർദേശിക്കുക `start_executor` ൽ `WorkflowBuilder()` |

---

## ഗ്രാഫ് ഡീബഗ് ചെയ്യൽ

### Agent Inspector ഉപയോഗിച്ച്

1. F5 അമർത്തി ഏജന്റിനെ പ്രാദേശികമായി ആരംഭിക്കുക.
2. Agent Inspector തുറക്കുക (`Ctrl+Shift+P` → **Foundry Toolkit: Agent Inspector തുറക്കുക**).
3. ഒരു പരീക്ഷണ സന്ദേശം അയയ്ക്കുക.
4. Inspector-ന്റെ പ്രതികരണ പാനലിൽ, ഇത് തിരയുക: **സ്ട്രീമിംഗ് ഔട്ട്‌പുട്ട്** — ഓരോ ഏജന്റിന്റെയും സംഭാവന ക്രമത്തിൽ ഇത് കാണിക്കുന്നു.


### ലോഗിംഗ് ഉപയോഗിച്ച്

ഡാറ്റാ പ്രവാഹം പിന്തുടരാൻ `main.py` ലോഗിംഗ് ചേർക്കുക:

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

സെർവർ ലോഗുകളിൽ ഏജന്റുകളുടെ പ്രവർത്തനക്രമവും MCP ടൂൾ കോളുകളും കാണാം:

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

### പരിശോധനാ ഘട്ടം

- [ ] വർക്ക്‌ഫ്ലോയിലെ രണ്ട് ഓർക്കസ്‌ട്രേഷൻ മാതൃകകൾ തിരിച്ചറിയാൻ നിങ്ങൾക്കാകും: തുടർച്ചയായ ശൃംഖലയും ഉള്ളടക്ക കൈമാറ്റവും
- [ ] എന്തുകൊണ്ടെന്ന് നിങ്ങൾക്ക് മനസ്സിലാകും `context_mode="last_agent"` ഏജന്റുകൾക്കിടയിൽ വ്യക്തമായ ഡാറ്റാ കൈമാറ്റം ആവശ്യപ്പെടുന്നു
- [ ] നിങ്ങൾക്ക് വായിക്കാനാകും `WorkflowBuilder` കോഡ്, ഓരോ `add_edge()` കോളും ദൃശ്യ ഗ്രാഫുമായി ബന്ധിപ്പിക്കാനാകും
- [ ] പൈപ്പ്‌ലൈനിന്റെ അവസാനം പുതിയ ഏജന്റിനെ എങ്ങനെ ചേർക്കാമെന്ന് നിങ്ങൾക്കറിയാം
- [ ] സാധാരണ ഗ്രാഫ് പിഴവുകളും അവയുടെ ലക്ഷണങ്ങളും തിരിച്ചറിയാൻ നിങ്ങൾക്കാകും

---

**മുൻപത്തേത്:** [03 - ഏജന്റുകളും പരിസ്ഥിതിയും ക്രമീകരിക്കുക](03-configure-agents.md) · **അടുത്തത്:** [05 - പ്രാദേശികമായി പരീക്ഷിക്കുക →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**അറിയിപ്പ്**:
ഈ രേഖ AI പരിഭാഷാ സേവനം [Co-op Translator](https://github.com/Azure/co-op-translator) ഉപയോഗിച്ച് പരിഭാഷപ്പെടുത്തിയതാണ്. ഞങ്ങൾ കൃത്യതയ്ക്കായി ശ്രമിക്കുന്നുവെങ്കിലും, ഓട്ടോമേറ്റഡ് പരിഭാഷകളിൽ പിഴവുകൾ അല്ലെങ്കിൽ തെറ്റായ വിവരങ്ങൾ ഉണ്ടാകാൻ സാധ്യതയുണ്ട്. അതിന്റെ സ്വാഭാവിക ഭാഷയിലുള്ള അസൽ രേഖയാണ് പ്രാമാണികമായ ഉറവിടമായി പരിഗണിക്കേണ്ടത്. നിർണായകമായ വിവരങ്ങൾക്ക്, പ്രൊഫഷണൽ മനുഷ്യ പരിഭാഷ ശുപാർശ ചെയ്യുന്നു. ഈ പരിഭാഷ ഉപയോഗിച്ച് ഉണ്ടാകുന്ന തെറ്റിദ്ധാരണകൾ അല്ലെങ്കിൽ തെറ്റായ വ്യാഖ്യാനങ്ങൾക്കായി ഞങ്ങൾ ഉത്തരവാദികളല്ല.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->