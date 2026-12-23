# Modul 0 - Úvod

⏱️ ~10 min

> [!WARNING]
> **Náhľad a obmedzenia:** [Hosted Agents](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) sú momentálne v **verzii verejného náhľadu** - neodporúča sa pre produkčné pracovné záťaže. Niektoré funkcie zobrazené v tomto workshope sa môžu meniť, keď služba prejde do GA.

## Čo si vybudujete

V tomto laboratóriu rozšírite zručnosti jedného agenta z Lab 01 a vytvoríte **workflow viacerých agentov** - evaluátor zhody životopisu na pracovnú pozíciu.

Vložíte sem **životopis** a **popis pracovnej pozície**. Štyria špecializovaní agenti spracujú vstupy postupne a potom vrátia:
- Skóre zhody (0–100 so zloženým hodnotením)
- Zoznam rozdielov v zručnostiach a certifikáciách
- Personalizovanú cestu učenia s reálnymi odkazmi na Microsoft Learn pre každý rozdiel

**Workflow používa:**
- **Microsoft Agent Framework** - `WorkflowBuilder` pre sekvenčnú orchestráciu pipeline
- **Foundry Toolkit pre VS Code** - scaffold, testovanie lokálne, nasadenie
- **AI model** (napr. `gpt-4.1-mini`) - používaný všetkými štyrmi agentmi
- **Microsoft Learn MCP server** - poskytuje reálne odkazy na vzdelávacie zdroje pre každý rozdiel v zručnostiach

---

## Vyberte si svoju cestu

> ⚠️ **Pokračujte tou istou cestou, akú ste použili v Lab 01.**

<details open>
<summary><strong>🅰️ Cesta A - Azure cloud (vyžaduje Azure predplatné)</strong></summary>

| | Podrobnosti |
|---|---|
| **Pre koho je táto cesta?** | Dokončili ste Lab 01 s Azure predplatným |
| **Model** | Azure OpenAI cez Foundry (napr. `gpt-4.1-mini`) |
| **Pokryté moduly** | Všetky moduly (00–09) |
| **Nasadiť do cloudu?** | ✅ Áno - plné end-to-end nasadenie |

</details>

<details open>
<summary><strong>🅱️ Cesta B - Foundry Local (nevyžaduje Azure predplatné)</strong></summary>

| | Podrobnosti |
|---|---|
| **Pre koho je táto cesta?** | Dokončili ste Lab 01 pomocou Foundry Local |
| **Model** | Foundry Local (zadarmo, beží na vašom počítači) |
| **Pokryté moduly** | Moduly 00–05 (preskočte 06–07 - nasadenie a overovanie v cloude) |
| **Nasadiť do cloudu?** | ❌ Nie - len lokálne testovanie cez Agent Inspector |

</details>

---

## Kontrola Lab 01

Lab 02 nadväzuje priamo na Lab 01. Najskôr dokončite Lab 01 predtým, ako začnete tu.

Ešte ste neurobili Lab 01? Začnite tu: [Lab 01 - Úvod](../../lab01-single-agent/docs/00-prerequisites.md)

<details open>
<summary><strong>🅰️ Cesta A - Azure cloud</strong></summary>

```powershell
az account show --query "{name:name, id:id}" --output table
```

Ak to zlyhá, spustite `az login`. Potom overte vo VS Code:

1. `Ctrl+Shift+P` → zadajte **Foundry Toolkit** → potvrďte, že sa zobrazia príkazy.
2. Kliknite na ikonu **Foundry Toolkit** → váš projekt a nasadený model ukazuje **Succeeded**.

![Foundry Toolkit bočný panel ukazujúci projekt pod Moje zdroje, s otvoreným výberom Prepnúť projekt / Vytvoriť projekt](../../../../../translated_images/sk/00-foundry-sidebar-project-model.51036e8b9386e1f4.webp)

> **RBAC:** Priradili ste **Foundry User** v Lab 01. Ak potrebujete opätovne priradiť, pozrite [Lab 01, Modul 1](../../lab01-single-agent/docs/01-setup.md#deploy-a-model--assign-rbac). Rola sa predtým volala **Azure AI User** - rovnaké oprávnenia.

</details>

<details open>
<summary><strong>🅱️ Cesta B - Foundry Local</strong></summary>

```powershell
Invoke-WebRequest -Uri "http://localhost:5273/v1/health" -UseBasicParsing | Select-Object StatusCode
```

Očakávané: `StatusCode: 200`. Ak nie, reštartujte Foundry Local z bočného panela Foundry Toolkit.

> Všetka inferencia beží na vašom počítači. Jediný odchádzajúci hovor je MCP nástroja na `https://learn.microsoft.com/api/mcp`.

</details>

---

## Čo je nové v Lab 02

| | Lab 01 | Lab 02 |
|--|--------|--------|
| Agent | 1 | 4 (spojené s WorkflowBuilder) |
| Šablóna scaffoldu | Základná - Agent Framework | Workflows - Agent Framework |
| Nový balík | - | `mcp` |
| Orchestration | Jeden konverzačný agent | Sekvenčná pipeline (WorkflowBuilder) |
| Nový nástroj | - | `search_microsoft_learn_for_plan` (MCP) |

---

**Ďalej:** [01 - Pochopiť architektúru →](01-understand-multi-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->