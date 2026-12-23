# ਮੋਡੀਊਲ 8 - ਸਮੱਸਿਆ ਨਿਵਾਰਣ

ਇਹ ਮੋਡੀਊਲ ਮਲਟੀ-ਏਜੰਟ ਵਰਕਫਲੋ ਨਾਲ ਸੰਬੰਧਿਤ ਆਮ ਗਲਤੀਆਂ, ਹੱਲ ਅਤੇ ਡੀਬੱਗਿੰਗ ਰਣਨੀਤੀਆਂ ਬਾਰੇ ਹੈ।

## ਏਜੰਟ ਆਉਟਪੁੱਟ ਦੀਆਂ ਸਮੱਸਿਆਵਾਂ

### GapAnalyzer ਕਹਿੰਦਾ ਹੈ “ਮੇਰੇ ਕੋਲ ਹਾਲੇ ਵੀ ਮੇਲ ਖਾਂਦੀ ਰਿਪੋਰਟ ਨਹੀਂ ਹੈ”

**ਲੱਛਣ:** GapAnalyzer ਦਾ ਜਵਾਬ ਤੁਹਾਨੂੰ “ਗੁੰਮ ਹੁਨਰ” ਅਤੇ “ਪ੍ਰਮਾਣੀਕਰਨ ਦੀਆਂ ਕਮੀਆਂ” ਵਾਲੀ ਮੇਲ ਖਾਂਦੀ ਰਿਪੋਰਟ ਪੇਸਟ ਕਰਨ ਲਈ ਕਹਿੰਦਾ ਹੈ। ਇਹ ਉਦੋਂ ਵੀ ਹੁੰਦਾ ਹੈ ਜਦੋਂ ਤੁਸੀਂ ਰੈਜ਼ਿਊਮੇ ਅਤੇ ਨੌਕਰੀ ਦਾ ਵੇਰਵਾ, ਦੋਵੇਂ ਭੇਜੇ ਹੋਣ।

**ਕਾਰਨ:** JD ਟੈਕਸਟ, JD Agent ਨੂੰ ਅੱਗੇ ਨਹੀਂ ਭੇਜਿਆ ਗਿਆ। `context_mode="last_agent"`, `resume_executor` ਇਕੱਲਾ ਐਗਜ਼ਿਕਿਊਟਰ ਹੈ ਜੋ ਕਦੇ ਵੀ ਵਰਤੋਂਕਾਰ ਦਾ ਅਸਲ ਸੁਨੇਹਾ ਵੇਖਦਾ ਹੈ। ਜੇ `RESUME_PARSER_INSTRUCTIONS` ਆਪਣੇ ਆਉਟਪੁੱਟ ਵਿੱਚ JD ਟੈਕਸਟ ਸ਼ਾਮਲ ਨਹੀਂ ਕਰਦਾ, ਤਾਂ JD Agent ਕੋਲ ਪਾਰਸ ਕਰਨ ਲਈ ਕੋਈ JD ਨਹੀਂ ਹੁੰਦਾ, MatchingAgent ਮੇਲ-ਜੋਲ ਦਾ ਸਕੋਰ ਨਹੀਂ ਕੱਢ ਸਕਦਾ, ਅਤੇ GapAnalyzer ਨੂੰ ਬੇਮਤਲਬ ਇਨਪੁੱਟ ਮਿਲਦੀ ਹੈ।

**ਜਾਂਚ:**

ਸਰਵਰ ਲੌਗਾਂ ਵਿੱਚ MatchingAgent ਦਾ span ਲੱਭੋ। ਜੇ ਇਸ ਵਿੱਚ ਇਹ ਹੈ:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
ਤਾਂ ਅੱਗੇ ਭੇਜਣ ਦੀ ਵਿਵਸਥਾ ਗੁੰਮ ਹੈ ਜਾਂ ਟੁੱਟੀ ਹੋਈ ਹੈ।

