# הגדרה: הרחבה, פרויקט ומודל

⏱️ ~15 דקות

במודול הזה תתקינו ותאמתו את ההרחבה Foundry Toolkit, תיצרו (או תתחברו אל) פרויקט Foundry ותפרסו מודל שהסוכן שלכם ישתמש בו.

## שלב 1: התקנת Foundry Toolkit

**Foundry Toolkit for VS Code** היא ההרחבה העיקרית לסדנה זו. היא מספקת יצירת פרויקטים, פריסת מודלים, תשתית לסוכנים, בדיקות מקומיות (Agent Inspector), ופריסה בענן — הכול מתוך VS Code.

1. פתחו את VS Code ולאחר מכן לחצו על `Ctrl+Shift+X` כדי לפתוח את חלונית **ההרחבות** .
2. חפשו **Foundry Toolkit**.
3. התקינו את **Foundry Toolkit for VS Code** (מפרסם: Microsoft, מזהה: `ms-windows-ai-studio.windows-ai-studio`).
4. לאחר ההתקנה, הסמל של **Foundry Toolkit** יופיע בסרגל הפעילות (בסרגל הצד השמאלי).

> *הערה: בגרסאות ישנות של ההרחבה, ייתכן שבסרגל הפעילות יופיע הכיתוב "AI TOOLKIT". הפונקציונליות זהה.*

