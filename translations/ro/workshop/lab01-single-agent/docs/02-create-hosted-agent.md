# Modulul 2 - Crearea unui nou agent găzduit

⏱️ ~5 minute

În acest modul, folosești Foundry Toolkit pentru a **crea structura unui proiect de agent găzduit**. Structura generată include întregul schelet al proiectului - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt` și configurația de depanare VS Code - astfel încât să te concentrezi pe personalizarea comportamentului agentului.

> **Concept cheie:** Folderul `agent/` din acest laborator este un exemplu de ceea ce generează Foundry Toolkit. Nu scrii aceste fișiere de la zero.

### Fluxul asistentului de creare a structurii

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

## Pasul 1: Deschide asistentul Create Hosted Agent

1. Apasă `Ctrl+Shift+P` pentru a deschide **Command Palette**.
2. Tastează: **Foundry Toolkit: Create new Hosted Agent** și selectează-l.

> **Alternativ: Creare prin Foundry Portal**
> Dacă preferi browserul, poți crea proiectul tău la [https://ai.azure.com](https://ai.azure.com). Odată ce proiectul este creat, revino în VS Code și folosește bara laterală **Foundry Toolkit** pentru a te conecta la el.

> **Alternativ:** În bara laterală Foundry Toolkit, poziționează cursorul peste **Agents** sub proiectul tău, fă clic pe icoana **+**, apoi selectează **Create in Code With Template**.

## Pasul 2: Alege setările

![Creare agent găzduit din eșantion - fila Agent Details afișând filtrele Language, Framework, Protocol și Template](../../../../../translated_images/ro/02-hosted-agents-sample.0aabd1638936c591.webp)

1. În secțiunea de navigare/opțiuni din stânga selectează următoarele:

| Meniu | Selecție | Note |
|--------|-----------|-------|
| **Language** | Python | C# este de asemenea suportat |
| **Framework** | Agent Framework | Punct de început simplu folosind Agent Framework SDK |
| **API type** | Response API | `POST /responses` - conversațional, cu istoric gestionat de platformă |
| **Template** | Basic | Punct de început simplu folosind Agent Framework SDK |

2. După selecție, apasă **Next**

![Creare agent găzduit - fila Create afișând Workspace Folder, Folder Name și opțiuni de Environment Setup](../../../../../translated_images/ro/02-create-hosted-agents.9f10b6a566df3053.webp)

3. În fereastra următoare, selectează următoarele:

| Meniu | Selecție | Note |
|--------|-----------|-------|
| **Workspace folder** | Alege un folder țintă | ex., `/workspace/Foundry_Toolkit_for_VSCode_Lab/` sau un subfolder din acest repo |
| **Agent name** | Introdu un nume | ex., `executive-summary-agent` |
| **Environment Setup** | sărind configurarea pentru acum |  |

Apasă **create** pentru a crea agentul. Va fi creat un dosar nou cu numele agentului găzduit.

## Pasul 3: Inspectează proiectul generat

După finalizarea structurării, verifică dacă vezi aceste fișiere în Explorer (`Ctrl+Shift+E`):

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

### Explicația fișierelor cheie

| Fișier | Scop |
|------|---------|
| `agent.yaml` | Declară agentul ca `kind: hosted`, mapează variabilele de mediu, definește protocolul `/responses` |
| `main.py` | Creează un `FoundryChatClient` → îl înfășoară într-un `Agent` cu instrucțiuni → servește prin `ResponsesHostServer` pe portul 8088 |
| `Dockerfile` | Folosește `python:3.12-slim`, instalează dependențe, expune portul 8088, rulează `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **Important:** Deschide direct folderul agentului creat în VS Code (folderul `agent/` în sine) pentru ca `.vscode/launch.json` și `tasks.json` să funcționeze corect la depanarea cu F5.

---

### ✅ Punct de verificare

- [ ] Proiectul creat cu structura completă și toate fișierele așteptate
- [ ] `agent.yaml` afișează `kind: hosted` și `protocol: responses`
- [ ] `main.py` importă `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] Folderul agentului este deschis în VS Code ca rădăcină de spațiu de lucru

---

**Anterior:** [01 - Instalare](01-setup.md) · **Următor:** [03 - Configurare & Cod →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Declinare a responsabilității**:
Acest document a fost tradus folosind serviciul de traducere AI [Co-op Translator](https://github.com/Azure/co-op-translator). În timp ce ne străduim pentru acuratețe, vă rugăm să rețineți că traducerile automate pot conține erori sau inexactități. Documentul original în limba sa nativă trebuie considerat sursa autorizată. Pentru informații critice, se recomandă traducerea profesională realizată de un om. Nu ne asumăm responsabilitatea pentru eventualele neînțelegeri sau interpretări greșite care decurg din utilizarea acestei traduceri.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->