**ਹੱਲ:** ਪੁਸ਼ਟੀ ਕਰੋ ਕਿ `RESUME_PARSER_INSTRUCTIONS` ਵਿੱਚ `main.py` ਇੱਕ `[JOB DESCRIPTION PASS-THROUGH]` ਭਾਗ ਅਤੇ ਇਹ ਨਿਯਮ ਮੌਜੂਦ ਹਨ:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
ਇਹ ਵੀ ਪੁਸ਼ਟੀ ਕਰੋ ਕਿ `JOB_DESCRIPTION_INSTRUCTIONS` ਵਿੱਚ ਇੱਕ `[PARSED RESUME PASS-THROUGH]` ਅੱਗੇ ਭੇਜਣ ਦਾ ਨਿਯਮ ਹੈ:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
ਜੇ ਦੋਹਾਂ ਵਿੱਚੋਂ ਕੋਈ ਵੀ ਹਦਾਇਤ-ਬਲਾਕ ਸਕੈਫੋਲਡ ਵਿਜ਼ਾਰਡ ਵੱਲੋਂ ਬਣਾਇਆ ਸਿਰਫ਼ ਇੱਕ ਨਮੂਨਾ ਹੈ, ਤਾਂ ਇਸਨੂੰ ਪੂਰੇ ਸੰਸਕਰਣ ਨਾਲ ਬਦਲੋ ਜੋ ਇੱਥੇ ਹੈ [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent “ਫਿਟ ਸਕੋਰ ਦੀ ਗਣਨਾ ਨਹੀਂ ਹੋ ਸਕਦੀ - ਕੋਈ JD ਨਹੀਂ ਦਿੱਤਾ ਗਿਆ” ਆਉਟਪੁੱਟ ਕਰਦਾ ਹੈ

ਇਹ ਉੱਪਰ ਦੱਸੇ ਕਾਰਨ ਵਾਲੀ ਹੀ ਸਮੱਸਿਆ ਹੈ। MatchingAgent ਨੂੰ JD Agent ਦਾ ਆਉਟਪੁੱਟ ਮਿਲਿਆ, ਪਰ `[PARSED RESUME PASS-THROUGH]` ਭਾਗ ਗੁੰਮ ਜਾਂ ਖਾਲੀ ਸੀ, ਇਸ ਲਈ ਇਹ ਦੋਹਾਂ ਪ੍ਰੋਫ਼ਾਈਲਾਂ ਦੀ ਤੁਲਨਾ ਨਹੀਂ ਕਰ ਸਕਿਆ। ਪੁਸ਼ਟੀ ਕਰੋ ਕਿ:
1. `JOB_DESCRIPTION_INSTRUCTIONS` ਵਿੱਚ ਅੱਗੇ ਭੇਜਣ ਦਾ ਨਿਯਮ ਸ਼ਾਮਲ ਹੈ: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` ਏਜੰਟ ਨੂੰ ਇਹ ਲੱਭਣ ਲਈ ਕਹਿੰਦਾ ਹੈ `[JD REQUIREMENTS]` ਅਤੇ `[PARSED RESUME PASS-THROUGH]` ਭਾਗਾਂ ਨੂੰ।

ਦੋਹਾਂ ਹਦਾਇਤ-ਬਲਾਕਾਂ ਨੂੰ ਇੱਥੇ ਦਿੱਤੇ ਪੂਰੇ ਸੰਸਕਰਣਾਂ ਨਾਲ ਬਦਲੋ [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### ਜਵਾਬ ਦੋ ਵਾਰ ਦਿਖਾਈ ਦਿੰਦਾ ਹੈ

**ਲੱਛਣ:** GapAnalyzer ਦਾ ਆਉਟਪੁੱਟ (ਜਾਂ ਪੂਰੀ ਪਾਈਪਲਾਈਨ ਦਾ ਆਉਟਪੁੱਟ) Agent Inspector ਦੇ ਜਵਾਬ ਵਿੱਚ ਦੋ ਵਾਰ ਦਿਖਾਈ ਦਿੰਦਾ ਹੈ।

**ਕਾਰਨ:** `WorkflowBuilder` ਆਉਣ ਵਾਲੇ ਕਿਨਾਰਿਆਂ ਲਈ OR-ਸੈਮੈਂਟਿਕਸ ਵਰਤਦਾ ਹੈ - ਕੋਈ ਡਾਊਨਸਟ੍ਰੀਮ ਐਗਜ਼ਿਕਿਊਟਰ ਤੁਰੰਤ ਚੱਲ ਪੈਂਦਾ ਹੈ ਜਦੋਂ **ਕੋਈ ਵੀ** ਪਿਛਲਾ ਐਗਜ਼ਿਕਿਊਟਰ ਪੂਰਾ ਹੋ ਜਾਵੇ। ਜੇ `matching_executor` ਦੇ ਦੋ ਆਉਣ ਵਾਲੇ ਕਿਨਾਰੇ ਹਨ (ਇੱਕ `resume_executor` ਤੋਂ ਅਤੇ ਇੱਕ `jd_executor`)ਤੋਂ, ਤਾਂ ਇਹ ਦੋ ਵਾਰ ਚੱਲਦਾ ਹੈ: ਇੱਕ ਵਾਰ ਜਦੋਂ ResumeParser ਪੂਰਾ ਹੁੰਦਾ ਹੈ ਅਤੇ ਫਿਰ ਜਦੋਂ JD Agent ਪੂਰਾ ਹੁੰਦਾ ਹੈ। ਇਸ ਤੋਂ ਬਾਅਦ GapAnalyzer ਵੀ ਦੋ ਵਾਰ ਚੱਲਦਾ ਹੈ।

**ਹੱਲ:** ਯਕੀਨੀ ਬਣਾਓ ਕਿ `WorkflowBuilder` ਗ੍ਰਾਫ ਇੱਕ ਸਖ਼ਤੀ ਨਾਲ ਕ੍ਰਮਵਾਰ ਪਾਈਪਲਾਈਨ ਹੈ, ਜਿਸ ਵਿੱਚ ਕੋਈ ਫੈਨ-ਇਨ ਨਹੀਂ ਹੈ:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

ਜੇ ਤੁਹਾਡੇ ਕੋਲ ਕੋਈ ਵਾਧੂ `.add_edge(resume_executor, matching_executor)` ਲਾਈਨ ਹੈ, ਤਾਂ ਇਸਨੂੰ ਹਟਾਓ। JD Agent ਦੇ ਆਉਟਪੁੱਟ ਵਿੱਚ ਮੌਜੂਦ `[PARSED RESUME PASS-THROUGH]` ਅੱਗੇ ਭੇਜਣ ਵਾਲਾ ਨਿਯਮ ਪਹਿਲਾਂ ਹੀ MatchingAgent ਨੂੰ ਰੈਜ਼ਿਊਮੇ ਤੱਕ ਪਹੁੰਚ ਦਿੰਦਾ ਹੈ।

---

## ਵਾਤਾਵਰਣ ਅਤੇ ਸੰਰਚਨਾ ਦੀਆਂ ਸਮੱਸਿਆਵਾਂ

### ਗੁੰਮ ਜਾਂ ਗਲਤ `.env` ਮੁੱਲ

ਫ਼ਾਈਲ `.env` ਨੂੰ `PersonalCareerCopilot/` ਡਾਇਰੈਕਟਰੀ ਵਿੱਚ ਹੋਣਾ ਚਾਹੀਦਾ ਹੈ (ਉਸੇ ਪੱਧਰ 'ਤੇ ਜਿਸ ਪੱਧਰ 'ਤੇ `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

ਉਮੀਦ ਕੀਤਾ `.env` ਸਮੱਗਰੀ:

**ਰਾਹ A - Foundry ਕਲਾਊਡ:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**ਰਾਹ B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> ਦੋਹਾਂ ਰਾਹਾਂ ਵਿੱਚ `FOUNDRY_PROJECT_ENDPOINT`ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ, ਪਰ ਮੁੱਲ ਵੱਖਰਾ ਹੈ: ਕਲਾਊਡ ਵਿੱਚ `https://` Foundry ਐਂਡਪੌਇੰਟ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ; ਲੋਕਲ ਵਿੱਚ `http://localhost:5273/v1`ਚਲਾਓ `foundry model list` ਤਾਂ ਜੋ ਰਾਹ B ਲਈ ਸਹੀ ਮਾਡਲ ਉਪਨਾਮ ਦੀ ਪੁਸ਼ਟੀ ਹੋ ਸਕੇ।

> **ਆਪਣਾ `FOUNDRY_PROJECT_ENDPOINT`:** 
- ਖੋਲ੍ਹੋ **Foundry Toolkit** VS Code ਵਿੱਚ ਸਾਈਡਬਾਰ → ਆਪਣੇ ਪ੍ਰੋਜੈਕਟ 'ਤੇ ਸੱਜਾ-ਕਲਿੱਕ ਕਰੋ → **ਪ੍ਰੋਜੈਕਟ ਐਂਡਪੌਇੰਟ ਕਾਪੀ ਕਰੋ**. 
- ਜਾਂ ਇੱਥੇ ਜਾਓ [Azure Portal](https://portal.azure.com) → ਆਪਣਾ Foundry ਪ੍ਰੋਜੈਕਟ → **ਜਾਣਕਾਰੀ** → **ਪ੍ਰੋਜੈਕਟ ਐਂਡਪੌਇੰਟ**.

> **ਆਪਣਾ `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** Foundry Toolkit ਸਾਈਡਬਾਰ ਵਿੱਚ, ਆਪਣਾ ਪ੍ਰੋਜੈਕਟ ਖੋਲ੍ਹੋ → **ਮਾਡਲ** → ਆਪਣੇ ਡਿਪਲੌਇ ਕੀਤੇ ਮਾਡਲ ਦਾ ਨਾਮ ਲੱਭੋ (ਉਦਾਹਰਨ ਲਈ, `gpt-4.1-mini`).

### ਵਾਤਾਵਰਣ ਵੇਰੀਏਬਲ ਦੀ ਤਰਜੀਹ

`main.py` ਵਰਤਦਾ ਹੈ `load_dotenv(override=True)`, ਜਿਸਦਾ ਮਤਲਬ ਹੈ:

| ਤਰਜੀਹ | ਸਰੋਤ | ਦੋਵੇਂ ਸੈੱਟ ਹੋਣ 'ਤੇ ਕਿਹੜਾ ਲਾਗੂ ਹੁੰਦਾ ਹੈ? |
|----------|--------|------------------------|
| 1 (ਸਭ ਤੋਂ ਉੱਚੀ) | `.env` ਫ਼ਾਈਲ | ਹਾਂ |
| 2 | ਸ਼ੈੱਲ / ਕੰਟੇਨਰ ਵਾਤਾਵਰਣ ਵੇਰੀਏਬਲ | ਉਦੋਂ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ ਜਦੋਂ ਉਹੀ ਕੁੰਜੀ ਇਸ ਵਿੱਚ ਮੌਜੂਦ ਨਾ ਹੋਵੇ `.env` |

ਲੋਕਲ ਡਿਵੈਲਪਮੈਂਟ ਵਿੱਚ, ਇਸ ਨਾਲ `.env` ਸੱਚਾਈ ਦਾ ਅਧਿਕਾਰਤ ਸਰੋਤ (ਸੰਪਾਦਨ `.env` ਚੱਲਣਾਂ 'ਤੇ ਤੁਰੰਤ ਅਸਰ ਪਾਂਦਾ ਹੈ). ਹੋਸਟ ਕੀਤੀ ਡਿਪਲੌਇਮੈਂਟ ਵਿੱਚ, Foundry ਕੰਟੇਨਰ ਪੱਧਰ 'ਤੇ ਵਾਤਾਵਰਣ ਵੇਰੀਏਬਲ ਸ਼ਾਮਲ ਕਰਦਾ ਹੈ; ਕਿਉਂਕਿ ਇਸ ਲੈਬ ਸੈੱਟਅੱਪ ਲਈ `.env` ਡਿਪਲੌਇ ਕੀਤੀ ਇਮੇਜ ਦਾ ਹਿੱਸਾ ਨਹੀਂ ਹੈ, ਇਸ ਲਈ ਕੰਟੇਨਰ ਵਿੱਚ ਸ਼ਾਮਲ ਕੀਤੇ ਮੁੱਲ ਵਰਤੇ ਜਾਂਦੇ ਹਨ।

---

## ਵਰਜਨ ਅਨੁਕੂਲਤਾ

### ਪੈਕੇਜ ਵਰਜਨ ਮੈਟ੍ਰਿਕਸ

ਮਲਟੀ-ਏਜੰਟ ਵਰਕਫਲੋ ਲਈ ਪੈਕੇਜਾਂ ਦੇ ਖਾਸ ਵਰਜਨ ਲੋੜੀਂਦੇ ਹਨ। ਮੇਲ ਨਾ ਖਾਂਦੇ ਵਰਜਨ ਰਨਟਾਈਮ ਗਲਤੀਆਂ ਪੈਦਾ ਕਰਦੇ ਹਨ।

| ਪੈਕੇਜ | ਲੋੜੀਂਦਾ ਵਰਜਨ | ਜਾਂਚ ਕਮਾਂਡ |
|---------|-----------------|---------------|
| `agent-framework-foundry` | ਨਵੀਨਤਮ | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | ਨਵੀਨਤਮ | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | ਨਵੀਨਤਮ | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### ਆਮ ਵਰਜਨ ਗਲਤੀਆਂ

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

### ਸਾਰੇ ਵਰਜਨਾਂ ਦੀ ਇੱਕੋ ਵਾਰ ਪੁਸ਼ਟੀ ਕਰੋ

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

ਉਮੀਦ ਕੀਤਾ ਆਉਟਪੁੱਟ:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## ਡਿਪਲੌਇਮੈਂਟ ਦੀਆਂ ਸਮੱਸਿਆਵਾਂ

### ਡਿਪਲੌਇਮੈਂਟ ਤੋਂ ਬਾਅਦ ਕੰਟੇਨਰ ਸ਼ੁਰੂ ਨਹੀਂ ਹੁੰਦਾ

1. **ਕੰਟੇਨਰ ਲੌਗ ਜਾਂਚੋ:**
   - ਖੋਲ੍ਹੋ **Foundry Toolkit** ਸਾਈਡਬਾਰ → ਆਪਣੇ ਪ੍ਰੋਜੈਕਟ ਹੇਠਾਂ, ਕਲਿੱਕ ਕਰੋ **ਏਜੰਟ** → **Hosted Agent** ਟੈਬ → ਆਪਣੇ ਏਜੰਟ 'ਤੇ ਕਲਿੱਕ ਕਰੋ। ਜਾਂਚੋ **ਸਥਿਤੀ** ਵਿੱਚ **ਵੇਰਵੇ** ਟੈਬ, ਫਿਰ ਖੋਲ੍ਹੋ **Playground** ਟੈਬ ਅਤੇ ਵਰਤੋ **ਲੌਗ** ਟੈਬ, ਜੋ ਇਸ ਵਿੱਚ ਹੈ **ਸੈਸ਼ਨ ਵੇਰਵੇ** ਪੈਨਲ, ਤਾਂ ਜੋ ਕੰਟੇਨਰ ਦਾ ਆਉਟਪੁੱਟ ਵੇਖਿਆ ਜਾ ਸਕੇ।
   - Python ਸਟੈਕ ਟ੍ਰੇਸ ਜਾਂ ਗੁੰਮ ਮੋਡੀਊਲ ਸੰਬੰਧੀ ਗਲਤੀਆਂ ਲੱਭੋ।

2. **ਕੰਟੇਨਰ ਸ਼ੁਰੂ ਹੋਣ ਸਮੇਂ ਆਉਣ ਵਾਲੀਆਂ ਆਮ ਅਸਫਲਤਾਵਾਂ:**

   | ਲੌਗਾਂ ਵਿੱਚ ਗਲਤੀ | ਕਾਰਨ | ਹੱਲ |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` ਇੱਕ ਪੈਕੇਜ ਗੁੰਮ ਹੈ | ਪੈਕੇਜ ਸ਼ਾਮਲ ਕਰੋ, ਫਿਰ ਮੁੜ ਡਿਪਲੌਇ ਕਰੋ |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` ਜਾਂ `.env` ਵਾਤਾਵਰਣ ਵੇਰੀਏਬਲ ਸੈੱਟ ਨਹੀਂ ਹਨ | ਅੱਪਡੇਟ ਕਰੋ `agent.yaml` → `environment_variables` ਭਾਗ (ਹੋਸਟ ਕੀਤੇ) ਜਾਂ `.env` (ਲੋਕਲ) |
   | `azure.identity.CredentialUnavailableError` | Managed Identity ਸੰਰਚਿਤ ਨਹੀਂ ਹੈ | Foundry ਇਹ ਆਪਣੇ ਆਪ ਸੈੱਟ ਕਰਦਾ ਹੈ - ਯਕੀਨੀ ਬਣਾਓ ਕਿ ਤੁਸੀਂ ਐਕਸਟੈਂਸ਼ਨ ਰਾਹੀਂ ਡਿਪਲੌਇ ਕਰ ਰਹੇ ਹੋ |
   | `OSError: port 8088 already in use` | Dockerfile ਵਿੱਚ ਗਲਤ ਪੋਰਟ ਦਿੱਤੀ ਹੈ ਜਾਂ ਪੋਰਟ ਟਕਰਾਅ ਹੈ | ਪੁਸ਼ਟੀ ਕਰੋ `EXPOSE 8088` Dockerfile ਵਿੱਚ ਅਤੇ `CMD ["python", "main.py"]` |
   | ਕੰਟੇਨਰ ਕੋਡ 1 ਨਾਲ ਬੰਦ ਹੋ ਜਾਂਦਾ ਹੈ | ਵਿੱਚ ਨਾ ਸੰਭਾਲਿਆ ਗਿਆ ਅਪਵਾਦ `main()` | ਪਹਿਲਾਂ ਲੋਕਲ ਤੌਰ 'ਤੇ ਜਾਂਚੋ ([ਮੋਡੀਊਲ 5](05-test-locally.md)) ਡਿਪਲੌਇ ਕਰਨ ਤੋਂ ਪਹਿਲਾਂ ਗਲਤੀਆਂ ਲੱਭਣ ਲਈ |

3. **ਸਮੱਸਿਆ ਠੀਕ ਕਰਨ ਤੋਂ ਬਾਅਦ ਮੁੜ ਡਿਪਲੌਇ ਕਰੋ:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Hosted Agent ਡਿਪਲੌਇ ਕਰੋ** → ਉਹੀ ਏਜੰਟ ਚੁਣੋ → ਨਵਾਂ ਵਰਜਨ ਡਿਪਲੌਇ ਕਰੋ।

### ਡਿਪਲੌਇਮੈਂਟ ਵਿੱਚ ਬਹੁਤ ਸਮਾਂ ਲੱਗਦਾ ਹੈ

ਮਲਟੀ-ਏਜੰਟ ਕੰਟੇਨਰਾਂ ਨੂੰ ਸ਼ੁਰੂ ਹੋਣ ਵਿੱਚ ਵਧੇਰੇ ਸਮਾਂ ਲੱਗਦਾ ਹੈ, ਕਿਉਂਕਿ ਸ਼ੁਰੂਆਤ ਵੇਲੇ ਉਹ 4 ਏਜੰਟ ਇੰਸਟੈਂਸ ਬਣਾਉਂਦੇ ਹਨ। ਆਮ ਸ਼ੁਰੂਆਤੀ ਸਮਾਂ:

| ਪੜਾਅ | ਉਮੀਦਿਤ ਮਿਆਦ |
|-------|------------------|
| ਕੰਟੇਨਰ ਇਮੇਜ ਬਿਲਡ | 1-3 ਮਿੰਟ |
| ACR 'ਤੇ ਇਮੇਜ ਪੁਸ਼ ਕਰਨਾ | 30-60 ਸਕਿੰਟ |
| ਕੰਟੇਨਰ ਸ਼ੁਰੂ ਹੋਣਾ (ਇੱਕੋ ਏਜੰਟ) | 15-30 ਸਕਿੰਟ |
| ਕੰਟੇਨਰ ਸ਼ੁਰੂ ਹੋਣਾ (ਮਲਟੀ-ਏਜੰਟ) | 30-120 ਸਕਿੰਟ |
| Playground ਵਿੱਚ ਏਜੰਟ ਉਪਲਬਧ | "Started" ਤੋਂ ਬਾਅਦ 1-2 ਮਿੰਟ |

> ਜੇ "Pending" ਸਥਿਤੀ 5 ਮਿੰਟ ਤੋਂ ਵੱਧ ਰਹੇ, ਤਾਂ ਗਲਤੀਆਂ ਲਈ ਕੰਟੇਨਰ ਲੌਗ ਜਾਂਚੋ।

---

## RBAC ਅਤੇ ਅਨੁਮਤੀ ਦੀਆਂ ਸਮੱਸਿਆਵਾਂ

### `403 Forbidden` ਜਾਂ `AuthorizationFailed`

ਤੁਹਾਨੂੰ ਆਪਣੇ Foundry ਪ੍ਰੋਜੈਕਟ 'ਤੇ ਇਹ ਭੂਮਿਕਾ ਚਾਹੀਦੀ ਹੈ **[Foundry User](https://aka.ms/foundry-ext-project-role)** ਭੂਮਿਕਾ (ਪਹਿਲਾਂ ਇਸਨੂੰ ਕਿਹਾ ਜਾਂਦਾ ਸੀ **Azure AI User** - ਭੂਮਿਕਾ ID ਨਹੀਂ ਬਦਲੀ):

1. ਇੱਥੇ ਜਾਓ [Azure Portal](https://portal.azure.com) → ਆਪਣਾ Foundry **ਪ੍ਰੋਜੈਕਟ** ਸਰੋਤ।
2. ਕਲਿੱਕ ਕਰੋ **ਪਹੁੰਚ ਨਿਯੰਤਰਣ (IAM)** → **ਭੂਮਿਕਾ ਨਿਯੁਕਤੀਆਂ**.
3. ਆਪਣਾ ਨਾਮ ਲੱਭੋ → ਪੁਸ਼ਟੀ ਕਰੋ ਕਿ **Foundry User** (ਜਾਂ ਪੁਰਾਣਾ ਲੇਬਲ **Azure AI User**) ਸੂਚੀ ਵਿੱਚ ਦਰਜ ਹੈ।
4. ਜੇ ਮੌਜੂਦ ਨਹੀਂ: **ਸ਼ਾਮਲ ਕਰੋ** → **ਭੂਮਿਕਾ ਨਿਯੁਕਤੀ ਸ਼ਾਮਲ ਕਰੋ** → ਲੱਭੋ **Foundry User** → ਆਪਣੇ ਖਾਤੇ ਨੂੰ ਨਿਯੁਕਤ ਕਰੋ।

ਵੇਰਵਿਆਂ ਲਈ [Microsoft Foundry ਲਈ RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) ਦਸਤਾਵੇਜ਼ ਵੇਖੋ।

### ਮਾਡਲ ਡਿਪਲੌਇਮੈਂਟ ਤੱਕ ਪਹੁੰਚ ਨਹੀਂ ਹੋ ਰਹੀ

ਜੇ ਏਜੰਟ ਮਾਡਲ-ਸੰਬੰਧੀ ਗਲਤੀਆਂ ਦਿੰਦਾ ਹੈ:

1. ਪੁਸ਼ਟੀ ਕਰੋ ਕਿ ਮਾਡਲ ਡਿਪਲੌਇ ਕੀਤਾ ਗਿਆ ਹੈ: Foundry ਸਾਈਡਬਾਰ → ਪ੍ਰੋਜੈਕਟ ਖੋਲ੍ਹੋ → **ਮਾਡਲ** → ਜਾਂਚੋ ਕਿ `gpt-4.1-mini` (ਜਾਂ ਤੁਹਾਡਾ ਮਾਡਲ) ਇਸ ਸਥਿਤੀ ਵਿੱਚ ਹੈ **Succeeded**.
2. ਪੁਸ਼ਟੀ ਕਰੋ ਕਿ ਡਿਪਲੌਇਮੈਂਟ ਦਾ ਨਾਮ ਮੇਲ ਖਾਂਦਾ ਹੈ: ਤੁਲਨਾ ਕਰੋ `AZURE_AI_MODEL_DEPLOYMENT_NAME` ਵਿੱਚ `.env` (ਜਾਂ `agent.yaml`) ਨਾਲ ਜੋ ਸਾਈਡਬਾਰ ਵਿੱਚ ਅਸਲ ਡਿਪਲੌਇਮੈਂਟ ਨਾਮ ਹੈ।
3. ਜੇ ਡਿਪਲੌਇਮੈਂਟ ਦੀ ਮਿਆਦ ਮੁੱਕ ਗਈ ਹੈ (ਮੁਫ਼ਤ ਟੀਅਰ): ਇੱਥੋਂ ਮੁੜ ਡਿਪਲੌਇ ਕਰੋ [ਮਾਡਲ ਕੈਟਾਲੌਗ](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: ਮਾਡਲ ਕੈਟਾਲੌਗ ਖੋਲ੍ਹੋ**).

---

## Foundry Local ਦੀਆਂ ਸਮੱਸਿਆਵਾਂ (ਰਾਹ B)

### Foundry Local ਸੇਵਾ ਚੱਲ ਨਹੀਂ ਰਹੀ

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| ਲੱਛਣ | ਕਾਰਨ | ਹੱਲ |
|---------|-------|-----|
| ਹੈਲਥ ਜਾਂਚ ਇਹ ਦਿੰਦੀ ਹੈ `503` | ਸੇਵਾ ਸ਼ੁਰੂ ਨਹੀਂ ਕੀਤੀ ਗਈ | `foundry local start` ਜਾਂ ਕਲਿੱਕ ਕਰੋ **ਸ਼ੁਰੂ ਕਰੋ** Foundry Toolkit ਸਾਈਡਬਾਰ ਵਿੱਚ |
| ਹੈਲਥ ਜਾਂਚ ਦਾ ਸਮਾਂ ਸਮਾਪਤ ਹੋ ਜਾਂਦਾ ਹੈ | ਮਾਡਲ ਹਾਲੇ ਲੋਡ ਹੋ ਰਿਹਾ ਹੈ | ਸ਼ੁਰੂ ਕਰਨ ਤੋਂ ਬਾਅਦ 30–60 ਸਕਿੰਟ ਉਡੀਕੋ; ਵੱਡੇ ਮਾਡਲਾਂ ਨੂੰ ਵਧੇਰੇ ਸਮਾਂ ਲੱਗਦਾ ਹੈ |
| `StatusCode: 404` ਚਾਲੂ `/v1/health` | ਗਲਤ ਪੋਰਟ | ਮੂਲ ਪੋਰਟ ਹੈ `5273`. ਜਾਂਚੋ `foundry local status` ਕਿ ਅਸਲ ਪੋਰਟ ਕਿਹੜੀ ਹੈ |
| ਸਰੋਤ ਨਾਕਾਫ਼ੀ ਹਨ | Foundry Local ਨੂੰ ~4 GB ਖਾਲੀ RAM | ਹੋਰ ਐਪਲੀਕੇਸ਼ਨਾਂ ਬੰਦ ਕਰੋ |
| ਮਾਡਲ ਡਾਊਨਲੋਡ ਅਸਫਲ ਹੁੰਦਾ ਹੈ | ਡਿਸਕ ਵਿੱਚ ਥਾਂ ਘੱਟ ਹੈ | ਮਾਡਲ 2–8 GB ਦੇ ਹੁੰਦੇ ਹਨ। ਥਾਂ ਖਾਲੀ ਕਰੋ, ਫਿਰ `foundry model pull <name>` |

### ਮਾਡਲ ਦਾ ਨਾਮ ਮੇਲ ਨਹੀਂ ਖਾਂਦਾ

```powershell
# List downloaded models and their exact aliases
foundry model list
```

ਸੈੱਟ ਕਰੋ `AZURE_AI_MODEL_DEPLOYMENT_NAME` ਵਿੱਚ `.env` ਦਿਖਾਏ ਗਏ ਸਹੀ ਉਪਨਾਮ 'ਤੇ (ਉਦਾਹਰਨ ਲਈ, `phi-4-mini`, ਨਾ ਕਿ `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` ਲੋਕਲ ਰਨ ਦੌਰਾਨ (ਰਾਹ B)

ਲੈਬ ਦਾ `main.py` ਵਰਤਦਾ ਹੈ `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`. Foundry Local ਲਈ ਇਸ ਵੇਰੀਏਬਲ ਦਾ ਲੋਕਲ ਸੇਵਾ ਵੱਲ ਇਸ਼ਾਰਾ ਕਰਨਾ ਲਾਜ਼ਮੀ ਹੈ - **ਇਹ ਨਹੀਂ** `AZURE_AI_PROJECT_ENDPOINT`. ਯਕੀਨੀ ਬਣਾਓ ਕਿ ਤੁਹਾਡੇ `.env` ਵਿੱਚ ਇਹ ਮੌਜੂਦ ਹੈ:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP ਟੂਲ ਹਾਲੇ ਵੀ ਬਾਹਰਲੇ ਐਂਡਪੌਇੰਟ ਨੂੰ ਕਾਲ ਕਰਦਾ ਹੈ (ਰਾਹ B)

ਇਹ ਉਮੀਦ ਮੁਤਾਬਕ ਹੈ। `search_microsoft_learn_for_plan` ਟੂਲ ਸਿੱਖਣ ਦੇ ਸਰੋਤ ਇੱਥੋਂ ਪ੍ਰਾਪਤ ਕਰਦਾ ਹੈ `https://learn.microsoft.com/api/mcp`. **ਸਿਰਫ਼ ਹੁਨਰ-ਨਾਮ ਦੀ ਪੁੱਛਗਿੱਛ** ਨੈੱਟਵਰਕ ਰਾਹੀਂ ਜਾਂਦੀ ਹੈ - ਰੈਜ਼ਿਊਮੇ ਅਤੇ JD ਟੈਕਸਟ ਪੂਰੀ ਤਰ੍ਹਾਂ ਤੁਹਾਡੀ ਡਿਵਾਈਸ 'ਤੇ ਹੀ ਪ੍ਰੋਸੈਸ ਹੁੰਦੇ ਹਨ ਅਤੇ ਕਦੇ ਵੀ ਭੇਜੇ ਨਹੀਂ ਜਾਂਦੇ। ਜੇ ਪੂਰੀ ਤਰ੍ਹਾਂ ਔਫਲਾਈਨ ਕੰਮ ਕਰਨਾ ਲਾਜ਼ਮੀ ਹੈ, ਤਾਂ ਟੂਲ ਵਿੱਚ ਇੱਕ `try/except` ਫਾਲਬੈਕ ਸ਼ਾਮਲ ਕਰੋ ਜੋ ਇੱਕ ਸਥਿਰ `learn.microsoft.com` URL ਵਾਪਸ ਕਰੇ ਜਦੋਂ ਐਂਡਪੌਇੰਟ ਤੱਕ ਪਹੁੰਚ ਨਾ ਹੋ ਸਕੇ।

---

## ਮਦਦ ਪ੍ਰਾਪਤ ਕਰਨਾ

ਜੇ ਉੱਪਰ ਦਿੱਤੇ ਹੱਲ ਅਜ਼ਮਾਉਣ ਤੋਂ ਬਾਅਦ ਵੀ ਸਮੱਸਿਆ ਹੱਲ ਨਾ ਹੋਵੇ:

1. **ਸਰਵਰ ਲੌਗ ਜਾਂਚੋ** - ਜ਼ਿਆਦਾਤਰ ਗਲਤੀਆਂ ਟਰਮੀਨਲ ਵਿੱਚ Python ਸਟੈਕ ਟ੍ਰੇਸ ਦਿੰਦੀਆਂ ਹਨ। ਪੂਰਾ ਟ੍ਰੇਸਬੈਕ ਪੜ੍ਹੋ।
2. **ਗਲਤੀ ਦਾ ਸੁਨੇਹਾ ਖੋਜੋ** - ਗਲਤੀ ਦਾ ਟੈਕਸਟ ਕਾਪੀ ਕਰੋ ਅਤੇ ਇੱਥੇ ਖੋਜੋ [Foundry Agent Service ਲਈ Microsoft Q&A](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **ਸਮੱਸਿਆ ਦਰਜ ਕਰੋ** - ਇੱਥੇ ਸਮੱਸਿਆ ਦਰਜ ਕਰੋ [ਵਰਕਸ਼ਾਪ ਰਿਪੋਜ਼ਟਰੀ](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) ਵਿੱਚ ਇਹ ਜਾਣਕਾਰੀ ਦਿਓ:
   - ਗਲਤੀ ਦਾ ਸੁਨੇਹਾ ਜਾਂ ਸਕ੍ਰੀਨਸ਼ੌਟ
   - ਤੁਹਾਡੇ ਪੈਕੇਜਾਂ ਦੇ ਵਰਜਨ (`pip list | Select-String "agent-framework"`)
   - ਤੁਹਾਡਾ Python ਵਰਜਨ (`python --version`)
   - ਕੀ ਸਮੱਸਿਆ ਲੋਕਲ ਹੈ ਜਾਂ ਡਿਪਲੌਇਮੈਂਟ ਤੋਂ ਬਾਅਦ ਆਈ ਹੈ

---

### ਜਾਂਚ ਬਿੰਦੂ

- [ ] ਤੁਸੀਂ ਜਾਣਦੇ ਹੋ ਕਿ ਕਿਵੇਂ ਜਾਂਚਣਾ ਅਤੇ ਠੀਕ ਕਰਨਾ ਹੈ `.env` ਸੰਰਚਨਾ ਦੀਆਂ ਸਮੱਸਿਆਵਾਂ
- [ ] ਤੁਸੀਂ ਪੁਸ਼ਟੀ ਕਰ ਸਕਦੇ ਹੋ ਕਿ ਪੈਕੇਜ ਵਰਜਨ ਲੋੜੀਂਦੇ ਮੈਟ੍ਰਿਕਸ ਨਾਲ ਮੇਲ ਖਾਂਦੇ ਹਨ
- [ ] ਤੁਸੀਂ ਜਾਣਦੇ ਹੋ ਕਿ ਡਿਪਲੌਇਮੈਂਟ ਦੀਆਂ ਅਸਫਲਤਾਵਾਂ ਲਈ ਕੰਟੇਨਰ ਲੌਗ ਕਿਵੇਂ ਜਾਂਚਣੇ ਹਨ
- [ ] ਤੁਸੀਂ Azure Portal ਵਿੱਚ RBAC ਭੂਮਿਕਾਵਾਂ ਦੀ ਪੁਸ਼ਟੀ ਕਰ ਸਕਦੇ ਹੋ

---

**ਪਿਛਲਾ:** [07 - Playground ਵਿੱਚ ਪੁਸ਼ਟੀ ਕਰੋ](07-verify-in-playground.md) · **ਅਗਲਾ:** [09 - ਸੰਖੇਪ →](09-summary.md) · **ਮੁੱਖ ਪੰਨਾ:** [ਲੈਬ 02 README](../README.md) · [ਵਰਕਸ਼ਾਪ ਦਾ ਮੁੱਖ ਪੰਨਾ](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ਅਸਵੀਕਾਰੋਪਣ**:
ਇਸ ਦਸਤਾਵੇਜ਼ ਦਾ ਅਨੁਵਾਦ ਏਆਈ ਅਨੁਵਾਦ ਸੇਵਾ [Co-op Translator](https://github.com/Azure/co-op-translator) ਦੀ ਵਰਤੋਂ ਕਰਕੇ ਕੀਤਾ ਗਿਆ ਹੈ। ਜਦੋਂ ਕਿ ਅਸੀਂ ਸਹੀਤਾਵਾਂ ਲਈ ਯਤਨਸ਼ੀਲ ਹਾਂ, ਕਿਰਪਾ ਕਰਕੇ ਧਿਆਨ ਰੱਖੋ ਕਿ ਸਵੈਚਾਲਿਤ ਅਨੁਵਾਦਾਂ ਵਿੱਚ ਗਲਤੀਆਂ ਜਾਂ ਅਸਮੱਤਿਆਵਾਂ ਹੋ ਸਕਦੀਆਂ ਹਨ। ਮੂਲ ਦਸਤਾਵੇਜ਼ ਆਪਣੀ ਮੂਲ ਭਾਸ਼ਾ ਵਿੱਚ ਅਧਿਕਾਰਕ ਸਰੋਤ ਮੰਨਿਆ ਜਾਣਾ ਚਾਹੀਦਾ ਹੈ। ਜਰੂਰੀ ਜਾਣਕਾਰੀ ਲਈ, ਪੇਸ਼ੇਵਰ ਮਨੁੱਖੀ ਅਨੁਵਾਦ ਦੀ ਸਿਫ਼ਾਰਸ਼ ਕੀਤੀ ਜਾਂਦੀ ਹੈ। ਅਸੀਂ ਇਸ ਅਨੁਵਾਦ ਦੇ ਉਪਯੋਗ ਤੋਂ ਪੈਦਾ ਹੋਣ ਵਾਲੀਆਂ ਕਿਸੇ ਵੀ ਗਲਤਫਹਿਮੀਆਂ ਜਾਂ ਗਲਤ ਵਿਆਖਿਆਵਾਂ ਲਈ ਜਵਾਬਦੇਹ ਨਹੀਂ ਹਾਂ।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->