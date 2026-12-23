# Zana ya Foundry + Warsha ya Wakala Waliopewa Nafasi Foundry

[![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Microsoft Agent Framework](https://img.shields.io/badge/Microsoft%20Agent%20Framework-v1.1.0%2B-5E5ADB?logo=microsoft&logoColor=white)](https://learn.microsoft.com/agent-framework/)
[![Hosted Agents](https://img.shields.io/badge/Hosted%20Agents-Enabled-5E5ADB?logo=microsoft&logoColor=white)](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
[![Microsoft Foundry](https://img.shields.io/badge/Microsoft%20Foundry-Agent%20Service-0078D4?logo=microsoft&logoColor=white)](https://ai.azure.com/)
[![Azure OpenAI](https://img.shields.io/badge/Azure%20OpenAI-GPT--4.1-0078D4?logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/azure/ai-services/openai/)
[![Azure CLI](https://img.shields.io/badge/Azure%20CLI-Required-0078D4?logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/cli/azure/install-azure-cli)
[![Azure Developer CLI](https://img.shields.io/badge/azd-Required-0078D4?logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
[![Docker](https://img.shields.io/badge/Docker-Optional-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Foundry Toolkit](https://img.shields.io/badge/Foundry%20Toolkit-VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Jenga, jaribu, na anzisha mawakala wa AI kwenye **Huduma ya Wakala ya Microsoft Foundry** kama **Wakala Waliopewa Nafasi** - kabisa kutoka VS Code ukitumia **kiongezi cha Microsoft Foundry** na **Zana ya Foundry**.

> **Mawakala Waliopewa Nafasi kwa sasa yapo katika awamu ya maonyesho.** Mikoa inayounga mkono ni chache - ona [upatikanaji wa mikoa](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).

> Folda ya `agent/` ndani ya kila maabara ni **imejengwa moja kwa moja** na kiongezi cha Foundry - kisha ubinafsishe msimbo, jaribu eneo lako, na uzindue.

### 🌐 Usaidizi wa Lugha Nyingi

#### Inasaidiwa kupitia Kitendo cha GitHub (Kiotomatiki & Kitaasisi Kila Wakati)

<!-- CO-OP TRANSLATOR LANGUAGES TABLE START -->
[Kiarabu](../ar/README.md) | [Kibengali](../bn/README.md) | [Kiblgaria](../bg/README.md) | [Kiburma (Myanmar)](../my/README.md) | [Kichina (kilorahisishwa)](../zh-CN/README.md) | [Kichina (cha jadi, Hong Kong)](../zh-HK/README.md) | [Kichina (cha jadi, Macau)](../zh-MO/README.md) | [Kichina (cha jadi, Taiwan)](../zh-TW/README.md) | [Kikroeshia](../hr/README.md) | [Kicheki](../cs/README.md) | [Kidenmaki](../da/README.md) | [Kiholanzi](../nl/README.md) | [Kiestonia](../et/README.md) | [Kifini](../fi/README.md) | [Kifaransa](../fr/README.md) | [Kijerumani](../de/README.md) | [Kigiriki](../el/README.md) | [Kiebrania](../he/README.md) | [Kihindi](../hi/README.md) | [Kihungari](../hu/README.md) | [Kihindonesia](../id/README.md) | [Kiitaliano](../it/README.md) | [Kijapani](../ja/README.md) | [Kikannada](../kn/README.md) | [Kikmeri](../km/README.md) | [Kikorea](../ko/README.md) | [Kilithuania](../lt/README.md) | [Kimalay](../ms/README.md) | [Kimalayalam](../ml/README.md) | [Kimarathi](../mr/README.md) | [Kinepali](../ne/README.md) | [Pidgin ya Nigeria](../pcm/README.md) | [Kinorwe](../no/README.md) | [Kiajemi (Farsi)](../fa/README.md) | [Kipolishi](../pl/README.md) | [Kireno (Brazil)](../pt-BR/README.md) | [Kireno (Portugal)](../pt-PT/README.md) | [Kipunjabi (Gurmukhi)](../pa/README.md) | [Kiromania](../ro/README.md) | [Kirusi](../ru/README.md) | [Kiserbia (Cyrillic)](../sr/README.md) | [Kislovakia](../sk/README.md) | [Kislovenia](../sl/README.md) | [Kihispania](../es/README.md) | [Kiswahili](./README.md) | [Kiswidi](../sv/README.md) | [Kitagalog (Kifilipino)](../tl/README.md) | [Kitamili](../ta/README.md) | [Kitelugu](../te/README.md) | [Kithai](../th/README.md) | [Kituruki](../tr/README.md) | [Kiukrania](../uk/README.md) | [Kiurdu](../ur/README.md) | [Kivietinamu](../vi/README.md)

> **Unapendelea Kuigiza Kwenye Kompyuta Binafsi?**
>
> Hifadhi hii ina tafsiri za lugha 50+ ambazo huongeza kiasi cha kupakua kwa kiasi kikubwa. Ili kuiga bila tafsiri, tumia sparse checkout:
>
> **Bash / macOS / Linux:**
> ```bash
> git clone --filter=blob:none --sparse https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab.git
> cd Foundry_Toolkit_for_VSCode_Lab
> git sparse-checkout set --no-cone '/*' '!translations' '!translated_images'
> ```
>
> **CMD (Windows):**
> ```cmd
> git clone --filter=blob:none --sparse https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab.git
> cd Foundry_Toolkit_for_VSCode_Lab
> git sparse-checkout set --no-cone "/*" "!translations" "!translated_images"
> ```
>
> Hii inakupa kila kitu unachohitaji kukamilisha kozi kwa kupakua kwa kasi zaidi.
<!-- CO-OP TRANSLATOR LANGUAGES TABLE END -->

---

## Muundo

```mermaid
flowchart TB
    subgraph Local["Local Development (VS Code)"]
        direction TB
        FE["Microsoft Foundry
        Extension"]
        FoundryToolkit["Foundry Toolkit
        Extension"]
        Scaffold["Scaffolded Agent Code
        (main.py · agent.yaml · Dockerfile)"]
        Inspector["Agent Inspector
        (Local Testing)"]
        FE -- "Create New
        Hosted Agent" --> Scaffold
        Scaffold -- "F5 Debug" --> Inspector
        FoundryToolkit -.- Inspector
    end

    subgraph Cloud["Microsoft Foundry"]
        direction TB
        ACR["Azure Container
        Registry"]
        AgentService["Foundry Agent Service
        (Hosted Agent Runtime)"]
        Model["Azure OpenAI
        (gpt-4.1 / gpt-4.1-mini)"]
        Playground["Foundry Playground
        & VS Code Playground"]
        ACR --> AgentService
        AgentService -- "/responses API" --> Model
        AgentService --> Playground
    end

    Scaffold -- "Deploy
    (Docker build + push)" --> ACR
    Inspector -- "POST /responses
    (localhost:8088)" --> Scaffold
    Playground -- "Test prompts" --> AgentService

    style Local fill:#f0f4ff,stroke:#4a6cf7,stroke-width:2px
    style Cloud fill:#fff4e6,stroke:#f59e0b,stroke-width:2px
```

**Mtiririko:** Kiongezi cha Foundry kinajenga wakala → wewe ubinafsishe msimbo & maagizo → jaribu ndani kwa Agent Inspector → anzisha kwenye Foundry (picha ya Docker inapandikizwa ACR) → hakiki kwenye Playground.

---

## Kile utakachojenga

| Maabara | Maelezo | Hali |
|-----|-------------|--------|
| **Maabara 01 - Wakala Mmoja** | Jenga **"Eleza Kama Mimi ni Mkurugenzi" Wakala**, jaribu ndani, na anzisha kwa Foundry | ✅ Inapatikana |
| **Maabara 02 - Mtiririko wa Wakala Wengi** | Jenga **"Tathmini ya Kupata Kazi Kutoka kwa Wasifu"** - mawakala 4 wanafanya kazi pamoja kutathmini usawa wa wasifu na kutengeneza ramani ya kujifunza | ✅ Inapatikana |

---

## Kutana na Wakala Mkurugenzi

Katika warsha hii utajenga **"Eleza Kama Mimi ni Mkurugenzi" Wakala** - wakala wa AI anayechukua maneno magumu ya kiufundi na kuyaeleza upya kwa muhtasari tulivu, unaofaa kwa mkutano wa bodi. Maana tuseme kweli, hakuna mtu kwenye ngazi ya juu anayetaka kusikia kuhusu "uchokozi wa thread pool ulio sababishwa na simu za synchronous zilizozinduliwa katika v3.2."

Nimejenga wakala huyu baada ya matukio mengi ambapo ripoti yangu kamili ya baada ya tukio ilipata jibu: *"Basi... tovuti imeshakufa au bado ipo hai?"*

### Jinsi inavyofanya kazi

Unampa taarifa ya kisasa ya kiufundi. Anarejeshea muhtasari wa mkurugenzi - pointi tatu, bila mchanganyiko wa maneno magumu, bila nyaraka za makosa, wala hofu ya maisha. Kila kitu ni **kilichotokea**, **athari za biashara**, na **hatua inayofuata**.

### Tazama inavyofanya kazi

**Unasema:**
> "Muda wa majibu ya API umeongezeka kutokana na uchokozi wa thread pool ulio sababishwa na simu za synchronous zilizoanzishwa katika v3.2."

**Wakala anajibu:**

> **Muhtasari wa Mkurugenzi:**
> - **Kilichotokea:** Baada ya toleo la hivi karibuni, mfumo ulichelewa.
> - **Athari za biashara:** Baadhi ya watumiaji walikumbwa na kuchelewa walipotumia huduma.
> - **Hatua inayofuata:** Mabadiliko yamerejeshwa nyuma na suluhisho linaandaliwa kabla ya uzindishaji tena.

### Kwa nini wakala huyu?

Ni wakala rahisi, mwenye lengo moja - kamilifu kwa kujifunza mtiririko wa wakala anayepewa nafasi kutoka mwanzo hadi mwisho bila kupotelea katika minyororo ngumu ya zana. Na ukweli ni kwamba? Kila timu ya uhandisi inaweza kutumia wakala huyu.

---

## Muundo wa warsha

```
📂 Foundry_Toolkit_for_VSCode_Lab/
├── 📄 README.md                      ← You are here
└── 📂 workshop/
    ├── 📂 lab01-single-agent/        ← Full lab: docs + agent code
    │   ├── README.md                 ← Hands-on lab instructions
    │   ├── 📂 docs/                  ← Step-by-step tutorial modules
    │   │   ├── 00-prerequisites.md
    │   │   ├── 01-setup.md
    │   │   ├── 02-create-hosted-agent.md
    │   │   ├── 03-configure-and-code.md
    │   │   ├── 04-test-locally.md
    │   │   ├── 05-deploy-to-foundry.md
    │   │   ├── 06-verify-in-playground.md
    │   │   ├── 07-summary.md
    │   │   └── 08-troubleshooting.md
    │   └── 📂 agent/                 ← Reference solution (auto-scaffolded by Foundry extension)
    │       ├── agent.yaml
    │       ├── Dockerfile
    │       ├── main.py
    │       └── requirements.txt
    └── 📂 lab02-multi-agent/         ← Resume → Job Fit Evaluator
        ├── README.md                 ← Hands-on lab instructions (end-to-end)
        ├── 📂 docs/                  ← Step-by-step tutorial modules
        │   ├── 00-prerequisites.md
        │   ├── 01-understand-multi-agent.md
        │   ├── 02-scaffold-multi-agent.md
        │   ├── 03-configure-agents.md
        │   ├── 04-orchestration-patterns.md
        │   ├── 05-test-locally.md
        │   ├── 06-deploy-to-foundry.md
        │   ├── 07-verify-in-playground.md
        │   ├── 08-troubleshooting.md
        │   └── 09-summary.md
        └── 📂 PersonalCareerCopilot/ ← Reference solution (multi-agent workflow)
            ├── agent.yaml
            ├── Dockerfile
            ├── main.py
            └── requirements.txt
```

> **Kumbuka:** Folda ya `agent/` ndani ya kila maabara ni ile ambayo **kiongezi cha Microsoft Foundry** kinazalisha unapotekeleza `Microsoft Foundry: Create a New Hosted Agent` kutoka kwenye Command Palette. Faili kisha hubinafsishwa na maagizo, zana, na usanidi wa wakala wako. Maabara 01 inakuongoza kujenga hii kutoka mwanzo.

---

## Kuanzia

### 1. Nakili hifadhi hii

```bash
git clone https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab.git
cd Foundry_Toolkit_for_VSCode_Lab
```

### 2. Anzisha mazingira ya Python virtual

```bash
python -m venv venv
```

Shinikiza:

- **Windows (PowerShell):**
  ```powershell
  .\venv\Scripts\Activate.ps1
  ```
- **macOS / Linux:**
  ```bash
  source venv/bin/activate
  ```

### 3. Sakinisha vitengo vinavyotegemezwa

```bash
pip install -r workshop/lab01-single-agent/agent/requirements.txt
```

### 4. Sanidi mazingira ya vigezo

Nakili faili mfano `.env` ndani ya folda ya wakala na jaza thamani zako:

```bash
cp workshop/lab01-single-agent/agent/.env.example workshop/lab01-single-agent/agent/.env
```

Hariri `workshop/lab01-single-agent/agent/.env`:

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=<your-model-deployment-name>
```

### 5. Fuata maabara za warsha

Kila maabara ni huru yenye moduli zake. Anza na **Maabara 01** kujifunza misingi, kisha hama kwenda **Maabara 02** kwa mtiririko wa mawakala wengi.

#### Maabara 01 - Wakala Mmoja ([maelekezo kamili](workshop/lab01-single-agent/README.md))

| # | Moduli | Kiungo |
|---|--------|------|
| 1 | Soma yale yanayohitajika | [00-prerequisites.md](workshop/lab01-single-agent/docs/00-prerequisites.md) |
| 2 | Sakinisha Zana ya Foundry & kiongezi cha Foundry | [01-setup.md](workshop/lab01-single-agent/docs/01-setup.md) |
| 3 | Tengeneza mradi wa Foundry | [01-setup.md](workshop/lab01-single-agent/docs/01-setup.md) |
| 4 | Tengeneza wakala aliyepewa nafasi | [02-create-hosted-agent.md](workshop/lab01-single-agent/docs/02-create-hosted-agent.md) |
| 5 | Sanidi maagizo & mazingira | [03-configure-and-code.md](workshop/lab01-single-agent/docs/03-configure-and-code.md) |
| 6 | Jaribu ndani | [04-test-locally.md](workshop/lab01-single-agent/docs/04-test-locally.md) |
| 7 | Anzisha kwa Foundry | [05-deploy-to-foundry.md](workshop/lab01-single-agent/docs/05-deploy-to-foundry.md) |
| 8 | Hakiki kwenye uwanja wa michezo | [06-verify-in-playground.md](workshop/lab01-single-agent/docs/06-verify-in-playground.md) |
| 9 | Muhtasari & hatua zinazofuata | [07-summary.md](workshop/lab01-single-agent/docs/07-summary.md) |
| 10 | Tatizo la utatuzi | [08-troubleshooting.md](workshop/lab01-single-agent/docs/08-troubleshooting.md) |

#### Maabara 02 - Mtiririko wa Wakala Wengi ([maelekezo kamili](workshop/lab02-multi-agent/README.md))

| # | Moduli | Kiungo |
|---|--------|------|
| 1 | Masharti (Maabara 02) | [00-prerequisites.md](workshop/lab02-multi-agent/docs/00-prerequisites.md) |
| 2 | Elewa muundo wa mawakala wengi | [01-understand-multi-agent.md](workshop/lab02-multi-agent/docs/01-understand-multi-agent.md) |
| 3 | Jenga mradi wa mawakala wengi | [02-scaffold-multi-agent.md](workshop/lab02-multi-agent/docs/02-scaffold-multi-agent.md) |
| 4 | Sanidi mawakala & mazingira | [03-configure-agents.md](workshop/lab02-multi-agent/docs/03-configure-agents.md) |
| 5 | Mifumo ya kuongoza mtiririko | [04-orchestration-patterns.md](workshop/lab02-multi-agent/docs/04-orchestration-patterns.md) |
| 6 | Jaribu ndani (mawakala wengi) | [05-test-locally.md](workshop/lab02-multi-agent/docs/05-test-locally.md) |
| 7 | Anzisha kwa Foundry | [06-deploy-to-foundry.md](workshop/lab02-multi-agent/docs/06-deploy-to-foundry.md) |
| 8 | Hakiki kwenye uwanja wa michezo | [07-verify-in-playground.md](workshop/lab02-multi-agent/docs/07-verify-in-playground.md) |
| 9 | Tatizo la utatuzi (mawakala wengi) | [08-troubleshooting.md](workshop/lab02-multi-agent/docs/08-troubleshooting.md) |
| 10 | Muhtasari & hatua zinazofuata | [09-summary.md](workshop/lab02-multi-agent/docs/09-summary.md) |

---

## Msimamizi

<table>
<tr>
    <td align="center"><a href="https://github.com/ShivamGoyal03">
        <img src="https://github.com/ShivamGoyal03.png" width="100px;" alt="Shivam Goyal"/><br />
        <sub><b>Shivam Goyal</b></sub>
    </a><br />
    </td>
</tr>
</table>

---

## Ruhusa zinazohitajika (marejeo ya haraka)

| Hali | Nafasi Zinazohitajika |
|----------|---------------|
| Tengeneza mradi mpya wa Foundry | **Azure AI Owner** kwenye rasilimali ya Foundry |
| Anzisha katika mradi uliopo (rasilimali mpya) | **Azure AI Owner** + **Contributor** kwenye usajili |
| Anzisha kwenye mradi uliosanidiwa kabisa | **Reader** kwenye akaunti + **Azure AI User** kwenye mradi |

> **Muhimu:** Nafasi za Azure `Owner` na `Contributor` zina ruhusa za *usimamizi* tu, si ruhusa za *maendeleo* (hatua za data). Unahitaji **Mtumiaji wa Azure AI** au **Mmiliki wa Azure AI** kujenga na kuanzisha mawakala.

---

## Marejeleo

- [Anza Haraka: Anzisha wakala wako wa kwanza mwenyeji (VS Code)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent)
- [Mawakala wenyeji ni nini?](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Tengeneza taratibu za wakala mwenyeji katika VS Code](https://learn.microsoft.com/azure/foundry/agents/how-to/vs-code-agents-workflow-pro-code)
- [Anzisha wakala mwenyeji](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [RBAC kwa Microsoft Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)
- [Mfano wa Wakala wa Mapitio ya Miundo](https://github.com/Azure-Samples/agent-architecture-review-sample) - Wakala halisi mwenyeji na zana za MCP, michoro ya Excalidraw, na uanzishaji mara mbili

---


## Leseni

[MIT](../../LICENSE)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->