# Moduli 2 - Tengeneza Wakala Mpya Aliyohudumiwa

⏱️ ~5 min

Katika moduli hii, unatumia Foundry Toolkit **kuandaa mradi wa wakala aliyehudumiwa**. Muundo huu huunda muundo mzima wa mradi - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, na usanidi wa kusuluhisha makosa wa VS Code - ili uweze kuzingatia kubinafsisha tabia ya wakala.

> **Dhana kuu:** Folda ya `agent/` katika maabara hii ni mfano wa kile Foundry Toolkit kinachosababisha. Huwezi kuandika faili hizi kutoka mwanzoni.

### Mtiririko wa mchawi wa kuandaa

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

## Hatua 1: Fungua mchawi wa Kuunda Wakala Aliyohudumiwa

1. Bonyeza `Ctrl+Shift+P` kufungua **Palette ya Amri**.
2. Andika: **Foundry Toolkit: Create new Hosted Agent** na ichague.

> **Chaguo mbadala: Unda kupitia Portal ya Foundry**
> Ikiwa unapendelea kivinjari, unaweza kuunda mradi wako katika [https://ai.azure.com](https://ai.azure.com). Mara mradi unapokuwa tayari, rudi VS Code na tumia bar ya Pembeni ya **Foundry Toolkit** kuunganishwa nalo.

> **Mbadala:** Katika bar ya Pembeni ya Foundry Toolkit, pita juu ya **Agents** chini ya mradi wako, bonyeza ikoni ya **+**, kisha chagua **Create in Code With Template**.

## Hatua ya 2: Chagua mipangilio

![Create Hosted Agent from Sample - Agent Details tab showing Language, Framework, Protocol, and Template filters](../../../../../translated_images/sw/02-hosted-agents-sample.0aabd1638936c591.webp)

1. Kwenye sehemu ya urambazaji/chaguzi upande wa kushoto chagua yafuatayo:

| Menyu | Uchaguzi | Maelezo |
|--------|-----------|-------|
| **Lugha** | Python | C# pia inasaidiwa |
| **Mfumo** | Agent Framework | Msingi rahisi wa kuanzia ukitumia Agent Framework SDK |
| **Aina ya API** | Response API | `POST /responses` - mazungumzo, na historia inayosimamiwa na jukwaa |
| **Kiolezo** | Msingi | Msingi rahisi wa kuanzia ukitumia Agent Framework SDK |

2. Baada ya kuchagua, bonyeza **Ifuatayo**

![Create Hosted Agent - Create tab showing Workspace Folder, Folder Name, and Environment Setup options](../../../../../translated_images/sw/02-create-hosted-agents.9f10b6a566df3053.webp)

3. Kwenye dirisha lifuatalo, chagua yafuatayo:

| Menyu | Uchaguzi | Maelezo |
|--------|-----------|-------|
| **Folda ya kazi** | Chagua folda lengwa | Mfano, `/workspace/Foundry_Toolkit_for_VSCode_Lab/` au folda ndogo ndani ya repo hii |
| **Jina la wakala** | Weka jina | Mfano, `executive-summary-agent` |
| **Mpangilio wa Mazingira** | ruka mpangilio kwa sasa |  |

Bonyeza **unda** kuunda wakala wetu. Folda mpya itaundwa yenye jina la wakala mwenyeji.

## Hatua ya 3: Kagua mradi ulioundwa

Baada ya ujenzi kukamilika, hakikisha unaona faili hizi katika Explorer (`Ctrl+Shift+E`):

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

### Faili Muhimu zilizobainishwa

| Faili | Kusudi |
|------|---------|
| `agent.yaml` | Inatangaza wakala kama `kind: hosted`, inaongoza mabadiliko ya mazingira, inaeleza itifaki ya `/responses` |
| `main.py` | Inaunda `FoundryChatClient` → inafunga ndani ya `Agent` yenye maelekezo → hutumikia kupitia `ResponsesHostServer` kwenye bandari 8088 |
| `Dockerfile` | Inatumia `python:3.12-slim`, inasakinisha tegemezi, inaonyesha bandari 8088, inaendesha `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **Muhimu:** Fungua folda ya wakala uliyojengwa moja kwa moja katika VS Code (folda ya `agent/` yenyewe) ili `.vscode/launch.json` na `tasks.json` ziweze kufanya kazi ipasavyo kwa urekebishaji wa F5.

---

### ✅ Sehemu ya Ukaguzi

- [ ] Mradi uliyojengwa umeundwa na faili zote zinazotarajiwa
- [ ] `agent.yaml` inaonyesha `kind: hosted` na `protocol: responses`
- [ ] `main.py` inaingiza `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] Folda ya wakala imefunguliwa katika VS Code kama mzizi wa eneo la kazi

---

**Iliyotangulia:** [01 - Setup](01-setup.md) · **Ifuatayo:** [03 - Configure & Code →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->