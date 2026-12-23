# מודול 6 - פריסה ל-Foundry Agent Service

⏱️ ~10 דקות

במודול הזה תפרסו את זרימת העבודה מרובת-הסוכנים שבדקתם מקומית אל [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) בתור **Hosted Agent**. תהליך הפריסה בונה תמונת Docker, דוחף אותה אל [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)ויוצר גרסה של סוכן מתארח ב- [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **ההבדל העיקרי לעומת Lab 01:** תהליך הפריסה זהה. Foundry מתייחסת לזרימת העבודה מרובת-הסוכנים שלכם כאל סוכן מתארח יחיד — המורכבות נמצאת בתוך הקונטיינר, אך ממשק הפריסה זהה `/responses` נקודת קצה.

### צינור הפריסה

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## בדיקת דרישות מוקדמות

לפני הפריסה, ודאו שכל הפריטים הבאים מתקיימים:

1. **הסוכן עובר בדיקות עשן מקומיות:**
   - השלמתם את שתי בדיקות העשן ב- [מודול 5](05-test-locally.md) וזרימת העבודה הפיקה פלט מלא עם כרטיסי פערים וכתובות URL של Microsoft Learn.

2. **יש לכם את התפקיד [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) כדי לפרוס, דרוש לכם לפחות התפקיד** (Foundry Project Manager **ברמת הפרויקט** הערה):

   > **שמות תפקידי RBAC של Foundry שונו לאחרונה — התפקידים:** Foundry User **Foundry Owner**, **ו-**, Foundry Project Manager **נקראו בעבר Azure AI User, Azure AI Owner ו-Azure AI Project Manager. מזהי התפקידים וההרשאות לא השתנו.** ודאו זאת ב-

   - Azure Portal [→ במשאב הפרויקט של Foundry שלכם →](https://portal.azure.com) פרויקט **→** בקרת גישה **IAM (הקצאות תפקידים)** → **→ ודאו שהתפקיד** Foundry User **או תפקיד בכיר יותר** (מופיע עבור החשבון שלכם.) אתם מחוברים ל-Azure ב-VS Code

3. **בדקו את סמל החשבונות בפינה השמאלית התחתונה של VS Code. שם החשבון שלכם אמור להופיע.:**
   - מכיל את הערכים הנכונים

4. **`agent.yaml` פתחו את:**
   - ובדקו: `PersonalCareerCopilot/agent.yaml` הוא
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` לא **מופיע כאן — Foundry מזריקה אותו בזמן הריצה. יש להצהיר רק על** . `AZURE_AI_MODEL_DEPLOYMENT_NAME` מכיל את הגרסאות הנכונות

5. **`requirements.txt` שלב 1: התחלת הפריסה:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## אפשרות א׳: פריסה מ-Agent Inspector

### מומלץ (אם הסוכן פועל באמצעות F5 ו-Agent Inspector פתוח:)

הביטו בפינה

1. הימנית העליונה **של החלונית Agent Inspector.** לחצו על הלחצן
2. פריסה **סמל הענן עם חץ כלפי מעלה ↑** אשף הפריסה ייפתח. (הפינה הימנית העליונה של Agent Inspector ובה הלחצן Deploy).
3. סמל ענן

![אפשרות ב׳: פריסה מ-Command Palette (לחצו על)](../../../../../translated_images/he/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### כדי לפתוח את

1. Command Palette `Ctrl+Shift+P` הקלידו: **Foundry Toolkit: Deploy Hosted Agent**.
2. ובחרו באפשרות הזאת. **אשף הפריסה ייפתח.** שלב 2: הגדרת הפריסה
3. 2.1 בחירת פרויקט היעד

---

## תפריט נפתח מציג את פרויקטי Foundry שלכם.

### בחרו את הפרויקט שבו השתמשתם לאורך הסדנה

1. לדוגמה,
2. 2.2 בחירת קובץ סוכן הקונטיינר (תתבקשו לבחור את נקודת הכניסה של הסוכן. `workshop-agents`).

### נווטו אל

1. ובחרו ב-
2. 2.3 הגדרת משאבים `workshop/lab02-multi-agent/PersonalCareerCopilot/` הגדרה **`main.py`**.

### ערך מומלץ

| הערות | שיטת פריסה | Container |
|---------|------------------|-------|
| **מומלץ** | **או** (Code) Container בונה תמונת Docker; Code מעלה את קוד המקור כקובץ ZIP **תצוגה מקדימה** | Container Registry (ACR ברירת מחדל) |
| **Foundry יוצרת ומנהלת אחד עבורכם** | **מעבד** | ברירת מחדל. זרימות עבודה מרובות-סוכנים אינן זקוקות לעוד מעבד, כי הקריאות למודל הן מוגבלות קלט/פלט |
| **מוגבל קלט/פלט** | `0.5` | זיכרון/ברירת מחדל. הגדילו את הכמות אם תוסיפו כלי עיבוד נתונים גדולים |
| **שלב 3: אישור ופריסה** | `1.0Gi` | האשף מציג סיכום של הפריסה. |

---

## בדקו את הסיכום ולחצו על

1. אישור ופריסה
2. עקבו אחר ההתקדמות ב-VS Code. **מה קורה במהלך הפריסה**.
3. צפו בחלונית

### Output

ובחרו בתפריט הנפתח "Microsoft Foundry" **בניית Docker** - בניית הקונטיינר מתוך (דחיפת Docker):

1. **- דחיפת התמונה אל ACR** 1–3 דקות בפריסה הראשונה `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **רישום הסוכן** - Foundry יוצרת סוכן מתארח באמצעות (מטא-נתונים. שם הסוכן הוא).

3. **הפעלת הקונטיינר** - הקונטיינר מופעל בתשתית המנוהלת של Foundry, עם זהות המנוהלת על ידי המערכת. `agent.yaml` הפריסה הראשונה איטית יותר `PersonalCareerCopilot`.

4. **דחיפות Docker מעלות את כל השכבות** . בפריסות הבאות נעשה שימוש חוזר בשכבות שבמטמון, ולכן הן מהירות יותר.

> **הערות ייחודיות לריבוי סוכנים** (כל ארבעת הסוכנים נמצאים בתוך קונטיינר אחד)Foundry רואה סוכן מתארח יחיד. גרף WorkflowBuilder פועל באופן פנימי.

### קריאות MCP יוצאות החוצה

- **הקונטיינר זקוק לגישה לאינטרנט כדי להגיע אל.** . תשתית Foundry המנוהלת מספקת גישה כזאת כברירת מחדל.
- **זהות מנוהלת.** Foundry יוצרת באופן אוטומטי `https://learn.microsoft.com/api/mcp`זהות Entra ייעודית לכל סוכן
- **[עבור כל סוכן מתארח בעת הפריסה. בסביבה המתארחת,](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** נפתר אוטומטית לזהות של הסוכן הזה — אין צורך להגדיר זהות מנוהלת באופן ידני. **שלב 4: אימות מצב הפריסה** פתחו את סרגל הצד של `DefaultAzureCredential` Foundry Toolkit

---

## לחצו על סמל Foundry Toolkit בסרגל הפעילויות

1. תחת הפרויקט שלכם, ב- **המשאבים שלי** לחצו על (סוכנים).
2. ואז בחרו בכרטיסייה **Hosted Agent**, . **לחצו על**, PersonalCareerCopilot **או על שם הסוכן שלכם** סביבת הניסוי של
3. הסוכן המתארח **נפתחת בכרטיסייה** (פרטים).
4. . בדקו את **פרטי הפריסה** מצב **סביבת הניסוי של הסוכן המתארח פתוחה בכרטיסייה Details, ו-Deployment Details מציגים את מצב הסוכן כ-Running** מצב **משמעות** → **פעיל**:

![הסוכן פועל ומוכן לקבל בקשות](../../../../../translated_images/he/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| יוצר | הקונטיינר מופעל |
|--------|---------|
| **המתינו 30–60 שניות** | נכשל |
| **הקונטיינר לא הצליח לעלות** | בדקו את היומנים — ראו להלן (הערה) |
| **בכרטיסייה** | Details (עשויות להופיע תוויות כמו "Running" או "Started", בעוד שמצב ה-API הבסיסי הוא) |

> **. שתי התצוגות מציינות אותו מצב.:** ההפעלה של ריבוי סוכנים נמשכת זמן רב יותר **מהפעלה של סוכן יחיד, מכיוון שהקונטיינר יוצר 4 מופעים של סוכנים בעת ההפעלה.** המתנה של עד 2 דקות היא תקינה. `active`/`creating`שגיאות פריסה נפוצות ופתרונות

> **שגיאה 1: ההרשאה נדחתה -** פתרון `creating` הקצו את התפקיד

---

## Foundry User

### שנקרא בעבר `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Azure AI User:** ברמת ה- **[פרויקט](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** . ראו (מודול 8 - פתרון בעיות **לקבלת הוראות מפורטות.**) שגיאה 2: Docker לא פועל **פתרון** הפעילו את Docker Desktop. [המתינו להודעה "Docker Desktop is running".](08-troubleshooting.md) אמתו:

### Windows

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**ודאו שהקצה האחורי של WSL 2 מופעל בהגדרות Docker Desktop.:**
1. נסו שוב.
2. שגיאה 3: pip install נכשל במהלך בניית Docker
3. פתרון `docker info`
4. **ודאו ש-:** תואם:
5. אם הבנייה עדיין נכשלת, ייתכן שרשת Docker חוסמת את PyPI. בדקו את

### הגדרות ה-proxy.

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**שגיאה 4: כלי MCP נכשל בסוכן המתארח:** אם Gap Analyzer מפסיק ליצור כתובות URL של Microsoft Learn לאחר הפריסה: `requirements.txt` סיבת השורש
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

מדיניות הרשת עשויה לחסום HTTPS יוצא מהקונטיינר. `docker info` פתרון

### בדרך כלל, זו אינה בעיה בתצורת ברירת המחדל של Foundry.

אם הבעיה מתרחשת, בדקו אם הרשת הווירטואלית של פרויקט Foundry כוללת NSG שחוסם HTTPS יוצא.

**לכלי MCP יש כתובות URL חלופיות מובנות, ולכן הסוכן עדיין יפיק פלט:** ללא כתובות URL פעילות

**נקודת ביקורת:**
1. פקודת הפריסה הסתיימה ללא שגיאות ב-VS Code
2. הסוכן מופיע בכרטיסייה
3. Hosted Agent (כשלוחצים על).

---

### Agents

- [ ] תחת הפרויקט שלכם בסרגל הצד של Foundry Toolkit
- [ ] שם הסוכן הוא **או השם שבחרתם** מצב הקונטיינר מציג **Started** או
- [ ] Running `PersonalCareerCopilot` (אם הופיעו שגיאות)
- [ ] זיהיתם את השגיאה, יישמתם את התיקון ופרסתם מחדש בהצלחה **הקודם** 05 - בדיקה מקומית **הבא**
- [ ] (07 - אימות ב-Playground →) הפריסה ל-Foundry Agent Service הסתיימה בהצלחה

---

**10 דקות:** [במודול הזה תפרסו את זרימת העבודה מרובת-הסוכנים שנבדקה מקומית אל](05-test-locally.md) · **Microsoft Foundry:** [בתור](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**כתב ויתור**:
מסמך זה תורגם באמצעות שירות תרגום אוטומטי [Co-op Translator](https://github.com/Azure/co-op-translator). למרות שאנו שואפים לדיוק, יש לקחת בחשבון שתרגומים אוטומטיים עלולים להכיל שגיאות או אי-דיוקים. יש להחשיב את המסמך המקורי בשפתו הטבעית כמקור הסמכות. למידע קריטי מומלץ להשתמש בתרגום מקצועי על ידי מתרגם אדם. אנו לא אחראים לכל אי-הבנה או פירוש שגוי הנובע מהשימוש בתרגום זה.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->