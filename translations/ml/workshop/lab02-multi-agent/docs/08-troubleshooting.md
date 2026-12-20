# മൊഡ്യൂൾ 8 - പ്രശ്നപരിഹാരം

ഈ മൊഡ്യൂളിൽ മൾട്ടി-ഏജന്റ് പ്രവാഹവുമായി ബന്ധപ്പെട്ട സാധാരണ പിശകുകൾ, പരിഹാരങ്ങൾ, ഡീബഗ്ഗിംഗ് തന്ത്രങ്ങൾ എന്നിവ ഉൾപ്പെടുന്നു.

## ഏജന്റ് ഔട്ട്പുട്ടിലെ പ്രശ്നങ്ങൾ

### GapAnalyzer “പൊരുത്തപ്പെടുന്ന റിപ്പോർട്ട് ഇപ്പോഴും ലഭിച്ചിട്ടില്ല” എന്ന് പറയുന്നു

**ലക്ഷണം:** “Missing Skills”, “Certification Gaps” എന്നിവയുള്ള പൊരുത്തപ്പെടുന്ന റിപ്പോർട്ട് ഒട്ടിക്കാൻ GapAnalyzer-ന്റെ പ്രതികരണം ആവശ്യപ്പെടുന്നു. ഒരു resume-ഉം job description-ഉം രണ്ടും അയച്ചിട്ടുണ്ടെങ്കിലും ഇത് സംഭവിക്കുന്നു.

**കാരണം:** JD Agent-ലേക്ക് JD ടെക്സ്റ്റ് തുടർഘട്ടത്തിലേക്ക് കൈമാറിയില്ല. കൂടെ `context_mode="last_agent"`, `resume_executor` എന്നതാണ് ഉപയോക്താവിന്റെ യഥാർത്ഥ സന്ദേശം കാണുന്ന ഏക executor. എങ്കിൽ `RESUME_PARSER_INSTRUCTIONS` അതിന്റെ ഔട്ട്പുട്ടിൽ JD ടെക്സ്റ്റ് ഉൾപ്പെടുത്തിയില്ലെങ്കിൽ, JD Agent-ന് വിശകലനം ചെയ്യാൻ JD ഉണ്ടാകില്ല, MatchingAgent-ന് പൊരുത്ത സ്കോർ കണക്കാക്കാനാകില്ല, GapAnalyzer-ന് അർത്ഥമില്ലാത്ത ഇൻപുട്ട് ലഭിക്കും.

**നിർണയം:**

സെർവർ ലോഗുകളിൽ MatchingAgent span തിരയുക. അതിൽ ഇതുണ്ടെങ്കിൽ:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
കൈമാറ്റം ഇല്ലാതായിരിക്കുന്നു അല്ലെങ്കിൽ തകരാറിലായിരിക്കുന്നു.

