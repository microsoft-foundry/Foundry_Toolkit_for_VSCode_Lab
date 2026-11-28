# Moduli 2 - Tengeneza Mradi wa Wakala Wengi

⏱️ ~5 min

Katika moduli hii, unatumia [Foundry Toolkit for VS Code](https://aka.ms/foundrytk) ku **tengeneza mradi wa wakala wengi**. Msaidizi hutengeneza `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`, na usanidi wa kutatua matatizo wa VS Code - ili uweze kuzingatia kuunganisha mtiririko wa kazi wa wakala 4 katika Moduli 3.

> **Dhana kuu:** Ngozi ni kipande cha kazi chenye wakala mmoja. Unabadili mantiki ya kielekezi na grafu ya `WorkflowBuilder` katika Moduli 3. Haufanyi maandishi ya msingi kutoka mwanzo.

> **Utekelezaji wa rejea:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) ni mfano kamili wa kazi. Tumia kulinganisha kazi yako unapoendelea.

### Mtiririko wa msaidizi wa ngozi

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

## Hatua 1: Fungua msaidizi wa Tengeneza Wakala Anayehudumiwa

1. Bonyeza `Ctrl+Shift+P` kufungua **Komandi Palette**.
2. Andika: **Foundry Toolkit: Create new Hosted Agent** na ichague.
3. Msaidizi hufunguka kwenye kichupo cha **Agent Details**.

> **Mbadala:** Bonyeza ikoni ya **Foundry Toolkit** katika Ukanda wa Shughuli → bonyeza ikoni ya **+** upande wa **Hosted Agents** → **Create New Hosted Agent**.

---

## Hatua 2: Chagua mipangilio

![Tengeneza Wakala Anayehudumiwa kutoka Sampuli - kichupo cha Maelezo ya Wakala chenye kiolezo cha Mtiririko wa Kazi kimechaguliwa](../../../../../translated_images/sw/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. Katika sehemu ya urambazaji/ chaguzi upande wa kushoto chagua yafuatayo:

| Menyu | Uchaguzi | Maelezo |
|--------|-----------|-------|
| **Lugha** | Python | C# (.NET) pia inasaidiwa |
| **Mfumo** | Agent Framework | Hutolewa `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **Aina ya API** | Response API | `POST /responses` - historia inayosimamiwa na jukwaa, msaada wa utiririshaji |
| **Kiolezo** | **Mtiririko wa Kazi** | Huita maombi kupitia mawakala wengi mfululizo |

2. Baada ya kuchagua, bonyeza **Next**

![Tengeneza Wakala Anayehudumiwa kutoka Sampuli - kichupo cha Tengeneza kinachoonyesha PersonalCareerCopilot kama jina la folda](../../../../../translated_images/sw/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. Katika dirisha lifuatalo, chagua yafuatayo:

| Menyu | Uchaguzi | Maelezo |
|--------|-----------|-------|
| **Folda ya Kazi** | Vinjari hadi folda lengwa | mfano, `workshop/lab02-multi-agent/` katika hifadhi hii |
| **Jina la Wakala** | `PersonalCareerCopilot` | Hii hutumika kama jina la saraka ya mradi |
| **Utekelezaji wa Modeli** | Chagua modeli ulioitekeleza | mfano, `gpt-4.1-mini` kutoka Lab 01 |

4. Bonyeza **Create** kuunda mradi. VS Code hutengeneza mafaili na kufungua folda.

> **Kipendekezo:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) huleta uwiano mzuri kati ya kasi na ubora kwa maendeleo ya wakala wengi.

---

## Hatua 3: Kagua mradi ulioanzishwa

Baada ya kukamilika kuundwa, hakikisha unaona mafaili haya katika Explorer (`Ctrl+Shift+E`):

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

> **Muhimu:** Fungua folda hii ya ngozi moja kwa moja katika VS Code ili `.vscode/launch.json` na `tasks.json` ziwe halali kwa kutatua matatizo kwa F5.

### Mafaili muhimu yaliyoelezewa

| Faili | Kusudi |
|------|---------|
| `agent.yaml` | HUTANGAZA `kind: hosted`, huunganisha mabadiliko ya mazingira, hufafanua itifaki ya `/responses` |
| `main.py` | Stub: wakala mmoja wa `FoundryChatClient` → `Agent` → `ResponsesHostServer`. Unabadilisha huu kuwa mawakala 4 + `WorkflowBuilder` katika Moduli 3 |
| `Dockerfile` | `python:3.12-slim`, huweka `requirements.txt`, huonesha lango 8088, huendesha `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **Rejea:** Tazama [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) na [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) kwa maudhui kamili yaliyotengenezwa.

---

### ✅ Kituo cha Kuchunguza

- [ ] Msaidizi wa ngozi umekamilika - saraka mpya ya mradi inaonekana kwenye Explorer
- [ ] Mafaili yote yanayotarajiwa yapo: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` inaonyesha `kind: hosted` na `protocol: responses`
- [ ] `main.py` inaleta `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] Folda ya ngozi imefunguliwa kama mzizi wa workspace wa VS Code
- [ ] Unaelewa `main.py` ni stub - `WorkflowBuilder` itaongezwa katika Moduli 3

---

**Iliyotangulia:** [01 - Elewa Miundo ya Wakala Wengi](01-understand-multi-agent.md) · **Inayofuata:** [03 - Sanidi Mawaidha & Mazingira →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->