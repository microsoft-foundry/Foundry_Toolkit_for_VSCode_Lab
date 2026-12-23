# ಮಾಡ್ಯೂಲ್ 2 - ಬಹು-ಏಜೆಂಟ್ ಪ್ರಾಜೆಕ್ಟ್‌ನ ಮೂಲ ರಚನೆ ಸಿದ್ಧಪಡಿಸಿ

⏱️ ~5 ನಿಮಿಷ

ಈ ಮಾಡ್ಯೂಲ್‌ನಲ್ಲಿ, ನೀವು [Foundry Toolkit for VS Code](https://aka.ms/foundrytk) ಬಳಸಿ **ಬಹು-ಏಜೆಂಟ್ ಪ್ರಾಜೆಕ್ಟ್‌ನ ಮೂಲ ರಚನೆಯನ್ನು ಸಿದ್ಧಪಡಿಸುತ್ತೀರಿ**. ವಿಝಾರ್ಡ್ ರಚಿಸುತ್ತದೆ `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`ಮತ್ತು VS Code ಡೀಬಗ್ ಸಂರಚನೆಯನ್ನು ಸಿದ್ಧಪಡಿಸುತ್ತದೆ - ಇದರಿಂದ ಮಾಡ್ಯೂಲ್ 3ರಲ್ಲಿ 4-ಏಜೆಂಟ್ ವರ್ಕ್‌ಫ್ಲೋವನ್ನು ಜೋಡಿಸುವತ್ತ ನೀವು ಗಮನಹರಿಸಬಹುದು.

> **ಪ್ರಮುಖ ಪರಿಕಲ್ಪನೆ:** ಒಂದು ಏಜೆಂಟ್ ಹೊಂದಿರುವ, ಕಾರ್ಯನಿರ್ವಹಿಸುವ ಮೂಲ ಮಾದರಿಯೇ ಈ ಮೂಲ ರಚನೆ. ಸ್ಥಾನಪಲ್ಲಟದ ಲಾಜಿಕ್ ಅನ್ನು ನೀವು `WorkflowBuilder` ಮಾಡ್ಯೂಲ್ 3ರ ಗ್ರಾಫ್‌ನಿಂದ ಬದಲಿಸುತ್ತೀರಿ. ಆರಂಭದಿಂದಲೇ ಬಾಯ್ಲರ್‌ಪ್ಲೇಟ್ ಕೋಡ್ ಬರೆಯಬೇಕಾಗಿಲ್ಲ.

> **ಉಲ್ಲೇಖ ಅನುಷ್ಠಾನ:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) ಸಂಪೂರ್ಣವಾಗಿ ಕಾರ್ಯನಿರ್ವಹಿಸುವ ಉದಾಹರಣೆಯಾಗಿದೆ. ಕೆಲಸ ಮುಂದುವರಿಸುತ್ತಾ ನಿಮ್ಮ ಕೆಲಸದೊಂದಿಗೆ ಹೋಲಿಸಲು ಇದನ್ನು ಬಳಸಿ.

### ಮೂಲ ರಚನೆ ಸಿದ್ಧಪಡಿಸುವ ವಿಝಾರ್ಡ್‌ನ ಹಂತಗಳು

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

## ಹಂತ 1: Create Hosted Agent ವಿಝಾರ್ಡ್ ತೆರೆಯಿರಿ

1. ಒತ್ತಿರಿ `Ctrl+Shift+P` ತೆರೆಯಲು **Command Palette**.
2. ಹೀಗೆ ಟೈಪ್ ಮಾಡಿ: **Foundry Toolkit: Create new Hosted Agent** ಮತ್ತು ಅದನ್ನು ಆಯ್ಕೆಮಾಡಿ.
3. ವಿಝಾರ್ಡ್ ತೆರೆಯುವಾಗ **Agent Details** ಟ್ಯಾಬ್ ಕಾಣಿಸುತ್ತದೆ.

