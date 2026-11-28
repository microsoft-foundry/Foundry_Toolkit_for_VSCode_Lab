# Modul 0 - Úvod

⏱️ ~10 min

> [!WARNING]
> **Náhľad a obmedzenia:** [hostovaní agenti](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) sú momentálne v **verzii verejného náhľadu** - nie sú odporúčané pre produkčné prostredia. Berte na vedomie nasledovné:
> - **Podporované regióny sú obmedzené** - overte si [dostupnosť regiónu](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) pred vytváraním zdrojov. Ak vyberiete nepodporovaný región, nasadenie zlyhá.
> - Balík `agent-framework-foundry-hosting` je predbežná verzia - API sa môže medzi verziami meniť.
> - Limity škálovania: hostovaní agenti podporujú 0–5 replík (vrátane škálovania na nulu).
> - Niektoré funkcie zobrazené v tomto workshope sa môžu meniť, keď sa služba blíži k všeobecnej dostupnosti.

## Čo si vytvoríte

V tomto workshope si vytvoríte agenta **"Vysvetli to, akoby som bol výkonný riaditeľ"** - hostovaného AI agenta, ktorý berie komplexné technické aktualizácie a prepíše ich do jednoduchých výkonných zhrnutí v angličtine.

```mermaid
flowchart LR
    A["🧑‍💻 You send a\ntechnical update"] --> B["🤖 Executive Summary\nAgent"]
    B --> C["📝 Plain-English\nexecutive summary"]
```

**Agent používa:**
- **Microsoft Agent Framework** - pre logiku a štruktúru agenta
- **Foundry Toolkit pre VS Code** - na vytvorenie kostry, lokálne testovanie a nasadenie
- **AI model** (napr. `gpt-4.1-mini/gpt-5-mini`) - na generovanie zhrnutí

Po skončení tohto laboratória budete mať funkčného agenta, ktorého môžete lokálne testovať cez Agent Inspector a prípadne nasadiť do cloudu.

---

## Čo sú hostovaní agenti?

**Hostovaný agent** je AI agent, ktorý beží ako spravovaná služba v Microsoft Foundry. Namiesto správy vlastnej infraštruktúry zabalíte kód agenta do kontajnera a Foundry sa postará o škálovanie, hosting a vystavenie cez štandardný HTTP endpoint.

| Koncept | Čo to znamená |
|---------|--------------|
| **Agent** | Váš Python kód, ktorý prijíma správu od používateľa, volá AI model a vracia štruktúrovanú odpoveď |
| **Hostovaný** | Foundry spúšťa váš kontajner za vás - žiadne VM, žiadny Kubernetes, žiadna infraštruktúra na správu |
| **Protokol odpovedí** | Štandardné HTTP API (`POST /responses`), ktoré môže volať ktorýkoľvek klient na interakciu s vaším agentom |
| **Agent Inspector** | Lokálne testovacie UI (založené vo Foundry Toolkite), ktoré vám umožní chatovať s agentom pred nasadením |

V tomto workshope prejdete od nuly k plne hostovanému agentovi - alebo sa môžete zastaviť pri lokálnom testovaní, ak si želáte.

---

## Vyberte si svoju cestu

> ⚠️ **Vyberte si jednu cestu pred pokračovaním.** Váš výber určuje, ktoré nástroje nainštalujete a ktoré moduly budú použité. Neskôr môžete prejsť z Cesty B → Cestu A, ak získate predplatné.

<details open>
<summary><strong>🅰️ Cesta A - Azure cloud (vyžaduje Azure predplatné)</strong></summary>

| | Podrobnosti |
|---|---|
| **Pre koho je táto cesta?** | Máte aktívne Azure predplatné a môžete vytvárať Foundry zdroje |
| **Model** | Azure OpenAI cez Foundry (napr. `gpt-4.1-mini/gpt-5-mini`) |
| **Pokryté moduly** | Všetky moduly (00–07) |
| **Nasadenie do cloudu?** | ✅ Áno - plná end-to-end implementácia |

</details>

<details open>
<summary><strong>🅱️ Cesta B - Lokálne / bezplatná verzia (Azure predplatné nie je potrebné)</strong></summary>

| | Podrobnosti |
|---|---|
| **Pre koho je táto cesta?** | MVP, študenti alebo ktokoľvek bez prístupu do Azure |
| **Model** | **Foundry Local** (zadarmo, beží na vašom stroji) |
| **Pokryté moduly** | Moduly 00–04 (preskočte nasadenie a overenie v cloude) |
| **Nasadenie do cloudu?** | ❌ Nie - len lokálne testovanie cez Agent Inspector |

</details>

---

## Všetky cesty: Povinné nástroje

Nainštalujte každý z nasledujúcich nástrojov. Po inštalácii overte ich funkčnosť spustením príkazu na kontrolu.

| # | Nástroj | Verzia | Inštalácia | Overenie (očakávaný výstup) |
|---|------|---------|---------|---------------------------|
| 1 | **Visual Studio Code** | Najnovšia | [code.visualstudio.com](https://code.visualstudio.com/) | Otvorí sa bez chýb |
| 2 | **Python** | 3.12 alebo vyššia | [python.org/downloads](https://www.python.org/downloads/) | `python --version` $\rightarrow$ `Python 3.12.x` |
| 3 | **Foundry Toolkit pre VS Code** | Najnovšia | ID rozšírenia: `ms-windows-ai-studio.windows-ai-studio` | Ikona Foundry v paneli Aktivít |
| 4 | **Python rozšírenie pre VS Code** | Najnovšia | ID rozšírenia: `ms-python.python` | Nainštalované v paneli rozšírení |

> [!TIP]
> **Tipy na inštaláciu:**
> - **Python PATH (Windows):** Vždy zaškrtnite **"Pridať Python do PATH"** na prvej obrazovke inštalátora Pythonu. Bez toho váš terminál nerozpozná `python`.
> - **Viaceré verzie Pythonu:** Ak máte nainštalované Python 3.10 aj 3.12, použite `python3.12 -m venv .venv`, aby ste zabezpečili použitie správnej verzie pre vaše virtuálne prostredie.
> - **Docker WSL 2 (Windows):** Počas inštalácie Docker Desktopu vyberte **WSL 2 backend**. Docker s Hyper-V je pomalší a môže spôsobiť problémy s budovaním Foundry kontajnerov.
> - **Docker sa nespúšťa?** Po spustení Docker Desktopu počkajte 30–60 sekúnd. Spustite `docker info` - ak vidíte "Cannot connect to the Docker daemon," Docker sa stále inicializuje.
> - **Rozšírenia v VS Code sa nenahrávajú?** Po inštalácii rozšírení obnovte okno: `Ctrl+Shift+P` → `Developer: Reload Window`.

> **Používatelia Windows:** Počas inštalácie Pythonu zaškrtnite **"Pridať Python do PATH"**.



**Ďalej:** [01 - Nastavenie →](01-setup.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->