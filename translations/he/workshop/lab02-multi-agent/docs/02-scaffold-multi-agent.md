# מודול 2 - בניית תשתית לפרויקט רב-סוכנים

⏱️ כ-5 דקות

במודול זה, אתה משתמש ב-[Foundry Toolkit for VS Code](https://aka.ms/foundrytk) כדי **לבנות תשתית לפרויקט רב-סוכנים**. האשף מייצר `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env` ותצורת דיבאג ב-VS Code - כדי שתוכל להתמקד בחיבור תהליך העבודה עם 4 סוכנים במודול 3.

> **מושג מרכזי:** התשתית היא תבנית עובדת עם סוכן אחד. אתה מחליף את הלוגיקה הממלאת את המקום בגרף `WorkflowBuilder` במודול 3. אינך כותב את התשתית מאפס.

> **מימוש לדוגמה:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) הוא דוגמה עובדת ומלאה. השתמש בו כדי להשוות את עבודתך תוך כדי תהליך.

### זרימת אשף התשתית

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

## שלב 1: פתח את אשף יצירת סוכן מאוחסן

1. לחץ על `Ctrl+Shift+P` כדי לפתוח את **Command Palette**.
2. הקלד: **Foundry Toolkit: Create new Hosted Agent** ובחר באפשרות.
3. האשף נפתח בלשונית **Agent Details**.

> **אלטרנטיבה:** לחץ על סמל **Foundry Toolkit** בסרגל הפעילות → לחץ על סמל ה-**+** לצד **Hosted Agents** → **Create New Hosted Agent**.

---

## שלב 2: בחר הגדרות

![יצירת סוכן מאוחסן מדוגמא - לשונית פרטי סוכן עם תבנית Workflows נבחרת](../../../../../translated_images/he/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. במקטע הניווט/אפשרויות בצד השמאלי בחר את הבאים:

| תפריט | בחירה | הערות |
|--------|-----------|-------|
| **שפה** | Python | C# (.NET) נתמכת גם כן |
| **מסגרת עבודה** | Agent Framework | מספקת `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **סוג API** | Response API | `POST /responses` - היסטוריה מנוהלת על ידי הפלטפורמה, תמיכה בזרימה |
| **תבנית** | **Workflows** | מעבירה בקשות דרך מספר סוכנים ברצף |

2. לאחר הבחירה, לחץ על **Next**

![יצירת סוכן מאוחסן מדוגמא - לשונית יצירה המציגה את PersonalCareerCopilot כשם התיקיה](../../../../../translated_images/he/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. בחלון הבא, בחר את הבא:

| תפריט | בחירה | הערות |
|--------|-----------|-------|
| **תיקיית עבודה** | דפדף אל התיקיה הרצויה | לדוגמה, `workshop/lab02-multi-agent/` במאגר זה |
| **שם הסוכן** | `PersonalCareerCopilot` | זה הופך לשם תיקיית הפרויקט |
| **פריסת מודל** | בחר את המודל שהפרסת | לדוגמה, `gpt-4.1-mini` ממעבדה 01 |

4. לחץ על **Create** כדי לבנות את התשתית. VS Code יוצר את הקבצים ופותח את התיקיה.

> **טיפ:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) מאזנת היטב בין מהירות לאיכות בפיתוח רב-סוכנים.

---

## שלב 3: בדוק את הפרויקט שנוצר

לאחר השלמת הבנייה, ודא שאתה רואה את הקבצים האלה בסייר הקבצים (`Ctrl+Shift+E`):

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

> **חשוב:** פתח את התיקיה הזו ישירות ב-VS Code כדי ש-`.vscode/launch.json` ו-`tasks.json` יפעלו כראוי לדיבאגינג עם F5.

### הסבר על הקבצים המרכזיים

| קובץ | מטרה |
|------|---------|
| `agent.yaml` | מכריז על `kind: hosted`, ממפה משתני סביבה, מגדיר את הפרוטוקול `/responses` |
| `main.py` | תבנית: סוכן אחד `FoundryChatClient` → `Agent` → `ResponsesHostServer`. אתה מחליף זאת עם 4 סוכנים + `WorkflowBuilder` במודול 3 |
| `Dockerfile` | `python:3.12-slim`, מתקין `requirements.txt`, חושף את הפורט 8088, מריץ את `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **הפניה:** ראה [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) ו-[`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) לתוכן המלא שנוצר.

---

### ✅ נקודת בדיקה

- [ ] השלמת אשף התשתית - תיקיית הפרויקט החדשה נראית בסייר הקבצים
- [ ] כל הקבצים שציפית נמצאים: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` מציג את `kind: hosted` ו-`protocol: responses`
- [ ] `main.py` מייבא את `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] תיקיית התשתית פתוחה כשורש סביבת העבודה של VS Code
- [ ] אתה מבין ש-`main.py` היא תבנית - `WorkflowBuilder` נוסף במודול 3

---

**קודם:** [01 - להבין את ארכיטקטורת רב-הסוכנים](01-understand-multi-agent.md) · **הבא:** [03 - קונפיגורציית סוכנים וסביבה →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**כתב ויתור**:
מסמך זה תורגם באמצעות שירות תרגום אוטומטי [Co-op Translator](https://github.com/Azure/co-op-translator). למרות שאנו שואפים לדיוק, יש לקחת בחשבון שתרגומים אוטומטיים עלולים להכיל שגיאות או אי-דיוקים. יש להחשיב את המסמך המקורי בשפתו הטבעית כמקור הסמכות. למידע קריטי מומלץ להשתמש בתרגום מקצועי על ידי מתרגם אדם. אנו לא אחראים לכל אי-הבנה או פירוש שגוי הנובע מהשימוש בתרגום זה.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->