> **ಪರ್ಯಾಯ ವಿಧಾನ:** ಕ್ಲಿಕ್ ಮಾಡಿ **Foundry Toolkit** Activity Bar‌ನಲ್ಲಿರುವ ಐಕಾನ್ → ಪಕ್ಕದಲ್ಲಿರುವ ಐಕಾನ್ ಕ್ಲಿಕ್ ಮಾಡಿ **+** ಐಕಾನ್ **Hosted Agents** → **Create New Hosted Agent**.

---

## ಹಂತ 2: ಸೆಟ್ಟಿಂಗ್‌ಗಳನ್ನು ಆಯ್ಕೆಮಾಡಿ

![ಮಾದರಿಯಿಂದ Hosted Agent ರಚಿಸಿ - Workflows ಟೆಂಪ್ಲೇಟ್ ಆಯ್ಕೆಮಾಡಿರುವ Agent Details ಟ್ಯಾಬ್](../../../../../translated_images/kn/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. ಎಡಭಾಗದ ನ್ಯಾವಿಗೇಶನ್‌ನಲ್ಲಿರುವ/ಆಯ್ಕೆಗಳ ವಿಭಾಗದಲ್ಲಿ ಈ ಕೆಳಗಿನವುಗಳನ್ನು ಆಯ್ಕೆಮಾಡಿ:

| ಮೆನು | ಆಯ್ಕೆ | ಟಿಪ್ಪಣಿಗಳು |
|--------|-----------|-------|
| **ಭಾಷೆ** | Python | C# (.NET) ಇವುಗಳಿಗೂ ಬೆಂಬಲವಿದೆ |
| **ಫ್ರೇಮ್‌ವರ್ಕ್** | Agent Framework | ಒದಗಿಸುತ್ತದೆ `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **API ಪ್ರಕಾರ** | Response API | `POST /responses` - ಪ್ಲಾಟ್‌ಫಾರ್ಮ್ ನಿರ್ವಹಿಸುವ ಇತಿಹಾಸ, ಸ್ಟ್ರೀಮಿಂಗ್ ಬೆಂಬಲ |
| **ಟೆಂಪ್ಲೇಟ್** | **Workflows** | ಅನೇಕ ಏಜೆಂಟ್‌ಗಳ ಮೂಲಕ ಕ್ರಮವಾಗಿ ವಿನಂತಿಗಳನ್ನು ಸಂಸ್ಕರಿಸುತ್ತದೆ |

2. ಆಯ್ಕೆ ಮಾಡಿದ ನಂತರ, ಕ್ಲಿಕ್ ಮಾಡಿ **ಮುಂದೆ**

![ಮಾದರಿಯಿಂದ Hosted Agent ರಚಿಸಿ - ಫೋಲ್ಡರ್ ಹೆಸರಾಗಿ PersonalCareerCopilot ತೋರಿಸಿರುವ Create ಟ್ಯಾಬ್](../../../../../translated_images/kn/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. ಮುಂದಿನ ವಿಂಡೋದಲ್ಲಿ, ಈ ಕೆಳಗಿನವುಗಳನ್ನು ಆಯ್ಕೆಮಾಡಿ:

| ಮೆನು | ಆಯ್ಕೆ | ಟಿಪ್ಪಣಿಗಳು |
|--------|-----------|-------|
| **ವರ್ಕ್‌ಸ್ಪೇಸ್ ಫೋಲ್ಡರ್** | ಗುರಿ ಫೋಲ್ಡರ್‌ಗೆ ಬ್ರೌಸ್ ಮಾಡಿ | ಉದಾ., `workshop/lab02-multi-agent/` ಈ ರೆಪೊದಲ್ಲಿ |
| **ಏಜೆಂಟ್ ಹೆಸರು** | `PersonalCareerCopilot` | ಇದೇ ಪ್ರಾಜೆಕ್ಟ್ ಡೈರೆಕ್ಟರಿಯ ಹೆಸರಾಗುತ್ತದೆ |
| **ಮಾದರಿ ನಿಯೋಜನೆ** | ನೀವು ನಿಯೋಜಿಸಿರುವ ಮಾದರಿಯನ್ನು ಆಯ್ಕೆಮಾಡಿ | ಉದಾ., `gpt-4.1-mini` Lab 01ರಿಂದ |

4. ಕ್ಲಿಕ್ ಮಾಡಿ **ರಚಿಸಿ** ಪ್ರಾಜೆಕ್ಟ್‌ನ ಮೂಲ ರಚನೆ ಸಿದ್ಧಪಡಿಸಲು. VS Code ಫೈಲ್‌ಗಳನ್ನು ರಚಿಸಿ ಫೋಲ್ಡರ್ ತೆರೆಯುತ್ತದೆ.

> **ಸಲಹೆ:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) ಬಹು-ಏಜೆಂಟ್ ಅಭಿವೃದ್ಧಿಗೆ ವೇಗ ಮತ್ತು ಗುಣಮಟ್ಟದ ಉತ್ತಮ ಸಮತೋಲನ ಒದಗಿಸುತ್ತದೆ.

---

## ಹಂತ 3: ರಚಿಸಿದ ಪ್ರಾಜೆಕ್ಟ್ ಪರಿಶೀಲಿಸಿ

ಮೂಲ ರಚನೆ ಸಿದ್ಧವಾದ ನಂತರ, Explorer‌ನಲ್ಲಿ ಈ ಫೈಲ್‌ಗಳು ಕಾಣಿಸುತ್ತಿವೆಯೇ ಎಂದು ಪರಿಶೀಲಿಸಿ (`Ctrl+Shift+E`):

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

> **ಮುಖ್ಯ:** ಈ ಮೂಲ ರಚನೆಯ ಫೋಲ್ಡರ್ ಅನ್ನು ನೇರವಾಗಿ VS Code‌ನಲ್ಲಿ ತೆರೆಯಿರಿ; ಆಗ `.vscode/launch.json` ಮತ್ತು `tasks.json` F5 ಡೀಬಗ್ ಮಾಡುವಾಗ ಸರಿಯಾಗಿ ಅನ್ವಯಿಸುತ್ತವೆ.

### ಪ್ರಮುಖ ಫೈಲ್‌ಗಳ ವಿವರಣೆ

| ಫೈಲ್ | ಉದ್ದೇಶ |
|------|---------|
| `agent.yaml` | ಘೋಷಿಸುತ್ತದೆ `kind: hosted`, env vars ಅನ್ನು ಮ್ಯಾಪ್ ಮಾಡುತ್ತದೆ, ಮತ್ತು `/responses` ಪ್ರೋಟೋಕಾಲ್ ಅನ್ನು ವ್ಯಾಖ್ಯಾನಿಸುತ್ತದೆ |
| `main.py` | ಮೂಲ ಮಾದರಿ: ಒಂದು `FoundryChatClient` → `Agent` → `ResponsesHostServer`. ಮಾಡ್ಯೂಲ್ 3ರಲ್ಲಿ ಇದನ್ನು 4 ಏಜೆಂಟ್‌ಗಳು + `WorkflowBuilder` ನಿಂದ ಬದಲಿಸುತ್ತೀರಿ |
| `Dockerfile` | `python:3.12-slim`, ಸ್ಥಾಪಿಸುತ್ತದೆ `requirements.txt`, 8088 ಪೋರ್ಟ್ ಅನ್ನು ಬಹಿರಂಗಪಡಿಸುತ್ತದೆ, ರನ್ ಮಾಡುತ್ತದೆ `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **ಉಲ್ಲೇಖ:** ನೋಡಿ [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) ಮತ್ತು [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) ರಚಿಸಿದ ಸಂಪೂರ್ಣ ವಿಷಯಕ್ಕಾಗಿ.

---

### ✅ ಪರಿಶೀಲನಾ ಹಂತ

- [ ] ವಿಝಾರ್ಡ್ ಮೂಲಕ ಮೂಲ ರಚನೆ ಸಿದ್ಧವಾಗಿದೆ - Explorer‌ನಲ್ಲಿ ಹೊಸ ಪ್ರಾಜೆಕ್ಟ್ ಫೋಲ್ಡರ್ ಕಾಣಿಸುತ್ತದೆ
- [ ] ನಿರೀಕ್ಷಿತ ಎಲ್ಲಾ ಫೈಲ್‌ಗಳು ಇವೆ: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` ತೋರಿಸುತ್ತದೆ `kind: hosted` ಮತ್ತು `protocol: responses`
- [ ] `main.py` ಆಮದು ಮಾಡುತ್ತದೆ `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] ಮೂಲ ರಚಿಸಿದ ಫೋಲ್ಡರ್ VS Code ವರ್ಕ್‌ಸ್ಪೇಸ್‌ನ ರೂಟ್ ಆಗಿ ತೆರೆಯಲಾಗಿದೆ
- [ ] ನಿಮಗೆ ಅರ್ಥವಾಗಿದೆ `main.py` ಮೂಲ ಮಾದರಿಯಾಗಿದೆ - `WorkflowBuilder` ಮಾಡ್ಯೂಲ್ 3ರಲ್ಲಿ ಸೇರಿಸಲಾಗುತ್ತದೆ

