# PersonalCareerCopilot - ರೆಸ್ಯೂಮ್ → ಉದ್ಯೋಗ ಹೊಂದಾಣಿಕೆ ಮೌಲ್ಯಮಾಪಕ

ರೆಸ್ಯೂಮ್ ಉದ್ಯೋಗ ವಿವರಣೆಗೆ ಎಷ್ಟು ಹೊಂದಿಕೆಯಾಗುತ್ತದೆ ಎಂಬುದನ್ನು ಮೌಲ್ಯಮಾಪನ ಮಾಡಿ, ನಂತರ ಅಂತರಗಳನ್ನು ತುಂಬಲು ವೈಯಕ್ತಿಕಗೊಳಿಸಿದ ಕಲಿಕಾ ಮಾರ್ಗಸೂಚಿಯನ್ನು ರಚಿಸುವ, ಕಾರ್ಯಪ್ರವಾಹ-ಆದ್ಯತೆಯ ಬಹು-ಏಜೆಂಟ್ ಆ್ಯಪ್.

---

## ಏಜೆಂಟ್‌ಗಳು

| ಏಜೆಂಟ್ | ಪಾತ್ರ | ಉಪಕರಣಗಳು |
|-------|------|-------|
| **ResumeParser** | ರೆಸ್ಯೂಮ್ ಪಠ್ಯದಿಂದ ಕೌಶಲ್ಯಗಳು, ಅನುಭವ ಮತ್ತು ಪ್ರಮಾಣಪತ್ರಗಳನ್ನು ರಚನಾತ್ಮಕ ರೂಪದಲ್ಲಿ ಹೊರತೆಗೆಯುತ್ತದೆ | - |
| **JobDescriptionAgent** | ಅಗತ್ಯವಿರುವ/ಆದ್ಯತೆಯ ಕೌಶಲ್ಯಗಳು, ಅನುಭವ ಮತ್ತು ಪ್ರಮಾಣಪತ್ರಗಳನ್ನು JDಯಿಂದ ಹೊರತೆಗೆಯುತ್ತದೆ | - |
| **MatchingAgent** | ಪ್ರೊಫೈಲ್ ಅನ್ನು ಅಗತ್ಯತೆಗಳೊಂದಿಗೆ ಹೋಲಿಸುತ್ತದೆ → ಹೊಂದಾಣಿಕೆ ಸ್ಕೋರ್ (0-100) + ಹೊಂದಿಕೆಯಾಗಿರುವ/ಕೌಶಲ್ಯಗಳು ಕಾಣೆಯಾಗಿವೆ | - |
| **GapAnalyzer** | Microsoft Learn ಸಂಪನ್ಮೂಲಗಳೊಂದಿಗೆ ವೈಯಕ್ತಿಕಗೊಳಿಸಿದ ಕಲಿಕಾ ಮಾರ್ಗಸೂಚಿಯನ್ನು ರೂಪಿಸುತ್ತದೆ | `search_microsoft_learn_for_plan` (MCP) |

## ಕಾರ್ಯಪ್ರವಾಹ

```mermaid
flowchart LR
    UserInput["User Input: Resume + Job Description"] --> ResumeParser
    ResumeParser -- "parsed resume + JD relay" --> JobDescriptionAgent
    JobDescriptionAgent -- "JD requirements + resume relay" --> MatchingAgent
    MatchingAgent -- "fit report + gaps" --> GapAnalyzerMCP["Gap Analyzer +\nMicrosoft Learn MCP"]
    GapAnalyzerMCP --> FinalOutput["Final Output:\nFit Score + Roadmap"]
```

---

## ತ್ವರಿತ ಪ್ರಾರಂಭ

### 1. ಪರಿಸರವನ್ನು ಸಿದ್ಧಪಡಿಸಿ

ಈ ಫೋಲ್ಡರ್ ಕಾರ್ಯಪ್ರವಾಹ-ಆಧಾರಿತ Lab 02 ಅಸ್ಥಿಪಂಜರದ ಉಲ್ಲೇಖ ಅನುಷ್ಠಾನವಾಗಿದೆ. ಇದರ `main.py` ಅಸ್ತಿತ್ವದಲ್ಲಿರುವ ಪ್ರಾಂಪ್ಟ್ ಬ್ಲಾಕ್‌ಗಳನ್ನು ಬಳಸುತ್ತದೆ, ಜೊತೆಗೆ `WorkflowBuilder` ನಾಲ್ಕು ಏಜೆಂಟ್‌ಗಳನ್ನು ಒಟ್ಟಿಗೆ ಜೋಡಿಸಲು.

