# മൊഡ്യൂൾ 2 - പുതിയ ഹോസ്റ്റഡ് ഏജന്റ് സൃഷ്ടിക്കുക

⏱️ ~5 മിനിറ്റ്

ഈ മൊഡ്യൂളിൽ, നിങ്ങൾ Foundry Toolkit ഉപയോഗിച്ച് **ഒരു ഹോസ്റ്റഡ് ഏജന്റ് പ്രോജക്റ്റിന്റെ അടിസ്ഥാന ഘടന സൃഷ്ടിക്കുന്നു**. അടിസ്ഥാന ഘടനയിൽ പൂർണ്ണമായ പ്രോജക്റ്റ് ഘടന സൃഷ്ടിക്കപ്പെടുന്നു - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, കൂടാതെ VS Code ഡീബഗ് കോൺഫിഗറേഷനും - അതിനാൽ ഏജന്റിന്റെ പെരുമാറ്റം ഇഷ്ടാനുസൃതമാക്കുന്നതിൽ നിങ്ങൾക്ക് ശ്രദ്ധ കേന്ദ്രീകരിക്കാം.

> **പ്രധാന ആശയം:** ഈ ലാബിലെ `agent/` ഫോൾഡർ Foundry Toolkit സൃഷ്ടിക്കുന്നതിന്റെ ഒരു ഉദാഹരണമാണ്. ഈ ഫയലുകൾ ആദ്യം മുതൽ നിങ്ങൾ എഴുതേണ്ടതില്ല.

### അടിസ്ഥാന ഘടന സൃഷ്ടിക്കുന്ന വിസാർഡിന്റെ ഘട്ടങ്ങൾ

```mermaid
flowchart LR
    A["Command Palette:
    Create new Hosted Agent"] --> B["Language:
    Python"]
    B --> C["Framework:
    Agent Framework"]
    C --> D["API type:
    Response API"]
    D --> E["Template:
    Basic"]
    E --> F["Workspace folder
    & agent name"]
    F --> G["Generated project"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#7B68EE,color:#fff
    style E fill:#7B68EE,color:#fff
    style F fill:#7B68EE,color:#fff
    style G fill:#27AE60,color:#fff
```

---

## ഘട്ടം 1: Create Hosted Agent വിസാർഡ് തുറക്കുക

1. അമർത്തുക `Ctrl+Shift+P` തുറക്കാൻ **കമാൻഡ് പാലറ്റ്**.
2. ടൈപ്പ് ചെയ്യുക: **Foundry Toolkit: Create new Hosted Agent** അത് തിരഞ്ഞെടുക്കുക.