![הסמל של Foundry Toolkit נבחר בסרגל הפעילות של VS Code, ובסרגל הצד מוצג My Resources (פרויקט עם Models, Agents, Tools, Knowledge ו-Evaluations) ו-Developer Tools](../../../../../translated_images/he/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## שלב 2: הגדרה בהתאם להרשאות הגישה שלכם

> **בחרו את המסלול שלכם:** הרחיבו את המקטע שלהלן שתואם להגדרה שלכם. עליכם להשלים רק **מסלול** אחד.

<details>
<summary><strong>🅰️ מסלול A — ענן Azure (דורש מינוי Azure)</strong></summary>

### Azure CLI

1. התקינו מתוך [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. אימות: `az --version` (צפו לגרסה 2.80.0 ומעלה).
3. התחברות: `az login`

### אפשרויות אימות

המסגרת [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) משתמשת ב- [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) שמנסה כמה שיטות אימות לפי הסדר. בחרו את השיטה המתאימה לסביבה שלכם:

#### אפשרות 1: חשבונות VS Code (מומלץ לסדנאות)
1. לחצו על סמל **Accounts** (חשבונות) (בצורת צללית של אדם) בפינה השמאלית התחתונה של VS Code.
2. בחרו **Sign in to use Microsoft Foundry** (או **Sign in with Azure**).
3. ייפתח דפדפן — התחברו באמצעות חשבון Azure שיש לו גישה למינוי שלכם.
4. חזרו אל VS Code. שם החשבון שלכם אמור להופיע בפינה השמאלית התחתונה.

#### אפשרות 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### אפשרות 3: Service Principal (ארגוני/CI)
בסביבות מוגבלות או לצורך CI/CD, הגדירו את משתני הסביבה האלה בקובץ `.env` :
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **איך `DefaultAzureCredential` זה עובד:** הוא בודק תחילה משתני סביבה, אחר כך זהות מנוהלת, לאחר מכן התחברות ל-VS Code ולבסוף Azure CLI — ומשתמש בשיטה הראשונה שמצליחה. ראו את [התיעוד על שרשרת האישורים](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. התקנה: `winget install microsoft.azd` (Windows) או עיינו ב [הוראות ההתקנה](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. אימות: `azd version`
3. התחברות: `azd auth login`

### Docker Desktop (אופציונלי)

יש צורך ב-Docker רק אם ברצונכם לבנות מכלים באופן מקומי. ההרחבה Foundry מטפלת בבנייה אוטומטית במהלך הפריסה.

1. התקינו מתוך [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. אימות: `docker info`

### מינוי Azure והרשאות RBAC

1. התחברו בכתובת [portal.azure.com](https://portal.azure.com).
2. נווטו אל **Subscriptions** ואשרו שלפחות מינוי אחד הוא **Active**.
3. רשמו את **מזהה המינוי** — תצטרכו אותו במודול 01.

![החלונית Subscriptions בפורטל Azure מציגה מינוי פעיל עם מזהה המינוי](../../../../../translated_images/he/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### טבלת תרחישי RBAC

[סוכן מתארח](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) פריסה דורשת הרשאות **לפעולות נתונים** שאינן כלולות בתפקידי Azure הסטנדרטיים `Owner` וב- `Contributor` תפקידים **אינם** כלולים. השתמשו בטבלה שלהלן כדי לקבוע אילו תפקידים דרושים לכם:

| תרחיש | תפקידים נדרשים | היכן להקצות אותם |
|----------|---------------|----------------------|
| יצירת פרויקט Foundry חדש | **Azure AI Owner** במשאב Foundry | משאב Foundry בפורטל Azure |
| פריסה בפרויקט קיים (משאבים חדשים) | **Azure AI Owner** + **Contributor** במינוי | המינוי ומשאב Foundry |
| פריסה בפרויקט שהוגדר במלואו | **Reader** בחשבון ו- **Azure AI User** בפרויקט | החשבון והפרויקט בפורטל Azure |
| בדיקות מקומיות בלבד (ללא פריסה) | **Azure AI User** בפרויקט | הפרויקט בפורטל Azure |

> **נקודה חשובה:** תפקידי Azure `Owner` ו- `Contributor` מכסים רק הרשאות *ניהול* של (פעולות ARM). נדרש לכם [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (או תפקיד בעל הרשאות גבוהות יותר) עבור *פעולות נתונים* כגון `agents/write` הנדרשות ליצירה ולפריסה של סוכנים.

## התחברות לפרויקט Foundry או יצירת פרויקט

![הפקודות של Foundry Toolkit בלוח הפקודות של VS Code](../../../../../translated_images/he/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. לחצו על `Ctrl+Shift+P` → הקלידו **Foundry Toolkit: Create Project** → בחרו בו.
2. בחרו את **מינוי Azure** שלכם מהרשימה הנפתחת.
3. בחרו או צרו **קבוצת משאבים** (לדוגמה, `rg-hosted-agents-workshop`).
4. בחרו **אזור** שתומך בסוכנים מתארחים: `East US`, `West US 2`, או `Sweden Central`. ראו [זמינות האזורים](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. הזינו שם לפרויקט (לדוגמה, `workshop-agents`).
6. המתינו 2–5 דקות להקצאת המשאבים. הודעת התקדמות תופיע ב-VS Code.
7. בסיום, הפרויקט יופיע בסרגל הצד של **Foundry Toolkit** תחת **My Resources**.

![סרגל הצד של Foundry Toolkit מציג את הפרויקט תחת My Resources, עם הצמתים Models ו-Agents שלו](../../../../../translated_images/he/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## פריסת מודל והקצאת RBAC

הסוכן המתארח שלכם זקוק למודל AI כדי ליצור תשובות.

#### מטריצת בחירת מודל
בהתאם לצרכים שלכם, תוכלו לבחור מבין רמות מודל שונות:

| מודל | מתאים במיוחד ל- | עלות | הערות |
|-------|----------|------|-------|
| `gpt-4.1` | תשובות איכותיות ומדויקות | גבוהה יותר | התוצאות הטובות ביותר, מומלץ לבדיקה סופית |
| `gpt-4.1-mini/gpt-5-mini` | איטרציות מהירות יותר ובעלות נמוכה יותר | נמוכה יותר | מתאים לפיתוח בסדנה ולבדיקות מהירות |
| `gpt-4.1-nano` | משימות קלות | הנמוכה ביותר | החסכוני ביותר, אך התשובות פשוטות יותר |

1. לחצו על `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (או לחצו על **Model Catalog** בסרגל הצד תחת **Developer Tools** → **Discover**).
2. חפשו **gpt-4.1** בקטלוג.
3. אתרו את **OpenAI GPT-4.1-mini** (או את `gpt-5-mini` לאיכות טובה יותר) ולחצו על **Deploy**.

![קטלוג המודלים מציג מודלים מסוג gpt-4.1 הזמינים לפריסה ב-Microsoft Foundry](../../../../../translated_images/he/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. בהגדרות הפריסה:
   - **שם הפריסה:** השאירו את ברירת המחדל או הזינו שם מותאם אישית. **זכרו את השם הזה.**
   - **יעד:** בחרו **Deploy to Foundry Toolkit** → בחרו את הפרויקט שלכם.
5. לחצו על **Deploy** והמתינו 1–3 דקות.

> **המלצה:** השתמשו ב- `gpt-4.1-mini/gpt-5-mini` לסדנה — הוא מהיר, משתלם ומפיק תוצאות טובות.

### רשמו את הערכים שלכם

לאחר הפריסה, רשמו את שני הערכים האלה (תצטרכו אותם במודול 03):

| ערך | היכן למצוא אותו |
|-------|-----------------|
| **נקודת הקצה של הפרויקט** | לחצו על הפרויקט בסרגל הצד → בתצוגת הפרטים תופיע כתובת ה-URL (לדוגמה, `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **שם פריסת המודל** | הרחיבו את הפרויקט → **Models** → השם שמופיע לצד המודל שפרסתם (לדוגמה, `gpt-4.1-mini/gpt-5-mini`) |

### הקצאת תפקיד RBAC

> ⚠️ **זהו השלב שהכי קל לפספס.** ללא התפקיד הנכון, הפריסה במודול 05 תיכשל.

#### איזה תפקיד דרוש לי?
בהתאם לתרחיש שלכם, נדרשים צירופי התפקידים הבאים:

| תרחיש | תפקידים נדרשים | היכן להקצות אותם |
|----------|---------------|----------------------|
| יצירת פרויקט Foundry חדש | **Azure AI Owner** במשאב Foundry | משאב Foundry בפורטל Azure |
| פריסה בפרויקט קיים (משאבים חדשים) | **Azure AI Owner** + **Contributor** במינוי | המינוי ומשאב Foundry |
| פריסה בפרויקט שהוגדר במלואו | **Reader** בחשבון ו- **Azure AI User** בפרויקט | החשבון והפרויקט בפורטל Azure |

**נקודה חשובה:** תפקידי Azure `Owner` ו- `Contributor` מכסים רק הרשאות *ניהול* . נדרש לכם **Azure AI User** (או תפקיד בעל הרשאות גבוהות יותר) עבור *פעולות נתונים* כגון `agents/write` הנדרשות ליצירה ולפריסה של סוכנים.

1. פתחו את [portal.azure.com](https://portal.azure.com).
2. חפשו את **שם פרויקט Foundry** → לחצו על התוצאה מהסוג **"Foundry Toolkit project"** (ולא על חשבון האב).
3. לחצו על **Access control (IAM)** בתפריט הניווט השמאלי.
4. לחצו על **+ Add** → **Add role assignment**.
5. **הכרטיסייה Role:** חפשו את **Azure AI User**, בחרו אותו ולחצו על **Next**.
6. **הכרטיסייה Members:** בחרו **User, group, or service principal** → לחצו על **+ Select members** → אתרו ובחרו את עצמכם → לחצו על **Select**.
7. לחצו על **Review + assign** → **Review + assign** שוב.
8. **המתינו 1–2 דקות** להפצת השינוי.

> **למה נדרש התפקיד הזה?** תפקידי Azure `Owner`/`Contributor` מעניקים הרשאות ניהול בלבד. התפקיד **Azure AI User** מעניק את הרשאת `agents/write` פעולת הנתונים הנדרשת ליצירה ולפריסה של סוכנים. ראו את [תיעוד RBAC של Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![דף Access Control IAM בפורטל Azure מציג הקצאת תפקיד Azure AI User](../../../../../translated_images/he/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ מסלול B — מקומי / רובד חינמי (אין צורך במינוי Azure)</strong></summary>

### Foundry Local

Foundry Local מאפשר להריץ מודלים של AI במחשב שלכם — ללא צורך בחשבון ענן. ניתן לגשת למודלים של Foundry Local באמצעות Foundry Toolkit דרך קטלוג המודלים, כך:

1. עברו להרחבה Foundry Toolkit.
2. בניווט של Foundry Toolkit עברו אל **Developer Tools** > ובחרו ב- **Model Catalog**
3. בחלון החדש, בחרו ב- **local** בסרגל הניווט. 
4. גללו מטה אל **Phi 4 Mini,** ולחצו על **כפתור ההוספה** תופיע הודעה קופצת המציינת שהמודל נמצא בתהליך הורדה.
5. לאחר הורדת המודל, תוכלו להמשיך לשלב הבא.

</details>

### ✅ נקודת בדיקה


- [ ] `Ctrl+Shift+P` → ב-"Foundry Toolkit" מוצגות פקודות זמינות
- [ ] ההרחבה Foundry Toolkit מותקנת וסרגל הצד נטען ללא שגיאות
- [ ] VS Code נפתח ופועל כראוי
- [ ] `python --version` מציג גרסה 3.12 ומעלה
- [ ] הסמל של Foundry Toolkit מופיע בסרגל הפעילות של VS Code
- [ ] **מסלול A:** `az login` הצליח, והמינוי במצב Active
- [ ] **מסלול B:** Foundry Local פועל (`foundry local status`)
- [ ] **מסלול A:** פרויקט Foundry מופיע בסרגל הצד, המודל נפרס, והתפקיד Azure AI User הוקצה
- [ ] **מסלול B:** Foundry Local פועל עם מודל
- [ ] רשמתם את **נקודת הקצה** ואת **שם פריסת המודל**



**הקודם:** [00 - דרישות מוקדמות](00-prerequisites.md) · **הבא:** [02 - יצירת סוכן מתארח →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**כתב ויתור**:
מסמך זה תורגם באמצעות שירות תרגום אוטומטי [Co-op Translator](https://github.com/Azure/co-op-translator). למרות שאנו שואפים לדיוק, יש לקחת בחשבון שתרגומים אוטומטיים עלולים להכיל שגיאות או אי-דיוקים. יש להחשיב את המסמך המקורי בשפתו הטבעית כמקור הסמכות. למידע קריטי מומלץ להשתמש בתרגום מקצועי על ידי מתרגם אדם. אנו לא אחראים לכל אי-הבנה או פירוש שגוי הנובע מהשימוש בתרגום זה.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->