```powershell
cd workshop\lab02-multi-agent\PersonalCareerCopilot
python -m venv .venv
.\.venv\Scripts\Activate.ps1          # Windows PowerShell
# source .venv/bin/activate            # macOS / Linux
pip install -r requirements.txt
```

### 2. ರುಜುವಾತುಗಳನ್ನು ಸಂರಚಿಸಿ

ಒಂದು `.env` ಫೈಲ್ ಅನ್ನು ಈ ಫೋಲ್ಡರ್‌ನಲ್ಲಿ ರಚಿಸಿ:

```powershell
copy .env .env.bak 2>$null; echo $null > .env
```

ಸಂಪಾದಿಸಿ `.env`:

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

| ಮೌಲ್ಯ | ಎಲ್ಲಿ ಕಂಡುಹಿಡಿಯುವುದು |
|-------|------------------|
| `FOUNDRY_PROJECT_ENDPOINT` | Foundry Toolkit ಸೈಡ್‌ಬಾರ್ → ನಿಮ್ಮ ಪ್ರಾಜೆಕ್ಟ್ ಮೇಲೆ ರೈಟ್-ಕ್ಲಿಕ್ ಮಾಡಿ → **ಪ್ರಾಜೆಕ್ಟ್ ಎಂಡ್‌ಪಾಯಿಂಟ್ ನಕಲಿಸಿ** |
| `AZURE_AI_MODEL_DEPLOYMENT_NAME` | Foundry ಸೈಡ್‌ಬಾರ್ → ಪ್ರಾಜೆಕ್ಟ್ ವಿಸ್ತರಿಸಿ → **ಮಾದರಿಗಳು + ಎಂಡ್‌ಪಾಯಿಂಟ್‌ಗಳು** → ನಿಯೋಜನೆಯ ಹೆಸರು |

### 3. ಸ್ಥಳೀಯವಾಗಿ ರನ್ ಮಾಡಿ

```powershell
python -m debugpy --listen 127.0.0.1:5679 main.py --port 8088
```

ಅಥವಾ VS Code ಕಾರ್ಯವನ್ನು ಬಳಸಿ: `Ctrl+Shift+P` → **ಕಾರ್ಯಗಳು: ಕಾರ್ಯವನ್ನು ರನ್ ಮಾಡಿ** → **Agent HTTP Server ರನ್ ಮಾಡಿ**.

F5 ಡೀಬಗ್ ಮಾಡಲು, ಇದನ್ನು ಬಳಸಿ **ಸ್ಥಳೀಯ Agent HTTP Server ಡೀಬಗ್ ಮಾಡಿ**.

### 4. Agent Inspector ಮೂಲಕ ಪರೀಕ್ಷಿಸಿ

Agent Inspector ತೆರೆಯಿರಿ: `Ctrl+Shift+P` → **Foundry Toolkit: Agent Inspector ತೆರೆಯಿರಿ**.

ಈ ಪರೀಕ್ಷಾ ಪ್ರಾಂಪ್ಟ್ ಅಂಟಿಸಿ:

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**ನಿರೀಕ್ಷಿತ ಫಲಿತಾಂಶ:** ಹೊಂದಾಣಿಕೆ ಸ್ಕೋರ್ (0-100), ಹೊಂದಿಕೆಯಾಗಿರುವ/ಕೌಶಲ್ಯಗಳು ಕಾಣೆಯಾಗಿವೆ, ಮತ್ತು Microsoft Learn URLಗಳೊಂದಿಗೆ ವೈಯಕ್ತಿಕಗೊಳಿಸಿದ ಕಲಿಕಾ ಮಾರ್ಗಸೂಚಿ.

### 5. Foundryಗೆ ನಿಯೋಜಿಸಿ

`Ctrl+Shift+P` → **Foundry Toolkit: ಹೋಸ್ಟ್ ಮಾಡಿದ ಏಜೆಂಟ್ ಅನ್ನು ನಿಯೋಜಿಸಿ** → ನಿಮ್ಮ ಪ್ರಾಜೆಕ್ಟ್ ಆಯ್ಕೆಮಾಡಿ → ದೃಢೀಕರಿಸಿ.

