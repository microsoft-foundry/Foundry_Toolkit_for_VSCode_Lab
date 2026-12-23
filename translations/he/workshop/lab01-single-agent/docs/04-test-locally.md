# מודול 4 - בדיקה מקומית

⏱️ ~10 דקות

במודול הזה תריצו את הסוכן באופן מקומי ותוודאו שהוא פועל כראוי באמצעות **בדיקות פונקציונליות של תרחישי הצלחה**. תשתמשו ב-Agent Inspector (ממשק משתמש חזותי) או בקריאות HTTP ישירות כדי לוודא שהסוכן מפיק תגובות מובנות ומדויקות.

### תהליך בדיקה מקומית

```mermaid
flowchart TD
    A["Start agent server"] --> B["Open Agent Inspector"]
    B --> C["Send test input"]
    C --> D["Agent produces 
    structured output"]
    D --> E["Validate output 
    against expected behavior"]
    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## אפשרות 1: לחצו על F5 - ניפוי שגיאות באמצעות Agent Inspector (מומלץ)

### הפעילו את מאתר הבאגים

1. פתחו את התיקייה **executive-summary-agent/** ישירות ב-VS Code (`File → Open Folder`).
2. פתחו את החלונית **Run and Debug** (הפעלה וניפוי שגיאות) (`Ctrl+Shift+D`).
3. בחרו באפשרות **Debug Local Agent HTTP Server** מהרשימה הנפתחת.
4. לחצו על **F5** (או לחצו על ▶ Start Debugging).

> ⚠️ **חשוב: בחרו את מפרש Python**
> אם מופיעה השגיאה "ModuleNotFoundError" או שמאתר הבאגים לא מצליח לפעול, עליכם להגדיר ל-VS Code להשתמש בסביבה הווירטואלית שלכם:
  > 1. לחצו על `Ctrl+Shift+P` $\rightarrow$ הקלידו **Python: Select Interpreter**.
  > 2. בחרו במפרש שנמצא בתיקייה `.venv` של הפרויקט (לדוגמה, `.\.venv\Scripts\python.exe` ב-Windows).
  > 3. הפעילו מחדש את הפעלת ניפוי השגיאות.
> אם עדיין מופיעות שגיאות, עדכנו ידנית את הקובץ `tasks.json` כך:
  > 1. נווטו אל `.vscode/tasks.json` הקובץ
  > 2. עברו אל המשימה שכותרתה: `Run Agent HTTP Server`
  > 3. עדכנו את ערך הפקודה כך:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### מה קורה

1. שרת ה-HTTP מופעל בכתובת `http://localhost:8088/responses`.
2. החלונית **Agent Inspector** נפתחת אוטומטית - ממשק צ'אט חזותי לבדיקה.
3. נקודות העצירה מופעלות ב `main.py`.

עקבו אחר הטרמינל כדי לראות:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **אם Agent Inspector לא נפתח:** לחצו על `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector מחובר ל-localhost:8088 ומציג תגובת Executive Summary](../../../../../translated_images/he/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *ייתכן שבצילום המסך מופיע המיתוג הישן 'AI TOOLKIT' מגרסה קודמת של התוסף.*

---

## אפשרות 2: בדיקה דרך הטרמינל (חלופה)

הפעילו את הסוכן בטרמינל אחד ושלחו בקשות מטרמינל אחר:

```bash
# Terminal 1: Start agent
cd executive-summary-agent/
source .venv/bin/activate
python main.py
```

```bash
# Terminal 2: Send test (curl)
curl -sS -X POST http://localhost:8088/responses \
  -H "Content-Type: application/json" \
  -d '{"input": "The API latency increased due to thread pool exhaustion caused by sync calls in v3.2.", "stream": false}'
