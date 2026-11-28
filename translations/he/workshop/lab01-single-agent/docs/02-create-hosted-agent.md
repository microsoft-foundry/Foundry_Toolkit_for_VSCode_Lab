# מודול 2 - יצירת סוכן מאוחסן חדש

⏱️ ~5 דקות

במודול זה, תשתמש ב-Foundry Toolkit כדי **להקים פרויקט סוכן מאוחסן**. ההקמה מייצרת את כל מבנה הפרויקט - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, וקונפיגורציית דיבוג ל-VS Code - כדי שתוכל להתמקד בהתאמה אישית של התנהגות הסוכן.

> **מושג מפתח:** תיקיית `agent/` במעבדה זו היא דוגמה למה ש-Foundry Toolkit מייצר. אינך כותב את הקבצים האלה מאפס.

### זרימת אשף ההקמה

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

## שלב 1: פתח את אשף יצירת סוכן מאוחסן

1. לחץ על `Ctrl+Shift+P` כדי לפתוח את **פלטת הפקודות**.
2. הקלד: **Foundry Toolkit: Create new Hosted Agent** ובחר באפשרות.

> **אלטרנטיבה: יצירה דרך פורטל Foundry**
> אם אתה מעדיף את הדפדפן, תוכל ליצור את הפרויקט שלך ב-[https://ai.azure.com](https://ai.azure.com). לאחר שהפרויקט מוקם, חזור ל-VS Code והשתמש בסרגל הכלים של **Foundry Toolkit** כדי להתחבר אליו.

> **אלטרנטיבה:** בסרגל הכלים של Foundry Toolkit, רחף מעל **Agents** תחת הפרויקט שלך, לחץ על סמל **+**, ואז בחר **Create in Code With Template**.

## שלב 2: בחר הגדרות

![Create Hosted Agent from Sample - Agent Details tab showing Language, Framework, Protocol, and Template filters](../../../../../translated_images/he/02-hosted-agents-sample.0aabd1638936c591.webp)

1. בצד הימני, בקטגוריית הניווט / אפשרויות בחר את הבאים:

| תפריט | בחירה | הערות |
|--------|-----------|-------|
| **שפה** | Python | C# גם נתמכת |
| **מסגרת עבודה** | Agent Framework | נקודת התחלה פשוטה עם חבילת ה-SDK של Agent Framework |
| **סוג API** | Response API | `POST /responses` - שיחה, עם היסטוריה מנוהלת על ידי הפלטפורמה |
| **תבנית** | Basic | נקודת התחלה פשוטה עם חבילת ה-SDK של Agent Framework |

2. לאחר הבחירה, לחץ על **הבא**

![Create Hosted Agent - Create tab showing Workspace Folder, Folder Name, and Environment Setup options](../../../../../translated_images/he/02-create-hosted-agents.9f10b6a566df3053.webp)

3. בחלון הבא, בחר את הבאים:

| תפריט | בחירה | הערות |
|--------|-----------|-------|
| **תיקיית העבודה** | בחר תיקיית יעד | לדוגמה `/workspace/Foundry_Toolkit_for_VSCode_Lab/` או תיקיית משנה במאגר זה |
| **שם הסוכן** | הזן שם | לדוגמה `executive-summary-agent` |
| **הגדרת סביבה** | דלג על ההגדרה לעת עתה |  |

לחץ על **צור** כדי ליצור את הסוכן שלנו. תיקייה חדשה תיווצר בשם הסוכן המאוחסן.

## שלב 3: בדוק את הפרויקט שנוצר

לאחר סיום ההקמה, וודא שאתה רואה את הקבצים האלה ב-Explorer (`Ctrl+Shift+E`):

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

### הסבר על קבצים מרכזיים

| קובץ | מטרה |
|------|---------|
| `agent.yaml` | מגדיר את הסוכן כ-`kind: hosted`, ממפה משתני סביבה, מגדיר את הפרוטוקול `/responses` |
| `main.py` | יוצר `FoundryChatClient` → עוטף אותו ב-`Agent` עם הוראות → משרת באמצעות `ResponsesHostServer` בנמל 8088 |
| `Dockerfile` | משתמש ב-`python:3.12-slim`, מתקין תלותיות, חושף את נמל 8088, מריץ `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **חשוב:** פתח את תיקיית הסוכן שנוצרה ישירות ב-VS Code (תיקיית `agent/` עצמה) כדי ש-`.vscode/launch.json` ו-`tasks.json` יעבדו כהלכה עם דיבוג F5.

---

### ✅ נקודת בדיקה

- [ ] פרויקט הסקופולד נוצר עם כל הקבצים הצפויים
- [ ] `agent.yaml` מציג את `kind: hosted` ו-`protocol: responses`
- [ ] `main.py` מייבא את `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] תיקיית הסוכן פתוחה ב-VS Code כ-root של סביבת העבודה

---

**קודם:** [01 - Setup](01-setup.md) · **הבא:** [03 - Configure & Code →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**כתב ויתור**:
מסמך זה תורגם באמצעות שירות תרגום אוטומטי [Co-op Translator](https://github.com/Azure/co-op-translator). למרות שאנו שואפים לדיוק, יש לקחת בחשבון שתרגומים אוטומטיים עלולים להכיל שגיאות או אי-דיוקים. יש להחשיב את המסמך המקורי בשפתו הטבעית כמקור הסמכות. למידע קריטי מומלץ להשתמש בתרגום מקצועי על ידי מתרגם אדם. אנו לא אחראים לכל אי-הבנה או פירוש שגוי הנובע מהשימוש בתרגום זה.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->