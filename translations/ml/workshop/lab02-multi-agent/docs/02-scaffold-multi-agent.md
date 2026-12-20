# മൊഡ്യൂൾ 2 - മൾട്ടി-ഏജന്റ് പ്രോജക്റ്റിന്റെ സ്കാഫോൾഡ് സൃഷ്ടിക്കുക

⏱️ ~5 മിനിറ്റ്

ഈ മൊഡ്യൂളിൽ, നിങ്ങൾ ഉപയോഗിക്കുന്നത് [Foundry Toolkit for VS Code](https://aka.ms/foundrytk) ഉപയോഗിച്ച് **ഒരു മൾട്ടി-ഏജന്റ് പ്രോജക്റ്റിന്റെ സ്കാഫോൾഡ് സൃഷ്ടിക്കാനാണ്**. വിസാർഡ് സൃഷ്ടിക്കുന്നത് `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`, കൂടാതെ VS Code ഡീബഗ് കോൺഫിഗറേഷനും — അതിനാൽ മൊഡ്യൂൾ 3-ൽ 4-ഏജന്റ് വർക്ക്ഫ്ലോ ബന്ധിപ്പിക്കുന്നതിൽ നിങ്ങൾക്ക് ശ്രദ്ധ കേന്ദ്രീകരിക്കാം.

> **പ്രധാന ആശയം:** ഒരു ഏജന്റുള്ള പ്രവർത്തിക്കുന്ന സ്റ്റബ്ബാണ് സ്കാഫോൾഡ്. പ്ലേസ്‌ഹോൾഡർ ലോജിക്കിന് പകരം നിങ്ങൾ `WorkflowBuilder` മൊഡ്യൂൾ 3-ലെ ഗ്രാഫ് ചേർക്കും. ബോയിലർപ്ലേറ്റ് ആദ്യം മുതൽ എഴുതേണ്ടതില്ല.

> **റഫറൻസ് ഇംപ്ലിമെന്റേഷൻ:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) പൂർണ്ണമായി പ്രവർത്തിക്കുന്ന ഒരു ഉദാഹരണമാണ്. മുന്നോട്ട് പോകുമ്പോൾ നിങ്ങളുടെ പ്രവർത്തനവുമായി താരതമ്യം ചെയ്യാൻ ഇത് ഉപയോഗിക്കുക.

### സ്കാഫോൾഡ് വിസാർഡ് ഘട്ടങ്ങൾ

```mermaid
flowchart LR
    A[Command Palette: Create New Hosted Agent] --> B[Language: Python]
    B --> C[API Type: Response API]
    C --> D[Template: Workflows]
    D --> E[Select Model]
    E --> F[Workspace Folder and Agent Name]
    F --> G[Generated Project]
```

---

## ഘട്ടം 1: Create Hosted Agent വിസാർഡ് തുറക്കുക

1. അമർത്തുക `Ctrl+Shift+P` തുറക്കാൻ **Command Palette**.
2. ടൈപ്പ് ചെയ്യുക: **Foundry Toolkit: Create new Hosted Agent** അത് തിരഞ്ഞെടുക്കുക.
3. വിസാർഡ് തുറക്കുന്നത് **Agent Details** ടാബിലാണ്.

> **മറ്റൊരു വഴി:** ക്ലിക്ക് ചെയ്യുക **Foundry Toolkit** Activity Bar-ലെ ഐക്കണിൽ → തുടർന്ന് **+** ഐക്കണിൽ ക്ലിക്ക് ചെയ്യുക **Hosted Agents-ന്റെ അടുത്തുള്ള** → **Create New Hosted Agent**.

---

## ഘട്ടം 2: ക്രമീകരണങ്ങൾ തിരഞ്ഞെടുക്കുക

