# Modul 0 - Úvod

⏱️ ~10 min

> [!WARNING]
> **Náhled a omezení:** [Hosted Agents](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) jsou momentálně v **veřejném náhledu** – nedoporučují se pro produkční nasazení. Vezměte na vědomí následující:
> - **Podporované regiony jsou omezené** – před vytvořením prostředků si zkontrolujte [dostupnost regionů](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability). Pokud zvolíte nepodporovaný region, nasazení selže.
> - Balíček `agent-framework-foundry-hosting` je ve fázi před vydáním – API může mezi verzemi měnit.
> - Limity škálování: hosted agents podporují 0–5 replik (včetně škálování na nulu).
> - Některé funkce z této workshopové části se mohou měnit, jakmile služba směřuje k obecné dostupnosti.

## Co si postavíte

V tomto workshopu si vytvoříte **"Vysvětli mi to, jako bych byl výkonný manažer"** agenta – hosted AI agenta, který převezme složité technické aktualizace a přepíše je do prostých anglických manažerských shrnutí.

```mermaid
flowchart LR
    A["🧑‍💻 You send a\ntechnical update"] --> B["🤖 Executive Summary\nAgent"]
    B --> C["📝 Plain-English\nexecutive summary"]
```

**Agent používá:**
- **Microsoft Agent Framework** – pro logiku a strukturu agenta
- **Foundry Toolkit for VS Code** – pro vytváření kostry, lokální testování a nasazení
- **AI model** (např. `gpt-4.1-mini/gpt-5-mini`) – pro generování shrnutí

Na konci tohoto labu budete mít funkční agenta, kterého můžete otestovat lokálně pomocí Agent Inspector, a případně nasadit do cloudu.

---

## Co jsou hosted agents?

**Hosted agent** je AI agent, který běží jako spravovaná služba v Microsoft Foundry. Místo správy vlastní infrastruktury zabalíte svůj agent kód do kontejneru a Foundry zvládne škálování, hostování a zpřístupnění přes standardní HTTP endpoint.

| Koncept | Co to znamená |
|---------|--------------|
| **Agent** | Váš Python kód, který přijme zprávu uživatele, zavolá AI model a vrátí strukturovanou odpověď |
| **Hosted** | Foundry spustí váš kontejner za vás – žádné VM, žádný Kubernetes, žádná infrastruktura k správě |
| **Protokol odpovědí** | Standardní HTTP API (`POST /responses`), které může každý klient volat pro interakci s agentem |
| **Agent Inspector** | Lokální testovací uživatelské rozhraní (součást Foundry Toolkit), které vám umožní chatovat s agentem před nasazením |

V tomto workshopu přejdete od nuly k plně hosted agentovi – případně můžete zůstat jen u lokálního testování.

---

## Vyberte si svou cestu

> ⚠️ **Před pokračováním si vyberte jednu cestu.** Váš výběr určuje, které nástroje nainstalujete a které moduly budou relevantní. Můžete později přejít z Cesty B → Cesta A, pokud získáte předplatné.

<details open>
<summary><strong>🅰️ Cesta A – Azure cloud (vyžaduje Azure předplatné)</strong></summary>

| | Podrobnosti |
|---|---|
| **Pro koho je?** | Máte aktivní Azure předplatné a můžete vytvářet Foundry zdroje |
| **Model** | Azure OpenAI přes Foundry (např. `gpt-4.1-mini/gpt-5-mini`) |
| **Pokryté moduly** | Všechny moduly (00–07) |
| **Nasazení do cloudu?** | ✅ Ano – kompletní nasazení end-to-end |

</details>

<details open>
<summary><strong>🅱️ Cesta B – Lokálně / free-tier (nevyžaduje Azure předplatné)</strong></summary>

| | Podrobnosti |
|---|---|
| **Pro koho je?** | MVP, studenti, nebo kdokoli bez přístupu k Azure |
| **Model** | **Foundry Local** (zdarma, běží na vašem počítači) |
| **Pokryté moduly** | Moduly 00–04 (vynecháno nasazení & ověření v cloudu) |
| **Nasazení do cloudu?** | ❌ Ne – pouze lokální testování přes Agent Inspector |

</details>

---

## Všechny cesty: Požadované nástroje

Nainstalujte každý níže uvedený nástroj. Po instalaci ověřte jeho funkčnost spuštěním kontrolního příkazu.

| # | Nástroj | Verze | Instalace | Ověření (očekávaný výstup) |
|---|------|---------|---------|---------------------------|
| 1 | **Visual Studio Code** | Nejnovější | [code.visualstudio.com](https://code.visualstudio.com/) | Otevře se bez chyb |
| 2 | **Python** | 3.12 nebo vyšší | [python.org/downloads](https://www.python.org/downloads/) | `python --version` $\rightarrow$ `Python 3.12.x` |
| 3 | **Foundry Toolkit for VS Code** | Nejnovější | ID rozšíření: `ms-windows-ai-studio.windows-ai-studio` | Ikona Foundry v Activity Bar |
| 4 | **Python rozšíření pro VS Code** | Nejnovější | ID rozšíření: `ms-python.python` | Nainstalováno v panelu rozšíření |

> [!TIP]
> **Profi tipy pro instalaci:**
> - **Python PATH (Windows):** Vždy zaškrtněte **"Add Python to PATH"** na první obrazovce instalátoru Pythonu. Bez toho nebude `python` rozpoznán v terminálu.
> - **Více verzí Pythonu:** Pokud máte nainstalovány Python 3.10 i 3.12, použijte `python3.12 -m venv .venv`, aby se zajistilo, že pro virtuální prostředí bude použita správná verze.
> - **Docker WSL 2 (Windows):** Při instalaci Docker Desktop zvolte backend **WSL 2**. Docker s Hyper-V je pomalejší a může způsobovat problémy při stavbě Foundry kontejnerů.
> - **Docker nenabíhá?** Po spuštění Docker Desktop počkejte 30–60 sekund. Spusťte `docker info` – pokud uvidíte "Cannot connect to the Docker daemon", Docker se teprve inicializuje.
> - **Rozšíření VS Code se nenabírají?** Po instalaci rozšíření obnovte okno: `Ctrl+Shift+P` → `Developer: Reload Window`.

> **Uživatelé Windows:** Během instalace Pythonu zkontrolujte **"Add Python to PATH"**.



**Další:** [01 - Nastavení →](01-setup.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->