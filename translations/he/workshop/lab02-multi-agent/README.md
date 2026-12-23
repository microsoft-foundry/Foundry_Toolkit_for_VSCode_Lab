# מעבדה 02 - זרימת עבודה רב-סוכנים: הערכת התאמת קו"ח למשרה

## סקירה כללית

במעבדה מעשית זו, תבנה **אפליקציית רב-סוכנים שמבוססת על זרימת עבודה** באמצעות Foundry Toolkit ב-VS Code ופריסה לשירות Microsoft Foundry Agent.

**מה תבנה:** מעריך התאמת קורות חיים למשרה שמנתח קו"ח ותיאור משרה, נותן ציון התאמה, ומפיק מפת דרכים מותאמת אישית ללמידה תוך שימוש במשאבי Microsoft Learn.

---

## ארכיטקטורה

```mermaid
flowchart TD
    A["User Input"] --> B["Resume Parser"]
    B -->|"[PARSED RESUME] + [JOB DESCRIPTION PASS-THROUGH]"| C["Job Description Agent"]
    C -->|"[JD REQUIREMENTS] + [PARSED RESUME PASS-THROUGH]"| D["Matching Agent"]
    D -->|fit report + gaps| E["Gap Analyzer + Microsoft Learn MCP"]
    E -->|fit score + roadmap| F["Output"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
    style F fill:#4A90D9,color:#fff
```

**איך זה עובד:**
1. המשתמש מדביק קו"ח ותיאור משרה.
2. **ResumeParser** מנתח את קו"ח ומעתיק את תיאור המשרה במלואו לקטע `[JOB DESCRIPTION PASS-THROUGH]`.
3. **JD Agent** מוציא דרישות מובנות מהמידע שעבר, ואז מעביר את `[PARSED RESUME]` הלאה בתור `[PARSED RESUME PASS-THROUGH]`.
4. **MatchingAgent** משווה בין `[PARSED RESUME PASS-THROUGH]` ל-`[JD REQUIREMENTS]` ומפיק ציון התאמה.
5. **GapAnalyzer** ממיר את הפערים למפת דרכים מעשית ומביא קישורים אמיתיים ל-Microsoft Learn דרך MCP.

---

## דרישות מוקדמות

יש להשלים את מעבדה 01 קודם:

- [מעבדה 01 - סוכן יחיד](../lab01-single-agent/README.md)

---

## חלק 1: קרא את המודולים לפי הסדר

ראה את מסלול הלמידה המלא ב:

- [מסמכי מעבדה 2 - דרישות מוקדמות](docs/00-prerequisites.md)
- [מסמכי מעבדה 2 - מסלול למידה מלא](docs/README.md)
- [מדריך הפעלה PersonalCareerCopilot](PersonalCareerCopilot/README.md)

---

## חלק 2: בנה ובדוק את זרימת העבודה

1. השתמש במאפר Foundry Toolkit כדי לתכנן את פרויקט מבוסס זרימת עבודה.
2. העתק את בלוקי הפקודה וגרף זרימת העבודה מ-`PersonalCareerCopilot/main.py` אל סביבת העבודה שלך.
3. הרץ מקומית עם Agent Inspector ואמת שכל ארבעת הסוכנים ועוד כלי MCP פעילים.
4. פרוס את הסוכן המתארח ב-Foundry כאשר הבדיקה המקומית מצליחה.

---

## תבניות אורקסטרציה

מעבדה 02 משתמשת ב**צינור רציף**: הפלט של כל סוכן מוזן לסוכן הבא, וזרימת העבודה מחזירה את תגובת הסוכן האחרון. שתי תבניות עושות זאת:

- **שרשרת רציפה** - `WorkflowBuilder` מחברת את ResumeParser → JD Agent → MatchingAgent → GapAnalyzer עם קריאת `add_edge()` אחת לכל שלב
- **העברת תוכן** - מאחר שכל סוכן רואה רק את הפלט הישיר של קודמו, ResumeParser ו-JD Agent מעתיקים את הנתונים שצריכים הסוכנים בהמשך לקטעי מעבר מסומנים

המסמכים מסבירים גם למה המעבדה לא משתמשת ב-fan-out/fan-in, ואיך להרחיב את הגרף עם סוכן נוסף.

ראה [docs/04-orchestration-patterns.md](docs/04-orchestration-patterns.md).

---

**קודם:** [מעבדה 01 - סוכן יחיד](../lab01-single-agent/README.md) · **חזרה ל:** [דף הבית של הסדנה](../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**כתב ויתור**:
מסמך זה תורגם באמצעות שירות תרגום אוטומטי [Co-op Translator](https://github.com/Azure/co-op-translator). למרות שאנו שואפים לדיוק, יש לקחת בחשבון שתרגומים אוטומטיים עלולים להכיל שגיאות או אי-דיוקים. יש להחשיב את המסמך המקורי בשפתו הטבעית כמקור הסמכות. למידע קריטי מומלץ להשתמש בתרגום מקצועי על ידי מתרגם אדם. אנו לא אחראים לכל אי-הבנה או פירוש שגוי הנובע מהשימוש בתרגום זה.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->