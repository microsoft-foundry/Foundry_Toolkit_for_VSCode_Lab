# Modul 2 - Vytvorenie nového hostovaného agenta

⏱️ ~5 min

V tomto module použijete Foundry Toolkit na **vytvorenie projektu hostovaného agenta**. Scaffold vygeneruje celú štruktúru projektu - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt` a konfiguračný súbor VS Code pre ladenie - takže sa môžete sústrediť na prispôsobenie správania agenta.

> **Kľúčový koncept:** Priečinok `agent/` v tomto kurze je príkladom toho, čo Foundry Toolkit generuje. Nemusíte tieto súbory písať od nuly.

### Priebeh sprievodcu scaffoldom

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

## Krok 1: Otvorte sprievodcu Create Hosted Agent

1. Stlačte `Ctrl+Shift+P` pre otvorenie **príkazovej palety**.
2. Zadajte: **Foundry Toolkit: Create new Hosted Agent** a vyberte ho.

> **Alternatíva: Vytvorenie cez Foundry Portal**
> Ak preferujete prehliadač, môžete vytvoriť projekt na [https://ai.azure.com](https://ai.azure.com). Akonáhle bude projekt zriadený, vráťte sa do VS Code a použite postranný panel **Foundry Toolkit** na pripojenie.

> **Alternatíva:** V postrannom paneli Foundry Toolkit najazdite na **Agents** pod vaším projektom, kliknite na ikonu **+** a potom vyberte **Create in Code With Template**.

## Krok 2: Vyberte nastavenia

![Vytvorenie hostovaného agenta z ukážky - karta Detaily agenta zobrazuje filtre Jazyka, Frameworku, Protokolu a Šablóny](../../../../../translated_images/sk/02-hosted-agents-sample.0aabd1638936c591.webp)

1. V ľavom navigačnom/voľbovom paneli vyberte nasledovné:

| Menu | Výber | Poznámky |
|--------|-----------|-------|
| **Jazyk** | Python | Podporovaný je aj C# |
| **Framework** | Agent Framework | Jednoduchý východiskový bod využívajúci Agent Framework SDK |
| **Typ API** | Response API | `POST /responses` - konverzačné, s historiou spravovanou platformou |
| **Šablóna** | Basic | Jednoduchý východiskový bod využívajúci Agent Framework SDK |

2. Po výbere kliknite na **Next**

![Vytvorenie hostovaného agenta - karta Create zobrazuje možnosti Workspace Folder, Folder Name a Environment Setup](../../../../../translated_images/sk/02-create-hosted-agents.9f10b6a566df3053.webp)

3. V nasledujúcom okne vyberte nasledovné:

| Menu | Výber | Poznámky |
|--------|-----------|-------|
| **Pracovný priečinok** | Vyberte cieľový priečinok | napríklad `/workspace/Foundry_Toolkit_for_VSCode_Lab/` alebo podpriečinok v tomto repozitári |
| **Názov agenta** | Zadajte názov | napríklad `executive-summary-agent` |
| **Nastavenie prostredia** | teraz preskočiť nastavenie |  |

Kliknite na **create**, aby ste vytvorili agenta. Bude vytvorený nový priečinok s názvom hostovaného agenta.

## Krok 3: Skontrolujte vygenerovaný projekt

Po dokončení scaffoldingu skontrolujte, či v Explorerovi vidíte tieto súbory (`Ctrl+Shift+E`):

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

### Vysvetlenie kľúčových súborov

| Súbor | Účel |
|------|---------|
| `agent.yaml` | Deklaruje agenta ako `kind: hosted`, mapuje premenné prostredia, definuje protokol `/responses` |
| `main.py` | Vytvára `FoundryChatClient` → obalí ho do `Agent` s inštrukciami → servuje cez `ResponsesHostServer` na porte 8088 |
| `Dockerfile` | Používa `python:3.12-slim`, inštaluje závislosti, vystavuje port 8088, spúšťa `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **Dôležité:** Otvorte scaffoldovaný priečinok agenta priamo vo VS Code (priečinok `agent/` samotný), aby správne fungovala `.vscode/launch.json` a `tasks.json` pre ladanie pomocou F5.

---

### ✅ Kontrolný bod

- [ ] Scaffoldovaný projekt vytvorený so všetkými očakávanými súbormi
- [ ] `agent.yaml` zobrazuje `kind: hosted` a `protocol: responses`
- [ ] `main.py` importuje `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] Priečinok agenta je otvorený vo VS Code ako koreň pracovného priestoru

---

**Predchádzajúce:** [01 - Setup](01-setup.md) · **Ďalšie:** [03 - Configure & Code →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->