![സാമ്പിളിൽ നിന്ന് Hosted Agent സൃഷ്ടിക്കുക - Workflows ടെംപ്ലേറ്റ് തിരഞ്ഞെടുത്തിരിക്കുന്ന Agent Details ടാബ്](../../../../../translated_images/ml/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. ഇടതുവശത്തെ നാവിഗേഷനിലെ/ഓപ്ഷൻ വിഭാഗത്തിൽ താഴെപ്പറയുന്നവ തിരഞ്ഞെടുക്കുക:

| മെനു | തിരഞ്ഞെടുപ്പ് | കുറിപ്പുകൾ |
|--------|-----------|-------|
| **ഭാഷ** | Python | C## (.NET) ഇതും പിന്തുണയ്ക്കുന്നു |
| **ഫ്രെയിംവർക്ക്** | Agent Framework | നൽകുന്നു `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **API തരം** | Response API | `POST /responses` - പ്ലാറ്റ്‌ഫോം കൈകാര്യം ചെയ്യുന്ന ചരിത്രം, സ്ട്രീമിംഗ് പിന്തുണ |
| **ടെംപ്ലേറ്റ്** | **Workflows** | ഒന്നിലധികം ഏജന്റുകളിലൂടെ തുടർച്ചയായി അഭ്യർത്ഥനകൾ പ്രോസസ്സ് ചെയ്യുന്നു |

2. തിരഞ്ഞെടുത്ത ശേഷം, ക്ലിക്ക് ചെയ്യുക **Next**

![സാമ്പിളിൽ നിന്ന് Hosted Agent സൃഷ്ടിക്കുക - ഫോൾഡർ നാമമായി PersonalCareerCopilot കാണിക്കുന്ന Create ടാബ്](../../../../../translated_images/ml/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. അടുത്ത വിൻഡോയിൽ, താഴെപ്പറയുന്നവ തിരഞ്ഞെടുക്കുക:

| മെനു | തിരഞ്ഞെടുപ്പ് | കുറിപ്പുകൾ |
|--------|-----------|-------|
| **വർക്ക്സ്പേസ് ഫോൾഡർ** | ലക്ഷ്യ ഫോൾഡറിലേക്ക് ബ്രൗസ് ചെയ്യുക | ഉദാ., `workshop/lab02-multi-agent/` ഈ റിപ്പോസിറ്ററിയിൽ |
| **ഏജന്റ് നാമം** | `PersonalCareerCopilot` | ഇത് പ്രോജക്റ്റ് ഡയറക്ടറിയുടെ പേരാകും |
| **മോഡൽ ഡിപ്ലോയ്‌മെന്റ്** | നിങ്ങൾ ഡിപ്ലോയ് ചെയ്ത മോഡൽ തിരഞ്ഞെടുക്കുക | ഉദാ., `gpt-4.1-mini` Lab 01-ൽ നിന്ന് |

4. ക്ലിക്ക് ചെയ്യുക **Create** പ്രോജക്റ്റിന്റെ സ്കാഫോൾഡ് സൃഷ്ടിക്കാൻ. VS Code ഫയലുകൾ സൃഷ്ടിച്ച് ഫോൾഡർ തുറക്കും.

> **നുറുങ്ങ്:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) മൾട്ടി-ഏജന്റ് വികസനത്തിന് വേഗതയും ഗുണമേന്മയും നന്നായി സന്തുലിതമാക്കുന്നു.

---

## ഘട്ടം 3: സൃഷ്ടിച്ച പ്രോജക്റ്റ് പരിശോധിക്കുക

സ്കാഫോൾഡിംഗ് പൂർത്തിയായ ശേഷം, Explorer-ൽ ഈ ഫയലുകൾ കാണുന്നുണ്ടെന്ന് ഉറപ്പാക്കുക (`Ctrl+Shift+E`):

```
📂 <your-agent-name>/
├── .azdignore          ← Files excluded from Azure Developer CLI deployments
├── .dockerignore       ← Files excluded from Docker builds
├── .env                ← Environment variables (placeholders - fill in Module 3)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted, protocol: responses)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Stub agent entry point (replace with WorkflowBuilder in Module 3)
└── requirements.txt    ← Python dependencies
```

> **പ്രധാനപ്പെട്ടത്:** സ്കാഫോൾഡ് ചെയ്ത ഈ ഫോൾഡർ VS Code-ൽ നേരിട്ട് തുറക്കുക, അങ്ങനെ `.vscode/launch.json` ഉം `tasks.json` F5 ഡീബഗ്ഗിംഗിനായി ശരിയായി പ്രാബല്യത്തിൽ വരും.

### പ്രധാന ഫയലുകളുടെ വിശദീകരണം

| ഫയൽ | ഉദ്ദേശ്യം |
|------|---------|
| `agent.yaml` | പ്രഖ്യാപിക്കുന്നു `kind: hosted`, env vars മാപ്പ് ചെയ്യുന്നു, കൂടാതെ `/responses` പ്രോട്ടോക്കോൾ നിർവചിക്കുന്നു |
| `main.py` | സ്റ്റബ്: ഒരു `FoundryChatClient` → `Agent` → `ResponsesHostServer`. ഇത് 4 ഏജന്റുകളും കൂടാതെ `WorkflowBuilder` മൊഡ്യൂൾ 3-ൽ ഉൾപ്പെടുത്തി മാറ്റിസ്ഥാപിക്കും |
| `Dockerfile` | `python:3.12-slim`, ഇൻസ്റ്റാൾ ചെയ്യുന്നു `requirements.txt`, പോർട്ട് 8088 തുറന്നുകൊടുക്കുന്നു, പ്രവർത്തിപ്പിക്കുന്നു `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **റഫറൻസ്:** കാണുക [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) കൂടാതെ [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) സൃഷ്ടിച്ച ഉള്ളടക്കത്തിന്റെ പൂർണ്ണരൂപത്തിനായി.

