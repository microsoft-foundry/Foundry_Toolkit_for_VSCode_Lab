# מודול 9 - סיכום ושלבים הבאים

⏱️ ~5 דקות

**מזל טוב!** בניתם, בדקתם, ואם בנתיב א', פרסתם תהליך עבודה רב-סוכני באמצעות Microsoft Foundry ו-Foundry Toolkit ל- VS Code.

---

## מה שבניתם

**Resume → Job Fit Evaluator** – תהליך עבודה רב-סוכני מתארח ש:
- מקבל קורות חיים + תיאור משרה דרך HTTP (`POST /responses`)
- מריץ ארבעה סוכנים מיוחדים בצינור רציף - כל סוכן מעביר את הנתונים שסוכן המשנה שלו צריך
- מחזיר ציון התאמה (0–100 עם חלוקה מפורטת), רשימת פערים בכישורים ובאישורים, ומפת למידה מותאמת אישית עם קישורים אמיתיים של Microsoft Learn לכל פער
- קורא לשרת Microsoft Learn MCP (`https://learn.microsoft.com/api/mcp`) כדי לקבל משאבי למידה רשמיים עבור כל פער כישורי מזוהה
- רץ כסוכן מתארח יחיד במכולה בשירות הסוכנים של Microsoft Foundry

---

## המושגים המרכזיים שנלמדו

| מושג | מה תרגלתם |
|---------|-------------------|
| **תזמור רב-סוכני** | `WorkflowBuilder` צינור טורי עם `add_edge()` |
| **התמחות סוכן** | ארבעה סוכנים ממוקדים עולים על סוכן כללי אחד |
| **תבנית נתב תוכן** | ResumeParser כפועל כאחראי ניתוב - הוא שומר על טקסט JD בקטע `[JOB DESCRIPTION PASS-THROUGH]` כך שסוכנים בהמשך הזרם יכולים לגשת אליו (נדרש מכיוון ש-`context_mode="last_agent"` פירושו שרק `start_executor` רואה את הודעת המשתמש הגולמית) |
| **תבנית העברת תוכן** | סוכן JD מעביר `[PARSED RESUME PASS-THROUGH]` קדימה כך ש-MatchingAgent מקבל את שני הפרופילים; נמנע מהטריגר הכפול עם OR שמגרפי fan-in גורמים לו |
| **אינטגרציית כלי MCP** | `@tool` + `streamable_http_client` קוראים לשרת MCP חיצוני |
| **מחזור חיי סוכן מאוחסן** | Scaffold → Configure → Test locally → Deploy → Verify in cloud |
| **`context_mode="last_agent"`** | כל מבצע רואה רק את הפלט הישיר של קודמו |
| **זרימת עבודה של Foundry Toolkit** | אשף Scaffold, Agent Inspector, Workflow Visualizer, פריסה בלחיצה אחת |

---

## מה שסיימת

<details open>
<summary><strong>🅰️ נתיב א - מנוי Foundry</strong></summary>

- [x] אימת הגדרת Lab 01: פרויקט, מודל ו-RBAC עדיין פעילים
- [x] יצר פרויקט רב-סוכני באמצעות תבנית Workflows
- [x] כתב ארבעה סטים של הוראות סוכן (ResumeParser, JD Agent, MatchingAgent, GapAnalyzer)
- [x] שילב את כלי Microsoft Learn MCP עם `streamable_http_client`
- [x] חבר את גרף זרימת העבודה עם `WorkflowBuilder` (צינור טורי עם העברת תוכן)
- [x] בדק מקומית עם 2 בדיקות עשן (Agent Inspector) - ניקוד התאמה, כרטיסי פער, וכתובות MCP
- [x] פרס לתוך שירות Foundry Agent (מוכלל, זהות מנוהלת)
- [x] אימת בפלייגראונד בענן - עקביות מבנית עם תוצאות מקומיות

</details>

<details open>
<summary><strong>🅱️ נתיב ב - Foundry מקומי</strong></summary>

- [x] אימת הגדרת Lab 01: Foundry מקומי רץ עם מודל מקומי
- [x] יצר פרויקט רב-סוכני באמצעות תבנית Workflows
- [x] כתב ארבעה סטים של הוראות סוכן וחיבר את גרף זרימת העבודה
- [x] שילב את כלי Microsoft Learn MCP
- [x] בדק מקומית עם 2 בדיקות עשן
- [x] ולידציה של התנהגות רב-סוכנית ללא צורך במשאבי ענן

