# Modulul 0 - Introducere

⏱️ ~10 min

> [!WARNING]
> **Previzualizare și Limitări:** [Hosted Agents](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) sunt în prezent în **previzualizare publică** - nu sunt recomandate pentru sarcini de producție. Unele caracteristici prezentate în acest atelier se pot schimba pe măsură ce serviciul se apropie de GA.

## Ce vei construi

În acest laborator, extinzi abilitățile cu un singur agent din Laboratorul 01 pentru a construi un **flux de lucru multi-agent** - Evaluatorul de potrivire CV → job.

Vei lipi un **CV** și o **descriere a postului**. Patru agenți specializați procesează intrarea secvențial, apoi returnează:
- Un scor de potrivire (0–100 cu defalcare a punctajului)
- O listă de lacune în abilități și certificări
- Un plan de învățare personalizat cu linkuri reale Microsoft Learn pentru fiecare lacună

**Fluxul de lucru folosește:**
- **Microsoft Agent Framework** - `WorkflowBuilder` pentru orchestrarea secvențială a pipeline-ului
- **Foundry Toolkit pentru VS Code** - schelet, testare locală, implementare
- **Un model AI** (de exemplu, `gpt-4.1-mini`) - folosit de toți cei patru agenți
- **Serverul Microsoft Learn MCP** - oferă linkuri reale către resurse de învățare pentru fiecare lacună de abilitate

---

## Alege-ți calea

> ⚠️ **Continuă pe aceeași cale pe care ai folosit-o în Laboratorul 01.**

<details open>
<summary><strong>🅰️ Calea A - Cloud Azure (necesită abonament Azure)</strong></summary>

| | Detalii |
|---|---|
| **Pentru cine este?** | Ai finalizat Laboratorul 01 folosind un abonament Azure |
| **Model** | Azure OpenAI prin Foundry (de exemplu, `gpt-4.1-mini`) |
| **Module acoperite** | Toate modulele (00–09) |
| **Se implementează în cloud?** | ✅ Da - implementare completă end-to-end |

</details>

<details open>
<summary><strong>🅱️ Calea B - Foundry Local (nu necesită abonament Azure)</strong></summary>

| | Detalii |
|---|---|
| **Pentru cine este?** | Ai finalizat Laboratorul 01 folosind Foundry Local |
| **Model** | Foundry Local (gratuit, rulează local pe mașina ta) |
| **Module acoperite** | Modulele 00–05 (sări peste 06–07 - implementare și verificare cloud) |
| **Se implementează în cloud?** | ❌ Nu - doar testare locală prin Agent Inspector |

</details>

---

## Verificare Laborator 01

Laboratorul 02 se bazează direct pe Laboratorul 01. Finalizează Laboratorul 01 înainte de a începe aici.

Nu ai făcut încă Laboratorul 01? Începe aici: [Laborator 01 - Introducere](../../lab01-single-agent/docs/00-prerequisites.md)

<details open>
<summary><strong>🅰️ Calea A - Cloud Azure</strong></summary>

```powershell
az account show --query "{name:name, id:id}" --output table
```

Dacă acest lucru eșuează, execută `az login`. Apoi verifică în VS Code:

1. `Ctrl+Shift+P` → tastează **Foundry Toolkit** → confirmă că apar comenzile.
2. Apasă pe pictograma **Foundry Toolkit** → proiectul tău și modelul implementat arată **Succeeded**.

![Foundry Toolkit bara laterală arătând proiectul în My Resources, cu picker-ul Switch project / Create project deschis](../../../../../translated_images/ro/00-foundry-sidebar-project-model.51036e8b9386e1f4.webp)

> **RBAC:** Ai atribuit rolul **Foundry User** în Laboratorul 01. Dacă trebuie să îl reasignezi, vezi [Laborator 01, Modulul 1](../../lab01-single-agent/docs/01-setup.md#deploy-a-model--assign-rbac). Rolul era denumit anterior **Azure AI User** - aceleași permisiuni.

</details>

<details open>
<summary><strong>🅱️ Calea B - Foundry Local</strong></summary>

```powershell
Invoke-WebRequest -Uri "http://localhost:5273/v1/health" -UseBasicParsing | Select-Object StatusCode
```

Așteptat: `StatusCode: 200`. Dacă nu, repornește Foundry Local din bara laterală Foundry Toolkit.

> Toată inferența rulează pe mașina ta. Singura apelare externă este instrumentul MCP către `https://learn.microsoft.com/api/mcp`.

</details>

---

## Noutăți în Laboratorul 02

| | Laborator 01 | Laborator 02 |
|--|--------|--------|
| Agenți | 1 | 4 (legate cu WorkflowBuilder) |
| Șablon schelet | Basic - Agent Framework | Workflows - Agent Framework |
| Pachet nou | - | `mcp` |
| Orchestrare | Agent conversațional unic | Pipeline secvențial (WorkflowBuilder) |
| Instrument nou | - | `search_microsoft_learn_for_plan` (MCP) |

---

**Următorul:** [01 - Înțelege arhitectura →](01-understand-multi-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Declinare a responsabilității**:
Acest document a fost tradus folosind serviciul de traducere AI [Co-op Translator](https://github.com/Azure/co-op-translator). În timp ce ne străduim pentru acuratețe, vă rugăm să rețineți că traducerile automate pot conține erori sau inexactități. Documentul original în limba sa nativă trebuie considerat sursa autorizată. Pentru informații critice, se recomandă traducerea profesională realizată de un om. Nu ne asumăm responsabilitatea pentru eventualele neînțelegeri sau interpretări greșite care decurg din utilizarea acestei traduceri.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->