**പരിഹാരം:** ഉറപ്പാക്കുക `RESUME_PARSER_INSTRUCTIONS` ൽ `main.py` ഒരു `[JOB DESCRIPTION PASS-THROUGH]` വിഭാഗവും ഈ നിയമവും ഉണ്ടെന്ന്:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
എന്നതും ഉറപ്പാക്കുക `JOB_DESCRIPTION_INSTRUCTIONS` ഒരു `[PARSED RESUME PASS-THROUGH]` relay നിയമം ഉൾക്കൊള്ളുന്നു:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
ഏതെങ്കിലും നിർദ്ദേശ ബ്ലോക്ക് scaffold wizard-ൽ നിന്നുള്ള ഒരു stub ആണെങ്കിൽ, അതിനു പകരം ഇതിൽ നിന്നുള്ള പൂർണ്ണ പതിപ്പ് ഉപയോഗിക്കുക [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent “Cannot compute fit score - no JD provided” എന്ന് ഔട്ട്പുട്ട് നൽകുന്നു

ഇതും മുകളിലെ അതേ അടിസ്ഥാന കാരണമാണ്. MatchingAgent-ന് JD Agent-ന്റെ ഔട്ട്പുട്ട് ലഭിച്ചെങ്കിലും `[PARSED RESUME PASS-THROUGH]` വിഭാഗം ഇല്ലാതിരുന്നതിനാലോ ശൂന്യമായിരുന്നതിനാലോ രണ്ട് പ്രൊഫൈലുകളും താരതമ്യം ചെയ്യാനായില്ല. ഇവ ഉറപ്പാക്കുക:
1. `JOB_DESCRIPTION_INSTRUCTIONS` relay നിയമം ഉൾക്കൊള്ളുന്നു: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` ഏജന്റിനോട് തിരയാൻ നിർദ്ദേശിക്കുന്നു `[JD REQUIREMENTS]` കൂടാതെ `[PARSED RESUME PASS-THROUGH]` വിഭാഗങ്ങൾ.

രണ്ട് നിർദ്ദേശ ബ്ലോക്കുകളും ഇതിൽ നിന്നുള്ള പൂർണ്ണ പതിപ്പുകൾ ഉപയോഗിച്ച് മാറ്റിസ്ഥാപിക്കുക [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### പ്രതികരണം രണ്ടുതവണ പ്രത്യക്ഷപ്പെടുന്നു

**ലക്ഷണം:** GapAnalyzer ഔട്ട്പുട്ട് (അല്ലെങ്കിൽ മുഴുവൻ pipeline ഔട്ട്പുട്ട്) Agent Inspector പ്രതികരണത്തിൽ രണ്ടുതവണ പ്രത്യക്ഷപ്പെടുന്നു.

**കാരണം:** `WorkflowBuilder` ഇൻകമിംഗ് എഡ്ജുകൾക്ക് OR-സെമാന്റിക്സ് ഉപയോഗിക്കുന്നു — താഴത്തെ executor, **ഏതെങ്കിലും** മുൻഗാമി പൂർത്തിയാകുമ്പോൾ തന്നെ പ്രവർത്തനം ആരംഭിക്കുന്നു. എങ്കിൽ `matching_executor` ന് രണ്ട് ഇൻകമിംഗ് എഡ്ജുകളുണ്ട് (ഒന്ന് `resume_executor` ൽ നിന്നും മറ്റൊന്ന് `jd_executor`)ൽ നിന്നും, അത് രണ്ടുതവണ പ്രവർത്തിക്കും: ResumeParser പൂർത്തിയാകുമ്പോൾ ഒരിക്കൽ, JD Agent പൂർത്തിയാകുമ്പോൾ വീണ്ടും. അതിനാൽ GapAnalyzer-വും രണ്ടുതവണ പ്രവർത്തിക്കും.

**പരിഹാരം:** ഉറപ്പാക്കുക `WorkflowBuilder` ഗ്രാഫ് fan-in ഇല്ലാത്ത, കർശനമായി തുടർച്ചയായ pipeline ആണെന്ന്:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

അനാവശ്യമായ `.add_edge(resume_executor, matching_executor)` വരി ഉണ്ടെങ്കിൽ അത് നീക്കം ചെയ്യുക. JD Agent-ന്റെ ഔട്ട്പുട്ടിലെ `[PARSED RESUME PASS-THROUGH]` relay, MatchingAgent-ന് resume-ലേക്കുള്ള പ്രവേശനം ഇതിനകം നൽകുന്നു.

---

## പരിസ്ഥിതിയും കോൺഫിഗറേഷനും സംബന്ധിച്ച പ്രശ്നങ്ങൾ

### നഷ്ടപ്പെട്ടതോ തെറ്റായതോ ആയ `.env` മൂല്യങ്ങൾ

ഫയൽ `.env` ഫയൽ `PersonalCareerCopilot/` ഡയറക്ടറിയിൽ (അതേ നിലയിൽ `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

പ്രതീക്ഷിക്കുന്ന `.env` ഉള്ളടക്കം:

**പാത A - Foundry cloud:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**പാത B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> രണ്ട് പാതകളും ഉപയോഗിക്കുന്നത് `FOUNDRY_PROJECT_ENDPOINT`ആണ്; അതായത് cloud ഉപയോഗിക്കുന്നത് `https://` Foundry endpoint ആണ്; local ഉപയോഗിക്കുന്നത് `http://localhost:5273/v1`ആജ്ഞ പ്രവർത്തിപ്പിക്കുക `foundry model list` പാത B-യ്ക്കുള്ള കൃത്യമായ മോഡൽ alias ഉറപ്പാക്കാൻ.

> **നിങ്ങളുടെ `FOUNDRY_PROJECT_ENDPOINT`:** 
- തുറക്കുക **Foundry Toolkit** VS Code-യിലെ sidebar → നിങ്ങളുടെ project-ൽ right-click ചെയ്യുക → **Project Endpoint പകർത്തുക**. 
- അല്ലെങ്കിൽ ഇതിലേക്ക് പോകുക [Azure Portal](https://portal.azure.com) → നിങ്ങളുടെ Foundry project → **അവലോകനം** → **Project endpoint**.

> **നിങ്ങളുടെ `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** Foundry Toolkit sidebar-ൽ, നിങ്ങളുടെ project വികസിപ്പിക്കുക → **Models** → വിന്യസിച്ചിരിക്കുന്ന നിങ്ങളുടെ മോഡലിന്റെ പേര് കണ്ടെത്തുക (ഉദാ., `gpt-4.1-mini`).

### Env var മുൻഗണനാക്രമം

`main.py` ഉപയോഗിക്കുന്നത് `load_dotenv(override=True)`ആണ്; അതായത്:

| മുൻഗണന | ഉറവിടം | രണ്ടും സജ്ജീകരിച്ചിരിക്കുമ്പോൾ ഏതിനാണ് മുൻഗണന? |
|----------|--------|------------------------|
| 1 (ഏറ്റവും ഉയർന്നത്) | `.env` ഫയൽ | അതെ |
| 2 | Shell / container പരിസ്ഥിതി വേരിയബിൾ | അതേ കീ ഇവിടെ ഇല്ലാത്തപ്പോൾ ഉപയോഗിക്കുന്നു `.env` |

പ്രാദേശിക വികസനത്തിൽ, ഇതുവഴി `.env` ആധികാരിക ഉറവിടമാകുന്നു (തിരുത്തുന്നത് `.env` പ്രവർത്തനങ്ങളെ ഉടൻ ബാധിക്കുന്നു). ഹോസ്റ്റുചെയ്ത വിന്യാസത്തിൽ, Foundry container തലത്തിൽ പരിസ്ഥിതി വേരിയബിളുകൾ ചേർക്കുന്നു; ഈ ലാബ് സജ്ജീകരണത്തിൽ വിന്യസിച്ച image-ന്റെ ഭാഗമല്ലാത്തതിനാൽ, `.env` container-ൽ ചേർത്ത മൂല്യങ്ങളാണ് ഉപയോഗിക്കുന്നത്.

---

## പതിപ്പ് അനുയോജ്യത

### പാക്കേജ് പതിപ്പുകളുടെ പട്ടിക

മൾട്ടി-ഏജന്റ് പ്രവാഹത്തിന് നിർദ്ദിഷ്ട പാക്കേജ് പതിപ്പുകൾ ആവശ്യമാണ്. പൊരുത്തമില്ലാത്ത പതിപ്പുകൾ runtime പിശകുകൾക്ക് കാരണമാകുന്നു.

| പാക്കേജ് | ആവശ്യമായ പതിപ്പ് | പരിശോധനാ കമാൻഡ് |
|---------|-----------------|---------------|
| `agent-framework-foundry` | ഏറ്റവും പുതിയത് | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | ഏറ്റവും പുതിയത് | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | ഏറ്റവും പുതിയത് | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### സാധാരണ പതിപ്പ് പിശകുകൾ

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

### എല്ലാ പതിപ്പുകളും ഒരുമിച്ച് പരിശോധിക്കുക

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

പ്രതീക്ഷിക്കുന്ന ഔട്ട്പുട്ട്:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## വിന്യാസവുമായി ബന്ധപ്പെട്ട പ്രശ്നങ്ങൾ

### വിന്യാസത്തിനു ശേഷം container ആരംഭിക്കുന്നില്ല

1. **Container ലോഗുകൾ പരിശോധിക്കുക:**
   - തുറക്കുക **Foundry Toolkit** sidebar → നിങ്ങളുടെ project-നു കീഴിൽ ക്ലിക്ക് ചെയ്യുക **Agents** → **Hosted Agent** ടാബ് → നിങ്ങളുടെ agent ക്ലിക്ക് ചെയ്യുക. പരിശോധിക്കുക **നില** ലെ **വിശദാംശങ്ങൾ** ടാബ്, തുടർന്ന് തുറക്കുക **Playground** ടാബ്, തുടർന്ന് ഉപയോഗിക്കുക **Logs** ടാബ് **Session Details** പാനലിൽ container-ന്റെ ഔട്ട്പുട്ട് കാണാൻ.
   - Python stack trace-ുകളോ നഷ്ടപ്പെട്ട module പിശകുകളോ തിരയുക.

2. **സാധാരണ container ആരംഭ പരാജയങ്ങൾ:**

   | ലോഗുകളിലെ പിശക് | കാരണം | പരിഹാരം |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` ഒരു പാക്കേജ് നഷ്ടപ്പെട്ടിരിക്കുന്നു | പാക്കേജ് ചേർത്ത് വീണ്ടും വിന്യസിക്കുക |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` അല്ലെങ്കിൽ `.env` env vars സജ്ജീകരിച്ചിട്ടില്ല | അപ്ഡേറ്റ് ചെയ്യുക `agent.yaml` → `environment_variables` വിഭാഗം (ഹോസ്റ്റുചെയ്ത) അല്ലെങ്കിൽ `.env` (പ്രാദേശിക) |
   | `azure.identity.CredentialUnavailableError` | Managed Identity കോൺഫിഗർ ചെയ്തിട്ടില്ല | Foundry ഇത് സ്വയം സജ്ജീകരിക്കും — extension വഴിയാണ് വിന്യസിക്കുന്നതെന്ന് ഉറപ്പാക്കുക |
   | `OSError: port 8088 already in use` | Dockerfile തെറ്റായ port പുറത്തുവിടുന്നു അല്ലെങ്കിൽ port conflict ഉണ്ട് | പരിശോധിക്കുക `EXPOSE 8088` Dockerfile-ൽ, കൂടാതെ `CMD ["python", "main.py"]` |
   | Container code 1 ഉപയോഗിച്ച് പുറത്തുകടക്കുന്നു | കൈകാര്യം ചെയ്യാത്ത exception `main()` | ആദ്യം പ്രാദേശികമായി പരീക്ഷിക്കുക ([മൊഡ്യൂൾ 5](05-test-locally.md)) വിന്യസിക്കുന്നതിന് മുമ്പ് പിശകുകൾ കണ്ടെത്താൻ |

3. **പരിഹരിച്ച ശേഷം വീണ്ടും വിന്യസിക്കുക:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Hosted Agent വിന്യസിക്കുക** → അതേ agent തിരഞ്ഞെടുക്കുക → പുതിയ പതിപ്പ് വിന്യസിക്കുക.

### വിന്യാസത്തിന് ഏറെ സമയം എടുക്കുന്നു

ആരംഭിക്കുമ്പോൾ 4 agent instance-ുകൾ സൃഷ്ടിക്കുന്നതിനാൽ മൾട്ടി-ഏജന്റ് container-ുകൾ ആരംഭിക്കാൻ കൂടുതൽ സമയം എടുക്കും. സാധാരണ ആരംഭ സമയങ്ങൾ:

| ഘട്ടം | പ്രതീക്ഷിക്കുന്ന ദൈർഘ്യം |
|-------|------------------|
| Container image നിർമ്മാണം | 1-3 മിനിറ്റ് |
| ACR-ലേക്ക് image push ചെയ്യൽ | 30-60 സെക്കൻഡ് |
| Container ആരംഭം (ഒറ്റ agent) | 15-30 സെക്കൻഡ് |
| Container ആരംഭം (മൾട്ടി-ഏജന്റ്) | 30-120 സെക്കൻഡ് |
| Playground-ൽ agent ലഭ്യമാകുന്നു | “Started” ആയതിന് ശേഷം 1-2 മിനിറ്റ് |

> “Pending” നില 5 മിനിറ്റിലധികം തുടരുകയാണെങ്കിൽ, പിശകുകൾക്കായി container ലോഗുകൾ പരിശോധിക്കുക.

---

## RBAC-യും അനുമതികളും സംബന്ധിച്ച പ്രശ്നങ്ങൾ

### `403 Forbidden` അല്ലെങ്കിൽ `AuthorizationFailed`

നിങ്ങൾക്ക് ആവശ്യമായത് **[Foundry User](https://aka.ms/foundry-ext-project-role)** നിങ്ങളുടെ Foundry project-ലെ role ആണ് (മുമ്പ് അറിയപ്പെട്ടിരുന്നത് **Azure AI User** — role ID മാറ്റമില്ല):

1. ഇതിലേക്ക് പോകുക [Azure Portal](https://portal.azure.com) → നിങ്ങളുടെ Foundry **project** റിസോഴ്സ്.
2. ക്ലിക്ക് ചെയ്യുക **പ്രവേശന നിയന്ത്രണം (IAM)** → **Role assignments**.
3. നിങ്ങളുടെ പേര് തിരയുക → എന്ന് ഉറപ്പാക്കുക **Foundry User** (അല്ലെങ്കിൽ പഴയ ലേബൽ **Azure AI User**) പട്ടികപ്പെടുത്തിയിട്ടുണ്ടെന്ന്.
4. ഇല്ലെങ്കിൽ: **ചേർക്കുക** → **Role assignment ചേർക്കുക** → തിരയുക **Foundry User** → നിങ്ങളുടെ അക്കൗണ്ടിന് നിയോഗിക്കുക.

വിശദാംശങ്ങൾക്ക് കാണുക [Microsoft Foundry-നുള്ള RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) ഡോക്യുമെന്റേഷൻ.

### മോഡൽ വിന്യാസത്തിലേക്ക് പ്രവേശിക്കാനാകുന്നില്ല

agent മോഡലുമായി ബന്ധപ്പെട്ട പിശകുകൾ നൽകുന്നുവെങ്കിൽ:

1. മോഡൽ വിന്യസിച്ചിട്ടുണ്ടെന്ന് ഉറപ്പാക്കുക: Foundry sidebar → project വികസിപ്പിക്കുക → **Models** → തിരയുക `gpt-4.1-mini` (അല്ലെങ്കിൽ നിങ്ങളുടെ മോഡൽ) ഈ നിലയോടെ **Succeeded**.
2. വിന്യാസനാമം പൊരുത്തപ്പെടുന്നുണ്ടെന്ന് ഉറപ്പാക്കുക: താരതമ്യം ചെയ്യുക `AZURE_AI_MODEL_DEPLOYMENT_NAME` ൽ `.env` (അല്ലെങ്കിൽ `agent.yaml`) sidebar-ലെ യഥാർത്ഥ വിന്യാസനാമവുമായി.
3. വിന്യാസം കാലഹരണപ്പെട്ടെങ്കിൽ (സൗജന്യ നിര): ഇതിൽ നിന്ന് വീണ്ടും വിന്യസിക്കുക [Model Catalog](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: Model Catalog തുറക്കുക**).

---

## Foundry Local സംബന്ധിച്ച പ്രശ്നങ്ങൾ (പാത B)

### Foundry Local സേവനം പ്രവർത്തിക്കുന്നില്ല

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| ലക്ഷണം | കാരണം | പരിഹാരം |
|---------|-------|-----|
| Health check-ൽ ലഭിക്കുന്നത് `503` | സേവനം ആരംഭിച്ചിട്ടില്ല | `foundry local start` അല്ലെങ്കിൽ ക്ലിക്ക് ചെയ്യുക **ആരംഭിക്കുക** Foundry Toolkit sidebar-ൽ |
| Health check സമയപരിധി കഴിഞ്ഞു | മോഡൽ ഇപ്പോഴും ലോഡ് ചെയ്യുന്നു | ആരംഭിച്ചതിന് ശേഷം 30–60 സെക്കൻഡ് കാത്തിരിക്കുക; വലിയ മോഡലുകൾക്ക് കൂടുതൽ സമയം വേണ്ടിവരും |
| `StatusCode: 404` ൽ `/v1/health` | തെറ്റായ port | സ്ഥിരസ്ഥിതി `5273`ആണ്. പരിശോധിക്കുക `foundry local status` യഥാർത്ഥ port അറിയാൻ |
| വിഭവങ്ങൾ അപര്യാപ്തമാണ് | Foundry Local-ന് ആവശ്യമായത് ~4 GB RAM ഒഴിവുണ്ടാകണം | മറ്റ് ആപ്ലിക്കേഷനുകൾ അടയ്ക്കുക |
| മോഡൽ ഡൗൺലോഡ് പരാജയപ്പെടുന്നു | ഡിസ്ക് ഇടം കുറവാണ് | മോഡലുകൾക്ക് 2–8 GB വേണം. ഇടം ഒഴിവാക്കിയ ശേഷം `foundry model pull <name>` |

### മോഡലിന്റെ പേര് പൊരുത്തപ്പെടുന്നില്ല

```powershell
# List downloaded models and their exact aliases
foundry model list
```

സജ്ജമാക്കുക `AZURE_AI_MODEL_DEPLOYMENT_NAME` ൽ `.env` കാണിച്ചിരിക്കുന്ന കൃത്യമായ alias ആയി (ഉദാ., `phi-4-mini`, അല്ല `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` പ്രാദേശികമായി പ്രവർത്തിപ്പിക്കുമ്പോൾ (പാത B)

ലാബിലെ `main.py` ഉപയോഗിക്കുന്നത് `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`ആണ്. Foundry Local-ന് ഈ വേരിയബിൾ പ്രാദേശിക സേവനത്തിലേക്ക് ചൂണ്ടിക്കാണിക്കണം — **അല്ല** `AZURE_AI_PROJECT_ENDPOINT`നിങ്ങളുടെ `.env` ഇതുണ്ടെന്ന് ഉറപ്പാക്കുക:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP tool ഇപ്പോഴും പുറത്തേക്കുള്ള call നടത്തുന്നു (പാത B)

ഇത് പ്രതീക്ഷിക്കാവുന്നതാണ്. ഈ `search_microsoft_learn_for_plan` tool പഠന വിഭവങ്ങൾ ലഭ്യമാക്കുന്നത് `https://learn.microsoft.com/api/mcp`. **skill-name ചോദ്യം മാത്രമാണ്** നെറ്റ്‌വർക്കിലൂടെ പോകുന്നത് — resume-ഉം JD ടെക്സ്റ്റും പൂർണ്ണമായും നിങ്ങളുടെ ഉപകരണത്തിൽ പ്രോസസ്സ് ചെയ്യപ്പെടുന്നു, ഒരിക്കലും അയയ്ക്കപ്പെടുന്നില്ല. പൂർണ്ണമായും offline പ്രവർത്തനം ആവശ്യമാണെങ്കിൽ, endpoint ലഭ്യമല്ലാത്തപ്പോൾ സ്ഥിരമായ `try/except` URL നൽകുന്ന ഒരു fallback `learn.microsoft.com` tool-ൽ ചേർക്കുക.

---

## സഹായം തേടൽ

മുകളിലെ പരിഹാരങ്ങൾ പരീക്ഷിച്ചിട്ടും പ്രശ്നം തുടരുകയാണെങ്കിൽ:

1. **സെർവർ ലോഗുകൾ പരിശോധിക്കുക** - മിക്ക പിശകുകളും terminal-ൽ Python stack trace സൃഷ്ടിക്കും. പൂർണ്ണ traceback വായിക്കുക.
2. **പിശക് സന്ദേശം തിരയുക** - പിശക് ടെക്സ്റ്റ് പകർത്തി ഇവിടെ തിരയുക [Foundry Agent Service-നുള്ള Microsoft Q&A](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **ഒരു issue തുറക്കുക** - ഇതിൽ ഒരു issue ഫയൽ ചെയ്യുക [workshop repository](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) ഇവ ഉൾപ്പെടുത്തി:
   - പിശക് സന്ദേശം അല്ലെങ്കിൽ സ്ക്രീൻഷോട്ട്
   - നിങ്ങളുടെ പാക്കേജ് പതിപ്പുകൾ (`pip list | Select-String "agent-framework"`)
   - നിങ്ങളുടെ Python പതിപ്പ് (`python --version`)
   - പ്രശ്നം പ്രാദേശികമാണോ വിന്യാസത്തിനു ശേഷമാണോ

---

### ചെക്ക്‌പോയിന്റ്

- [ ] പരിശോധിക്കാനും പരിഹരിക്കാനും നിങ്ങൾക്കറിയാം `.env` കോൺഫിഗറേഷൻ പ്രശ്നങ്ങൾ
- [ ] പാക്കേജ് പതിപ്പുകൾ ആവശ്യമായ പട്ടികയുമായി പൊരുത്തപ്പെടുന്നുവെന്ന് പരിശോധിക്കാനാകും
- [ ] വിന്യാസ പരാജയങ്ങൾക്ക് container ലോഗുകൾ എങ്ങനെ പരിശോധിക്കാമെന്ന് നിങ്ങൾക്കറിയാം
- [ ] Azure Portal-ൽ RBAC role-ുകൾ പരിശോധിക്കാനാകും

---

**മുമ്പത്തേത്:** [07 - Playground-ൽ പരിശോധിക്കുക](07-verify-in-playground.md) · **അടുത്തത്:** [09 - സംഗ്രഹം →](09-summary.md) · **ഹോം:** [Lab 02 README](../README.md) · [Workshop ഹോം](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**അറിയിപ്പ്**:
ഈ രേഖ AI പരിഭാഷാ സേവനം [Co-op Translator](https://github.com/Azure/co-op-translator) ഉപയോഗിച്ച് പരിഭാഷപ്പെടുത്തിയതാണ്. ഞങ്ങൾ കൃത്യതയ്ക്കായി ശ്രമിക്കുന്നുവെങ്കിലും, ഓട്ടോമേറ്റഡ് പരിഭാഷകളിൽ പിഴവുകൾ അല്ലെങ്കിൽ തെറ്റായ വിവരങ്ങൾ ഉണ്ടാകാൻ സാധ്യതയുണ്ട്. അതിന്റെ സ്വാഭാവിക ഭാഷയിലുള്ള അസൽ രേഖയാണ് പ്രാമാണികമായ ഉറവിടമായി പരിഗണിക്കേണ്ടത്. നിർണായകമായ വിവരങ്ങൾക്ക്, പ്രൊഫഷണൽ മനുഷ്യ പരിഭാഷ ശുപാർശ ചെയ്യുന്നു. ഈ പരിഭാഷ ഉപയോഗിച്ച് ഉണ്ടാകുന്ന തെറ്റിദ്ധാരണകൾ അല്ലെങ്കിൽ തെറ്റായ വ്യാഖ്യാനങ്ങൾക്കായി ഞങ്ങൾ ഉത്തരവാദികളല്ല.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->