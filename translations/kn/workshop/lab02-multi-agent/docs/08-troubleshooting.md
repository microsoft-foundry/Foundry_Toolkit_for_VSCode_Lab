# ಮಾಡ್ಯೂಲ್ 8 - ದೋಷನಿವಾರಣೆ

ಈ ಮಾಡ್ಯೂಲ್ ಬಹು-ಏಜೆಂಟ್ ಕಾರ್ಯಪ್ರವಾಹಕ್ಕೆ ನಿರ್ದಿಷ್ಟವಾದ ಸಾಮಾನ್ಯ ದೋಷಗಳು, ಪರಿಹಾರಗಳು ಮತ್ತು ಡೀಬಗ್ಗಿಂಗ್ ತಂತ್ರಗಳನ್ನು ಒಳಗೊಂಡಿದೆ.

## ಏಜೆಂಟ್ ಔಟ್‌ಪುಟ್ ಸಮಸ್ಯೆಗಳು

### GapAnalyzer “ಇನ್ನೂ ಹೊಂದಾಣಿಕೆಯ ವರದಿ ನನ್ನ ಬಳಿ ಇಲ್ಲ” ಎಂದು ಹೇಳುತ್ತದೆ

**ಲಕ್ಷಣ:** GapAnalyzer ಪ್ರತಿಕ್ರಿಯೆಯು “Missing Skills” ಮತ್ತು “Certification Gaps” ಹೊಂದಿರುವ ಹೊಂದಾಣಿಕೆಯ ವರದಿಯನ್ನು ಅಂಟಿಸಲು ಕೇಳುತ್ತದೆ. ನೀವು ರೆಸ್ಯೂಮ್ ಮತ್ತು ಉದ್ಯೋಗ ವಿವರಣೆ ಎರಡನ್ನೂ ಕಳುಹಿಸಿದ್ದರೂ ಇದು ಸಂಭವಿಸುತ್ತದೆ.

**ಕಾರಣ:** JD ಪಠ್ಯವನ್ನು JD Agent‌ಗೆ ಮುಂದಕ್ಕೆ ರವಾನಿಸಲಾಗಿಲ್ಲ. ಇದರೊಂದಿಗೆ `context_mode="last_agent"`, `resume_executor` ಬಳಕೆದಾರರ ಮೂಲ ಸಂದೇಶವನ್ನು ನೋಡುವ ಏಕೈಕ ಕಾರ್ಯನಿರ್ವಾಹಕವಾಗಿದೆ. ಒಂದು ವೇಳೆ `RESUME_PARSER_INSTRUCTIONS` ತನ್ನ ಔಟ್‌ಪುಟ್‌ನಲ್ಲಿ JD ಪಠ್ಯವನ್ನು ಸೇರಿಸದಿದ್ದರೆ, JD Agent‌ಗೆ ಪಾರ್ಸ್ ಮಾಡಲು JD ಇರುವುದಿಲ್ಲ, MatchingAgent ಹೊಂದಾಣಿಕೆ ಸ್ಕೋರ್ ಲೆಕ್ಕಹಾಕಲು ಸಾಧ್ಯವಾಗುವುದಿಲ್ಲ ಮತ್ತು GapAnalyzer ಅರ್ಥಹೀನ ಇನ್‌ಪುಟ್ ಪಡೆಯುತ್ತದೆ.

**ರೋಗನಿರ್ಣಯ:**

ಸರ್ವರ್ ಲಾಗ್‌ಗಳಲ್ಲಿ MatchingAgent span ಅನ್ನು ಹುಡುಕಿ. ಅದರಲ್ಲಿ ಹೀಗೆ ಇದ್ದರೆ:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
ಮುಂದಕ್ಕೆ ರವಾನಿಸುವಿಕೆ ಕಾಣೆಯಾಗಿದೆ ಅಥವಾ ಮುರಿದಿದೆ.

