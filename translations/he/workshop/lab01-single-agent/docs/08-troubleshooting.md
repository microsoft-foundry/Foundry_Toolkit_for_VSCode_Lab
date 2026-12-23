# מודול 8 - פתרון בעיות

מודול זה הוא מדריך התייחסות לבעיות שכיחות. שמור אותו והחזר אליו כשמשהו משתבש.

---

## 1. שגיאות הרשאה

### 1.1 `agents/write` הרשאה נדחתה

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**סיבה שורשית:** חסר תפקיד `Azure AI User` ברמת **הפרויקט**. זו השגיאה מספר 1 בסדנה.

**תיקון:**
1. פתח את [portal.azure.com](https://portal.azure.com).
2. חפש את שם **הפרויקט** שלך ב-Foundry → לחץ על התוצאה מסוג **"Microsoft Foundry project"** (לא חשבון ההורה).
3. **בקרת גישה (IAM)** → **+ הוסף** → **הוסף הקצאת תפקיד**.
4. תפקיד: **Azure AI User** → הבא.
5. חברים: בחר את עצמך → בדוק + הקצה → בדוק + הקצה.
6. **המתן 1–2 דקות** → נסה שוב.

> **למה בעלים/תורם לא מספיקים:** תפקידים אלו מעניקים פעולות *ניהול* בלבד. פעולות סוכן דורשות את `agents/write` *פעולת נתונים*, הנמצאת רק ב-`Azure AI User`, `Azure AI Developer`, או `Azure AI Owner`. ראה [מסמכי Foundry RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry).

### 1.2 `AuthorizationFailed` במהלך הפרוביזיונינג

**תיקון:** בקש מהמנהל שלך להקצות **Contributor** על קבוצת המשאבים, או שיצור עבורך את הפרויקט וייתן לך **Azure AI User** עליו.

### 1.3 `SubscriptionNotRegistered`

```bash
az provider register --namespace Microsoft.CognitiveServices
az provider show --namespace Microsoft.CognitiveServices --query "registrationState"
# Wait until: "Registered"
```

---

## 2. שגיאות Docker

> Docker הוא **אופציונלי**. אלה חלים רק אם Docker Desktop מותקן וההרחבה מנסה בנייה מקומית.

### 2.1 Docker daemon לא פועל

**תיקון:** הפעל את Docker Desktop → המתן למצב "רצים" → אמת עם `docker info` → נסה שוב.

### 2.2 הבנייה נכשלת עם שגיאות תלות

**תיקון:** אמת איות `requirements.txt`, בדוק תחילה מקומית: `pip install -r requirements.txt`.

### 2.3 חוסר התאמה בפלטפורמה (Apple Silicon)

```bash
docker build --platform linux/amd64 -t myagent:v1 .
```

---

## 3. שגיאות אימות

### 3.1 `DefaultAzureCredential` נכשל

**תיקון (נסה לפי הסדר):**
1. `az login` (התחבר מחדש)
2. `az account set --subscription "<id>"` (מנוי נכון)
3. VS Code → חשבונות → התנתק → התחבר שוב
4. אמת: `az account get-access-token --resource https://cognitiveservices.azure.com`

### 3.2 טוקן עובד מקומית אבל לא באירוח

**צפוי:** סוכנים מאוחסנים משתמשים בזהות מנוהלת על ידי המערכת, לא באישור שלך. אם לסוכן המאוחסן יש שגיאות אימות:
- אמת ש-`AZURE_AI_MODEL_DEPLOYMENT_NAME` ב-`agent.yaml` מפנה לשם הפרוסת המודל שלך (`FOUNDRY_PROJECT_ENDPOINT` מוזרק על ידי Foundry בזמן ריצה - אל תצהיר אותו ב-`agent.yaml`)
- בדוק שזהות המנוהלת של הפרויקט כוללת גישה למודל

---

## 4. שגיאות במודל

### 4.1 פריסת מודל לא נמצאה

**תקן:** השם הוא **רגיש לאותיות גדולות וקטנות**. השווה `.env` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` עם השם המדויק בסרגל הצד Foundry → Models.

### 4.2 פלט בלתי צפוי של מודל

**תקן:** בדוק את `AGENT_INSTRUCTIONS` ב-`main.py` (לא קוצר?). נסה מודל אחר (`gpt-4.1` מול `gpt-4.1-mini`).

---

## 5. שגיאות בפריסה

### 5.1 הרשאה למשוך מ-ACR נדחתה

**תקן:** פורטל Azure → Container Registry → בקרת גישה (IAM) → הוסף תפקיד **AcrPull** ל-managed identity של פרויקט Foundry.

### 5.2 הסוכן נכשל להתחיל (נשאר ב"המתנה" או "נכשל")

בדוק יומני מכולות בסרגל הצד. סיבות נפוצות:

| הודעת יומן | תיקון |
|-------------|-----|
| `ModuleNotFoundError` | הוסף את החבילה החסרה ל-`requirements.txt`, פרוס מחדש |
| `ValueError: Missing required environment variables` | וודא כי `AZURE_AI_MODEL_DEPLOYMENT_NAME` מוגדר ב-`agent.yaml` תחת `environment_variables` ויש לו ערך, ואז פרוס מחדש. `FOUNDRY_PROJECT_ENDPOINT` מוזרק על ידי Foundry בזמן ריצה |
| `Address already in use` | ודא שרק תהליך אחד קשור לפורט 8088 |

### 5.3 זמן הפריסה פג

**תקן:** בדוק את חיבור האינטרנט. הפריסה הראשונה שולחת >100MB. מאחורי פרוקסי? קבע הגדרות פרוקסי בדוקר דסקטופ.

---

## 6. מסלול ב' - Foundry Local

### 6.1 Foundry Local לא מתחיל

| בעיה | תיקון |
|-------|-----|
| `foundry: command not found` | התקן מחדש: `winget install Microsoft.FoundryLocal` |
| משאבים לא מספקים | Foundry Local צריך כ-4GB RAM פנוי. סגור אפליקציות אחרות. |
| הורדת מודל נכשלת | בדוק את שטח הדיסק (מודלים הם 2–8 GB). נסה שוב: `foundry local models pull <name>` |

### 6.2 שגיאות במודל Foundry Local

| בעיה | תיקון |
|-------|-----|
| תגובות איטיות | צפוי – מודלים מקומיים רצים על CPU אלא אם יש לך GPU. היה סבלני. |
| פלט באיכות ירודה | נסה מודל גדול יותר אם החומרה שלך מאפשרת. `phi-4-mini` הוא איזון טוב. |
| קבלת חיבור נדחתה | ודא ש-Foundry Local פועל: `foundry local status`. אתחל מחדש במידת הצורך. |

---

## 7. הפנייה מהירה: תפקידי RBAC

| תפקיד | תחום | מעניק |
|------|-------|--------|
| **משתמש Azure AI** | פרויקט | פעולות נתונים: `agents/write`, `agents/read` |
| **מפתח Azure AI** | פרויקט/חשבון | פעולות נתונים + יצירת פרויקט |
| **בעל Azure AI** | חשבון | גישה מלאה + ניהול תפקידים |
| **תורם** | מנוי/קבוצת משאבים | פעולות ניהול בלבד (**ללא** פעולות נתונים) |
| **בעלים** | מנוי/קבוצת משאבים | ניהול + מתן תפקידים (**ללא** פעולות נתונים) |

---

## 8. רשימת בדיקה להשלמת סדנה

| # | פריט | מודול |
|---|------|--------|
| 1 | prerequisites מותקנים ואומתו | [00](00-prerequisites.md) |
| 2 | תוסף Foundry Toolkit מותקן, פרויקט מחובר (או מסלול ב' מוגדר) | [01](01-setup.md) |
| 3 | סוכן מאוחסן מוקם | [02](02-create-hosted-agent.md) |
| 4 | `.env` מוגדר, הוראות נכתבו, תלות מותקנת | [03](03-configure-and-code.md) |
| 5 | הסוכן נבדק מקומית - 3 תרחישים פונקציונליים עוברים | [04](04-test-locally.md) |
| 6 | פרוס ל-Foundry (רק מסלול א') | [05](05-deploy-to-foundry.md) |
| 7 | מבחני קצה/בטיחות עוברים בענן (רק מסלול א') | [06](06-verify-in-playground.md) |
| 8 | סיכום נסקר, זוהו צעדים הבאים | [07](07-summary.md) |

---

**הקודם:** [07 - סיכום](07-summary.md) · **ראשי:** [README הסדנה](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**כתב ויתור**:
מסמך זה תורגם באמצעות שירות תרגום אוטומטי [Co-op Translator](https://github.com/Azure/co-op-translator). למרות שאנו שואפים לדיוק, יש לקחת בחשבון שתרגומים אוטומטיים עלולים להכיל שגיאות או אי-דיוקים. יש להחשיב את המסמך המקורי בשפתו הטבעית כמקור הסמכות. למידע קריטי מומלץ להשתמש בתרגום מקצועי על ידי מתרגם אדם. אנו לא אחראים לכל אי-הבנה או פירוש שגוי הנובע מהשימוש בתרגום זה.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->