```

---

## בדיקות תרחישים: אימות פונקציונלי של תרחישי הצלחה

הריצו את **כל שלושת** התרחישים שלהלן. הם מוודאים שהסוכן מפיק פלט נכון ומובנה עבור קלטים מציאותיים.

![חלונית Run and Debug ב-VS Code המציגה את Agent Inspector פועל עם תגובת Executive Summary](../../../../../translated_images/he/04-local-testing.0c9b1b37b14b0b25.webp)

### תרחיש 1: תקרית IT - זינוק בזמן ההשהיה של ה-API

**קלט:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**התנהגות צפויה:**
- ✅ פועל לפי מבנה "Executive Summary" (מה קרה / ההשפעה העסקית / השלב הבא)
- ✅ ללא ז'רגון טכני (אין "thread pool", אין "/orders", אין "v3.2")
- ✅ מציין בבירור את ההשפעה העסקית (לדוגמה, משתמשים חוו עיכובים)
- ✅ כולל שלב הבא (לדוגמה, התיקון נפרס והניטור פעיל)

---

### תרחיש 2: צינור נתונים - כשל בתהליך ETL

**קלט:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**התנהגות צפויה:**
- ✅ מסכם את כשל רענון הנתונים בשפה פשוטה
- ✅ מציין את ההשפעה על לוח המחוונים של APAC
- ✅ כולל שלב הבא לתיקון הבעיה
- ✅ אינו מזכיר את "ETL", "schema" או מונחים טכניים אחרים

---

### תרחיש 3: אבטחה - פרטי גישה שנחשפו

**קלט:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**התנהגות צפויה:**
- ✅ מתאר בעיית אבטחה/של פרטי גישה בשפה המותאמת למנהלים
- ✅ מציין סיכון אפשרי (גישה לא מורשית)
- ✅ מציין את פעולת התיקון (החלפת פרטי הגישה, ביקורת)
- ✅ אינו כולל מונחים כגון "static analysis", "commit history" או "hardcoded"

---

## קריטריוני אימות

עבור כל תרחיש, בדקו:

| # | קריטריונים | תנאי מעבר |
|---|----------|---------------|
| 1 | **מבנה** | התגובה משתמשת בתבנית "Executive Summary" וכוללת את שלוש הנקודות |
| 2 | **שפה פשוטה** | אין ז'רגון טכני שמנהל לא יבין |
| 3 | **דיוק** | הסיכום משקף את הקלט - ללא פרטים מומצאים |
| 4 | **תמציתיות** | התגובה כוללת פחות מ-100 מילים |
| 5 | **השלב הבא** | מצוינת פעולה או דרך ברורה לצמצום הסיכון |

---

## עצות לניפוי שגיאות

| בעיה | פתרון |
|-------|-----|
| הסוכן לא מופעל | בדקו את ערכי `.env` ‏, ודאו שהסביבה הווירטואלית פעילה, והפעילו את `pip install -r requirements.txt` |
| תגובה ריקה או כללית | עיינו בהוראות שבקובץ `main.py` - ודאו שפורמט הפלט מצוין |
| התגובה כוללת ז'רגון | חזקו את הכללים "להסרת מונחים טכניים" שבהוראות |
| Agent Inspector לא נפתח | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| שגיאות מודל בטרמינל | ודאו ש- `AZURE_AI_MODEL_DEPLOYMENT_NAME` תואם במדויק ((תלוי אותיות רישיות)) |

---

### ✅ נקודת ביקורת

- [ ] הסוכן מופעל באופן מקומי ללא שגיאות
- [ ] Agent Inspector נפתח ומציג ממשק צ'אט (אם משתמשים ב-F5)
- [ ] **תרחיש 1** (תקרית IT) - Executive Summary מובנה, ללא ז'רגון
- [ ] **תרחיש 2** (צינור נתונים) - סיכום רלוונטי הכולל את ההשפעה העסקית
- [ ] **תרחיש 3** (התראת אבטחה) - תקשור סיכונים הולם
- [ ] כל התגובות פועלות לפי מבנה הפלט שהוגדר

> **שמרו את התגובות שלכם** (העתיקו או צלמו צילום מסך) - תשוו אותן לתוצאות בענן במודול 06.

---

**הקודם:** [03 - הגדרה וקוד](03-configure-and-code.md) · **הבא:** [05 - פריסה ב-Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**כתב ויתור**:
מסמך זה תורגם באמצעות שירות תרגום אוטומטי [Co-op Translator](https://github.com/Azure/co-op-translator). למרות שאנו שואפים לדיוק, יש לקחת בחשבון שתרגומים אוטומטיים עלולים להכיל שגיאות או אי-דיוקים. יש להחשיב את המסמך המקורי בשפתו הטבעית כמקור הסמכות. למידע קריטי מומלץ להשתמש בתרגום מקצועי על ידי מתרגם אדם. אנו לא אחראים לכל אי-הבנה או פירוש שגוי הנובע מהשימוש בתרגום זה.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->