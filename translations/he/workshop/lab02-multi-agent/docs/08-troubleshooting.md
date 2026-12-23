# מודול 8 - פתרון תקלות

מודול זה מכסה שגיאות נפוצות, תיקונים ואסטרטגיות איתור תקלות ספציפיות לזרימת העבודה הרב-סוכנית.

## בעיות ביציאת סוכן

### GapAnalyzer אומר "עדיין אין לי את הדוח התואם"

**תסמין:** תגובת GapAnalyzer מבקשת ממך להדביק דוח תואם עם "מיומנויות חסרות" ו"פערי הסמכה." זה קורה אפילו ששלחת קורות חיים ותיאור משרה.

**סיבה:** טקסט תיאור המשרה לא הועבר הלאה לסוכן תיאור המשרה. עם `context_mode="last_agent"`, `resume_executor` הוא המבצע היחיד שרואה אי פעם את ההודעה המקורית של המשתמש. אם `RESUME_PARSER_INSTRUCTIONS` אינו כולל את טקסט תיאור המשרה ביציאתו, לסוכן תיאור המשרה אין תיאור משרה לעבד, MatchingAgent אינו יכול לחשב נקודת התאמה, ו-GapAnalyzer מקבל קלט חסר משמעות.

**אבחון:**

ביומני השרת, חפש את ה-span של MatchingAgent. אם הוא מכיל:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
ההעברה חסרה או שבורה.

