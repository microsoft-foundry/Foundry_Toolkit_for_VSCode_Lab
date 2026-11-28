# Modul 2 - Vytvorenie základnej štruktúry multi-agentného projektu

⏱️ ~5 min

V tomto module použijete [Foundry Toolkit pre VS Code](https://aka.ms/foundrytk) na **vytvorenie základnej štruktúry multi-agentného projektu**. Sprievodca vygeneruje `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env` a debugovaciu konfiguráciu pre VS Code - takže sa môžete sústrediť na prepojenie pracovného postupu so 4 agentmi v Module 3.

> **Kľúčový koncept:** Základná štruktúra je funkčný náčrt s jedným agentom. V Module 3 nahradíte dočasnú logiku grafom `WorkflowBuilder`. Nemusíte písať základný kód od nuly.

> **Referenčná implementácia:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) je kompletný funkčný príklad. Použite ho na porovnanie svojej práce počas postupu.

### Priebeh sprievodcu vytvorením základnej štruktúry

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

## Krok 1: Otvorte sprievodcu Create Hosted Agent

1. Stlačte `Ctrl+Shift+P` na otvorenie **Command Palette**.
2. Napíšte: **Foundry Toolkit: Create new Hosted Agent** a vyberte túto možnosť.
3. Sprievodca sa otvorí na karte **Agent Details**.

> **Alternatíva:** Kliknite na ikonu **Foundry Toolkit** v Activity Bar → kliknite na ikonu **+** vedľa **Hosted Agents** → **Create New Hosted Agent**.

---

## Krok 2: Vyberte nastavenia

![Create Hosted Agent from Sample - Agent Details tab with Workflows template selected](../../../../../translated_images/sk/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. V ľavom navigačnom/voľbovom paneli vyberte nasledovné:

| Menu | Výber | Poznámky |
|--------|-----------|-------|
| **Jazyk** | Python | Podporuje aj C# (.NET) |
| **Framework** | Agent Framework | Poskytuje `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **Typ API** | Response API | `POST /responses` - platformou spravovaná história, podpora streamovania |
| **Šablóna** | **Workflows** | Spracováva požiadavky cez viacerých agentov v poradí |

2. Keď vyberiete, kliknite na **Next**

![Create Hosted Agent from Sample - Create tab showing PersonalCareerCopilot as the folder name](../../../../../translated_images/sk/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. V ďalšom okne vyberte nasledovné:

| Menu | Výber | Poznámky |
|--------|-----------|-------|
| **Pracovný priečinok** | Prejdite na cieľový priečinok | napr. `workshop/lab02-multi-agent/` v tomto repozitári |
| **Názov agenta** | `PersonalCareerCopilot` | Toto sa stane názvom priečinka projektu |
| **Nasadenie modelu** | Vyberte váš nasadený model | napr. `gpt-4.1-mini` zo Cvičenia 01 |

4. Kliknite na **Create** pre vytvorenie základnej štruktúry projektu. VS Code vygeneruje súbory a otvorí priečinok.

> **Tip:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) dobre vyvažuje rýchlosť a kvalitu pri vývoji multi-agentov.

---

## Krok 3: Preskúmajte vygenerovaný projekt

Po dokončení vytvorenia základnej štruktúry si overte, že vidíte tieto súbory v Prieskumníkovi (`Ctrl+Shift+E`):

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

> **Dôležité:** Otvorte tento základný priečinok priamo vo VS Code, aby sa správne uplatnili `.vscode/launch.json` a `tasks.json` pre ladenie na F5.

### Vysvetlenie kľúčových súborov

| Súbor | Účel |
|------|---------|
| `agent.yaml` | Deklaruje `kind: hosted`, mapuje env premenné, definuje protokol `/responses` |
| `main.py` | Náčrt: jeden `FoundryChatClient` → `Agent` → `ResponsesHostServer`. V Module 3 toto nahradíte 4 agentmi + `WorkflowBuilder` |
| `Dockerfile` | `python:3.12-slim`, inštaluje `requirements.txt`, vystavuje port 8088, spúšťa `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **Referencia:** Viď [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) a [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) pre úplný vygenerovaný obsah.

---

### ✅ Kontrolný bod

- [ ] Sprievodca vytvorením základnej štruktúry dokončený - nový priečinok projektu je viditeľný v Prieskumníkovi
- [ ] Všetky očakávané súbory sú prítomné: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` ukazuje `kind: hosted` a `protocol: responses`
- [ ] `main.py` importuje `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] Základný priečinok je otvorený ako koreň pracovného priestoru vo VS Code
- [ ] Rozumiete, že `main.py` je náčrt - `WorkflowBuilder` sa pridáva v Module 3

---

**Predchádzajúce:** [01 - Porozumieť multi-agentnej architektúre](01-understand-multi-agent.md) · **Ďalšie:** [03 - Konfigurácia agentov a prostredia →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->