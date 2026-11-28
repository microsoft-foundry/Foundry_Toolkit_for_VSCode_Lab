# Foundry Toolkit + Foundry Hostolt Ügynökök Műhely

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

Építsen, teszteljen és telepítsen MI ügynököket a **Microsoft Foundry Agent Service**-hez **Hostolt Ügynökként** – teljes egészében VS Code-ból a **Microsoft Foundry bővítmény** és a **Foundry Toolkit** használatával.

> **A Hostolt Ügynökök jelenleg előnézetben vannak.** A támogatott régiók korlátozottak - lásd a [régió elérhetőségét](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).

> A minden laborban lévő `agent/` mappa **automatikusan generálódik** a Foundry bővítmény által – ezt követően testreszabja a kódot, helyben tesztel, majd telepít.

### 🌐 Többnyelvű támogatás

#### GitHub Action segítségével támogatott (automatizált és mindig naprakész)

<!-- CO-OP TRANSLATOR LANGUAGES TABLE START -->
[Arab](../ar/README.md) | [Bengáli](../bn/README.md) | [Bolgár](../bg/README.md) | [Burmai (Myanmar)](../my/README.md) | [Kínai (egyszerűsített)](../zh-CN/README.md) | [Kínai (hagyományos, Hongkong)](../zh-HK/README.md) | [Kínai (hagyományos, Makaó)](../zh-MO/README.md) | [Kínai (hagyományos, Tajvan)](../zh-TW/README.md) | [Horvát](../hr/README.md) | [Cseh](../cs/README.md) | [Dán](../da/README.md) | [Holland](../nl/README.md) | [Észt](../et/README.md) | [Finn](../fi/README.md) | [Francia](../fr/README.md) | [Német](../de/README.md) | [Görög](../el/README.md) | [Héber](../he/README.md) | [Hindi](../hi/README.md) | [Magyar](./README.md) | [Indonéz](../id/README.md) | [Olasz](../it/README.md) | [Japán](../ja/README.md) | [Kannada](../kn/README.md) | [Khmer](../km/README.md) | [Koreai](../ko/README.md) | [Litván](../lt/README.md) | [Maláj](../ms/README.md) | [Malayalam](../ml/README.md) | [Marathi](../mr/README.md) | [Nepáli](../ne/README.md) | [Nigériai pidgin](../pcm/README.md) | [Norvég](../no/README.md) | [Perzsa (Fárszi)](../fa/README.md) | [Lengyel](../pl/README.md) | [Portugál (Brazília)](../pt-BR/README.md) | [Portugál (Portugália)](../pt-PT/README.md) | [Pandzsábi (Gurmukhi)](../pa/README.md) | [Román](../ro/README.md) | [Orosz](../ru/README.md) | [Szerb (cirill)](../sr/README.md) | [Szlovák](../sk/README.md) | [Szlovén](../sl/README.md) | [Spanyol](../es/README.md) | [Szuahéli](../sw/README.md) | [Svéd](../sv/README.md) | [Tagalog (Filippínó)](../tl/README.md) | [Tamil](../ta/README.md) | [Telugu](../te/README.md) | [Thai](../th/README.md) | [Török](../tr/README.md) | [Ukrán](../uk/README.md) | [Urdu](../ur/README.md) | [Vietnami](../vi/README.md)

> **Inkábban helyben szeretne klónozni?**
>
> Ez a tárház több mint 50 nyelvi fordítást tartalmaz, ami jelentősen megnöveli a letöltési méretet. Ha lefordítások nélkül szeretné klónozni, használja a sparse checkout-ot:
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
> Ez biztosít Önnek minden szükséges fájlt a tanfolyam befejezéséhez sokkal gyorsabb letöltéssel.
<!-- CO-OP TRANSLATOR LANGUAGES TABLE END -->

---

## Architektúra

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

**Folyamat:** A Foundry bővítmény felállítja az ügynököt → Ön testre szabja a kódot és az utasításokat → helyben teszteli az Agent Inspector segítségével → telepíti a Foundry-ba (a Docker képet az ACR-be tolja) → ellenőrzi a Playground-ban.

---

## Mit fog építeni

| Labor | Leírás | Állapot |
|-----|-------------|--------|
| **Labor 01 - Egyszeres Ügynök** | Építse meg a **„Magyarázd el úgy, mintha felsővezető volnék” ügynököt**, tesztelje helyben, majd telepítse a Foundry-ba | ✅ Elérhető |
| **Labor 02 - Több ügynökös munkafolyamat** | Építse meg a **„Önéletrajz → Munkára való alkalmasság értékelő”** ügynököt – 4 ügynök együttműködik az önéletrajz értékelésében és egy tanulási útvonal kidolgozásában | ✅ Elérhető |

