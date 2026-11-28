# Modul 9 - Zhrnutie a ďalšie kroky

⏱️ ~5 min

**Gratulujeme!** Vytvorili ste, otestovali a (ak ste na Ceste A) nasadili viacagentný pracovný tok pomocou Microsoft Foundry a Foundry Toolkit pre VS Code.

---

## Čo ste vytvorili

**Resume → Job Fit Evaluator** - viacagentný hosťovaný pracovný tok, ktorý:
- Prijíma životopis + popis práce cez HTTP (`POST /responses`)
- Spúšťa štyroch špecializovaných agentov v sekvenčnom potrubí - každý agent posiela dáta, ktoré potrebuje jeho nasledovník
- Vracia skóre zhody (0–100 s rozpisom), zoznam chýbajúcich zručností a certifikácií a personalizovanú učebnú cestu s reálnymi odkazmi na Microsoft Learn pre každú medzeru
- Volá Microsoft Learn MCP server (`https://learn.microsoft.com/api/mcp`) na získanie oficiálnych učebných zdrojov pre každú zistenú medzeru v zručnostiach
- Beží ako jediný kontajnerizovaný hosťovaný agent v Microsoft Foundry Agent Service

---

## Kľúčové koncepty, ktoré ste sa naučili

| Koncept | Čo ste precvičili |
|---------|-------------------|
| **Viacagentná orchestrácia** | `WorkflowBuilder` sekvenčné potrubie s `add_edge()` |
| **Špecializácia agentov** | Štyria zameraní agenti prekonávajú jedného univerzálneho agenta |
| **Vzorec Content Router** | ResumeParser zároveň slúži ako router - zachováva text JD v sekcii `[JOB DESCRIPTION PASS-THROUGH]`, aby k nemu mali prístup nižšie uvedení agenti (je to potrebné, pretože `context_mode="last_agent"` znamená, že len `start_executor` vidí surovú správu používateľa) |
| **Vzorec Content Relay** | JD Agent posiela ďalej `[PARSED RESUME PASS-THROUGH]` tak, aby MatchingAgent dostal oba profily; vyhýba sa dvojitému spusteniu so zmyslom OR, ktoré spôsobujú fan-in grafy |
| **Integrácia MCP nástroja** | `@tool` + `streamable_http_client` volanie externého MCP servera |
| **Životný cyklus hosťovaného agenta** | Scaffold → Konfigurácia → Lokálne testovanie → Nasadenie → Overenie v cloude |
| **`context_mode="last_agent"`** | Každý vykonávateľ vidí iba výstup svojho priamého predchodcu |
| **Foundry Toolkit pracovný tok** | Sprievodca Scaffold, Agent Inspector, Workflow Visualizer, nasadenie jedným kliknutím |

---

## Čo ste dokončili

<details open>
<summary><strong>🅰️ Cesta A - Predplatné Foundry</strong></summary>

- [x] Overili ste nastavenie Lab 01: projekt, model a RBAC stále aktívne
- [x] Vytvorili viacagentný projekt pomocou šablóny Workflows
- [x] Napísali ste štyri sady inštrukcií pre agentov (ResumeParser, JD Agent, MatchingAgent, GapAnalyzer)
- [x] Integrovali Microsoft Learn MCP nástroj s `streamable_http_client`
- [x] Spájali ste graf pracovného toku s `WorkflowBuilder` (sekvenčné potrubie s Content Relay)
- [x] Testovali ste lokálne so 2 základnými testami (Agent Inspector) - fit score, gap cards a MCP URL
- [x] Nasadili ste do Foundry Agent Service (kontajnerizované, spravovaná identita)
- [x] Overili ste v cloud playgroundu - štrukturálna zhoda s lokálnymi výsledkami

</details>

<details open>
<summary><strong>🅱️ Cesta B - Foundry Local</strong></summary>

