# מודול 5 - בדיקה מקומית

⏱️ ~15 דקות

במודול זה, תריצו את זרימת העבודה מרובת הסוכנים באופן מקומי, תבדקו אותה באמצעות Agent Inspector ותוודאו שכל ארבעת הסוכנים וכלי MCP פועלים כראוי לפני הפריסה.

---

## שלב 1: הפעלת שרת הסוכנים

### אפשרות א׳: שימוש במשימה של VS Code (מומלץ)

1. פתחו `workshop/lab02-multi-agent/PersonalCareerCopilot/` כתיקיית VS Code.
2. לחצו על `Ctrl+Shift+P` ← הקלידו **Tasks: Run Task** ← בחרו **Run Agent HTTP Server**.
3. המשימה מפעילה את השרת כאשר debugpy מחובר ביציאה `5679` ואת הסוכן ביציאה `8088`.
4. המתינו עד שהפלט יציג את הודעת ההפעלה, ולאחריה את הודעת המוכנות של השרת עצמו (ייתכן שיופיעו שורות יומן נוספות ביניהן):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### אפשרות ב׳: שימוש ב-F5 (מצב ניפוי באגים)

1. לחצו על `F5` ← בחרו **Debug Local Agent HTTP Server**.
2. השרת מופעל עם תמיכה מלאה בנקודות עצירה - שימושי לבדיקת תגובות MCP או פלטי הסוכנים.

---

## שלב 2: פתיחת Agent Inspector

1. לחצו על `Ctrl+Shift+P` ← הקלידו **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector נפתח כחלונית של VS Code המחוברת אל `http://localhost:8088`.
3. אתם אמורים לראות את ממשק הסוכן מוכן לקבל הודעות.

