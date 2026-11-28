# מודול 5 - פריסה לשירות סוכן Foundry

⏱️ ~10 דקות

> ⚠️ **משתמשי מסלול B:** מודול זה דורש מנוי ל-Foundry. אם אתם משתמשים ב-Foundry Local, דלגו אל [מודול 07 - סיכום](07-summary.md). סיימתם בהצלחה את משימות הפיתוח המקומיות!

במודול זה, אתם מפרסים את הסוכן שנבדק מקומית ל-Microsoft Foundry כסוכן **מאוחסן**. הפריסה בונה תמונת מכולה, דוחפת אותה אל Azure Container Registry, ומפעילה את הסוכן בתשתית מנוהלת של Foundry.

### צנרת הפריסה

```mermaid
flowchart LR
    A["Dockerfile
    main.py"] -->|docker build| B["Container
    Image"]
    B -->|docker push| C["Azure Container
    Registry (ACR)"]
    C -->|register agent| D["Foundry Agent
    Service"]
    D -->|start container| E["/responses
    endpoint ready"]

    style A fill:#9B59B6,color:#fff
    style B fill:#9B59B6,color:#fff
    style C fill:#E67E22,color:#fff
    style D fill:#3498DB,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## בדיקת דרישות מוקדמות

לפני הפריסה, ודאו:

- [ ] הסוכן עובר את כל 3 התרחישים המקומיים מ-[מודול 04](04-test-locally.md)
- [ ] יש לכם את תפקיד **Azure AI User** ברמת הפרויקט ([מודול 01, הקצאת RBAC](01-setup.md#deploy-a-model--assign-rbac))
- [ ] אתם מחוברים ל-Azure ב-VS Code (סמל החשבונות מציג את שמכם)

---

## שלב 1: התחלת הפריסה

### אפשרות א': פריסה מ-Agent Inspector (מומלץ)

אם ה-Agent Inspector פתוח (מהבדיקות):
1. לחצו על כפתור **פריסה** בפינה הימנית העליונה (סמל ענן עם חץ ↑).

### אפשרות ב': פריסה מפלטת הפקודות

1. לחצו `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent**.

---

## שלב 2: קונפיגורציית הפריסה

אשף ההגדרה יבקש מכם:

![Project Config](../../../../../translated_images/he/05-foundry-project-setup.ca6ad16a6484e054.webp)

| קריאה | בחירה |
|--------|-----------|
| **מנוי** | מנוי Azure שלכם |
| **פרויקט יעד** | פרויקט Foundry שלכם (למשל, `workshop-agents`) |

לחצו **הבא** לקונפיגורציית הסוכן.

![Basics config](../../../../../translated_images/he/05-configure-basics.4d5f3d6b0d96f033.webp)

| קריאה | בחירה |
|--------|-----------|
| **שיטת פריסה** | מכולה |
| **מאגר מכולות** | **ACR ברירת מחדל** (Microsoft Foundry יוצר ומנהל אחת עבורכם) |
| **פריסה אל** | סוכן חדש (שם, `executive-summary-agent`) |

לחצו **הבא** לסקירה ולפריסה של הסוכן.

![Review and deploy](../../../../../translated_images/he/05-review-deploy.12b449d426bff886.webp)

| קריאה | בחירה |
|--------|-----------|
| **מעבד וזיכרון** | **0.5 ליבות CPU, 1.0 ג'יגה זיכרון** (ברירת מחדל - מספק לעבודה במפגש) |

---

## שלב 3: פריסה ומעקב

1. לחצו על **פריסה**.
2. צפו בפאנל **פלט** (בחרו **Microsoft Foundry** מהרשימה הנפתחת).
3. הפריסה עוברת את השלבים הבאים:
   - **בניית Docker** - בונה מכולה מקובץ Dockerfile שלכם
   - **דחיפת Docker** - דוחף תמונה ל-ACR (1–3 דקות בפריסה ראשונה)
   - **רישום סוכן** - יוצר סוכן מאוחסן ב-Foundry
   - **הפעלה של מכולה** - מתחיל עם זהות מנוהלת מערכתית

4. בסיום, מופיעה התראה:
   > **executive-summary-agent הופרס בהצלחה.** `View logs` `Run agent`

5. לחצו על **הפעל סוכן** כדי לפתוח את Agent Playground.

![Deployment success showing Agent Playground with Running status](../../../../../translated_images/he/05-deployed-asset.b59e6a5eef31c0b1.webp)

### ערכי מצב הפריסה

| סטטוס | משמעות |
|--------|---------|
| **רץ** | מיכל מוכן, הסוכן מגיב |
| **ממתין** | המיכל מתחיל - המתן 30–60 שניות |
| **נכשל** | בדוק יומנים (ראה פתרון בעיות למטה) |

---

## שגיאות נפוצות בפריסה

| שגיאה | סיבת שורש | תיקון |
|-------|-----------|-----|
| `agents/write` הרשאה נדחתה | חסר תפקיד **משתמש Azure AI** ברמת הפרויקט | [מודול 01, הקצה RBAC](01-setup.md#deploy-a-model--assign-rbac) |
| Docker לא פועל | Docker Desktop לא הופעל | הפעל את Docker Desktop → אמת `docker info` |
| הרשאת ACR | זהות מנוהלת אינה יכולה למשוך תמונה | ראה [מודול 08 - פתרון בעיות](08-troubleshooting.md) |

---

### ✅ נקודת בדיקה

- [ ] הפריסה הושלמה ללא שגיאות
- [ ] הסוכן מופיע תחת הלשונית **Hosted Agent** כאשר לוחצים על **Agents** תחת הפרויקט בסרגל הכלים Foundry Toolkit
- [ ] סטטוס המיכל מציג **רץ**
- [ ] לשונית Agent Playground נפתחה ומציגה פרטי סוכן וכתובת נקודת הקצה

---

**הקודם:** [04 - בדיקה מקומית](04-test-locally.md) · **הבא:** [06 - אימות ב-Playground →](06-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**כתב ויתור**:
מסמך זה תורגם באמצעות שירות תרגום אוטומטי [Co-op Translator](https://github.com/Azure/co-op-translator). למרות שאנו שואפים לדיוק, יש לקחת בחשבון שתרגומים אוטומטיים עלולים להכיל שגיאות או אי-דיוקים. יש להחשיב את המסמך המקורי בשפתו הטבעית כמקור הסמכות. למידע קריטי מומלץ להשתמש בתרגום מקצועי על ידי מתרגם אדם. אנו לא אחראים לכל אי-הבנה או פירוש שגוי הנובע מהשימוש בתרגום זה.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->