# Modul 9 - Shrnutí a další kroky

⏱️ ~5 min

**Gratulujeme!** Vybudovali, otestovali a (pokud jste na cestě A) nasadili víceagentní pracovní postup pomocí Microsoft Foundry a Foundry Toolkit pro VS Code.

---

## Co jste vytvořili

**Resume → Job Fit Evaluator** - víceagentní hostovaný pracovní postup, který:
- Přijímá životopis + popis pracovní pozice přes HTTP (`POST /responses`)
- Spouští čtyři specializované agenty v sekvenčním potrubí - každý agent předává data, která potřebuje jeho nástupce
- Vrací skóre shody (0–100 s rozpisem), seznam dovedností a certifikací, které chybí, a personalizovanou učební cestu s reálnými odkazy na Microsoft Learn pro každý nedostatek
- Volá Microsoft Learn MCP server (`https://learn.microsoft.com/api/mcp`) pro získání oficiálních výukových zdrojů k jednotlivým identifikovaným mezerám ve dovednostech
- Běží jako jeden kontejnerizovaný hostovaný agent ve službě Microsoft Foundry Agent Service

---

## Klíčové naučené koncepty

| Koncept | Co jste procvičovali |
|---------|---------------------|
| **Orchestrace více agentů** | `WorkflowBuilder` sekvenční potrubí s `add_edge()` |
| **Specializace agentů** | Čtyři zaměření agenti překonají jednoho všeobecného agenta |
| **Vzor Content Router** | ResumeParser funguje také jako směrovač - uchovává text popisu pracovní pozice v sekci `[JOB DESCRIPTION PASS-THROUGH]`, aby k němu měli přístup odchozí agenti (nutné, protože `context_mode="last_agent"` znamená, že pouze `start_executor` vidí původní uživatelskou zprávu) |
| **Vzor Content Relay** | JD Agent předává `[PARSED RESUME PASS-THROUGH]` dále, takže MatchingAgent získá oba profily; zabraňuje dvojnásobnému spuštění OR-semantiky, které grafy fan-in způsobují |
| **Integrace nástroje MCP** | `@tool` + `streamable_http_client` volání externího MCP serveru |
| **Životní cyklus hostovaného agenta** | Scaffold → Konfigurace → Lokální testování → Nasazení → Ověření v cloudu |
| **`context_mode="last_agent"`** | Každý vykonavač vidí pouze výstup svého přímého předchůdce |
| **Pracovní postup Foundry Toolkit** | Průvodce scaffoldingu, Agent Inspector, Workflow Visualizer, nasazení jedním kliknutím |

---

## Co jste dokončili

<details open>
<summary><strong>🅰️ Cesta A - Předplatné Foundry</strong></summary>

- [x] Ověřili nastavení Laboratoře 01: projekt, model a RBAC jsou stále aktivní
- [x] Scaffoldovali víceagentní projekt pomocí šablony Workflows
- [x] Napsali čtyři sady instrukcí pro agenty (ResumeParser, JD Agent, MatchingAgent, GapAnalyzer)
- [x] Integrovali Microsoft Learn MCP nástroj s `streamable_http_client`
- [x] Propojili graf pracovního postupu s `WorkflowBuilder` (sekvenční potrubí s přenosem obsahu)
- [x] Testovali lokálně pomocí 2 smoke testů (Agent Inspector) - skóre shody, karty mezer, a MCP URL
- [x] Nasadili do Foundry Agent Service (kontejnerizované, spravovaná identita)
- [x] Ověřili v cloudovém playgroundu - strukturální shoda s lokálními výsledky

</details>

<details open>
<summary><strong>🅱️ Cesta B - Foundry Local</strong></summary>

- [x] Ověřili nastavení Laboratoře 01: Foundry Local běží s lokálním modelem
- [x] Scaffoldovali víceagentní projekt pomocí šablony Workflows
- [x] Napsali čtyři sady instrukcí agentů a propojili graf pracovního postupu
- [x] Integrovali Microsoft Learn MCP nástroj
- [x] Testovali lokálně pomocí 2 smoke testů
- [x] Ověřili chování více agentů bez nutnosti cloudových zdrojů

</details>

---

## Další kroky

### Pokračujte ve vzdělávání

| Zdroj | Popis |
|----------|-------------|
| **[Agent Framework SDK reference](https://learn.microsoft.com/agent-framework/)** | API dokumentace pro `agent-framework-foundry`, `WorkflowBuilder`, `AgentExecutor` |
| **[MCP tool catalog](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)** | Připojte agenty k jiným MCP serverům (Bing, GitHub, vlastní) |
| **[Add knowledge (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Ukotvěte agenty dokumenty, vektorovými úložišti nebo vyhledáváním Bing |
| **[Foundry Evaluations](https://learn.microsoft.com/azure/foundry/concepts/evaluation-overview)** | Měřte kvalitu agentů v měřítku pomocí automatizovaných hodnotitelů |
| **[Microsoft Foundry documentation](https://learn.microsoft.com/azure/foundry/)** | Kompletní referenční dokumentace platformy |
| **[Foundry Toolkit - What's New](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Poznámky k vydání rozšíření a changelog |

### Nápady, jak rozšířit tento pracovní postup

- **Přidejte 5. agenta** - Kouč na pohovory, který vytváří pravděpodobné otázky na základě zprávy o mezerách
- **Přidejte nástroj Bing grounding** - Nechte JD Agenta hledat podobné pracovní nabídky k obohacení požadavků
- **Připojte se k databázi životopisů** - Stahujte kandidátní profily z databáze pomocí vlastního `@tool`
- **Vyzkoušejte různé modely** - Porovnejte výstup a latenci `gpt-4.1` vs. `gpt-4.1-mini`
- **Vyhodnoťte pomocí Foundry** - Použijte funkci Evaluations k ohodnocení zpráv o shodě vůči zlaté sadě dat

### Pro uživatele cesty B: Aktualizace na nasazení do cloudu

Až budete připraveni na nasazení do cloudu:
1. Získejte předplatné Azure ([azure.microsoft.com/free](https://azure.microsoft.com/free/))
2. Dokončete [Laboratoř 01, Modul 01](../../lab01-single-agent/docs/01-setup.md) (vytvoření projektu, nasazení modelu, přiřazení RBAC)
3. Aktualizujte svůj `.env` o konečný bod projektu Foundry a název nasazení modelu
4. Pokračujte od [Modulu 06 - Deploy to Foundry](06-deploy-to-foundry.md)

---

## Vyčištění zdrojů (volitelné)

Pokud chcete odstranit Azure zdroje vytvořené během tohoto workshopu:

### Možnost 1: Smazání skupiny prostředků (smaže vše)

```powershell
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Možnost 2: Smazání pouze hostovaného agenta

1. Otevřete [ai.azure.com](https://ai.azure.com) → váš projekt → **Build** → **Agents**.
2. Najděte **PersonalCareerCopilot** → klikněte na **Delete**.

### Možnost 3: Smazání nasazení modelu

1. V postranním panelu Foundry rozbalte svůj projekt → **Models**.
2. Klikněte pravým tlačítkem na nasazení modelu → **Delete**.

> **Poznámka k nákladům:** Hostovaní agenti účtují náklady pouze při běhu. Pokud agenta zastavíte nebo smažete, žádné další poplatky nejsou účtovány. Nasazení modelu může mít malý poplatek za vyhrazenou kapacitu - smažte jej, pokud už není potřeba.

---

**Předchozí:** [08 - Troubleshooting](08-troubleshooting.md) · **Domů:** [Lab 02 README](../README.md) · [Workshop Home](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->