- [x] Overili ste nastavenie Lab 01: Foundry Local beží s lokálnym modelom
- [x] Vytvorili viacagentný projekt pomocou šablóny Workflows
- [x] Napísali ste štyri sady inštrukcií pre agentov a spájali graf pracovného toku
- [x] Integrovali Microsoft Learn MCP nástroj
- [x] Testovali ste lokálne so 2 základnými testami
- [x] Overili ste správanie viac agentov bez potreby cloudových zdrojov

</details>

---

## Ďalšie kroky

### Pokračujte v učení

| Zdroj | Popis |
|----------|-------------|
| **[Referenčné API Agent Framework SDK](https://learn.microsoft.com/agent-framework/)** | API dokumentácia pre `agent-framework-foundry`, `WorkflowBuilder`, `AgentExecutor` |
| **[Katalóg MCP nástroja](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)** | Pripojenie agentov k iným MCP serverom (Bing, GitHub, vlastné) |
| **[Pridať vedomosti (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Založiť agentov na dokumentoch, vektorových úložiskách alebo Bing vyhľadávaní |
| **[Foundry vyhodnotenia](https://learn.microsoft.com/azure/foundry/concepts/evaluation-overview)** | Meranie kvality agentov vo veľkom s automatizovanými hodnotiteľmi |
| **[Dokumentácia Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | Kompletná referencia platformy |
| **[Foundry Toolkit - Novinky](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Poznámky k vydaniu rozšírenia a zmeny |

### Nápady na rozšírenie tohto pracovného toku

- **Pridať 5. agenta** - Kouč na pohovor, ktorý vytvára pravdepodobné otázky na základe správy o medzerách
- **Pridať Bing nástroj na zakladanie poznatkov** - Nech agent JD vyhľadáva podobné pracovné ponuky na obohatenie požiadaviek
- **Pripojiť na databázu životopisov** - Sťahovať profily kandidátov z databázy cez vlastný `@tool`
- **Vyskúšať rôzne modely** - Porovnať kvalitu výstupu a latenciu `gpt-4.1` a `gpt-4.1-mini`
- **Vyhodnotiť s Foundry** - Použiť funkciu Vyhodnotenia na hodnotenie správ za pomoci zlatej dátovej sady

### Pre používateľov Cesty B: Prechod na cloudové nasadenie

Keď ste pripravení nasadiť do cloudu:
1. Získajte Azure predplatné ([azure.microsoft.com/free](https://azure.microsoft.com/free/))
2. Dokončite [Lab 01, Modul 01](../../lab01-single-agent/docs/01-setup.md) (vytvorte projekt, nasadte model, priraďte RBAC)
3. Aktualizujte svoj `.env` s koncovým bodom projektu Foundry a názvom nasadenia modelu
4. Pokračujte z [Modulu 06 - Nasadenie do Foundry](06-deploy-to-foundry.md)

---

## Vyčistenie zdrojov (voliteľné)

Ak chcete odstrániť Azure zdroje vytvorené počas tohto workshopu:

### Možnosť 1: Vymazať skupinu zdrojov (odstráni všetko)

```powershell
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Možnosť 2: Vymazať iba hosťovaného agenta

1. Otvorte [ai.azure.com](https://ai.azure.com) → váš projekt → **Build** → **Agents**.
2. Nájdite **PersonalCareerCopilot** → kliknite na **Delete**.

### Možnosť 3: Vymazať nasadenie modelu

1. V postrannom paneli Foundry rozbaľte váš projekt → **Models**.
2. Pravým tlačidlom kliknite na nasadenie modelu → **Delete**.

> **Poznámka k nákladom:** Hosťovaní agenti spôsobujú náklad iba počas behu. Ak agenta zastavíte alebo vymažete, nie je žiadny priebežný poplatok. Nasadenie modelu môže spôsobiť malý poplatok za rezervovanú kapacitu - vymažte ho, ak ste skončili.

---

**Predchádzajúce:** [08 - Riešenie problémov](08-troubleshooting.md) · **Domov:** [Lab 02 README](../README.md) · [Domov Workshopu](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->