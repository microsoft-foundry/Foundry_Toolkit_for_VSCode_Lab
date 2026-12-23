# ಮಾಡ್ಯೂಲ್ 2 - ಹೊಸ ಹೋಸ್ಟ್ ಮಾಡಿದ ಏಜೆಂಟ್ ರಚಿಸಿ

⏱️ ~5 ನಿಮಿಷ

ಈ ಮಾಡ್ಯೂಲ್‌ನಲ್ಲಿ, ನೀವು Foundry Toolkit ಬಳಸಿ **ಹೋಸ್ಟ್ ಮಾಡಿದ ಏಜೆಂಟ್ ಪ್ರಾಜೆಕ್ಟ್‌ನ ಮೂಲ ರಚನೆಯನ್ನು ಸೃಷ್ಟಿಸುತ್ತೀರಿ**. ಸ್ಕಾಫೋಲ್ಡ್ ಸಂಪೂರ್ಣ ಪ್ರಾಜೆಕ್ಟ್ ರಚನೆಯನ್ನು ಸೃಷ್ಟಿಸುತ್ತದೆ - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, ಮತ್ತು VS Code ಡೀಬಗ್ ಸಂರಚನೆಯನ್ನು ಸಹ - ಇದರಿಂದ ನೀವು ಏಜೆಂಟ್‌ನ ನಡವಳಿಕೆಯನ್ನು ಕಸ್ಟಮೈಸ್ ಮಾಡುವುದರ ಮೇಲೆ ಗಮನಹರಿಸಬಹುದು.

> **ಪ್ರಮುಖ ಪರಿಕಲ್ಪನೆ:** ಈ `agent/` ಪ್ರಯೋಗದಲ್ಲಿರುವ ಫೋಲ್ಡರ್ Foundry Toolkit ಏನನ್ನು ರಚಿಸುತ್ತದೆ ಎಂಬುದಕ್ಕೆ ಉದಾಹರಣೆಯಾಗಿದೆ. ನೀವು ಈ ಫೈಲ್‌ಗಳನ್ನು ಶೂನ್ಯದಿಂದ ಬರೆಯುವುದಿಲ್ಲ.

### ಸ್ಕಾಫೋಲ್ಡ್ ವಿಝಾರ್ಡ್ ಪ್ರಕ್ರಿಯೆ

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

## ಹಂತ 1: Create Hosted Agent ವಿಝಾರ್ಡ್ ತೆರೆಯಿರಿ

1. ಒತ್ತಿರಿ `Ctrl+Shift+P` ತೆರೆಯಲು **ಕಮಾಂಡ್ ಪ್ಯಾಲೆಟ್**.
2. ಟೈಪ್ ಮಾಡಿ: **Foundry Toolkit: Create new Hosted Agent** ಮತ್ತು ಅದನ್ನು ಆಯ್ಕೆಮಾಡಿ.

