# Modul 2 - Vytvoření rámce multiagentního projektu

⏱️ ~5 min

V tomto modulu použijete [Foundry Toolkit for VS Code](https://aka.ms/foundrytk) k **vytvoření rámce multiagentního projektu**. Průvodce vygeneruje `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`, a konfiguraci ladění ve VS Code - takže se můžete soustředit na propojení pracovního postupu se 4 agenty v Modulu 3.

> **Klíčový koncept:** Rámec je funkční šablona s jedním agentem. Místo zástupné logiky nahradíte v Modulu 3 grafem `WorkflowBuilder`. Nepíšete základní strukturu od začátku.

> **Referenční implementace:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) je kompletní funkční příklad. Použijte jej pro porovnání své práce během práce.

### Průběh průvodce vytvářením rámce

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

## Krok 1: Otevřete průvodce Create Hosted Agent

1. Stiskněte `Ctrl+Shift+P` pro otevření **Příkazové palety**.
2. Napište: **Foundry Toolkit: Create new Hosted Agent** a vyberte ji.
3. Průvodce se otevře na záložce **Detaily agenta**.

> **Alternativa:** Klikněte na ikonu **Foundry Toolkit** v liště aktivit → klikněte na ikonu **+** vedle **Hosted Agents** → **Create New Hosted Agent**.

---

## Krok 2: Vyberte nastavení

![Create Hosted Agent from Sample - záložka Detaily agenta s vybranou šablonou Workflows](../../../../../translated_images/cs/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. V levé navigační/volitelné sekci vyberte následující:

| Menu | Výběr | Poznámky |
|--------|-----------|-------|
| **Jazyk** | Python | Podpora také pro C# (.NET) |
| **Framework** | Agent Framework | Poskytuje `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **Typ API** | Response API | `POST /responses` - platformou řízená historie, podpora streamování |
| **Šablona** | **Workflows** | Zpracovává požadavky přes více agentů za sebou |

2. Po výběru klikněte na **Další**

![Create Hosted Agent from Sample - záložka Create s názvem složky PersonalCareerCopilot](../../../../../translated_images/cs/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. V dalším okně vyberte následující:

| Menu | Výběr | Poznámky |
|--------|-----------|-------|
| **Pracovní složka** | Procházet cílovou složku | např. `workshop/lab02-multi-agent/` v tomto repozitáři |
| **Název agenta** | `PersonalCareerCopilot` | Toto se stane názvem složky projektu |
| **Nasazení modelu** | Vyberte nasazený model | např. `gpt-4.1-mini` z Lab 01 |

4. Klikněte na **Vytvořit** pro vygenerování rámce projektu. VS Code vytvoří soubory a otevře složku.

> **Tip:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) dobře vyvažuje rychlost a kvalitu při vývoji multiagentních projektů.

---

## Krok 3: Prohlédněte si vygenerovaný projekt

Po dokončení rámce ověřte, že vidíte tyto soubory v Průzkumníku (`Ctrl+Shift+E`):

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

> **Důležité:** Otevřete tuto rámcovou složku přímo ve VS Code, aby `.vscode/launch.json` a `tasks.json` správně fungovaly při ladění klávesou F5.

### Vysvětlení klíčových souborů

| Soubor | Účel |
|------|---------|
| `agent.yaml` | Deklaruje `kind: hosted`, mapuje proměnné prostředí, definuje protokol `/responses` |
| `main.py` | Šablona: jeden `FoundryChatClient` → `Agent` → `ResponsesHostServer`. V Modulu 3 toto nahradíte 4 agenty + `WorkflowBuilder` |
| `Dockerfile` | `python:3.12-slim`, instaluje `requirements.txt`, vystavuje port 8088, spouští `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **Reference:** Podívejte se na [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) a [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) pro kompletní vygenerovaný obsah.

---

### ✅ Kontrolní bod

- [ ] Průvodce rámcem dokončen - nová složka projektu je viditelná v Průzkumníku
- [ ] Všechny očekávané soubory přítomny: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` zobrazuje `kind: hosted` a `protocol: responses`
- [ ] `main.py` importuje `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] Rámcová složka je otevřená jako kořen pracovního prostoru VS Code
- [ ] Rozumíte, že `main.py` je šablona - `WorkflowBuilder` bude přidán v Modulu 3

---

**Předchozí:** [01 - Porozumění multi-agentní architektuře](01-understand-multi-agent.md) · **Další:** [03 - Konfigurace agentů a prostředí →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->