> **മറ്റൊരു മാർഗം: Foundry Portal വഴി സൃഷ്ടിക്കുക**
> ബ്രൗസർ ഉപയോഗിക്കാനാണ് ഇഷ്ടമെങ്കിൽ, ഇവിടെ നിങ്ങളുടെ പ്രോജക്റ്റ് സൃഷ്ടിക്കാം [https://ai.azure.com](https://ai.azure.com). പ്രോജക്റ്റ് സജ്ജമായിക്കഴിഞ്ഞാൽ, VS Code-ലേക്ക് മടങ്ങി **Foundry Toolkit** സൈഡ്ബാർ ഉപയോഗിച്ച് അതിലേക്ക് കണക്റ്റുചെയ്യുക.

> **മറ്റൊരു മാർഗം:** Foundry Toolkit സൈഡ്ബാറിൽ, നിങ്ങളുടെ പ്രോജക്റ്റിന് കീഴിലുള്ള **Agents** എന്നതിൽ ഹോവർ ചെയ്ത്, **+** ഐക്കണിൽ ക്ലിക്കുചെയ്ത് **Create in Code With Template തിരഞ്ഞെടുക്കുക**.

## ഘട്ടം 2: ക്രമീകരണങ്ങൾ തിരഞ്ഞെടുക്കുക

![സാമ്പിളിൽ നിന്ന് ഹോസ്റ്റഡ് ഏജന്റ് സൃഷ്ടിക്കുക - Language, Framework, Protocol, Template ഫിൽട്ടറുകൾ കാണിക്കുന്ന Agent Details ടാബ്](../../../../../translated_images/ml/02-hosted-agents-sample.0aabd1638936c591.webp)

1. ഇടതുവശത്തെ നാവിഗേഷനിലെ/ഓപ്ഷനുകൾ വിഭാഗത്തിൽ, ഇനിപ്പറയുന്നവ തിരഞ്ഞെടുക്കുക:

| മെനു | തിരഞ്ഞെടുപ്പ് | കുറിപ്പുകൾ |
|--------|-----------|-------|
| **ഭാഷ** | Python | C# എന്നിവയും പിന്തുണയ്ക്കുന്നു |
| **ഫ്രെയിംവർക്ക്** | Agent Framework | Agent Framework SDK ഉപയോഗിച്ച് ആരംഭിക്കാനുള്ള ലളിതമായ മാതൃക |
| **API തരം** | Response API | `POST /responses` - പ്ലാറ്റ്ഫോം കൈകാര്യം ചെയ്യുന്ന ചരിത്രത്തോടുകൂടിയ സംഭാഷണരീതി |
| **ടെംപ്ലേറ്റ്** | Basic | Agent Framework SDK ഉപയോഗിച്ച് ആരംഭിക്കാനുള്ള ലളിതമായ മാതൃക |

2. തിരഞ്ഞെടുത്തുകഴിഞ്ഞാൽ, ക്ലിക്കുചെയ്യുക **അടുത്തത്**

![ഹോസ്റ്റഡ് ഏജന്റ് സൃഷ്ടിക്കുക - Workspace Folder, Folder Name, Environment Setup ഓപ്ഷനുകൾ കാണിക്കുന്ന Create ടാബ്](../../../../../translated_images/ml/02-create-hosted-agents.9f10b6a566df3053.webp)

3. അടുത്ത വിൻഡോയിൽ, ഇനിപ്പറയുന്നവ തിരഞ്ഞെടുക്കുക:

| മെനു | തിരഞ്ഞെടുപ്പ് | കുറിപ്പുകൾ |
|--------|-----------|-------|
| **വർക്ക്‌സ്‌പേസ് ഫോൾഡർ** | ലക്ഷ്യ ഫോൾഡർ തിരഞ്ഞെടുക്കുക | ഉദാ., `/workspace/Foundry_Toolkit_for_VSCode_Lab/` അല്ലെങ്കിൽ ഈ റിപ്പോയിലെ ഒരു ഉപഫോൾഡർ |
| **ഏജന്റിന്റെ പേര്** | ഒരു പേര് നൽകുക | ഉദാ., `executive-summary-agent` |
| **പരിസ്ഥിതി സജ്ജീകരണം** | ഇപ്പോൾ സജ്ജീകരണം ഒഴിവാക്കുക |  |

ക്ലിക്കുചെയ്യുക **സൃഷ്ടിക്കുക** നമ്മുടെ ഏജന്റ് സൃഷ്ടിക്കാൻ. ഹോസ്റ്റഡ് ഏജന്റിന്റെ പേരിൽ ഒരു പുതിയ ഫോൾഡർ സൃഷ്ടിക്കപ്പെടും.

## ഘട്ടം 3: സൃഷ്ടിച്ച പ്രോജക്റ്റ് പരിശോധിക്കുക

അടിസ്ഥാന ഘടന സൃഷ്ടിച്ചുകഴിഞ്ഞാൽ, Explorer-ൽ ഈ ഫയലുകൾ കാണുന്നുണ്ടെന്ന് ഉറപ്പാക്കുക (`Ctrl+Shift+E`):

```
📂 executive-summary-agent/
├── .env                ← Environment variables (placeholders)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Agent entry point (your main code)
└── requirements.txt    ← Python dependencies
```

### പ്രധാന ഫയലുകളുടെ വിശദീകരണം

| ഫയൽ | ഉദ്ദേശ്യം |
|------|---------|
| `agent.yaml` | ഏജന്റിനെ ഇങ്ങനെ പ്രഖ്യാപിക്കുന്നു `kind: hosted`, പരിസ്ഥിതി വേരിയബിളുകൾ മാപ്പ് ചെയ്യുന്നു, കൂടാതെ `/responses` പ്രോട്ടോക്കോൾ നിർവചിക്കുന്നു |
| `main.py` | ഒരു `FoundryChatClient` സൃഷ്ടിക്കുന്നു → അതിനെ ഒരു `Agent` ൽ പൊതിഞ്ഞ് നിർദ്ദേശങ്ങൾ നൽകുന്നു → വഴി നൽകുന്നു `ResponsesHostServer` 8088 പോർട്ടിൽ |
| `Dockerfile` | ഉപയോഗിക്കുന്നു `python:3.12-slim`, ആശ്രിതങ്ങൾ ഇൻസ്റ്റാൾ ചെയ്യുന്നു, 8088 പോർട്ട് തുറക്കുന്നു, പ്രവർത്തിപ്പിക്കുന്നു `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **പ്രധാനം:** അടിസ്ഥാന ഘടന സൃഷ്ടിച്ച ഏജന്റ് ഫോൾഡർ നേരിട്ട് VS Code-ൽ തുറക്കുക (ആ `agent/` ഫോൾഡർ തന്നെ) അതുവഴി `.vscode/launch.json` യും `tasks.json` F5 ഡീബഗിങ്ങിനായി ശരിയായി പ്രവർത്തിക്കും.

---

### ✅ പരിശോധനാ ഘട്ടം

- [ ] പ്രതീക്ഷിച്ച എല്ലാ ഫയലുകളോടും കൂടി പ്രോജക്റ്റിന്റെ അടിസ്ഥാന ഘടന സൃഷ്ടിച്ചു
- [ ] `agent.yaml` കാണിക്കുന്നു `kind: hosted` യും `protocol: responses`
- [ ] `main.py` ഇറക്കുമതികൾ `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] ഏജന്റ് ഫോൾഡർ VS Code-ൽ വർക്ക്‌സ്‌പേസ് റൂട്ടായി തുറന്നിരിക്കുന്നു

