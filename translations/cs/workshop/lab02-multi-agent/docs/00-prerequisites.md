# Modul 0 - Úvod

⏱️ ~10 min

> [!WARNING]
> **Náhled a omezení:** [Hostovaní agenti](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) jsou momentálně ve **verzi veřejného náhledu** - nedoporučuje se pro produkční provoz. Některé funkce zobrazené v tomto workshopu se mohou změnit, jakmile služba dosáhne GA.

## Co vytvoříte

V tomto laboratoři rozšíříte dovednosti jednoho agenta z Lab 01 a vytvoříte **víceagentní workflow** - Hodnotič shody životopisu a práce.

Vložíte **životopis** a **popis pracovní pozice**. Čtyři specializovaní agenti zpracují vstup sekvenčně a potom vrátí:
- Skóre shody (0–100 s rozpisem hodnocení)
- Seznam nedostatků ve znalostech a certifikacích
- Personalizovanou učební cestu s odkazy na skutečné Microsoft Learn zdroje pro každý nedostatek

**Workflow využívá:**
- **Microsoft Agent Framework** - `WorkflowBuilder` pro orchestraci sekvenčního pipeline
- **Foundry Toolkit pro VS Code** - scaffold, lokální testování, nasazení
- **Model umělé inteligence** (např. `gpt-4.1-mini`) - používaný všemi čtyřmi agenty
- **Microsoft Learn MCP server** - poskytuje skutečné odkazy na učební zdroje pro každou mezeru ve znalostech

---

## Vyberte si svou cestu

> ⚠️ **Pokračujte stejnou cestou, jakou jste použili v Lab 01.**

<details open>
<summary><strong>🅰️ Cesta A - Azure cloud (vyžaduje předplatné Azure)</strong></summary>

| | Detaily |
|---|---|
| **Pro koho je?** | Úspěšně jste dokončili Lab 01 s předplatným Azure |
| **Model** | Azure OpenAI přes Foundry (např. `gpt-4.1-mini`) |
| **Pokryté moduly** | Všechny moduly (00–09) |
| **Nasazení do cloudu?** | ✅ Ano - kompletní end-to-end nasazení |

</details>

<details open>
<summary><strong>🅱️ Cesta B - Foundry Local (není potřeba předplatné Azure)</strong></summary>

| | Detaily |
|---|---|
| **Pro koho je?** | Úspěšně jste dokončili Lab 01 s Foundry Local |
| **Model** | Foundry Local (zdarma, běží na vašem počítači) |
| **Pokryté moduly** | Moduly 00–05 (přeskočit 06–07 - nasazení & cloudová verifikace) |
| **Nasazení do cloudu?** | ❌ Ne - pouze lokální testování přes Agent Inspector |

</details>

---

## Kontrola Lab 01

Lab 02 navazuje přímo na Lab 01. Nejprve dokončete Lab 01, než začnete zde.

Ještě jste nedělali Lab 01? Začněte zde: [Lab 01 - Úvod](../../lab01-single-agent/docs/00-prerequisites.md)

<details open>
<summary><strong>🅰️ Cesta A - Azure cloud</strong></summary>

```powershell
az account show --query "{name:name, id:id}" --output table
```

Pokud to selže, spusťte `az login`. Pak ověřte ve VS Code:

1. `Ctrl+Shift+P` → zadejte **Foundry Toolkit** → potvrďte, že se zobrazí příkazy.
2. Klikněte na ikonu **Foundry Toolkit** → váš projekt a nasazený model zobrazí **Úspěch**.

![Postranní panel Foundry Toolkit ukazující projekt pod Moje zdroje, se otevřeným výběrem Přepnout projekt / Vytvořit projekt](../../../../../translated_images/cs/00-foundry-sidebar-project-model.51036e8b9386e1f4.webp)

> **RBAC:** V Lab 01 jste přiřadili **Foundry User**. Pokud je třeba znovu přiřadit, viz [Lab 01, Modul 1](../../lab01-single-agent/docs/01-setup.md#deploy-a-model--assign-rbac). Role byla dříve pojmenována **Azure AI User** - stejné oprávnění.

</details>

<details open>
<summary><strong>🅱️ Cesta B - Foundry Local</strong></summary>

```powershell
Invoke-WebRequest -Uri "http://localhost:5273/v1/health" -UseBasicParsing | Select-Object StatusCode
```

Očekává se: `StatusCode: 200`. Pokud ne, restartujte Foundry Local z postranního panelu Foundry Toolkit.

> Veškerý inference běží na vašem stroji. Jediný odchozí hovor je nástroj MCP na `https://learn.microsoft.com/api/mcp`.

</details>

---

## Co je nového v Lab 02

| | Lab 01 | Lab 02 |
|--|--------|--------|
| Agenti | 1 | 4 (řetězeno s WorkflowBuilder) |
| Scaffolding šablona | Základní - Agent Framework | Workflows - Agent Framework |
| Nový balíček | - | `mcp` |
| Orchestrace | Jediný konverzační agent | Sekvenční pipeline (WorkflowBuilder) |
| Nový nástroj | - | `search_microsoft_learn_for_plan` (MCP) |

---

**Další:** [01 - Porozumění architektuře →](01-understand-multi-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->