**תיקון:** ודא כי `RESUME_PARSER_INSTRUCTIONS` בתוך `main.py` מכיל קטע `[JOB DESCRIPTION PASS-THROUGH]` ואת הכלל:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
וודא גם ש-`JOB_DESCRIPTION_INSTRUCTIONS` מכיל כלל העברה של `[PARSED RESUME PASS-THROUGH]`:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
אם אחד מחסימות ההוראות הוא טיוטה מווizard הבסיס, החלף בגרסה המלאה מ-[`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent מחזיר "Cannot compute fit score - no JD provided"

זו אותה סיבה שורשית כמו למעלה. MatchingAgent קיבל את הפלט של JD Agent אך הקטע `[PARSED RESUME PASS-THROUGH]` נעדר או ריק, ולכן לא יכול היה להשוות בין שני הפרופילים. אשר:
1. `JOB_DESCRIPTION_INSTRUCTIONS` כולל את כלל ההעברה: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` אומר לסוכן לחפש בקטעים `[JD REQUIREMENTS]` ו-`[PARSED RESUME PASS-THROUGH]`.

החלף את שתי חסימות ההוראות בגרסאות המלאות מ-[`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### התגובה מופיעה פעמיים

**תסמין:** פלט GapAnalyzer (או פלט כל הצינור) מופיע פעמיים בתשובת Agent Inspector.

**סיבה:** `WorkflowBuilder` משתמש בסמנטיקה של OR לקשתות נכנסות - מבצע מטה מופעל מיד כשכל **קודמו** מסיים. אם ל-`matching_executor` יש שתי קשתות נכנסות (אחת מ-`resume_executor` ואחת מ-`jd_executor`), הוא מופעל פעמיים: פעם כש-ResumeParser מסיים ופעם שנייה כש-JD Agent מסיים. GapAnalyzer אז גם פועל פעמיים.

**תיקון:** ודא שגרף `WorkflowBuilder` הוא צינור רציף לחלוטין ללא התכנסות:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

אם יש לך שורת `.add_edge(resume_executor, matching_executor)` מיותרת, הסר אותה. היחידה להעברה ב-`[PARSED RESUME PASS-THROUGH]` בפלט JD Agent כבר נותנת ל-MatchingAgent גישה לקורות החיים.

---

## בעיות סביבה וקונפיגורציה

### ערכי `.env` חסרים או שגויים

קובץ `.env` חייב להיות בתיקיית `PersonalCareerCopilot/` (אותו רמה כמו `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

תוכן `.env` צפוי:

**מסלול א' - Foundry בענן:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**מסלול ב' - Foundry מקומי:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> שני המסלולים משתמשים ב-`FOUNDRY_PROJECT_ENDPOINT`. הערך שונה: בענן משתמשים ב-`https://` של Foundry; המקומי משתמש ב-`http://localhost:5273/v1`. הרץ את `foundry model list` לאשר את כינוי הדגם המדויק למסלול ב'.

> **למצוא את `FOUNDRY_PROJECT_ENDPOINT` שלך:** 
- פתח את סרגל הכלים Foundry Toolkit ב-VS Code → לחץ ימני על הפרויקט שלך → **Copy Project Endpoint**. 
- או עבור ל-[Azure Portal](https://portal.azure.com) → הפרויקט Foundry שלך → **Overview** → **Project endpoint**.

> **למצוא את `AZURE_AI_MODEL_DEPLOYMENT_NAME` שלך:** בסרגל הכלים Foundry Toolkit, הרחב את הפרויקט → **Models** → מצא את שם הדגם המופעל (למשל, `gpt-4.1-mini`).

### קדימות משתני סביבה

`main.py` משתמש ב-`load_dotenv(override=True)`, מה שאומר:

| עדיפות | מקור | מנצח כאשר שניהם מוגדרים? |
|----------|--------|------------------------|
| 1 (הגבוהה ביותר) | קובץ `.env` | כן |
| 2 | משתנה סביבה ב-shell / מכולה | משמש כאשר אותו מפתח אינו קיים ב-`.env` |

בפיתוח מקומי, זה עושה את `.env` למקור האמת (עריכת `.env` משפיעה מיידית על הריצות). בפריסה מאוחסנת, Foundry מזריקה משתני סביבה ברמת המכולה; מאחר ש-`.env` אינו חלק מהתמונה המופצת עבור ההגדרה במעבדה זו, משמשים ערכי המכולה המוזרקים.

---

## תאימות גרסאות

### מטריצת גרסאות חבילות

זרימת עבודה מרובת סוכנים דורשת גרסאות חבילה ספציפיות. גרסאות לא תואמות גורמות לשגיאות ריצה.

| חבילה | גרסה דרושה | פקודת בדיקה |
|---------|-----------------|---------------|
| `agent-framework-foundry` | העדכנית ביותר | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | העדכנית ביותר | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | העדכנית ביותר | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### שגיאות גרסה נפוצות

**`ImportError: cannot import name 'WorkflowBuilder' from 'agent_framework'`**

```powershell
# Fix: reinstall agent-framework-foundry
pip install agent-framework-foundry agent-framework-foundry-hosting
```

**`AttributeError: module 'mcp.client' has no attribute 'streamable_http'`**

```powershell
# Fix: upgrade mcp package
pip install mcp --upgrade
```

### אמת את כל הגרסאות בבת אחת

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

פלט צפוי:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## בעיות בפריסה

### המכולה לא מתחילה לאחר הפריסה

1. **בדוק יומני מכולה:**
   - פתח את סרגל הכלים Foundry Toolkit → מתחת לפרויקט שלך, לחץ על **Agents** → כרטיסייה **Hosted Agent** → לחץ על הסוכן שלך. בדוק **Status** בכרטיסיית **Details**, ואז פתח את כרטיסיית **Playground** והשתמש בלשונית **Logs** בלוח **Session Details** כדי לראות את פלט המכולה.
   - חפש עקבות שגיאה של Python או שגיאות מודולים חסרים.

2. **כשלי התחלה נפוצים של מכולות:**

   | שגיאה ביומנים | סיבה | תיקון |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | חסר חבילה ב-`requirements.txt` | הוסף את החבילה, פרס מחדש |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | משתני סביבה `agent.yaml` או `.env` לא מוגדרים | עדכן את `agent.yaml` → סעיף `environment_variables` (מאוחסן) או `.env` (מקומי) |
   | `azure.identity.CredentialUnavailableError` | זהות מנוהלת לא מוגדרת | Foundry מגדיר זאת אוטומטית - ודא שאתה מפרסם דרך התוסף |
   | `OSError: port 8088 already in use` | Dockerfile חושף פורט שגוי או סכסוך פורטים | ודא את `EXPOSE 8088` בקובץ Dockerfile ואת `CMD ["python", "main.py"]` |
   | המכולה יוצאת עם קוד 1 | חריגה לא מטופלת ב-`main()` | בדוק קודם כל מקומית ([מודול 5](05-test-locally.md)) כדי לתפוס שגיאות לפני הפריסה |

3. **פרס מחדש לאחר תיקון:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent** → בחר את אותו סוכן → פרס גרסה חדשה.

### הפריסה נמשכת זמן רב מדי

מכולות מרובת סוכנים לוקחות יותר זמן להפעיל כי הן יוצרות 4 מופעים של הסוכן בהפעלה. זמני הפעלה רגילים:

| שלב | משך ציפוי |
|-------|------------------|
| בניית תמונת מכולה | 1-3 דקות |
| דחיפת תמונה ל-ACR | 30-60 שניות |
| התחלת מכולה (סוכן יחיד) | 15-30 שניות |
| התחלת מכולה (מרובה סוכנים) | 30-120 שניות |
| סוכן זמין ב-Playground | 1-2 דקות לאחר "Started" |

> אם סטטוס "Pending" נמשך מעבר ל-5 דקות, בדוק יומני מכולה עבור שגיאות.

---

## בעיות RBAC והרשאות

### `403 Forbidden` או `AuthorizationFailed`

אתה צריך את תפקיד **[Foundry User](https://aka.ms/foundry-ext-project-role)** בפרויקט Foundry שלך (שנקרא בעבר **Azure AI User** - מזהה התפקיד לא שונה):

1. עבור אל [Azure Portal](https://portal.azure.com) → משאב ה**פרויקט** שלך Foundry.
2. לחץ על **Access control (IAM)** → **Role assignments**.
3. חפש את שמך → אשר שהרשימה כוללת **Foundry User** (או התווית הישנה **Azure AI User**).
4. אם חסר: **הוסף** → **Add role assignment** → חפש **Foundry User** → הקצה לחשבונך.

ראה את התיעוד של [RBAC for Microsoft Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) לפרטים.

### פריסת המודל לא נגישה

אם הסוכן מחזיר שגיאות הקשורות למודל:

1. אמת שהמודל פרוס: סרגל הצד Foundry → הרחב את הפרויקט → **Models** → בדוק אם `gpt-4.1-mini` (או המודל שלך) במצב **Succeeded**.
2. אמת ששמו של הפריסה תואם: השווה בין `AZURE_AI_MODEL_DEPLOYMENT_NAME` ב-`.env` (או `agent.yaml`) לשם הפריסה בפועל בסרגל הצד.
3. אם הפריסה פגה (שכבת חינם): פרוס מחדש מתוך [Model Catalog](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog**).

---

## בעיות Foundry Local (נתיב ב׳)

### שירות Foundry Local אינו פועל

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| תסמין | סיבה | תיקון |
|---------|-------|-----|
| בדיקת בריאות מחזירה `503` | השירות לא התחיל | `foundry local start` או לחץ על **Start** בסרגל הכלים Foundry Toolkit |
| בדיקת בריאות מתבטלת | המודל עדיין מתטעין | המתן 30–60 שניות לאחר ההפעלה; מודלים גדולים יותר לוקחים יותר זמן |
| `StatusCode: 404` ב־`/v1/health` | פורט שגוי | ברירת מחדל היא `5273`. בדוק את `foundry local status` עבור הפורט בפועל |
| משאבים לא מספיקים | Foundry Local צריך כ ~4 GB RAM פנוי | סגור יישומים אחרים |
| כישלון בהורדת מודל | שטח דיסק נמוך | מודלים הם בגודל 2–8 ג״ב. שחרר מקום ואז `foundry model pull <name>` |

### חוסר התאמה בשם המודל

```powershell
# List downloaded models and their exact aliases
foundry model list
```

הגדר את `AZURE_AI_MODEL_DEPLOYMENT_NAME` ב־`.env` לשם המדויק המופיע (למשל, `phi-4-mini`, לא `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` בהרצה מקומית (נתיב ב׳)

`main.py` של המעבדה משתמש ב־`os.environ["FOUNDRY_PROJECT_ENDPOINT"]`. Foundry Local דורש שמשתנה זה יפנה אל השירות המקומי - **לא** ל־`AZURE_AI_PROJECT_ENDPOINT`. ודא ש־`.env` שלך מכיל:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### כלי MCP עדיין מבצע קריאה יוצאת (נתיב ב׳)

זה צפוי. הכלי `search_microsoft_learn_for_plan` מושך משאבי לימוד מ־`https://learn.microsoft.com/api/mcp`. **רק שאילתת שם המיומנות** נשלחת ברשת - קורות החיים וטקסט ה־JD מעובדים לגמרי במכשיר שלך ולא משודרים לעולם. אם דרושה הפעלה מלאה במצב לא מקוון, הוסף `try/except` גיבוי בכלי שמחזיר כתובת URL סטטית של `learn.microsoft.com` כשנקודת הקצה אינה נגישה.

---

## קבלת עזרה

אם אתה תקוע לאחר ניסיון תיקונים מעלה:

1. **בדוק את יומני השרת** - רוב השגיאות מייצרות עקבות שגיאה בפייתון במסוף. קרא את עקבות השגיאה המלאים.
2. **חפש את הודעת השגיאה** - העתק את הטקסט של השגיאה וחפש ב־[Microsoft Q&A for Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **פתח דיווח על בעיה** - פתור דיווח ב-[מאגר הסדנה](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) עם:
   - הודעת השגיאה או צילום מסך
   - גרסאות החבילות שלך (`pip list | Select-String "agent-framework"`)
   - גרסת פייתון שלך (`python --version`)
   - האם הבעיה מקומית או לאחר פריסה

---

### נקודת בדיקה

- [ ] אתה יודע כיצד לבדוק ולתקן בעיות בהגדרת `.env`
- [ ] אתה יכול לוודא שגרסאות החבילות תואמות את המטריצה הנדרשת
- [ ] אתה יודע כיצד לבדוק יומני מכולות לכישלונות בפריסה
- [ ] אתה יכול לאמת תפקידי RBAC בפורטל Azure

---

**הקודם:** [07 - Verify in Playground](07-verify-in-playground.md) · **הבא:** [09 - Summary →](09-summary.md) · **בית:** [Lab 02 README](../README.md) · [Workshop Home](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**כתב ויתור**:
מסמך זה תורגם באמצעות שירות תרגום אוטומטי [Co-op Translator](https://github.com/Azure/co-op-translator). למרות שאנו שואפים לדיוק, יש לקחת בחשבון שתרגומים אוטומטיים עלולים להכיל שגיאות או אי-דיוקים. יש להחשיב את המסמך המקורי בשפתו הטבעית כמקור הסמכות. למידע קריטי מומלץ להשתמש בתרגום מקצועי על ידי מתרגם אדם. אנו לא אחראים לכל אי-הבנה או פירוש שגוי הנובע מהשימוש בתרגום זה.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->