---

### ✅ പരിശോധനാ ഘട്ടം

- [ ] സ്കാഫോൾഡ് വിസാർഡ് പൂർത്തിയായി - പുതിയ പ്രോജക്റ്റ് ഫോൾഡർ Explorer-ൽ കാണാം
- [ ] പ്രതീക്ഷിച്ച എല്ലാ ഫയലുകളും നിലവിലുണ്ട്: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` കാണിക്കുന്നു `kind: hosted` കൂടാതെ `protocol: responses`
- [ ] `main.py` ഇറക്കുമതി ചെയ്യുന്നു `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] സ്കാഫോൾഡ് ചെയ്ത ഫോൾഡർ VS Code വർക്ക്സ്പേസ് റൂട്ടായി തുറന്നിരിക്കുന്നു
- [ ] നിങ്ങൾ മനസ്സിലാക്കിയിരിക്കുന്നു `main.py` ഒരു സ്റ്റബ്ബാണ് - `WorkflowBuilder` മൊഡ്യൂൾ 3-ൽ ചേർക്കുന്നു

---

**മുമ്പത്തേത്:** [01 - മൾട്ടി-ഏജന്റ് ആർക്കിടെക്ചർ മനസ്സിലാക്കുക](01-understand-multi-agent.md) · **അടുത്തത്:** [03 - ഏജന്റുകളും പരിസ്ഥിതിയും കോൺഫിഗർ ചെയ്യുക →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**അറിയിപ്പ്**:
ഈ രേഖ AI പരിഭാഷാ സേവനം [Co-op Translator](https://github.com/Azure/co-op-translator) ഉപയോഗിച്ച് പരിഭാഷപ്പെടുത്തിയതാണ്. ഞങ്ങൾ കൃത്യതയ്ക്കായി ശ്രമിക്കുന്നുവെങ്കിലും, ഓട്ടോമേറ്റഡ് പരിഭാഷകളിൽ പിഴവുകൾ അല്ലെങ്കിൽ തെറ്റായ വിവരങ്ങൾ ഉണ്ടാകാൻ സാധ്യതയുണ്ട്. അതിന്റെ സ്വാഭാവിക ഭാഷയിലുള്ള അസൽ രേഖയാണ് പ്രാമാണികമായ ഉറവിടമായി പരിഗണിക്കേണ്ടത്. നിർണായകമായ വിവരങ്ങൾക്ക്, പ്രൊഫഷണൽ മനുഷ്യ പരിഭാഷ ശുപാർശ ചെയ്യുന്നു. ഈ പരിഭാഷ ഉപയോഗിച്ച് ഉണ്ടാകുന്ന തെറ്റിദ്ധാരണകൾ അല്ലെങ്കിൽ തെറ്റായ വ്യാഖ്യാനങ്ങൾക്കായി ഞങ്ങൾ ഉത്തരവാദികളല്ല.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->