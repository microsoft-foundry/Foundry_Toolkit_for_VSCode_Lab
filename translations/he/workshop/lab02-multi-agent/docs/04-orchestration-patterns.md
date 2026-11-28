# מודול 4 - דפוסי תזמור

⏱️ ~10 דקות

במודול זה, אתם חוקרים את דפוסי התזמור המשמשים ב-Resume Job Fit Evaluator ולומדים כיצד לקרוא, לשנות ולהרחיב את גרף זרימת העבודה. הבנת דפוסים אלה חיונית לאיתור תקלות בזרימת הנתונים ולבניית [זרימות עבודה מרובות סוכנים משלכם](https://learn.microsoft.com/agent-framework/workflows/).

---

## דפוס 1: שרשרת רציפה

הדפוס היסודי בזרימת העבודה הוא **שרשרת רציפה** - פלט כל סוכן מוזן ישירות לסוכן הבא.

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

בקוד, כל קריאת `add_edge()` יוצרת שלב אחד בשרשרת:

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **למה רציפה, לא הפצה-איחוד?** `WorkflowBuilder` משתמש בסמנטיקה **OR** לקצוות נכנסים: מפעיל שיור ירה מיד כש**אחד** מקודמיו מסתיים. אם ל-`matching_executor` היו שני קצוות נכנסים (גם מ-`resume_executor` וגם מ-`jd_executor`), הוא היה מופעל פעמיים - פעם כשה-ResumeParser מסתיים ופעם כשה-JD Agent מסתיים - מה שיגרום גם ל-GapAnalyzer לרוץ פעמיים ולהופעת הפלט פעמיים. צינור רציף מונע זאת לחלוטין.

## דפוס 2: העברת תוכן

מאחר ו-`context_mode="last_agent"` פירושו שכל מפעיל רואה רק את **פלט הקודמיו הישיר**, סוכנים בשרשרת רציפה חייבים להעביר במפורש כל נתון שסוכנים במטה זקוקים לו.

בזרימת עבודה זו:
- **ResumeParser** מעתיק את ה-JD במלואו ל-`[JOB DESCRIPTION PASS-THROUGH]` (כדי ש-JD Agent יוכל למצוא אותו).
- **JD Agent** מעתיק את ה-`[PARSED RESUME]` במלואו ל-`[PARSED RESUME PASS-THROUGH]` (כדי ש-MatchingAgent יוכל להשוות בין הפרופילים).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

כל קטע העברה חייב להיות מועתק **כמילה במילה** - סיכום או פרפראזה עליו ישבור את הסוכן שמסתמך עליו במטה.

---

## הגרף המלא

שילוב דפוס השרשרת הרציפה ודפוס העברת התוכן מייצר את זרימת העבודה המלאה:

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

Agent Inspector מציג את אותה מבנה גרף כשסוכן רץ באופן מקומי. עיינו ב-[מודול 5 - בדיקה מקומית](05-test-locally.md) לצילומי מסך.

---

## קריאת קוד ה-WorkflowBuilder

גרף זרימת העבודה בנוי בפונקציית `main()` ב-[`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py). שלוש הקריאות ל-`add_edge()` בונות את צינור הרציף:

| # | קצה | השפעה |
|---|------|--------|
| 1 | `resume_executor → jd_executor` | JD Agent מקבל `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgent מקבל `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzer מקבל דוח התאמה + רשימת הפרשי |

---

## שינוי הגרף

### הוספת סוכן חדש

להוסיף סוכן חמישי (למשל, **InterviewPrepAgent** אחרי GapAnalyzer):

1. הגדרת הקבוע `INTERVIEW_PREP_INSTRUCTIONS`.
2. יצירת אובייקטים מסוג `Agent` + `AgentExecutor` (באותו דפוס כמו הארבעה הקיימים).
3. הוספת `.add_edge(gap_executor, interview_exec)` בתוך `WorkflowBuilder`.
4. עדכון `output_executors=[interview_exec]`.

> **חשוב:** `start_executor` הוא הסוכן היחיד שמקבל קלט משתמש גולמי. כל שאר הסוכנים מקבלים פלט מהקצה שלהם למעלה.

---

## טעויות נפוצות בגרף

| טעות | סימפטום | תיקון |
|---------|---------|-----|
| קצה חסר ל-`output_executors` | הסוכן רץ אך הפלט ריק | וודא שיש מסלול מ-`start_executor` לכל סוכן ב-`output_executors` |
| תלות מעגלית | לולאה אינסופית או timeout | בדוק שאף סוכן לא מאעגן חזרה לסוכן מעלה |
| סוכן ב-`output_executors` ללא קצה נכנס | פלט ריק | הוסף לפחות `add_edge(source, that_agent)` אחד |
| מספר `output_executors` בלי fan-in | הפלט מכיל תגובה של סוכן אחד בלבד | השתמש בסוכן פלט יחיד שמאגד, או קבל פלטים מרובים |
| חסר `start_executor` | `ValueError` בזמן הבנייה | תמיד ציין `start_executor` ב-`WorkflowBuilder()` |

---

## איתור שגיאות בגרף

### שימוש ב-Agent Inspector

1. הפעל את הסוכן מקומית עם F5.
2. פתח את Agent Inspector (`Ctrl+Shift+P` → **Foundry Toolkit: פתח את Agent Inspector**).
3. שלח הודעת בדיקה.
4. בפאנל התגובות של Inspector, חפש את **פלט הזרם** - הוא מציג את תרומתו של כל סוכן ברצף.


### שימוש ברישום לוגים

הוסף רישום ל-`main.py` כדי לעקוב אחר זרימת הנתונים:

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

יומני השרת מציגים את סדר ביצוע הסוכן וקריאות לכלי MCP:

```
INFO:agent_framework:Executing agent: ResumeParser
INFO:agent_framework:Executing agent: JobDescriptionAgent
INFO:agent_framework:Executing agent: MatchingAgent
INFO:agent_framework:Executing agent: GapAnalyzer
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Kubernetes")
POST https://learn.microsoft.com/api/mcp → 200
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Terraform")
POST https://learn.microsoft.com/api/mcp → 200
```

---

### נקודת ביקורת

- [ ] אתה יכול לזהות את שני דפוסי התזמור בזרימת העבודה: שרשרת רציפה והעברת תוכן
- [ ] אתה מבין מדוע `context_mode="last_agent"` דורש העברת נתונים מפורשת בין סוכנים
- [ ] אתה יכול לקרוא את קוד ה-`WorkflowBuilder` ולמפות כל קריאת `add_edge()` לגרף הוויזואלי
- [ ] אתה יודע כיצד להוסיף סוכן חדש לסוף הצינור
- [ ] אתה יכול לזהות טעויות נפוצות בגרף ואת הסימפטומים שלהן

---

**קודם:** [03 - הגדרת סוכנים וסביבה](03-configure-agents.md) · **הבא:** [05 - בדיקה מקומית →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**כתב ויתור**:
מסמך זה תורגם באמצעות שירות תרגום אוטומטי [Co-op Translator](https://github.com/Azure/co-op-translator). למרות שאנו שואפים לדיוק, יש לקחת בחשבון שתרגומים אוטומטיים עלולים להכיל שגיאות או אי-דיוקים. יש להחשיב את המסמך המקורי בשפתו הטבעית כמקור הסמכות. למידע קריטי מומלץ להשתמש בתרגום מקצועי על ידי מתרגם אדם. אנו לא אחראים לכל אי-הבנה או פירוש שגוי הנובע מהשימוש בתרגום זה.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->