---

## ಪ್ರಾಜೆಕ್ಟ್ ರಚನೆ

```
PersonalCareerCopilot/
├── .env                ← Your credentials (git-ignored)
├── agent.yaml          ← Hosted agent definition (name, resources, env vars)
├── Dockerfile          ← Container image for Foundry deployment
├── main.py             ← 4-agent workflow (instructions, MCP tool, WorkflowBuilder)
└── requirements.txt    ← Python dependencies
```

## ಪ್ರಮುಖ ಫೈಲ್‌ಗಳು

### `agent.yaml`

Foundry Agent Service ಗಾಗಿ ಹೋಸ್ಟ್ ಮಾಡಿದ ಏಜೆಂಟ್ ಅನ್ನು ವ್ಯಾಖ್ಯಾನಿಸುತ್ತದೆ:
- `kind: hosted` - ನಿರ್ವಹಿತ ಕಂಟೇನರ್ ಆಗಿ ರನ್ ಆಗುತ್ತದೆ
- `protocols` - `responses` ಪ್ರೋಟೋಕಾಲ್ ಅನ್ನು ಬಳಸಿಕೊಂಡು `version: 2.0.0`ಯನ್ನು ಬಹಿರಂಗಪಡಿಸುತ್ತದೆ, `/responses` HTTP ಎಂಡ್‌ಪಾಯಿಂಟ್ ಅನ್ನು
- `environment_variables` - `AZURE_AI_MODEL_DEPLOYMENT_NAME` ಇಲ್ಲಿ ಘೋಷಿಸಲಾಗಿದೆ; `FOUNDRY_PROJECT_ENDPOINT` ನಿಯೋಜನೆಯ ಸಮಯದಲ್ಲಿ ಸ್ವಯಂಚಾಲಿತವಾಗಿ ಸೇರಿಸಲಾಗುತ್ತದೆ

### `main.py`

ಇವುಗಳನ್ನು ಒಳಗೊಂಡಿದೆ:
- **ಏಜೆಂಟ್ ಸೂಚನೆಗಳು** - ನಾಲ್ಕು `*_INSTRUCTIONS` ಸ್ಥಿರಾಂಕಗಳು, ಪ್ರತಿ ಏಜೆಂಟ್‌ಗೆ ಒಂದರಂತೆ
- **MCP ಉಪಕರಣ** - `search_microsoft_learn_for_plan()` ಕರೆಗಳು `https://learn.microsoft.com/api/mcp` Streamable HTTP ಮೂಲಕ
- **ಏಜೆಂಟ್ ರಚನೆ** - ನಾಲ್ಕು `Agent()` + `AgentExecutor()` ಒಂದೇ `FoundryChatClient`
- **ಕಾರ್ಯಪ್ರವಾಹ ಗ್ರಾಫ್** - `WorkflowBuilder` ಏಜೆಂಟ್‌ಗಳನ್ನು ಅನುಕ್ರಮ ಪೈಪ್‌ಲೈನ್ ಆಗಿ ಜೋಡಿಸುತ್ತದೆ: ResumeParser → JD Agent → MatchingAgent → GapAnalyzer
- **ಸರ್ವರ್ ಪ್ರಾರಂಭ** - `ResponsesHostServer` 8088 ಪೋರ್ಟ್‌ನಲ್ಲಿ ರನ್ ಆಗುತ್ತದೆ

### `requirements.txt`

| ಪ್ಯಾಕೇಜ್ | ಉದ್ದೇಶ |
|---------|----------|
| `agent-framework-foundry` | ಮುಖ್ಯ ರನ್‌ಟೈಮ್: `Agent`, `AgentExecutor`, `WorkflowBuilder`, `@tool`, `FoundryChatClient` |
| `agent-framework-foundry-hosting` | `ResponsesHostServer` + Foundry ಹೋಸ್ಟಿಂಗ್ ಏಕೀಕರಣ |
| `mcp<2,>=1.24.0` | GapAnalyzer ಗಾಗಿ MCP ಕ್ಲೈಂಟ್ (`streamable_http_client`) |
| `debugpy` | Python ಡೀಬಗಿಂಗ್ (VS Codeನಲ್ಲಿ F5) |

---