> **ಪರ್ಯಾಯ: Foundry Portal ಮೂಲಕ ರಚಿಸಿ**
> ಬ್ರೌಸರ್ ಬಳಸಲು ಬಯಸಿದರೆ, ಇಲ್ಲಿ ನಿಮ್ಮ ಪ್ರಾಜೆಕ್ಟ್ ಅನ್ನು ರಚಿಸಬಹುದು [https://ai.azure.com](https://ai.azure.com). ಪ್ರಾಜೆಕ್ಟ್ ಸಿದ್ಧವಾದ ನಂತರ, VS Code ಗೆ ಹಿಂತಿರುಗಿ ಮತ್ತು **Foundry Toolkit** ಸೈಡ್‌ಬಾರ್ ಬಳಸಿ ಅದಕ್ಕೆ ಸಂಪರ್ಕಪಡಿಸಿ.

> **ಪರ್ಯಾಯ:** Foundry Toolkit ಸೈಡ್‌ಬಾರ್‌ನಲ್ಲಿ, ನಿಮ್ಮ ಪ್ರಾಜೆಕ್ಟ್‌ನ ಅಡಿಯಲ್ಲಿ ಇರುವ **Agents** ಮೇಲೆ ಕರ್ಸರ್ ಇರಿಸಿ, **+** ಐಕಾನ್ ಕ್ಲಿಕ್ ಮಾಡಿ, ನಂತರ **Create in Code With Template ಆಯ್ಕೆಮಾಡಿ**.

## ಹಂತ 2: ಸೆಟ್ಟಿಂಗ್‌ಗಳನ್ನು ಆಯ್ಕೆಮಾಡಿ

![Create Hosted Agent ನಿಂದ Sample ರಚಿಸಿ - Language, Framework, Protocol ಮತ್ತು Template ಫಿಲ್ಟರ್‌ಗಳನ್ನು ತೋರಿಸುವ Agent Details ಟ್ಯಾಬ್](../../../../../translated_images/kn/02-hosted-agents-sample.0aabd1638936c591.webp)

1. ಎಡ ನ್ಯಾವಿಗೇಶನ್‌ನಲ್ಲಿರುವ/ಆಯ್ಕೆಗಳ ವಿಭಾಗದಲ್ಲಿ ಈ ಕೆಳಗಿನವುಗಳನ್ನು ಆಯ್ಕೆಮಾಡಿ:

| ಮೆನು | ಆಯ್ಕೆ | ಟಿಪ್ಪಣಿಗಳು |
|--------|-----------|-------|
| **ಭಾಷೆ** | Python | C# ಇದೂ ಬೆಂಬಲಿತವಾಗಿದೆ |
| **ಫ್ರೇಮ್‌ವರ್ಕ್** | Agent Framework | Agent Framework SDK ಬಳಸುವ ಸರಳ ಆರಂಭಿಕ ಆಯ್ಕೆ |
| **API ಪ್ರಕಾರ** | Response API | `POST /responses` - ಸಂವಾದಾತ್ಮಕ, ಇತಿಹಾಸವನ್ನು ಪ್ಲಾಟ್‌ಫಾರ್ಮ್ ನಿರ್ವಹಿಸುತ್ತದೆ |
| **ಟೆಂಪ್ಲೇಟ್** | Basic | Agent Framework SDK ಬಳಸುವ ಸರಳ ಆರಂಭಿಕ ಆಯ್ಕೆ |

2. ಆಯ್ಕೆ ಮಾಡಿದ ನಂತರ, ಕ್ಲಿಕ್ ಮಾಡಿ **ಮುಂದೆ**

![Create Hosted Agent - Workspace Folder, Folder Name ಮತ್ತು Environment Setup ಆಯ್ಕೆಗಳನ್ನು ತೋರಿಸುವ Create ಟ್ಯಾಬ್](../../../../../translated_images/kn/02-create-hosted-agents.9f10b6a566df3053.webp)

3. ಮುಂದಿನ ವಿಂಡೋದಲ್ಲಿ, ಈ ಕೆಳಗಿನವುಗಳನ್ನು ಆಯ್ಕೆಮಾಡಿ:

| ಮೆನು | ಆಯ್ಕೆ | ಟಿಪ್ಪಣಿಗಳು |
|--------|-----------|-------|
| **ಕಾರ್ಯಕ್ಷೇತ್ರದ ಫೋಲ್ಡರ್** | ಗುರಿ ಫೋಲ್ಡರ್ ಆಯ್ಕೆಮಾಡಿ | ಉದಾ., `/workspace/Foundry_Toolkit_for_VSCode_Lab/` ಅಥವಾ ಈ ರೆಪೊದಲ್ಲಿನ ಉಪಫೋಲ್ಡರ್ |
| **ಏಜೆಂಟ್ ಹೆಸರು** | ಹೆಸರನ್ನು ನಮೂದಿಸಿ | ಉದಾ., `executive-summary-agent` |
| **ಪರಿಸರ ಸೆಟಪ್** | ಸದ್ಯಕ್ಕೆ ಸೆಟಪ್ ಅನ್ನು ಬಿಟ್ಟುಬಿಡಿ |  |

ಕ್ಲಿಕ್ ಮಾಡಿ **ರಚಿಸಿ** ನಮ್ಮ ಏಜೆಂಟ್ ಅನ್ನು ರಚಿಸಲು. ಹೋಸ್ಟ್ ಮಾಡಿದ ಏಜೆಂಟ್‌ನ ಹೆಸರಿನೊಂದಿಗೆ ಹೊಸ ಫೋಲ್ಡರ್ ರಚನೆಯಾಗುತ್ತದೆ.

## ಹಂತ 3: ರಚಿಸಲಾದ ಪ್ರಾಜೆಕ್ಟ್ ಪರಿಶೀಲಿಸಿ

ಸ್ಕಾಫೋಲ್ಡಿಂಗ್ ಪೂರ್ಣಗೊಂಡ ನಂತರ, Explorer ನಲ್ಲಿ ಈ ಫೈಲ್‌ಗಳು ಕಾಣಿಸುತ್ತಿವೆಯೇ ಎಂದು ಪರಿಶೀಲಿಸಿ (`Ctrl+Shift+E`):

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

### ಪ್ರಮುಖ ಫೈಲ್‌ಗಳ ವಿವರಣೆ

| ಫೈಲ್ | ಉದ್ದೇಶ |
|------|---------|
| `agent.yaml` | ಏಜೆಂಟ್ ಅನ್ನು ಹೀಗೆ ಘೋಷಿಸುತ್ತದೆ `kind: hosted`, ಪರಿಸರ ವೇರಿಯೇಬಲ್‌ಗಳನ್ನು ಮ್ಯಾಪ್ ಮಾಡುತ್ತದೆ, `/responses` ಪ್ರೋಟೋಕಾಲ್ ಅನ್ನು ವ್ಯಾಖ್ಯಾನಿಸುತ್ತದೆ |
| `main.py` | ಒಂದು `FoundryChatClient` ರಚಿಸಿ → ಅದನ್ನು `Agent` ಸೂಚನೆಗಳೊಂದಿಗೆ ಸುತ್ತುವರಿದು → ಇದರ ಮೂಲಕ ಒದಗಿಸುತ್ತದೆ `ResponsesHostServer` ಪೋರ್ಟ್ 8088 ನಲ್ಲಿ |
| `Dockerfile` | ಬಳಸುತ್ತದೆ `python:3.12-slim`, ಅವಲಂಬನೆಗಳನ್ನು ಸ್ಥಾಪಿಸುತ್ತದೆ, ಪೋರ್ಟ್ 8088 ಅನ್ನು ಬಹಿರಂಗಪಡಿಸುತ್ತದೆ, ಮತ್ತು ಚಲಾಯಿಸುತ್ತದೆ `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **ಮುಖ್ಯ:** ಸ್ಕಾಫೋಲ್ಡ್ ಮಾಡಿದ ಏಜೆಂಟ್ ಫೋಲ್ಡರ್ ಅನ್ನು ನೇರವಾಗಿ VS Code ನಲ್ಲಿ ತೆರೆಯಿರಿ (ಆ `agent/` ಫೋಲ್ಡರ್‌ನನ್ನೇ) ಇದರಿಂದ `.vscode/launch.json` ಮತ್ತು `tasks.json` F5 ಡೀಬಗ್ ಮಾಡಲು ಸರಿಯಾಗಿ ಕೆಲಸ ಮಾಡುತ್ತವೆ.

---

### ✅ ಪರಿಶೀಲನಾ ಹಂತ

- [ ] ನಿರೀಕ್ಷಿತ ಎಲ್ಲ ಫೈಲ್‌ಗಳೊಂದಿಗೆ ಸ್ಕಾಫೋಲ್ಡ್ ಮಾಡಿದ ಪ್ರಾಜೆಕ್ಟ್ ರಚಿಸಲಾಗಿದೆ
- [ ] `agent.yaml` ತೋರಿಸುತ್ತದೆ `kind: hosted` ಮತ್ತು `protocol: responses`
- [ ] `main.py` ಇಂಪೋರ್ಟ್‌ಗಳನ್ನು `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] ಏಜೆಂಟ್ ಫೋಲ್ಡರ್ VS Code ನಲ್ಲಿ ಕಾರ್ಯಕ್ಷೇತ್ರದ ಮೂಲವಾಗಿ ತೆರೆಯಲಾಗಿದೆ

