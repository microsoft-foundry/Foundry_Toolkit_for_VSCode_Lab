# מודול 0 - מבוא

⏱️ ~10 דקות

> [!WARNING]
> **תצוגה מקדימה ומגבלות:** [סוכנים מאוחסנים](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) נמצאים כרגע ב**תצוגה מקדימה ציבורית** - לא מומלצים לעומסי עבודה בייצור. חלק מהפיצ'רים המוצגים בסדנה זו עלולים להשתנות כאשר השירות יתקרב להשקה רשמית.

## מה תבנה

במעבדה זו, תרחיב את הכישורים של סוכן יחיד מ־Lab 01 כדי לבנות **זרימת עבודה מרובת סוכנים** - המעריך התאמת קורות חיים לתפקיד.

תדביק קורות חיים ו**תיאור משרה**. ארבעה סוכנים מתמחים מעבדים את הקלט ברצף ואז מחזירים:
- ציון התאמה (0–100 עם פירוט ניקוד)
- רשימת פערים בכישורים ובהסמכות
- מסלול למידה מותאם אישית עם קישורים אמיתיים של Microsoft Learn לכל פער

**זרימת העבודה משתמשת ב:**
- **Microsoft Agent Framework** - `WorkflowBuilder` לארגון צינור עבודה רציף
- **Foundry Toolkit for VS Code** - תבנית, בדיקה מקומית, פריסה
- **מודל בינה מלאכותית** (למשל, `gpt-4.1-mini`) - בשימוש ארבעת הסוכנים
- **שרת Microsoft Learn MCP** - מספק קישורי משאבים ללמידה עבור כל פער כישורי

---

## בחר את הנתיב שלך

> ⚠️ **המשך באותו הנתיב שבו השתמשת ב־Lab 01.**

<details open>
<summary><strong>🅰️ נתיב א - ענן Azure (דורש מנוי Azure)</strong></summary>

| | פרטים |
|---|---|
| **למי זה מתאים?** | השלמת את Lab 01 באמצעות מנוי Azure |
| **מודל** | Azure OpenAI דרך Foundry (למשל, `gpt-4.1-mini`) |
| **מודולים מכוסים** | כל המודולים (00–09) |
| **פריסה לענן?** | ✅ כן - פריסה מלאה מקצה לקצה |

</details>

<details open>
<summary><strong>🅱️ נתיב ב - Foundry מקומי (ללא צורך במנוי Azure)</strong></summary>

| | פרטים |
|---|---|
| **למי זה מתאים?** | השלמת את Lab 01 באמצעות Foundry מקומי |
| **מודל** | Foundry מקומי (חינמי, רץ על המחשב שלך) |
| **מודולים מכוסים** | מודולים 00–05 (דלג על 06–07 - פריסה ואימות בענן) |
| **פריסה לענן?** | ❌ לא - בדיקות מקומיות בלבד דרך Agent Inspector |

</details>

---

## בדיקת Lab 01

Lab 02 בונה ישירות על Lab 01. השלם את Lab 01 קודם לפני שאתה מתחיל כאן.

עדיין לא עשית את Lab 01? התחל כאן: [Lab 01 - מבוא](../../lab01-single-agent/docs/00-prerequisites.md)

<details open>
<summary><strong>🅰️ נתיב א - ענן Azure</strong></summary>

```powershell
az account show --query "{name:name, id:id}" --output table
```

אם זה נכשל, הפעל `az login`. ואז אמת ב־VS Code:

1. `Ctrl+Shift+P` → הקלד **Foundry Toolkit** → וודא שהפקודות מופיעות.
2. לחץ על סמל **Foundry Toolkit** → הפרויקט שלך והמודל המופעל מציגים **הצלחה**.

![Foundry Toolkit sidebar showing the project under My Resources, with the Switch project / Create project picker open](../../../../../translated_images/he/00-foundry-sidebar-project-model.51036e8b9386e1f4.webp)

> **RBAC:** הקצת **Foundry User** ב־Lab 01. אם עליך להקצות מחדש, ראה [Lab 01, מודול 1](../../lab01-single-agent/docs/01-setup.md#deploy-a-model--assign-rbac). התפקיד נקרא בעבר **Azure AI User** - אותם הרשאות.

</details>

<details open>
<summary><strong>🅱️ נתיב ב - Foundry מקומי</strong></summary>

```powershell
Invoke-WebRequest -Uri "http://localhost:5273/v1/health" -UseBasicParsing | Select-Object StatusCode
```

צפוי: `StatusCode: 200`. אם לא, הפעל מחדש את Foundry מקומי מסרגל הכלים של Foundry Toolkit.

> כל ההסקות רצות על המחשב שלך. הקריאה היחידה החוצה היא כלי MCP ל־`https://learn.microsoft.com/api/mcp`.

</details>

---

## מה חדש ב־Lab 02

| | Lab 01 | Lab 02 |
|--|--------|--------|
| סוכנים | 1 | 4 (מחוברים עם WorkflowBuilder) |
| תבנית בנייה | בסיסית - Agent Framework | זרימות עבודה - Agent Framework |
| חבילה חדשה | - | `mcp` |
| ארגון | סוכן שיח בודד | צינור רציף (WorkflowBuilder) |
| כלי חדש | - | `search_microsoft_learn_for_plan` (MCP) |

---

**הבא:** [01 - להבין את הארכיטקטורה →](01-understand-multi-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**כתב ויתור**:
מסמך זה תורגם באמצעות שירות תרגום אוטומטי [Co-op Translator](https://github.com/Azure/co-op-translator). למרות שאנו שואפים לדיוק, יש לקחת בחשבון שתרגומים אוטומטיים עלולים להכיל שגיאות או אי-דיוקים. יש להחשיב את המסמך המקורי בשפתו הטבעית כמקור הסמכות. למידע קריטי מומלץ להשתמש בתרגום מקצועי על ידי מתרגם אדם. אנו לא אחראים לכל אי-הבנה או פירוש שגוי הנובע מהשימוש בתרגום זה.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->