## ದೋಷನಿವಾರಣೆ

| ಸಮಸ್ಯೆ | ಪರಿಹಾರ |
|-------|-----|
| `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` ಅಥವಾ `KeyError: 'AZURE_AI_MODEL_DEPLOYMENT_NAME'` | ರಚಿಸಿ `.env` ಎರಡನ್ನೂ ಹೊಂದಿರುವ `FOUNDRY_PROJECT_ENDPOINT` ಮತ್ತು `AZURE_AI_MODEL_DEPLOYMENT_NAME` ಹೊಂದಿಸಿ |
| `ModuleNotFoundError: No module named 'agent_framework'` | venv ಸಕ್ರಿಯಗೊಳಿಸಿ ಮತ್ತು ರನ್ ಮಾಡಿ `pip install -r requirements.txt` |
| ಔಟ್‌ಪುಟ್‌ನಲ್ಲಿ Microsoft Learn URLಗಳಿಲ್ಲ | ಇದಕ್ಕೆ ಇಂಟರ್ನೆಟ್ ಸಂಪರ್ಕವನ್ನು ಪರಿಶೀಲಿಸಿ `https://learn.microsoft.com/api/mcp` |
| ಕೇವಲ 1 ಅಂತರ ಕಾರ್ಡ್ (ಮೊಟಕುಗೊಂಡಿದೆ) | ಪರಿಶೀಲಿಸಿ `GAP_ANALYZER_INSTRUCTIONS` ಇದನ್ನು ಒಳಗೊಂಡಿದೆ `CRITICAL:` ಬ್ಲಾಕ್ |
| 8088 ಪೋರ್ಟ್ ಬಳಕೆಯಲ್ಲಿದೆ | ಇತರ ಸರ್ವರ್‌ಗಳನ್ನು ನಿಲ್ಲಿಸಿ: `netstat -ano \| findstr :8088` |

ವಿವರವಾದ ದೋಷನಿವಾರಣೆಗಾಗಿ, ಇದನ್ನು ನೋಡಿ [Module 8 - ದೋಷನಿವಾರಣೆ](../docs/08-troubleshooting.md).

---

**ಸಂಪೂರ್ಣ ಮಾರ್ಗದರ್ಶಿ:** [Lab 02 ದಸ್ತಾವೇಜುಗಳು](../docs/README.md) · **ಹಿಂದಿರುಗಿ:** [Lab 02 READMEಗೆ](../README.md) · [ಕಾರ್ಯಾಗಾರದ ಮುಖಪುಟ](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ಅಸ್ವೀಕಾರ**:
ಈ ದಸ್ತಾವೇಜು AI ಅನುವಾದ ಸೇವೆ [Co-op Translator](https://github.com/Azure/co-op-translator) ಬಳಸಿ ಅನುವಾದಿಸಲಾಗಿದೆ. ನಾವು ನಿಖರತೆಯನ್ನು ಸಾಧಿಸಲು ಪ್ರಯತ್ನಿಸುತ್ತಿದ್ದರೂ, ದಯವಿಟ್ಟು ಗಮನಿಸಿ, ಸ್ವಯಂಚಾಲಿತ ಅನುವಾದಗಳಲ್ಲಿ ದೋಷಗಳು ಅಥವಾ ಅಸಡ್ಡೆಗಳು ಇರಬಹುದು. ಮೂಲ ಭಾಷೆಯಲ್ಲಿರುವ ಮೂಲ ದಸ್ತಾವೇಜು ಪ್ರಾಮಾಣಿಕ ಮೂಲವೆಂದು ಪರಿಗಣಿಸಬೇಕು. ಪ್ರಮುಖ ಮಾಹಿತಿಗಾಗಿ, ವೃತ್ತಿಪರ ಮಾನವ ಅನುವಾದವನ್ನು ಶಿಫಾರಸು ಮಾಡಲಾಗುತ್ತದೆ. ಈ ಅನುವಾದವನ್ನು ಬಳಸುವ ಮೂಲಕ ಉಂಟಾಗುವ ಯಾವುದೇ ತಪ್ಪು ಅರ್ಥಗಳ ಅಥವಾ ತಪ್ಪು ವ್ಯಾಖ್ಯಾನಗಳ ಬಗ್ಗೆ ನಾವು ಹೊಣೆಗಾರರಲ್ಲ.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->