---

**ಹಿಂದಿನದು:** [01 - ಬಹು-ಏಜೆಂಟ್ ಆರ್ಕಿಟೆಕ್ಚರ್ ಅರ್ಥಮಾಡಿಕೊಳ್ಳಿ](01-understand-multi-agent.md) · **ಮುಂದಿನದು:** [03 - ಏಜೆಂಟ್‌ಗಳು ಮತ್ತು ಪರಿಸರವನ್ನು ಸಂರಚಿಸಿ →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ಅಸ್ವೀಕಾರ**:
ಈ ದಸ್ತಾವೇಜು AI ಅನುವಾದ ಸೇವೆ [Co-op Translator](https://github.com/Azure/co-op-translator) ಬಳಸಿ ಅನುವಾದಿಸಲಾಗಿದೆ. ನಾವು ನಿಖರತೆಯನ್ನು ಸಾಧಿಸಲು ಪ್ರಯತ್ನಿಸುತ್ತಿದ್ದರೂ, ದಯವಿಟ್ಟು ಗಮನಿಸಿ, ಸ್ವಯಂಚಾಲಿತ ಅನುವಾದಗಳಲ್ಲಿ ದೋಷಗಳು ಅಥವಾ ಅಸಡ್ಡೆಗಳು ಇರಬಹುದು. ಮೂಲ ಭಾಷೆಯಲ್ಲಿರುವ ಮೂಲ ದಸ್ತಾವೇಜು ಪ್ರಾಮಾಣಿಕ ಮೂಲವೆಂದು ಪರಿಗಣಿಸಬೇಕು. ಪ್ರಮುಖ ಮಾಹಿತಿಗಾಗಿ, ವೃತ್ತಿಪರ ಮಾನವ ಅನುವಾದವನ್ನು ಶಿಫಾರಸು ಮಾಡಲಾಗುತ್ತದೆ. ಈ ಅನುವಾದವನ್ನು ಬಳಸುವ ಮೂಲಕ ಉಂಟಾಗುವ ಯಾವುದೇ ತಪ್ಪು ಅರ್ಥಗಳ ಅಥವಾ ತಪ್ಪು ವ್ಯಾಖ್ಯಾನಗಳ ಬಗ್ಗೆ ನಾವು ಹೊಣೆಗಾರರಲ್ಲ.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->