---

**ಹಿಂದಿನದು:** [01 - ಸೆಟಪ್](01-setup.md) · **ಮುಂದೆ:** [03 - ಕಾನ್ಫಿಗರ್ ಮಾಡಿ ಮತ್ತು ಕೋಡ್ ಬರೆಯಿರಿ →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ಅಸ್ವೀಕಾರ**:
ಈ ದಸ್ತಾವೇಜು AI ಅನುವಾದ ಸೇವೆ [Co-op Translator](https://github.com/Azure/co-op-translator) ಬಳಸಿ ಅನುವಾದಿಸಲಾಗಿದೆ. ನಾವು ನಿಖರತೆಯನ್ನು ಸಾಧಿಸಲು ಪ್ರಯತ್ನಿಸುತ್ತಿದ್ದರೂ, ದಯವಿಟ್ಟು ಗಮನಿಸಿ, ಸ್ವಯಂಚಾಲಿತ ಅನುವಾದಗಳಲ್ಲಿ ದೋಷಗಳು ಅಥವಾ ಅಸಡ್ಡೆಗಳು ಇರಬಹುದು. ಮೂಲ ಭಾಷೆಯಲ್ಲಿರುವ ಮೂಲ ದಸ್ತಾವೇಜು ಪ್ರಾಮಾಣಿಕ ಮೂಲವೆಂದು ಪರಿಗಣಿಸಬೇಕು. ಪ್ರಮುಖ ಮಾಹಿತಿಗಾಗಿ, ವೃತ್ತಿಪರ ಮಾನವ ಅನುವಾದವನ್ನು ಶಿಫಾರಸು ಮಾಡಲಾಗುತ್ತದೆ. ಈ ಅನುವಾದವನ್ನು ಬಳಸುವ ಮೂಲಕ ಉಂಟಾಗುವ ಯಾವುದೇ ತಪ್ಪು ಅರ್ಥಗಳ ಅಥವಾ ತಪ್ಪು ವ್ಯಾಖ್ಯಾನಗಳ ಬಗ್ಗೆ ನಾವು ಹೊಣೆಗಾರರಲ್ಲ.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->