---

**മുമ്പത്തേത്:** [01 - സജ്ജീകരണം](01-setup.md) · **അടുത്തത്:** [03 - ക്രമീകരിക്കുകയും കോഡ് എഴുതുകയും ചെയ്യുക →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**അറിയിപ്പ്**:
ഈ രേഖ AI പരിഭാഷാ സേവനം [Co-op Translator](https://github.com/Azure/co-op-translator) ഉപയോഗിച്ച് പരിഭാഷപ്പെടുത്തിയതാണ്. ഞങ്ങൾ കൃത്യതയ്ക്കായി ശ്രമിക്കുന്നുവെങ്കിലും, ഓട്ടോമേറ്റഡ് പരിഭാഷകളിൽ പിഴവുകൾ അല്ലെങ്കിൽ തെറ്റായ വിവരങ്ങൾ ഉണ്ടാകാൻ സാധ്യതയുണ്ട്. അതിന്റെ സ്വാഭാവിക ഭാഷയിലുള്ള അസൽ രേഖയാണ് പ്രാമാണികമായ ഉറവിടമായി പരിഗണിക്കേണ്ടത്. നിർണായകമായ വിവരങ്ങൾക്ക്, പ്രൊഫഷണൽ മനുഷ്യ പരിഭാഷ ശുപാർശ ചെയ്യുന്നു. ഈ പരിഭാഷ ഉപയോഗിച്ച് ഉണ്ടാകുന്ന തെറ്റിദ്ധാരണകൾ അല്ലെങ്കിൽ തെറ്റായ വ്യാഖ്യാനങ്ങൾക്കായി ഞങ്ങൾ ഉത്തരവാദികളല്ല.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->