**ಪರಿಹಾರ:** ಇದನ್ನು ಖಚಿತಪಡಿಸಿಕೊಳ್ಳಿ `RESUME_PARSER_INSTRUCTIONS` ನಲ್ಲಿ `main.py` ಒಂದು `[JOB DESCRIPTION PASS-THROUGH]` ವಿಭಾಗ ಮತ್ತು ಈ ನಿಯಮವಿದೆ:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
ಇದನ್ನೂ ಖಚಿತಪಡಿಸಿಕೊಳ್ಳಿ `JOB_DESCRIPTION_INSTRUCTIONS` ಒಂದು `[PARSED RESUME PASS-THROUGH]` ರಿಲೇ ನಿಯಮವಿದೆ:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
ಯಾವುದಾದರೂ ಸೂಚನಾ ಬ್ಲಾಕ್ scaffold wizard‌ನಿಂದ ಬಂದ ಮಾದರಿ ಮಾತ್ರವಾಗಿದ್ದರೆ, ಅದನ್ನು ಸಂಪೂರ್ಣ ಆವೃತ್ತಿಯಿಂದ ಬದಲಾಯಿಸಿ [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent “ಹೊಂದಾಣಿಕೆ ಸ್ಕೋರ್ ಲೆಕ್ಕಹಾಕಲು ಸಾಧ್ಯವಿಲ್ಲ - JD ಒದಗಿಸಿಲ್ಲ” ಎಂದು ಔಟ್‌ಪುಟ್ ನೀಡುತ್ತದೆ

ಇದು ಮೇಲಿನ ಅದೇ ಮೂಲ ಕಾರಣವಾಗಿದೆ. MatchingAgent‌ಗೆ JD Agent‌ನ ಔಟ್‌ಪುಟ್ ಬಂದರೂ `[PARSED RESUME PASS-THROUGH]` ವಿಭಾಗ ಕಾಣೆಯಾಗಿದೆ ಅಥವಾ ಖಾಲಿಯಾಗಿದೆ, ಆದ್ದರಿಂದ ಎರಡು ಪ್ರೊಫೈಲ್‌ಗಳನ್ನು ಹೋಲಿಸಲು ಸಾಧ್ಯವಾಗಲಿಲ್ಲ. ಇವುಗಳನ್ನು ಖಚಿತಪಡಿಸಿಕೊಳ್ಳಿ:
1. `JOB_DESCRIPTION_INSTRUCTIONS` ರಿಲೇ ನಿಯಮವನ್ನು ಒಳಗೊಂಡಿದೆ: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` ಏಜೆಂಟ್‌ಗೆ ಹುಡುಕಲು ಸೂಚಿಸುತ್ತದೆ `[JD REQUIREMENTS]` ಮತ್ತು `[PARSED RESUME PASS-THROUGH]` ವಿಭಾಗಗಳು.

ಎರಡೂ ಸೂಚನಾ ಬ್ಲಾಕ್‌ಗಳನ್ನು ಇಲ್ಲಿನ ಸಂಪೂರ್ಣ ಆವೃತ್ತಿಗಳಿಂದ ಬದಲಾಯಿಸಿ [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### ಪ್ರತಿಕ್ರಿಯೆ ಎರಡು ಬಾರಿ ಕಾಣಿಸುತ್ತದೆ

**ಲಕ್ಷಣ:** GapAnalyzer ಔಟ್‌ಪುಟ್ (ಅಥವಾ ಸಂಪೂರ್ಣ ಪೈಪ್‌ಲೈನ್ ಔಟ್‌ಪುಟ್) Agent Inspector ಪ್ರತಿಕ್ರಿಯೆಯಲ್ಲಿ ಎರಡು ಬಾರಿ ಕಾಣಿಸುತ್ತದೆ.

**ಕಾರಣ:** `WorkflowBuilder` ಒಳಬರುವ ಎಡ್ಜ್‌ಗಳಿಗೆ OR-ಸೆಮ್ಯಾಂಟಿಕ್ಸ್ ಬಳಸುತ್ತದೆ - ಯಾವುದೇ **ಒಂದು** ಪೂರ್ವವರ್ತಿ ಪೂರ್ಣಗೊಂಡ ತಕ್ಷಣ ಮುಂದಿನ ಕಾರ್ಯನಿರ್ವಾಹಕ ಚಾಲನೆಯಾಗುತ್ತದೆ. ಒಂದು ವೇಳೆ `matching_executor` ಎರಡು ಒಳಬರುವ ಎಡ್ಜ್‌ಗಳನ್ನು ಹೊಂದಿದ್ದರೆ (ಒಂದು ಇದರಿಂದ `resume_executor` ಮತ್ತು ಇನ್ನೊಂದು ಇದರಿಂದ `jd_executor`), ಅದು ಎರಡು ಬಾರಿ ಚಾಲನೆಯಾಗುತ್ತದೆ: ResumeParser ಪೂರ್ಣಗೊಂಡಾಗ ಒಮ್ಮೆ ಮತ್ತು JD Agent ಪೂರ್ಣಗೊಂಡಾಗ ಮತ್ತೊಮ್ಮೆ. ನಂತರ GapAnalyzer ಕೂಡ ಎರಡು ಬಾರಿ ಚಾಲನೆಯಾಗುತ್ತದೆ.

**ಪರಿಹಾರ:** ಇದನ್ನು ಖಚಿತಪಡಿಸಿಕೊಳ್ಳಿ `WorkflowBuilder` ಗ್ರಾಫ್ ಯಾವುದೇ fan-in ಇಲ್ಲದ ಕಟ್ಟುನಿಟ್ಟಾಗಿ ಅನುಕ್ರಮ ಪೈಪ್‌ಲೈನ್ ಆಗಿದೆ:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

ಹೆಚ್ಚುವರಿಯಾಗಿ ಇರುವ `.add_edge(resume_executor, matching_executor)` ಸಾಲು ಇದ್ದರೆ, ಅದನ್ನು ತೆಗೆದುಹಾಕಿ. JD Agent‌ನ ಔಟ್‌ಪುಟ್‌ನಲ್ಲಿರುವ `[PARSED RESUME PASS-THROUGH]` ರಿಲೇ ಈಗಾಗಲೇ MatchingAgent‌ಗೆ ರೆಸ್ಯೂಮ್ ಪ್ರವೇಶವನ್ನು ಒದಗಿಸುತ್ತದೆ.

---

## ಪರಿಸರ ಮತ್ತು ಸಂರಚನಾ ಸಮಸ್ಯೆಗಳು

### ಕಾಣೆಯಾದ ಅಥವಾ ತಪ್ಪಾದ `.env` ಮೌಲ್ಯಗಳು

ಈ `.env` ಫೈಲ್ `PersonalCareerCopilot/` ಡೈರೆಕ್ಟರಿಯಲ್ಲಿ ಇರಬೇಕು (ಇದರ ಸಮಾನ ಮಟ್ಟದಲ್ಲಿ `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

ನಿರೀಕ್ಷಿತ `.env` ವಿಷಯ:

**ಮಾರ್ಗ A - Foundry ಕ್ಲೌಡ್:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**ಮಾರ್ಗ B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> ಎರಡೂ ಮಾರ್ಗಗಳು ಇದನ್ನು ಬಳಸುತ್ತವೆ `FOUNDRY_PROJECT_ENDPOINT`. ಮೌಲ್ಯವು ಬೇರೆ: ಕ್ಲೌಡ್‌ನಲ್ಲಿ `https://` Foundry ಎಂಡ್‌ಪಾಯಿಂಟ್; ಸ್ಥಳೀಯವಾಗಿ `http://localhost:5273/v1`. ಮಾರ್ಗ Bಗೆ ನಿಖರವಾದ ಮಾದರಿ ಅಲಿಯಾಸ್ ಖಚಿತಪಡಿಸಲು ಇದನ್ನು ಚಲಾಯಿಸಿ `foundry model list` .

> **ನಿಮ್ಮದನ್ನು ಹುಡುಕುವುದು `FOUNDRY_PROJECT_ENDPOINT`:** 
- ಇದನ್ನು ತೆರೆಯಿರಿ **Foundry Toolkit** VS Code‌ನ ಸೈಡ್‌ಬಾರ್ → ನಿಮ್ಮ ಪ್ರಾಜೆಕ್ಟ್ ಮೇಲೆ ಬಲ ಕ್ಲಿಕ್ ಮಾಡಿ → **ಪ್ರಾಜೆಕ್ಟ್ ಎಂಡ್‌ಪಾಯಿಂಟ್ ನಕಲಿಸಿ**. 
- ಅಥವಾ ಇಲ್ಲಿಗೆ ಹೋಗಿ [Azure Portal](https://portal.azure.com) → ನಿಮ್ಮ Foundry ಪ್ರಾಜೆಕ್ಟ್ → **ಅವಲೋಕನ** → **ಪ್ರಾಜೆಕ್ಟ್ ಎಂಡ್‌ಪಾಯಿಂಟ್**.

> **ನಿಮ್ಮದನ್ನು ಹುಡುಕುವುದು `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** Foundry Toolkit ಸೈಡ್‌ಬಾರ್‌ನಲ್ಲಿ, ನಿಮ್ಮ ಪ್ರಾಜೆಕ್ಟ್ ವಿಸ್ತರಿಸಿ → **ಮಾದರಿಗಳು** → ನಿಮ್ಮ ನಿಯೋಜಿತ ಮಾದರಿಯ ಹೆಸರನ್ನು ಹುಡುಕಿ (ಉದಾ., `gpt-4.1-mini`).

### ಪರಿಸರ ವೇರಿಯಬಲ್‌ಗಳ ಆದ್ಯತೆ

`main.py` ಬಳಸುತ್ತದೆ `load_dotenv(override=True)`, ಅಂದರೆ:

| ಆದ್ಯತೆ | ಮೂಲ | ಎರಡೂ ಹೊಂದಿಸಿದಾಗ ಗೆಲ್ಲುವುದು? |
|----------|--------|------------------------|
| 1 (ಅತ್ಯಧಿಕ) | `.env` ಫೈಲ್ | ಹೌದು |
| 2 | ಶೆಲ್ / ಕಂಟೇನರ್ ಪರಿಸರ ವೇರಿಯಬಲ್ | ಅದೇ ಕೀ ಇಲ್ಲಿ ಇಲ್ಲದಿದ್ದಾಗ ಬಳಸಲಾಗುತ್ತದೆ `.env` |

ಸ್ಥಳೀಯ ಅಭಿವೃದ್ಧಿಯಲ್ಲಿ, ಇದರಿಂದ `.env` ನಿಜವಾದ ಮೂಲವಾಗುತ್ತದೆ (ಸಂಪಾದಿಸುವುದರಿಂದ `.env` ರನ್‌ಗಳ ಮೇಲೆ ತಕ್ಷಣ ಪರಿಣಾಮ ಬೀರುತ್ತದೆ). ಹೋಸ್ಟ್ ಮಾಡಿದ ನಿಯೋಜನೆಯಲ್ಲಿ, Foundry ಕಂಟೇನರ್ ಮಟ್ಟದಲ್ಲಿ ಪರಿಸರ ವೇರಿಯಬಲ್‌ಗಳನ್ನು ಸೇರಿಸುತ್ತದೆ; ಈ ಲ್ಯಾಬ್ ಸೆಟಪ್‌ನ ನಿಯೋಜಿತ ಇಮೇಜ್‌ನಲ್ಲಿ `.env` ಇಲ್ಲದಿರುವುದರಿಂದ, ಸೇರಿಸಲಾದ ಕಂಟೇನರ್ ಮೌಲ್ಯಗಳನ್ನು ಬಳಸಲಾಗುತ್ತದೆ.

---

## ಆವೃತ್ತಿ ಹೊಂದಾಣಿಕೆ

### ಪ್ಯಾಕೇಜ್ ಆವೃತ್ತಿಗಳ ಮ್ಯಾಟ್ರಿಕ್ಸ್

ಬಹು-ಏಜೆಂಟ್ ಕಾರ್ಯಪ್ರವಾಹಕ್ಕೆ ನಿರ್ದಿಷ್ಟ ಪ್ಯಾಕೇಜ್ ಆವೃತ್ತಿಗಳ ಅಗತ್ಯವಿದೆ. ಹೊಂದಿಕೆಯಾಗದ ಆವೃತ್ತಿಗಳು ರನ್‌ಟೈಮ್ ದೋಷಗಳಿಗೆ ಕಾರಣವಾಗುತ್ತವೆ.

| ಪ್ಯಾಕೇಜ್ | ಅಗತ್ಯವಿರುವ ಆವೃತ್ತಿ | ಪರಿಶೀಲನಾ ಆಜ್ಞೆ |
|---------|-----------------|---------------|
| `agent-framework-foundry` | ಇತ್ತೀಚಿನ | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | ಇತ್ತೀಚಿನ | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | ಇತ್ತೀಚಿನ | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### ಸಾಮಾನ್ಯ ಆವೃತ್ತಿ ದೋಷಗಳು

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

### ಎಲ್ಲಾ ಆವೃತ್ತಿಗಳನ್ನು ಒಮ್ಮೆಲೇ ಪರಿಶೀಲಿಸಿ

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

ನಿರೀಕ್ಷಿತ ಔಟ್‌ಪುಟ್:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## ನಿಯೋಜನೆ ಸಮಸ್ಯೆಗಳು

### ನಿಯೋಜನೆಯ ನಂತರ ಕಂಟೇನರ್ ಪ್ರಾರಂಭವಾಗುವುದಿಲ್ಲ

1. **ಕಂಟೇನರ್ ಲಾಗ್‌ಗಳನ್ನು ಪರಿಶೀಲಿಸಿ:**
   - ತೆರೆಯಿರಿ **Foundry Toolkit** ಸೈಡ್‌ಬಾರ್ → ನಿಮ್ಮ ಪ್ರಾಜೆಕ್ಟ್ ಅಡಿಯಲ್ಲಿ, ಕ್ಲಿಕ್ ಮಾಡಿ **ಏಜೆಂಟ್‌ಗಳು** → **ಹೋಸ್ಟ್ ಮಾಡಿದ ಏಜೆಂಟ್** ಟ್ಯಾಬ್ → ನಿಮ್ಮ ಏಜೆಂಟ್ ಕ್ಲಿಕ್ ಮಾಡಿ. ಇದರಲ್ಲಿನ **ಸ್ಥಿತಿ** ಅನ್ನು ಪರಿಶೀಲಿಸಿ **ವಿವರಗಳು** ಟ್ಯಾಬ್, ನಂತರ ತೆರೆಯಿರಿ **ಪ್ಲೇಗ್ರೌಂಡ್** ಟ್ಯಾಬ್ ಮತ್ತು ಬಳಸಿ **ಲಾಗ್‌ಗಳು** ಟ್ಯಾಬ್ ಅನ್ನು **ಸೆಷನ್ ವಿವರಗಳು** ಫಲಕದಲ್ಲಿ ಕಂಟೇನರ್‌ನ ಔಟ್‌ಪುಟ್ ನೋಡಲು.
   - Python stack trace‌ಗಳು ಅಥವಾ ಕಾಣೆಯಾದ ಮಾಡ್ಯೂಲ್ ದೋಷಗಳನ್ನು ಹುಡುಕಿ.

2. **ಸಾಮಾನ್ಯ ಕಂಟೇನರ್ ಪ್ರಾರಂಭ ವೈಫಲ್ಯಗಳು:**

   | ಲಾಗ್‌ಗಳಲ್ಲಿನ ದೋಷ | ಕಾರಣ | ಪರಿಹಾರ |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` ಪ್ಯಾಕೇಜ್ ಕಾಣೆಯಾಗಿದೆ | ಪ್ಯಾಕೇಜ್ ಸೇರಿಸಿ, ಮರುನಿಯೋಜಿಸಿ |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` ಅಥವಾ `.env` env vars ಹೊಂದಿಸಿಲ್ಲ | ನವೀಕರಿಸಿ `agent.yaml` → `environment_variables` ವಿಭಾಗ (ಹೋಸ್ಟ್ ಮಾಡಿದ) ಅಥವಾ `.env` (ಸ್ಥಳೀಯ) |
   | `azure.identity.CredentialUnavailableError` | Managed Identity ಸಂರಚಿಸಿಲ್ಲ | Foundry ಇದನ್ನು ಸ್ವಯಂಚಾಲಿತವಾಗಿ ಹೊಂದಿಸುತ್ತದೆ - ನೀವು extension ಮೂಲಕ ನಿಯೋಜಿಸುತ್ತಿರುವುದನ್ನು ಖಚಿತಪಡಿಸಿಕೊಳ್ಳಿ |
   | `OSError: port 8088 already in use` | Dockerfile ತಪ್ಪಾದ ಪೋರ್ಟ್ ಅನ್ನು ಪ್ರಕಟಿಸುತ್ತದೆ ಅಥವಾ ಪೋರ್ಟ್ ಸಂಘರ್ಷವಿದೆ | ಪರಿಶೀಲಿಸಿ `EXPOSE 8088` Dockerfile‌ನಲ್ಲಿ ಮತ್ತು `CMD ["python", "main.py"]` |
   | ಕಂಟೇನರ್ ಕೋಡ್ 1 ರೊಂದಿಗೆ ನಿರ್ಗಮಿಸುತ್ತದೆ | ಇದರಲ್ಲಿ ನಿರ್ವಹಿಸದ ವಿನಾಯಿತಿ `main()` | ಮೊದಲು ಸ್ಥಳೀಯವಾಗಿ ಪರೀಕ್ಷಿಸಿ ([ಮಾಡ್ಯೂಲ್ 5](05-test-locally.md)) ನಿಯೋಜನೆಗೆ ಮೊದಲು ದೋಷಗಳನ್ನು ಪತ್ತೆಹಚ್ಚಲು |

3. **ಸರಿಪಡಿಸಿದ ನಂತರ ಮರುನಿಯೋಜಿಸಿ:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: ಹೋಸ್ಟ್ ಮಾಡಿದ ಏಜೆಂಟ್ ನಿಯೋಜಿಸಿ** → ಅದೇ ಏಜೆಂಟ್ ಆಯ್ಕೆಮಾಡಿ → ಹೊಸ ಆವೃತ್ತಿಯನ್ನು ನಿಯೋಜಿಸಿ.

### ನಿಯೋಜನೆಗೆ ತುಂಬಾ ಸಮಯ ಹಿಡಿಯುತ್ತದೆ

ಬಹು-ಏಜೆಂಟ್ ಕಂಟೇನರ್‌ಗಳು ಪ್ರಾರಂಭಿಸುವಾಗ 4 ಏಜೆಂಟ್ ನಿದರ್ಶನಗಳನ್ನು ರಚಿಸುವುದರಿಂದ, ಅವು ಪ್ರಾರಂಭಗೊಳ್ಳಲು ಹೆಚ್ಚು ಸಮಯ ತೆಗೆದುಕೊಳ್ಳುತ್ತವೆ. ಸಾಮಾನ್ಯ ಪ್ರಾರಂಭ ಸಮಯಗಳು:

| ಹಂತ | ನಿರೀಕ್ಷಿತ ಅವಧಿ |
|-------|------------------|
| ಕಂಟೇನರ್ ಇಮೇಜ್ ನಿರ್ಮಾಣ | 1-3 ನಿಮಿಷಗಳು |
| ಇಮೇಜ್ ಅನ್ನು ACRಗೆ ತಳ್ಳುವುದು | 30-60 ಸೆಕೆಂಡುಗಳು |
| ಕಂಟೇನರ್ ಪ್ರಾರಂಭ (ಏಕ ಏಜೆಂಟ್) | 15-30 ಸೆಕೆಂಡುಗಳು |
| ಕಂಟೇನರ್ ಪ್ರಾರಂಭ (ಬಹು-ಏಜೆಂಟ್) | 30-120 ಸೆಕೆಂಡುಗಳು |
| ಪ್ಲೇಗ್ರೌಂಡ್‌ನಲ್ಲಿ ಏಜೆಂಟ್ ಲಭ್ಯ | “Started” ಆದ ನಂತರ 1-2 ನಿಮಿಷಗಳು |

> “Pending” ಸ್ಥಿತಿ 5 ನಿಮಿಷಗಳಿಗಿಂತ ಹೆಚ್ಚು ಮುಂದುವರಿದರೆ, ದೋಷಗಳಿಗಾಗಿ ಕಂಟೇನರ್ ಲಾಗ್‌ಗಳನ್ನು ಪರಿಶೀಲಿಸಿ.

---

## RBAC ಮತ್ತು ಅನುಮತಿ ಸಮಸ್ಯೆಗಳು

### `403 Forbidden` ಅಥವಾ `AuthorizationFailed`

ನಿಮಗೆ ಈ ಪಾತ್ರದ ಅಗತ್ಯವಿದೆ **[Foundry User](https://aka.ms/foundry-ext-project-role)** ನಿಮ್ಮ Foundry ಪ್ರಾಜೆಕ್ಟ್‌ನಲ್ಲಿ (ಹಿಂದೆ ಇದನ್ನು ಕರೆಯಲಾಗುತ್ತಿತ್ತು **Azure AI User** - ಪಾತ್ರದ ID ಬದಲಾಗಿಲ್ಲ):

1. ಇಲ್ಲಿಗೆ ಹೋಗಿ [Azure Portal](https://portal.azure.com) → ನಿಮ್ಮ Foundry **ಪ್ರಾಜೆಕ್ಟ್** ಸಂಪನ್ಮೂಲ.
2. ಕ್ಲಿಕ್ ಮಾಡಿ **ಪ್ರವೇಶ ನಿಯಂತ್ರಣ (IAM)** → **ಪಾತ್ರ ನಿಯೋಜನೆಗಳು**.
3. ನಿಮ್ಮ ಹೆಸರನ್ನು ಹುಡುಕಿ → ಖಚಿತಪಡಿಸಿಕೊಳ್ಳಿ **Foundry User** (ಅಥವಾ ಹಳೆಯ ಹೆಸರು **Azure AI User**) ಪಟ್ಟಿಯಲ್ಲಿದೆ.
4. ಇಲ್ಲದಿದ್ದರೆ: **ಸೇರಿಸಿ** → **ಪಾತ್ರ ನಿಯೋಜನೆ ಸೇರಿಸಿ** → ಇದಕ್ಕಾಗಿ ಹುಡುಕಿ **Foundry User** → ನಿಮ್ಮ ಖಾತೆಗೆ ನಿಯೋಜಿಸಿ.

ವಿವರಗಳಿಗಾಗಿ ನೋಡಿ [Microsoft Foundry ಗಾಗಿ RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) ದಸ್ತಾವೇಜನ್ನು.

### ಮಾದರಿ ನಿಯೋಜನೆಯನ್ನು ಪ್ರವೇಶಿಸಲಾಗುವುದಿಲ್ಲ

ಏಜೆಂಟ್ ಮಾದರಿಗೆ ಸಂಬಂಧಿಸಿದ ದೋಷಗಳನ್ನು ಹಿಂತಿರುಗಿಸಿದರೆ:

1. ಮಾದರಿ ನಿಯೋಜಿತವಾಗಿದೆಯೇ ಎಂದು ಪರಿಶೀಲಿಸಿ: Foundry ಸೈಡ್‌ಬಾರ್ → ಪ್ರಾಜೆಕ್ಟ್ ವಿಸ್ತರಿಸಿ → **ಮಾದರಿಗಳು** → ಇದನ್ನು ಹುಡುಕಿ `gpt-4.1-mini` (ಅಥವಾ ನಿಮ್ಮ ಮಾದರಿ) ಈ ಸ್ಥಿತಿಯೊಂದಿಗೆ **ಯಶಸ್ವಿಯಾಗಿದೆ**.
2. ನಿಯೋಜನೆಯ ಹೆಸರು ಹೊಂದಿಕೆಯಾಗಿದೆಯೇ ಎಂದು ಪರಿಶೀಲಿಸಿ: ಇದನ್ನು ಹೋಲಿಸಿ `AZURE_AI_MODEL_DEPLOYMENT_NAME` ಇಲ್ಲಿ `.env` (ಅಥವಾ `agent.yaml`) ಸೈಡ್‌ಬಾರ್‌ನಲ್ಲಿರುವ ನಿಜವಾದ ನಿಯೋಜನೆಯ ಹೆಸರಿನೊಂದಿಗೆ.
3. ನಿಯೋಜನೆ ಅವಧಿ ಮೀರಿದ್ದರೆ (ಉಚಿತ ಶ್ರೇಣಿ): ಇಲ್ಲಿಂದ ಮರುನಿಯೋಜಿಸಿ [ಮಾದರಿ ಕ್ಯಾಟಲಾಗ್](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: ಮಾದರಿ ಕ್ಯಾಟಲಾಗ್ ತೆರೆಯಿರಿ**).

---

## Foundry Local ಸಮಸ್ಯೆಗಳು (ಮಾರ್ಗ B)

### Foundry Local ಸೇವೆ ಚಾಲನೆಯಲ್ಲಿಲ್ಲ

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| ಲಕ್ಷಣ | ಕಾರಣ | ಪರಿಹಾರ |
|---------|-------|-----|
| ಆರೋಗ್ಯ ಪರಿಶೀಲನೆಯು ಹಿಂತಿರುಗಿಸುತ್ತದೆ `503` | ಸೇವೆ ಪ್ರಾರಂಭವಾಗಿಲ್ಲ | `foundry local start` ಅಥವಾ ಕ್ಲಿಕ್ ಮಾಡಿ **ಪ್ರಾರಂಭಿಸಿ** Foundry Toolkit ಸೈಡ್‌ಬಾರ್‌ನಲ್ಲಿ |
| ಆರೋಗ್ಯ ಪರಿಶೀಲನೆಯ ಅವಧಿ ಮೀರಿದೆ | ಮಾದರಿ ಇನ್ನೂ ಲೋಡ್ ಆಗುತ್ತಿದೆ | ಪ್ರಾರಂಭಿಸಿದ ನಂತರ 30–60 ಸೆಕೆಂಡುಗಳು ಕಾಯಿರಿ; ದೊಡ್ಡ ಮಾದರಿಗಳಿಗೆ ಹೆಚ್ಚು ಸಮಯ ಬೇಕಾಗುತ್ತದೆ |
| `StatusCode: 404` ಇದರಲ್ಲಿ `/v1/health` | ತಪ್ಪಾದ ಪೋರ್ಟ್ | ಡೀಫಾಲ್ಟ್ `5273`. ನಿಜವಾದ ಪೋರ್ಟ್‌ಗಾಗಿ ಪರಿಶೀಲಿಸಿ `foundry local status` ನಿಜವಾದ ಪೋರ್ಟ್‌ಗಾಗಿ |
| ಸಂಪನ್ಮೂಲಗಳು ಸಾಕಾಗಿಲ್ಲ | Foundry Local‌ಗೆ ಅಗತ್ಯವಿದೆ ~4 GB ಉಚಿತ RAM | ಇತರ ಅಪ್ಲಿಕೇಶನ್‌ಗಳನ್ನು ಮುಚ್ಚಿ |
| ಮಾದರಿ ಡೌನ್‌ಲೋಡ್ ವಿಫಲವಾಗುತ್ತದೆ | ಡಿಸ್ಕ್ ಸ್ಥಳ ಕಡಿಮೆ | ಮಾದರಿಗಳು 2–8 GB ಗಾತ್ರದಲ್ಲಿರುತ್ತವೆ. ಸ್ಥಳ ಖಾಲಿ ಮಾಡಿ, ನಂತರ `foundry model pull <name>` |

### ಮಾದರಿಯ ಹೆಸರು ಹೊಂದಿಕೆಯಾಗಿಲ್ಲ

```powershell
# List downloaded models and their exact aliases
foundry model list
```

ಹೊಂದಿಸಿ `AZURE_AI_MODEL_DEPLOYMENT_NAME` ಇಲ್ಲಿ `.env` ತೋರಿಸಿರುವ ನಿಖರ ಅಲಿಯಾಸ್‌ಗೆ (ಉದಾ., `phi-4-mini`, ಇದಲ್ಲ `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` ಸ್ಥಳೀಯವಾಗಿ ರನ್ ಮಾಡುವಾಗ (ಮಾರ್ಗ B)

ಲ್ಯಾಬ್‌ನ `main.py` ಬಳಸುತ್ತದೆ `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`. ಈ ವೇರಿಯಬಲ್ ಸ್ಥಳೀಯ ಸೇವೆಯನ್ನು ಸೂಚಿಸುವಂತೆ Foundry Local‌ಗೆ ಅಗತ್ಯವಿದೆ - **ಇದಲ್ಲ** `AZURE_AI_PROJECT_ENDPOINT`. ನಿಮ್ಮ `.env` ಇದನ್ನು ಒಳಗೊಂಡಿರುವುದನ್ನು ಖಚಿತಪಡಿಸಿಕೊಳ್ಳಿ:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP ಟೂಲ್ ಇನ್ನೂ ಹೊರಹೋಗುವ ಕರೆ ಮಾಡುತ್ತದೆ (ಮಾರ್ಗ B)

ಇದು ನಿರೀಕ್ಷಿತವಾಗಿದೆ. ಈ `search_microsoft_learn_for_plan` ಟೂಲ್ ಇದರಿಂದ ಕಲಿಕಾ ಸಂಪನ್ಮೂಲಗಳನ್ನು ಪಡೆಯುತ್ತದೆ `https://learn.microsoft.com/api/mcp`. **ಕೌಶಲ್ಯದ ಹೆಸರಿನ ಪ್ರಶ್ನೆ ಮಾತ್ರ** ನೆಟ್‌ವರ್ಕ್ ಮೂಲಕ ಸಾಗುತ್ತದೆ - ರೆಸ್ಯೂಮ್ ಮತ್ತು JD ಪಠ್ಯವನ್ನು ಸಂಪೂರ್ಣವಾಗಿ ನಿಮ್ಮ ಸಾಧನದಲ್ಲೇ ಸಂಸ್ಕರಿಸಲಾಗುತ್ತದೆ ಮತ್ತು ಎಂದಿಗೂ ರವಾನಿಸಲಾಗುವುದಿಲ್ಲ. ಸಂಪೂರ್ಣ ಆಫ್‌ಲೈನ್ ಕಾರ್ಯಾಚರಣೆ ಅಗತ್ಯವಿದ್ದರೆ, ಟೂಲ್‌ನಲ್ಲಿ `try/except` fallback ಸೇರಿಸಿ; ಅದು ಸ್ಥಿರವಾದ `learn.microsoft.com` ಎಂಡ್‌ಪಾಯಿಂಟ್ ತಲುಪಲಾಗದಾಗ URL ಹಿಂತಿರುಗಿಸುತ್ತದೆ.

---

## ಸಹಾಯ ಪಡೆಯುವುದು

ಮೇಲಿನ ಪರಿಹಾರಗಳನ್ನು ಪ್ರಯತ್ನಿಸಿದರೂ ಸಮಸ್ಯೆ ಮುಂದುವರಿದರೆ:

1. **ಸರ್ವರ್ ಲಾಗ್‌ಗಳನ್ನು ಪರಿಶೀಲಿಸಿ** - ಹೆಚ್ಚಿನ ದೋಷಗಳು ಟರ್ಮಿನಲ್‌ನಲ್ಲಿ Python stack trace ಉಂಟುಮಾಡುತ್ತವೆ. ಸಂಪೂರ್ಣ traceback ಓದಿ.
2. **ದೋಷ ಸಂದೇಶವನ್ನು ಹುಡುಕಿ** - ದೋಷ ಪಠ್ಯವನ್ನು ನಕಲಿಸಿ ಮತ್ತು ಇಲ್ಲಿ ಹುಡುಕಿ [Foundry Agent Service ಗಾಗಿ Microsoft Q&A](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **ಸಮಸ್ಯೆ ದಾಖಲಿಸಿ** - ಇಲ್ಲಿ ಸಮಸ್ಯೆಯನ್ನು ದಾಖಲಿಸಿ [ಕಾರ್ಯಾಗಾರ ರೆಪೊಸಿಟರಿ](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) ಇವುಗಳೊಂದಿಗೆ:
   - ದೋಷ ಸಂದೇಶ ಅಥವಾ ಸ್ಕ್ರೀನ್‌ಶಾಟ್
   - ನಿಮ್ಮ ಪ್ಯಾಕೇಜ್ ಆವೃತ್ತಿಗಳು (`pip list | Select-String "agent-framework"`)
   - ನಿಮ್ಮ Python ಆವೃತ್ತಿ (`python --version`)
   - ಸಮಸ್ಯೆ ಸ್ಥಳೀಯವಾಗಿದೆಯೇ ಅಥವಾ ನಿಯೋಜನೆಯ ನಂತರ ಉಂಟಾಗಿದೆಯೇ

---

### ಪರಿಶೀಲನಾ ಹಂತ

- [ ] ಇವುಗಳನ್ನು ಪರಿಶೀಲಿಸುವುದು ಮತ್ತು ಸರಿಪಡಿಸುವುದು ನಿಮಗೆ ತಿಳಿದಿದೆ `.env` ಸಂರಚನಾ ಸಮಸ್ಯೆಗಳು
- [ ] ಪ್ಯಾಕೇಜ್ ಆವೃತ್ತಿಗಳು ಅಗತ್ಯವಿರುವ ಮ್ಯಾಟ್ರಿಕ್ಸ್‌ಗೆ ಹೊಂದಿಕೆಯಾಗುತ್ತವೆಯೇ ಎಂದು ನೀವು ಪರಿಶೀಲಿಸಬಹುದು
- [ ] ನಿಯೋಜನೆ ವೈಫಲ್ಯಗಳಿಗಾಗಿ ಕಂಟೇನರ್ ಲಾಗ್‌ಗಳನ್ನು ಪರಿಶೀಲಿಸುವುದು ನಿಮಗೆ ತಿಳಿದಿದೆ
- [ ] Azure Portal‌ನಲ್ಲಿ RBAC ಪಾತ್ರಗಳನ್ನು ಪರಿಶೀಲಿಸಬಹುದು

---

**ಹಿಂದಿನದು:** [07 - ಪ್ಲೇಗ್ರೌಂಡ್‌ನಲ್ಲಿ ಪರಿಶೀಲಿಸಿ](07-verify-in-playground.md) · **ಮುಂದೆ:** [09 - ಸಾರಾಂಶ →](09-summary.md) · **ಮುಖಪುಟ:** [ಲ್ಯಾಬ್ 02 README](../README.md) · [ಕಾರ್ಯಾಗಾರದ ಮುಖಪುಟ](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ಅಸ್ವೀಕಾರ**:
ಈ ದಸ್ತಾವೇಜು AI ಅನುವಾದ ಸೇವೆ [Co-op Translator](https://github.com/Azure/co-op-translator) ಬಳಸಿ ಅನುವಾದಿಸಲಾಗಿದೆ. ನಾವು ನಿಖರತೆಯನ್ನು ಸಾಧಿಸಲು ಪ್ರಯತ್ನಿಸುತ್ತಿದ್ದರೂ, ದಯವಿಟ್ಟು ಗಮನಿಸಿ, ಸ್ವಯಂಚಾಲಿತ ಅನುವಾದಗಳಲ್ಲಿ ದೋಷಗಳು ಅಥವಾ ಅಸಡ್ಡೆಗಳು ಇರಬಹುದು. ಮೂಲ ಭಾಷೆಯಲ್ಲಿರುವ ಮೂಲ ದಸ್ತಾವೇಜು ಪ್ರಾಮಾಣಿಕ ಮೂಲವೆಂದು ಪರಿಗಣಿಸಬೇಕು. ಪ್ರಮುಖ ಮಾಹಿತಿಗಾಗಿ, ವೃತ್ತಿಪರ ಮಾನವ ಅನುವಾದವನ್ನು ಶಿಫಾರಸು ಮಾಡಲಾಗುತ್ತದೆ. ಈ ಅನುವಾದವನ್ನು ಬಳಸುವ ಮೂಲಕ ಉಂಟಾಗುವ ಯಾವುದೇ ತಪ್ಪು ಅರ್ಥಗಳ ಅಥವಾ ತಪ್ಪು ವ್ಯಾಖ್ಯಾನಗಳ ಬಗ್ಗೆ ನಾವು ಹೊಣೆಗಾರರಲ್ಲ.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->