</details>

---

## צעדים הבאים

### המשך ללמוד

| משאב | תיאור |
|----------|-------------|
| **[מסגרת SDK לסוכן](https://learn.microsoft.com/agent-framework/)** | תיעוד API עבור `agent-framework-foundry`, `WorkflowBuilder`, `AgentExecutor` |
| **[קטלוג כלי MCP](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)** | חיבור סוכנים לשרתי MCP אחרים (Bing, GitHub, מותאם אישית) |
| **[הוסף ידע (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | בסיס סוכנים עם מסמכים, חנויות וקטורים, או חיפוש Bing |
| **[הערכות Foundry](https://learn.microsoft.com/azure/foundry/concepts/evaluation-overview)** | מדוד איכות סוכן בקנה מידה עם מעריכים אוטומטיים |
| **[תיעוד Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | הפנייה מלאה לפלטפורמה |
| **[Foundry Toolkit - מה חדש](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | הערות שחרור הרחבות ויומן שינויים |

### רעיונות להרחבת זרימת העבודה הזו

- **הוסף סוכן חמישי** - מאמן ראיון שמייצר שאלות ראיון אפשריות על בסיס דוח פערים
- **הוסף כלי חיבור לבינג** - אפשר ל-JD Agent לחפש מודעות דרושים דומות להעשיר את הדרישות
- **חבר למסד נתוני קורות חיים** - משוך פרופילי מועמדים ממסד נתונים דרך `@tool` מותאם אישית
- **נסה מודלים שונים** - השווה איכות פלט והשהיה בין `gpt-4.1` ל-`gpt-4.1-mini`
- **הערך עם Foundry** - השתמש בפיצ'ר הערכות כדי לדרג דוחות התאמה מול מאגר זהב

### למשתמשי נתיב ב: שדרגו לפריסת ענן

כשאתה מוכן לפרוס לענן:
1. קבל מנוי Azure ([azure.microsoft.com/free](https://azure.microsoft.com/free/))
2. השלם את [Lab 01, מודול 01](../../lab01-single-agent/docs/01-setup.md) (צור פרויקט, פרוס מודל, הקצה RBAC)
3. עדכן את `.env` עם נקודת הקצה של פרויקט Foundry ושם פריסת המודל
4. המשך מ-[מודול 06 - פריסה ל-Foundry](06-deploy-to-foundry.md)

---

## ניקוי משאבים (אופציונלי)

אם ברצונך להסיר את משאבי Azure שנוצרו במהלך סדנה זו:

### אפשרות 1: מחק את קבוצת המשאבים (מוסר הכל)

```powershell
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### אפשרות 2: מחק רק את הסוכן המאוחסן

1. פתח את [ai.azure.com](https://ai.azure.com) → הפרויקט שלך → **Build** → **Agents**.
2. מצא את **PersonalCareerCopilot** → לחץ על **Delete**.

### אפשרות 3: מחק את פריסת המודל

1. בצד Foundry, הרחב את הפרויקט שלך → **Models**.
2. לחץ ימני על פריסת המודל → **Delete**.

> **הערת עלות:** סוכנים מאוחסנים גובים עלות רק כאשר הם פועלים. אם תעצור או תמחק את הסוכן, אין חיוב מתמשך. לפריסת המודל ייתכן ויש חיוב קטן על קיבולת שמורה - מחק אותה כאשר סיימת.

---

**הקודם:** [08 - פתרון תקלות](08-troubleshooting.md) · **בית:** [Lab 02 README](../README.md) · [בית הסדנה](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**כתב ויתור**:
מסמך זה תורגם באמצעות שירות תרגום אוטומטי [Co-op Translator](https://github.com/Azure/co-op-translator). למרות שאנו שואפים לדיוק, יש לקחת בחשבון שתרגומים אוטומטיים עלולים להכיל שגיאות או אי-דיוקים. יש להחשיב את המסמך המקורי בשפתו הטבעית כמקור הסמכות. למידע קריטי מומלץ להשתמש בתרגום מקצועי על ידי מתרגם אדם. אנו לא אחראים לכל אי-הבנה או פירוש שגוי הנובע מהשימוש בתרגום זה.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->