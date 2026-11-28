# Modul 2 - Vytvoření nového hostovaného agenta

⏱️ ~5 min

V tomto modulu použijete Foundry Toolkit k **vygenerování projektu hostovaného agenta**. Generátor vytvoří kompletní strukturu projektu - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt` a debug konfiguraci pro VS Code - takže se můžete soustředit na přizpůsobení chování agenta.

> **Klíčový koncept:** Složka `agent/` v tomto cvičení je ukázkovým příkladem toho, co Foundry Toolkit generuje. Tyto soubory nepíšete ručně od začátku.

### Průvodce generováním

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

## Krok 1: Otevřete průvodce Create Hosted Agent

1. Stiskněte `Ctrl+Shift+P` pro otevření **Příkazové palety**.
2. Napište: **Foundry Toolkit: Create new Hosted Agent** a vyberte jej.

> **Alternativa: Vytvoření přes Foundry Portal**
> Pokud dáváte přednost prohlížeči, svůj projekt můžete vytvořit na [https://ai.azure.com](https://ai.azure.com). Jakmile je projekt připraven, vraťte se do VS Code a použijte postranní panel **Foundry Toolkit** pro připojení k projektu.

> **Alternativa:** V postranním panelu Foundry Toolkit přejděte na **Agents** ve vašem projektu, klikněte na ikonu **+** a poté vyberte **Create in Code With Template**.

## Krok 2: Vyberte nastavení

![Create Hosted Agent from Sample - záložka Agent Details ukazující filtry Language, Framework, Protocol a Template](../../../../../translated_images/cs/02-hosted-agents-sample.0aabd1638936c591.webp)

1. V levé navigaci/sekci možností vyberte následující:

| Nabídka | Výběr | Poznámky |
|--------|-----------|-------|
| **Language** | Python | Podporován je také C# |
| **Framework** | Agent Framework | Jednoduchý výchozí bod využívající Agent Framework SDK |
| **API type** | Response API | `POST /responses` - konverzační, s historií spravovanou platformou |
| **Template** | Basic | Jednoduchý výchozí bod využívající Agent Framework SDK |

2. Po výběru klikněte na **Next**

![Create Hosted Agent - záložka Create zobrazující možnosti Workspace Folder, Folder Name a Environment Setup](../../../../../translated_images/cs/02-create-hosted-agents.9f10b6a566df3053.webp)

3. V dalším okně vyberte následující:

| Nabídka | Výběr | Poznámky |
|--------|-----------|-------|
| **Workspace folder** | Vyberte cílovou složku | např. `/workspace/Foundry_Toolkit_for_VSCode_Lab/` nebo podsložka v tomto repozitáři |
| **Agent name** | Zadejte název | např. `executive-summary-agent` |
| **Environment Setup** | nyní přeskočit nastavení |  |

Klikněte na **create** pro vytvoření agenta. Bude vytvořena nová složka s názvem hostovaného agenta.

## Krok 3: Prohlédněte si vygenerovaný projekt

Po dokončení generování ověřte, že v Průzkumníku vidíte tyto soubory (`Ctrl+Shift+E`):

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

### Vysvětlení klíčových souborů

| Soubor | Účel |
|------|---------|
| `agent.yaml` | Deklaruje agenta jako `kind: hosted`, mapuje proměnné prostředí, definuje protokol `/responses` |
| `main.py` | Vytváří `FoundryChatClient` → zabalí ho do `Agent` s instrukcemi → zpřístupňuje přes `ResponsesHostServer` na portu 8088 |
| `Dockerfile` | Používá `python:3.12-slim`, instaluje závislosti, vystavuje port 8088, spouští `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **Důležité:** Otevřete složku vygenerovaného agenta přímo ve VS Code (přímo složku `agent/`) aby správně fungovaly `.vscode/launch.json` a `tasks.json` při ladění pomocí klávesy F5.

---

### ✅ Kontrolní bod

- [ ] Vygenerovaný projekt vytvořen se všemi očekávanými soubory
- [ ] `agent.yaml` ukazuje `kind: hosted` a `protocol: responses`
- [ ] `main.py` importuje `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] Složka agenta je otevřena ve VS Code jako kořen pracovního prostoru

---

**Předchozí:** [01 - Nastavení](01-setup.md) · **Následující:** [03 - Konfigurace a kódování →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->