![Agent Inspector פתוח ומוכן - Playground מציג את הודעת הפתיחה](../../../../../translated_images/he/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **אם Agent Inspector לא נפתח:** ודאו שהשרת הופעל במלואו (אתם רואים את `Running on http://0.0.0.0:8088` היומן). אם יציאה 5679 תפוסה, עיינו ב- [מודול 8 - פתרון בעיות](08-troubleshooting.md).

---

## שלב 2ב: (אופציונלי) פתיחת Workflow Visualizer

Foundry Toolkit כולל כלי בזמן אמת בשם **Workflow Visualizer** שמציג כיצד הסוכנים מתקשרים במהלך ביצוע הגרף. הוא שימושי במיוחד לניפוי באגים במערכות מרובות סוכנים.

1. לחצו על `Ctrl+Shift+P` ← הקלידו **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. כרטיסייה חדשה של VS Code נפתחת ומציגה את גרף הביצוע בזמן אמת.
3. כשאתם שולחים הודעות ב-Agent Inspector, כלי ההמחשה מתעדכן אוטומטית - צמתים ירוקים מציינים סוכנים שהשלימו את פעולתם, וקשתות מונפשות מציגות את זרימת הנתונים ביניהם.

> **התנגשות יציאות:** אם יציאת כלי ההמחשה כבר בשימוש, שנו אותה בהגדרות VS Code ← **Extensions** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## שלב 3: הרצת בדיקות עשן

הריצו את שתי הבדיקות האלה לפי הסדר. כל בדיקה בוחנת חלק נוסף בזרימת העבודה.

### בדיקה 1: קורות חיים בסיסיים + תיאור משרה

הדביקו את הטקסט הבא ב-Agent Inspector:

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**מבנה הפלט הצפוי:**

התגובה צריכה לכלול פלט מכל ארבעת הסוכנים ברצף:

1. **פלט Resume Parser** - שני חלקים עם כותרות: `[PARSED RESUME]` (פרופיל מועמד עם מיומנויות מקובצות) וכן `[JOB DESCRIPTION PASS-THROUGH]` (הטקסט המדויק של תיאור המשרה, שמועבר לסוכן JD)
2. **פלט JD Agent** - דרישות מובנות, עם הפרדה בין מיומנויות נדרשות למועדפות
3. **פלט Matching Agent** - ציון התאמה (0-100) עם פירוט, מיומנויות תואמות, מיומנויות חסרות ופערים
4. **פלט Gap Analyzer** - כרטיסי פערים נפרדים עבור כל מיומנות חסרה, כל אחד עם כתובות URL של Microsoft Learn

![Agent Inspector מציג תגובה מלאה עם ציון התאמה, כרטיסי פערים וכתובות URL של Microsoft Learn](../../../../../translated_images/he/05-inspector-test1-complete-response.8c63a52995899333.webp)

![חלונית התגובה של Agent Inspector מציגה משאבי למידה עם קישורים ל-Microsoft Learn](../../../../../translated_images/he/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### מה יש לאמת בבדיקה 1

| בדיקה | צפוי | עבר? |
|-------|----------|-------|
| התגובה כוללת ציון התאמה | מספר בין 0 ל-100 עם פירוט | |
| מיומנויות תואמות מופיעות ברשימה | Python, CI/CD (חלקי), וכו׳. | |
| מיומנויות חסרות מופיעות ברשימה | Azure, Kubernetes, Terraform וכו׳. | |
| קיימים כרטיסי פערים עבור כל מיומנות חסרה | כרטיס אחד לכל מיומנות | |
| קיימות כתובות URL של Microsoft Learn | אמיתיים `learn.microsoft.com` קישורים | |
| אין הודעות שגיאה בתגובה | פלט מובנה ונקי | |

### בדיקה 2: מקרה קצה - מועמד עם התאמה גבוהה

הדביקו קורות חיים שתואמים היטב לתיאור המשרה, כדי לוודא ש-GapAnalyzer מטפל בתרחישים של התאמה גבוהה:

```
Resume:
Alex Chen
Senior Cloud Engineer with 7 years of experience.
Skills: Python, Azure (AKS, Functions, DevOps), Kubernetes, Terraform, CI/CD (GitHub Actions, Azure Pipelines), Go, Prometheus, Grafana, cost optimization.
Certifications: Azure Solutions Architect Expert, Azure DevOps Engineer Expert.
Led infrastructure migration to Azure for 3 enterprise clients.
Education: M.S. Computer Science, Tech University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**התנהגות צפויה:**
- ציון ההתאמה צריך להיות **80+** (רוב המיומנויות תואמות)
- כרטיסי הפערים צריכים להתמקד בליטוש/ובמוכנות לראיונות, ולא בלמידה בסיסית
- בהנחיות של GapAnalyzer כתוב: "אם ציון ההתאמה >= 80, התמקדו בליטוש/ובמוכנות לראיונות"

---

## שלב 4: בדיקה עם נתונים משלכם (אופציונלי)

נסו להדביק קורות חיים משלכם ותיאור משרה אמיתי. כך תוכלו לוודא ש:

- הסוכנים מטפלים בפורמטים שונים של קורות חיים (כרונולוגי, פונקציונלי, משולב)
- סוכן JD מטפל בסגנונות שונים של תיאורי משרה (נקודות, פסקאות, מבנה מובנה)
- כלי MCP מחזיר משאבים רלוונטיים עבור מיומנויות אמיתיות
- כרטיסי הפערים מותאמים אישית לרקע הספציפי שלכם

> **פרטיות - נתיב א׳ (Foundry בענן):** טקסט קורות החיים ותיאור המשרה נשלח לפריסה שלכם של Azure OpenAI לצורך הסקה. תשתית הסדנה אינה מתעדת או מאחסנת אותו. השתמשו בשמות חלופיים (לדוגמה, "Jane Doe") אם תעדיפו.
>
> **פרטיות - נתיב ב׳ (Foundry מקומי):** כל ארבע פעולות ההסקה של הסוכנים מתבצעות במלואן במכשיר שלכם. טקסט קורות החיים ותיאור המשרה שלכם **לעולם אינו עוזב את המחשב שלכם**. השיחה היוצאת היחידה היא זו שבה כלי MCP מאחזר משאבים מ- `https://learn.microsoft.com/api/mcp`; השאילתה הזו מכילה רק את שם המיומנות, ולא את הנתונים האישיים שלכם.

---

### נקודת ביקורת

- [ ] השרת הופעל בהצלחה ביציאה `8088` (היומן מציג `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector נפתח והתחבר לסוכן
- [ ] בדיקה 1: תגובה מלאה עם ציון התאמה, מיומנויות תואמות ו/מיומנויות חסרות, כרטיסי פערים וכתובות URL של Microsoft Learn
- [ ] בדיקה 2: מועמד עם התאמה גבוהה מקבל ציון 80+ והמלצות המתמקדות בליטוש
- [ ] כל כרטיסי הפערים קיימים (כרטיס אחד לכל מיומנות חסרה, ללא קטיעה)
- [ ] אין שגיאות או עקבות מחסנית במסוף השרת

---

**הקודם:** [04 - דפוסי תזמור](04-orchestration-patterns.md) · **הבא:** [06 - פריסה ב-Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**כתב ויתור**:
מסמך זה תורגם באמצעות שירות תרגום אוטומטי [Co-op Translator](https://github.com/Azure/co-op-translator). למרות שאנו שואפים לדיוק, יש לקחת בחשבון שתרגומים אוטומטיים עלולים להכיל שגיאות או אי-דיוקים. יש להחשיב את המסמך המקורי בשפתו הטבעית כמקור הסמכות. למידע קריטי מומלץ להשתמש בתרגום מקצועי על ידי מתרגם אדם. אנו לא אחראים לכל אי-הבנה או פירוש שגוי הנובע מהשימוש בתרגום זה.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->