---

## Ismerje meg a Felsővezető Ügynököt

Ebben a műhelymunkában megépíti a **„Magyarázd el úgy, mintha felsővezető volnék” ügynököt** – egy MI ügynököt, amely a bonyolult technikai zsargont nyugodt, igazgatósági értekezletre kész összefoglalókká fordítja le. Mert őszinték legyünk, senki a felsővezetésben nem akar hallani az olyanokról, hogy „szál medence kimerülés, amit a v3.2-ben bevezetett szinkron hívások okoztak.”

Ezt az ügynököt olyan esetek után készítettem, amikor a tökéletes posztmortememre az volt a válasz: *„Szóval… elérhetetlen a weboldal vagy sem?”*

### Hogyan működik

Megad egy technikai frissítést. Visszadob egy vezetői összefoglalót – három pontban, zsargon nélkül, veremkövetési hibák nélkül, semmiféle létezési szorongás nélkül. Csak az **ami történt**, a **üzleti hatás**, és a **következő lépés**.

### Nézze meg működés közben

**Ön ezt mondja:**
> „Az API késleltetése megnőtt a szál medence kimerülése miatt, amit a v3.2-ben bevezetett szinkron hívások okoztak.”

**Az ügynök ezt válaszolja:**

> **Vezetői összefoglaló:**
> - **Ami történt:** A legutóbbi kiadás után a rendszer lelassult.
> - **Üzleti hatás:** Néhány felhasználó késést tapasztalt a szolgáltatás használata közben.
> - **Következő lépés:** A változtatást visszavonták, javítás készül az újratelepítés előtt.

### Miért pont ez az ügynök?

Egy egyszerű, egycélú ügynök – tökéletes arra, hogy végigkövesse a hostolt ügynök munkafolyamatát anélkül, hogy bonyolult eszköztárakba bukna bele. És őszintén? Minden mérnöki csapatnak jól jönne egy ilyen.

---

## A műhelymunkák struktúrája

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

> **Megjegyzés:** A minden laborban lévő `agent/` mappát a **Microsoft Foundry bővítmény** generálja, amikor futtatja a Command Palette-ből az `Microsoft Foundry: Create a New Hosted Agent` parancsot. A fájlok ezután testreszabhatók az ügynöke utasításaival, eszközeivel és konfigurációjával. Az 1. laborban bemutatjuk, hogyan kell ezt nulláról újrateremteni.

---

## Kezdés

### 1. Klónozza a tárházat

```bash
git clone https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab.git
cd Foundry_Toolkit_for_VSCode_Lab
```

### 2. Állítson be egy Python virtuális környezetet

```bash
python -m venv venv
```

Aktiválja:

- **Windows (PowerShell):**
  ```powershell
  .\venv\Scripts\Activate.ps1
  ```
- **macOS / Linux:**
  ```bash
  source venv/bin/activate
  ```

### 3. Telepítse a függőségeket

```bash
pip install -r workshop/lab01-single-agent/agent/requirements.txt
```

### 4. Állítsa be a környezeti változókat

Másolja az agent mappán belül az `.env` minta fájlt, és töltse ki az értékeket:

```bash
cp workshop/lab01-single-agent/agent/.env.example workshop/lab01-single-agent/agent/.env
```

