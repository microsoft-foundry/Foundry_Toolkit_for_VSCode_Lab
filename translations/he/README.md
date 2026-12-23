# סדנת Foundry Toolkit + סוכני Foundry מתארחים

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

בנו, בדקו ופרסמו סוכני AI ל**שירות סוכנים של Microsoft Foundry** כסוכנים **מתארחים** — הכל ב-VS Code באמצעות **ההרחבה Microsoft Foundry** ו-**Foundry Toolkit**.

> **הסוכנים המתארחים נמצאים כרגע בבצורת תצוגה מוקדמת.** האזורים הנתמכים מוגבלים - ראה [זמינות אזורים](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).

> תיקיית `agent/` בתוך כל מעבדה היא **מונחת אוטומטית** על ידי ההרחבה Foundry — לאחר מכן אתה מתאים את הקוד, בודק מקומית, ומפרסם.

### 🌐 תמיכה רב-שפתית

#### נתמך דרך GitHub Action (אוטומטי ותמיד מעודכן)

<!-- CO-OP TRANSLATOR LANGUAGES TABLE START -->
[ערבית](../ar/README.md) | [בנגלית](../bn/README.md) | [בולגרית](../bg/README.md) | [בורמזית (מיאנמר)](../my/README.md) | [סינית (מפושטת)](../zh-CN/README.md) | [סינית (מסורתית, הונג קונג)](../zh-HK/README.md) | [סינית (מסורתית, מקאו)](../zh-MO/README.md) | [סינית (מסורתית, טאיוואן)](../zh-TW/README.md) | [קרואטית](../hr/README.md) | [צ'כית](../cs/README.md) | [דנית](../da/README.md) | [הולנדית](../nl/README.md) | [אסטונית](../et/README.md) | [פינית](../fi/README.md) | [צרפתית](../fr/README.md) | [גרמנית](../de/README.md) | [יוונית](../el/README.md) | [עברית](./README.md) | [הינדי](../hi/README.md) | [הונגרית](../hu/README.md) | [אינדונזית](../id/README.md) | [איטלקית](../it/README.md) | [יפנית](../ja/README.md) | [קאנדה](../kn/README.md) | [חמר](../km/README.md) | [קוריאנית](../ko/README.md) | [ליטאית](../lt/README.md) | [מלאית](../ms/README.md) | [מלאיאלאם](../ml/README.md) | [מרטהית](../mr/README.md) | [נפאלית](../ne/README.md) | [פידג'ין ניגרית](../pcm/README.md) | [נורווגית](../no/README.md) | [פרסית (פרסי)](../fa/README.md) | [פולנית](../pl/README.md) | [פורטוגזית (ברזיל)](../pt-BR/README.md) | [פורטוגזית (פורטוגל)](../pt-PT/README.md) | [פונג'אבית (גורמוכי)](../pa/README.md) | [רומנית](../ro/README.md) | [רוסית](../ru/README.md) | [סרבית (קירילית)](../sr/README.md) | [סלובקית](../sk/README.md) | [סלובנית](../sl/README.md) | [ספרדית](../es/README.md) | [סווהילי](../sw/README.md) | [שוודית](../sv/README.md) | [טגלוג (פיליפינית)](../tl/README.md) | [טמילית](../ta/README.md) | [טלוגו](../te/README.md) | [תאית](../th/README.md) | [טורקית](../tr/README.md) | [אוקראינית](../uk/README.md) | [אורדו](../ur/README.md) | [וייטנאמית](../vi/README.md)

> **מעדיפים לשכפל מקומית?**
>
> מאגר זה כולל למעלה מ-50 תרגומים, מה שמגדיל משמעותית את גודל ההורדה. לשכפול ללא תרגומים, השתמש ב-sparse checkout:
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
> זה נותן לך את כל מה שצריך כדי להשלים את הקורס במהירות הורדה מהירה הרבה יותר.
<!-- CO-OP TRANSLATOR LANGUAGES TABLE END -->

---

## ארכיטקטורה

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

**זרימה:** הרחבת Foundry מטפלת בבניית הסוכן → אתה מתאים את הקוד והוראות → מבחן מקומי עם Agent Inspector → פריסה ל-Foundry (תמונת Docker נדחפת ל-ACR) → אימות ב-Playground.

---

## מה תבנה

| מעבדה | תיאור | מצב |
|-----|-------------|--------|
| **מעבדה 01 - סוכן יחיד** | בנה את סוכן **"הסבר כאילו אני מנכ"ל"**, בדוק אותו מקומית, ופרוס ל-Foundry | ✅ זמין |
| **מעבדה 02 - תהליך עבודה רב-סוכני** | בנה את **"קורות חיים → מעריך התאמת תפקיד"** - 4 סוכנים משתפים פעולה לדרג התאמת קורות חיים וליצור מפת דרכים ללמידה | ✅ זמין |

---

## הכירו את הסוכן המנכ"ל

בסדנה זו תבנה את הסוכן **"הסבר כאילו אני מנכ"ל"** — סוכן AI שלוקח שפה טכנית מסובכת ומתרגם לסיכומים רגועים ומוכנים לישיבות דירקטוריון. כי בואו נהיה כנים, אף אחד ב-C-suite לא רוצה לשמוע על "התפ Exhaustion של thread pool שנגרם על ידי קריאות סינכרוניות שהוכנסו בגרסת v3.2."

בניתי את הסוכן הזה אחרי יותר מדי מקרים שבהם הפוסט-מורמולד שלי נענה בתגובה: *"אז... האם האתר נפל או לא?"*

### איך זה עובד

מזינים אליו עדכון טכני. הוא מחזיר סיכום מנהלים - שלוש נקודות בולטות, בלי ז'רגון, בלי עקבות מחסני זיכרון, בלי ייאוש קיומי. רק **מה קרה**, **השפעה עסקית**, ו**הצעד הבא**.

### ראה את זה בפעולה

**אתה אומר:**
> "השהיית ה-API עלתה בגלל התפ Exhaustion של thread pool שנגרם על ידי קריאות סינכרוניות שהוכנסו בגרסת v3.2."

**הסוכן משיב:**

> **סיכום מנהלים:**
> - **מה קרה:** לאחר השחרור האחרון, המערכת האטה.
> - **השפעה עסקית:** כמה משתמשים חוו עיכובים בשירות.
> - **הצעד הבא:** השינוי בוטל ותיקון מתכונן לפני הפריסה מחדש.

### למה הסוכן הזה?

זה סוכן פשוט למטרה אחת — מושלם ללימוד תהליך העבודה של סוכן מתארח מקצה לקצה בלי להסתבך בשרשראות כלים מורכבות. וכנות? כל צוות הנדסי יכול להשתמש באחד כזה.

---

## מבנה הסדנה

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

> **הערה:** תיקיית `agent/` בתוך כל מעבדה היא מה שההרחבה **Microsoft Foundry** יוצרת כשמריצים את `Microsoft Foundry: Create a New Hosted Agent` מפלטת הפקודות. הקבצים מותאמים אז עם הוראות, כלים וקונפיגורציה של הסוכן שלך. מעבדה 01 מובילה אותך בצעד אחר צעד ליצירה מאפס.

---

## התחלה

### 1. שכפל את המאגר

```bash
git clone https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab.git
cd Foundry_Toolkit_for_VSCode_Lab
```

### 2. הקם סביבה וירטואלית עבור Python

```bash
python -m venv venv
```

הפעל אותה:

- **Windows (PowerShell):**
  ```powershell
  .\venv\Scripts\Activate.ps1
  ```
- **macOS / Linux:**
  ```bash
  source venv/bin/activate
  ```

### 3. התקן תלותיות

```bash
pip install -r workshop/lab01-single-agent/agent/requirements.txt
```

### 4. הגדר משתני סביבה

העתק את קובץ הדוגמה `.env` לתוך תיקיית הסוכן ומלא את הערכים שלך:

```bash
cp workshop/lab01-single-agent/agent/.env.example workshop/lab01-single-agent/agent/.env
```

ערוך את `workshop/lab01-single-agent/agent/.env`:

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=<your-model-deployment-name>
```

### 5. עקוב אחרי סדנת המעבדות

כל מעבדה עצמאית עם המודולים שלה. התחל עם **מעבדה 01** ללימוד היסודות, ואז המשך ל-**מעבדה 02** של תהליכי עבודה רב-סוכניים.

#### מעבדה 01 - סוכן יחיד ([הוראות מלאות](workshop/lab01-single-agent/README.md))

| # | מודול | קישור |
|---|--------|------|
| 1 | קרא את הדרישות המוקדמות | [00-prerequisites.md](workshop/lab01-single-agent/docs/00-prerequisites.md) |
| 2 | התקן Foundry Toolkit והרחבה Foundry | [01-setup.md](workshop/lab01-single-agent/docs/01-setup.md) |
| 3 | צור פרויקט Foundry | [01-setup.md](workshop/lab01-single-agent/docs/01-setup.md) |
| 4 | צור סוכן מתארח | [02-create-hosted-agent.md](workshop/lab01-single-agent/docs/02-create-hosted-agent.md) |
| 5 | הגדר הוראות וסביבה | [03-configure-and-code.md](workshop/lab01-single-agent/docs/03-configure-and-code.md) |
| 6 | בדוק מקומית | [04-test-locally.md](workshop/lab01-single-agent/docs/04-test-locally.md) |
| 7 | פרוס ל-Foundry | [05-deploy-to-foundry.md](workshop/lab01-single-agent/docs/05-deploy-to-foundry.md) |
| 8 | אמת ב-Playground | [06-verify-in-playground.md](workshop/lab01-single-agent/docs/06-verify-in-playground.md) |
| 9 | סיכום והשלבים הבאים | [07-summary.md](workshop/lab01-single-agent/docs/07-summary.md) |
| 10 | פתרון בעיות | [08-troubleshooting.md](workshop/lab01-single-agent/docs/08-troubleshooting.md) |

#### מעבדה 02 - תהליך עבודה רב-סוכני ([הוראות מלאות](workshop/lab02-multi-agent/README.md))

| # | מודול | קישור |
|---|--------|------|
| 1 | דרישות מוקדמות (מעבדה 02) | [00-prerequisites.md](workshop/lab02-multi-agent/docs/00-prerequisites.md) |
| 2 | הבן ארכיטקטורת רב-סוכנים | [01-understand-multi-agent.md](workshop/lab02-multi-agent/docs/01-understand-multi-agent.md) |
| 3 | הנח פרויקט רב-סוכנים | [02-scaffold-multi-agent.md](workshop/lab02-multi-agent/docs/02-scaffold-multi-agent.md) |
| 4 | קונפיגורציה של הסוכנים והסביבה | [03-configure-agents.md](workshop/lab02-multi-agent/docs/03-configure-agents.md) |
| 5 | תבניות אורקסטרציה | [04-orchestration-patterns.md](workshop/lab02-multi-agent/docs/04-orchestration-patterns.md) |
| 6 | מבחן מקומי (רב-סוכנים) | [05-test-locally.md](workshop/lab02-multi-agent/docs/05-test-locally.md) |
| 7 | פרוס ל-Foundry | [06-deploy-to-foundry.md](workshop/lab02-multi-agent/docs/06-deploy-to-foundry.md) |
| 8 | אמת ב-Playground | [07-verify-in-playground.md](workshop/lab02-multi-agent/docs/07-verify-in-playground.md) |
| 9 | פתרון בעיות (רב-סוכנים) | [08-troubleshooting.md](workshop/lab02-multi-agent/docs/08-troubleshooting.md) |
| 10 | סיכום והשלבים הבאים | [09-summary.md](workshop/lab02-multi-agent/docs/09-summary.md) |

---

## מתחזקים

<table>
<tr>
    <td align="center"><a href="https://github.com/ShivamGoyal03">
        <img src="https://github.com/ShivamGoyal03.png" width="100px;" alt="שיבאם גויאל"/><br />
        <sub><b>שיבאם גויאל</b></sub>
    </a><br />
    </td>
</tr>
</table>

---

## הרשאות דרושות (עיון מהיר)

| תרחיש | תפקידים דרושים |
|----------|---------------|
| יצירת פרויקט Foundry חדש | **בעלים של Azure AI** על משאב Foundry |
| פריסה לפרויקט קיים (משאבים חדשים) | **בעלים של Azure AI** + **תורם** במנוי |
| פריסה לפרויקט שהוגדר במלואו | **קורא** על חשבון + **משתמש Azure AI** על פרויקט |

> **חשוב:** תפקידי Azure `Owner` ו-`Contributor` כוללים רק הרשאות *ניהול*, לא הרשאות *פיתוח* (פעולות נתונים). אתה צריך את **Azure AI User** או את **Azure AI Owner** כדי לבנות ולפרוס סוכנים.

---

## הפניות

- [התחלה מהירה: פרוס את הסוכן המתארח הראשון שלך (VS Code)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent)
- [מהם סוכנים מתארחים?](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [צור תזרימי עבודה לסוכנים מתארחים ב-VS Code](https://learn.microsoft.com/azure/foundry/agents/how-to/vs-code-agents-workflow-pro-code)
- [פרוס סוכן מתארח](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [RBAC עבור Microsoft Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)
- [דוגמת סוכן לסקירת ארכיטקטורה](https://github.com/Azure-Samples/agent-architecture-review-sample) - סוכן מתארח מעשי עם כלי MCP, דיאגרמות Excalidraw, ופריסה כפולה

---


## רישיון

[MIT](../../LICENSE)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**כתב ויתור**:
מסמך זה תורגם באמצעות שירות תרגום אוטומטי [Co-op Translator](https://github.com/Azure/co-op-translator). למרות שאנו שואפים לדיוק, יש לקחת בחשבון שתרגומים אוטומטיים עלולים להכיל שגיאות או אי-דיוקים. יש להחשיב את המסמך המקורי בשפתו הטבעית כמקור הסמכות. למידע קריטי מומלץ להשתמש בתרגום מקצועי על ידי מתרגם אדם. אנו לא אחראים לכל אי-הבנה או פירוש שגוי הנובע מהשימוש בתרגום זה.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->