Szerkessze az `workshop/lab01-single-agent/agent/.env` fájlt:

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=<your-model-deployment-name>
```

### 5. Kövesse a műhelymunkák laborjait

Minden labor önálló, saját modulokkal. Kezdje a **Labor 01**-gyel az alapok elsajátításához, majd lépjen tovább a **Labor 02**-ra a több-ügynökös munkafolyamatokhoz.

#### Labor 01 - Egyszeres Ügynök ([teljes útmutató](workshop/lab01-single-agent/README.md))

| # | Modul | Link |
|---|--------|------|
| 1 | Olvassa el az előfeltételeket | [00-prerequisites.md](workshop/lab01-single-agent/docs/00-prerequisites.md) |
| 2 | Telepítse a Foundry Toolkit-et és a Foundry bővítményt | [01-setup.md](workshop/lab01-single-agent/docs/01-setup.md) |
| 3 | Hozzon létre egy Foundry projektet | [01-setup.md](workshop/lab01-single-agent/docs/01-setup.md) |
| 4 | Készítsen egy hostolt ügynököt | [02-create-hosted-agent.md](workshop/lab01-single-agent/docs/02-create-hosted-agent.md) |
| 5 | Állítsa be az utasításokat és a környezetet | [03-configure-and-code.md](workshop/lab01-single-agent/docs/03-configure-and-code.md) |
| 6 | Tesztelje helyben | [04-test-locally.md](workshop/lab01-single-agent/docs/04-test-locally.md) |
| 7 | Telepítse a Foundry-ba | [05-deploy-to-foundry.md](workshop/lab01-single-agent/docs/05-deploy-to-foundry.md) |
| 8 | Ellenőrizze a playground-ban | [06-verify-in-playground.md](workshop/lab01-single-agent/docs/06-verify-in-playground.md) |
| 9 | Összegzés és következő lépések | [07-summary.md](workshop/lab01-single-agent/docs/07-summary.md) |
| 10 | Hibakeresés | [08-troubleshooting.md](workshop/lab01-single-agent/docs/08-troubleshooting.md) |

#### Labor 02 - Több-ügynökös munkafolyamat ([teljes útmutató](workshop/lab02-multi-agent/README.md))

| # | Modul | Link |
|---|--------|------|
| 1 | Előfeltételek (Labor 02) | [00-prerequisites.md](workshop/lab02-multi-agent/docs/00-prerequisites.md) |
| 2 | Ismerje meg a több-ügynökös architektúrát | [01-understand-multi-agent.md](workshop/lab02-multi-agent/docs/01-understand-multi-agent.md) |
| 3 | Állítsa fel a több-ügynökös projektet | [02-scaffold-multi-agent.md](workshop/lab02-multi-agent/docs/02-scaffold-multi-agent.md) |
| 4 | Konfigurálja az ügynököket és a környezetet | [03-configure-agents.md](workshop/lab02-multi-agent/docs/03-configure-agents.md) |
| 5 | Orchestration minták | [04-orchestration-patterns.md](workshop/lab02-multi-agent/docs/04-orchestration-patterns.md) |
| 6 | Tesztelje helyben (több ügynök) | [05-test-locally.md](workshop/lab02-multi-agent/docs/05-test-locally.md) |
| 7 | Telepítse a Foundry-ba | [06-deploy-to-foundry.md](workshop/lab02-multi-agent/docs/06-deploy-to-foundry.md) |
| 8 | Ellenőrizze a playground-ban | [07-verify-in-playground.md](workshop/lab02-multi-agent/docs/07-verify-in-playground.md) |
| 9 | Hibakeresés (több ügynök) | [08-troubleshooting.md](workshop/lab02-multi-agent/docs/08-troubleshooting.md) |
| 10 | Összegzés és következő lépések | [09-summary.md](workshop/lab02-multi-agent/docs/09-summary.md) |

---

## Karbantartó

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

## Szükséges engedélyek (gyorsreferencia)

| Forgatókönyv | Szükséges szerepkörök |
|----------|---------------|
| Új Foundry projekt létrehozása | **Azure AI tulajdonos** a Foundry erőforráson |
| Telepítés meglévő projekthez (új erőforrások) | **Azure AI tulajdonos** + **Közreműködő** az előfizetésen |
| Teljesen konfigurált projekthez telepítés | **Olvasó** a fiókon + **Azure AI felhasználó** a projekten |

> **Fontos:** Az Azure `Owner` és `Contributor` szerepkörök csak *kezelői* jogosultságokat tartalmaznak, nem *fejlesztői* (adatműveleti) jogosultságokat. Ügynökök építéséhez és telepítéséhez **Azure AI User** vagy **Azure AI Owner** szerepkör szükséges.

---

## Hivatkozások

- [Gyors kezdés: Az első hosztolt ügynök telepítése (VS Code)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent)
- [Mik azok a hosztolt ügynökök?](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Hosztolt ügynök munkafolyamatok létrehozása VS Code-ban](https://learn.microsoft.com/azure/foundry/agents/how-to/vs-code-agents-workflow-pro-code)
- [Hosztolt ügynök telepítése](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [RBAC a Microsoft Foundry-hoz](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)
- [Architecture Review Agent minta](https://github.com/Azure-Samples/agent-architecture-review-sample) - Valós hosztolt ügynök MCP eszközökkel, Excalidraw diagramokkal és kettős telepítéssel

---


## Licenc

[MIT](../../LICENSE)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->