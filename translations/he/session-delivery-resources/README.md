# איך להעביר את המפגש הזה

תודה על העברת המפגש הזה!

לפני העברת הסדנה, נא:

1. לקרוא את המסמך הזה ואת כל המשאבים המצורפים במלואם.
2. לצפות בהקלטת ההעברה של המפגש ובסקירה המלאה של הסדנה.
3. לעבור בעצמך על שתי המעבדות השונות לפחות **פעם אחת** לפני האירוע.
4. לאמת את פרויקט Microsoft Foundry שלך, פריסות המודל, והמכסות.
5. לפנות למתחזק במקרה שמשהו לא ברור.

---

## תקציר הקובץ

| משאב                      | קישור                                                                             | תיאור                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| מצגת הסדנה           | [Workshop Deck](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | שקופיות מצגת עבור הסדנה עם הערות המציגים וסרטוני דמו משובצים                            |
| הקלטת העברת המפגש    | _תינתן על ידי המתחזק_                                               | הקדמה לסדנה והקלטת סריקת השקופיות                                                   |
| הקלטת סוף-לסוף של הסדנה | _תינתן על ידי המתחזק_                                               | הקלטת סוף-לסוף של שתי המעבדות מנקודת מבט של לומד                                     |
| תיעוד הסדנה        | [Repository](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | רפקוזיטורי מקור, קבצי README של המעבדות, מודולים שלב אחר שלב                        |
| מעבדה 01 - סוכן יחיד         | [Lab 01](../workshop/lab01-single-agent/README.md)                               | מעבדה מעשית: בנייה, בדיקה ופריסה של סוכן *Explain Like I'm an Executive* מתארח       |
| מעבדה 02 - תהליך רב-סוכנים | [Lab 02](../workshop/lab02-multi-agent/README.md)                                | מעבדה מעשית: בניית תהליך *Resume to Job Fit Evaluator* עם 4 סוכנים                    |
| דמו 1: סוכן מנהלי             | [Lab01 agent](../../../workshop/lab01-single-agent/agent)                                              | דמו למעבדה 01: לתרגם סלנג טכני לסיכום מנהלי                                         |
| דמו 2: Resume to Job Fit Evaluator | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | דמו למעבדה 02: תהליך של 4 סוכנים שמדרג התאמת קורות חיים למשרה ומפיק המלצות          |

> **הערה למדריכים:** מצגת וקישורי וידאו יתווספו ברגע שההקלטות יפורסמו. עד אז, פנו למתחזק (ראו [Contacts](#contacts)) לקבלת הנכסים העדכניים.

---

## להתחלה

סדנה זו מלמדת מפתחים כיצד לבנות, לבדוק ולפרוס סוכנים מבוססי AI ל**Microsoft Foundry Agent Service** כסוכנים מתארחים ישירות מ- VS Code, באמצעות התוסף **Microsoft Foundry Toolkit**.

הסדנה מחולקת למספר חלקים הכוללים שקופיות, **2 דמואים חיים**, ו- **2 מעבדות מעשיות**.

### זמנים

#### העברה מלאה (כ-2 שעות)

| זמן            | תיאור                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | מבוא: סוכנים מתארחים, Foundry Agent Service, והכלי                        |
| 10:00 - 20:00   | דמו: סוכן מנהלי סוף-לסוף                                             |
| 20:00 - 60:00   | מעבדה 01 - סוכן יחיד (בניין, בדיקה מקומית, פריסה, שטח ניסוי)         |
| 60:00 - 110:00  | מעבדה 02 - תהליך רב-סוכנים (Resume to Job Fit Evaluator)           |
| 110:00 - 120:00 | סיכום, שאלות ותשובות, ומשאבים ללמידה מתקדמת                        |

#### העברה קצרה (כ-75 דקות)

| זמן          | תיאור                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | מבוא וסקירה כללית                                      |
| 10:00 - 20:00 | דמו: סוכן מנהלי                                        |
| 20:00 - 70:00 | רק מעבדה 01 (הכוונת משתתפים למעבדה 02 כעבודה עצמאית)    |
| 70:00 - 75:00 | סיכום ושאלות ותשובות                                  |

### הכנה

| משאב                       | קישור                                                                                          | תיאור                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| תיעוד הסדנה         | [Repository](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | תיעוד הסדנה ומקור                           |
| הוראות מעבדה 01            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | מעבדה מעשית: סוכן יחיד מתארח              |
| הוראות מעבדה 02            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | מעבדה מעשית: תהליך רב-סוכנים               |
| רשימת דרישות מוקדמות        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | כלים, חשבונות, וגישה ל-Azure דרושים        |
| התחלת עבודה מהירה עם סוכנים מתארחים (azd) | [Learn](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | התחלה רשמית לפריסת סוכן מתארח עם `azd` |
| זמינות אזורים לסוכנים מתארחים | [Learn](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | אזורים נתמכים לסוכנים מתארחים (בגרסת תצוגה מוקדמת)     |

### דרישות מוקדמות למדריכים

לפני ההעברה, וודא שיש לך:

- **מנוי Azure** עם הרשאות ליצירת משאבים (בעלים או שותף בקבוצת משאבים).
- גישה ל- **Microsoft Foundry project** ב[אזור התומך בסוכנים מתארחים](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- מכסת שימוש ל- **gpt-4.1** (או **gpt-4.1-mini**) בפרויקט Foundry שלך.
- הכלים הבאים מותקנים:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [תוסף Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (אופציונלי)
  - פייתון 3.12 או יותר חדש

הפעל את [התחלת העבודה המהירה עם סוכנים מתארחים ב-`azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) לפחות פעם אחת לפני ההעברה כדי שיהיה לך פרויקט Foundry ידוע, פריסת מודל, ורישום Azure Container Registry מוכר במקרה של תקלה של לומד.

---

## סריקת השקופיות

המצגת מתארת את אותו זרם כמו המעבדות. נקודות שיחה מוצעות לכל חלק:

| חלק                     | מסר מרכזי                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| כותרת וסדר יום            | להגדיר את הסדנה כ-*VS Code ל-Foundry* ללא צורך במעבר פורטל.                                              |
| למה סוכנים מתארחים?          | סביבה מנוהלת, פריסה מבוססת ACR, API תואם OpenAI `/responses`, הממוקד לפרויקטים ב-Foundry.            |
| דיאגרמת ארכיטקטורה        | סקור את [ארכיטקטורת ה-README](../README.md#architecture): מסגרת, Inspector, ACR, Agent Service.             |
| מבנה סוכן מתארח   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` - מה כל קובץ עושה.                              |
| דמו חי: סוכן מנהלי  | לעבור ל- VS Code ולהריץ את דמו [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) סוף-לסוף (ראו [דמו 1](#demo-1-executive-agent)). |
| דמו חי: Resume to Job Fit Evaluator | לעבור ל- VS Code ולהריץ את דמו [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) ל-4 סוכנים (ראו [דמו 2](#demo-2-resume-to-job-fit-evaluator)). |
| סקירת מעבדה 01                | להעביר ללומדים. להפנות ל-[`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| דפוסים של רב-סוכנים        | רציף לעומת מקבילי לעומת handoff - תצוגה מקדימה לפני תחילת מעבדה 02.                   |
| סקירת מעבדה 02                | להעביר ללומדים. להפנות ל-[`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| סיכום ומשאבים       | קישורים ללמידה מתקדמת מתוך חלק [Additional resources](#additional-resources).                      |

---

## דמואים

שני דמואים חיים נכללים בהעברה. יש להקדיש 10 דקות לכל אחד.

| דמו | מעבדה | קבצים | מה להראות |
|------|-----|-------|--------------|
| סוכן מנהלי | מעבדה 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | סוכן מתארח יחיד; לתרגם סלנג טכני לסיכום מנהלי |
| Resume to Job Fit Evaluator | מעבדה 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | תיאום של 4 סוכנים; דירוג התאמת קורות חיים למשרה ויצירת המלצה |

### דמו 1: סוכן מנהלי

סוכן עצמאי ב- [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). יש להשתמש בזה כדמו של 10 דקות לפני מעבדה 01.

1. פתח את [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) ועבור על הגדרת הסוכן (הנחיית המערכת, מודל, מסגרת עבודה).
2. לחץ על `F5` לפתוח את **Agent Inspector** במחשב המקומי.
3. הדבק את ההנחיה לדוגמה מתוך [README](../README.md#see-it-in-action) והראה את התגובה לסיכום המנהלי.
4. הצג את [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) ואת [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) להסביר את הארטיפקטים של הפריסה.
5. הדגם את תהליך הפריסה (Docker build, דחיפה ל-ACR, יצירת סוכן מתארח) מבלי לחכות לסיום.

### דמו 2: Resume to Job Fit Evaluator

תהליך של 4 סוכנים ב- [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). יש להשתמש בזה כדמו של 10 דקות לפני מעבדה 02.

1. פתח את [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) והראה כיצד ארבעת הסוכנים מחוברים ברצף בתהליך.
2. לחץ על `F5` לפתוח את **Agent Inspector** עבור תהליך רב-סוכנים.
3. הדבק תיאור תפקיד קצר וקורות חיים לדוגמה בשיחת ה-Inspector.
4. סקור את צינור 4 הסוכנים: מנתח קורות חיים, מחלץ דרישות תפקיד, מדורג התאמה, וכותב המלצות.
5. הצבע כיצד התוצר של כל תת-סוכן הופך להקשר של הסוכן הבא, תוך הדגשת דפוס העברת המשימה.
6. הצג את [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) כדי להשוות לסוכן יחיד כפי שבדמו 1.

---

## טיפים להעברה

- **קבע ציפיות מוקדם.** סוכנים מתארחים נמצאים בגרסת תצוגה מוקדמת - תדגיש מגבלות אזור ומכסה מראש כדי למנוע הפתעות באמצע המעבדה.
- **הרץ קודם את משימת הדרישות המוקדמות.** כל אחת מהמעבדות כוללת משימת `Validate prerequisites` ל-VS Code - יש להפעיל אותה לפני כתיבת קוד.
- **השאר את Agent Inspector פתוח ונראה לעין.** רוב רגעי ה"אאה" מתרחשים כאשר הלומדים רואים את סיבוב `/responses` המקומי מתרחש.
- **הכנס פרויקט גיבוי.** אם לפרויקט Foundry של לומד נגמרת המכסה, שתף איתו פרויקט מוכן לשלב הפריסה כדי לא לחסום את הכיתה.
- **זוג משתתפים.** מעבדה 02 (רב-סוכנים) הרבה יותר קלה כאשר הלומדים יכולים לדבר על התהליך עם שותף.
- **השתמש במודולים של התיעוד כנקודות עצירה.** תיקיית `docs/` בכל מעבדה מחולקת למודולים ממוספרים - משתמש בהם כנקודות הפסקה טבעיות.
- **משוך מראש את תמונת Docker הבסיסית** במחשבי המעבדה המשותפים כדי להימנע ממגבלות קצב ברישום.

---

## פתרון בעיות בזמן ההעברה

| סימפטום                                      | הדבר הראשון שיש לנסות                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector אינו מתחבר               | ודא שפורט `8088` פנוי ושהמשימה `Run Agent HTTP Server` פועלת.               |
| הדיבג נכשל בהתחברות                     | בדוק שפורט `5679` פנוי; הפעל מחדש את VS Code אם `debugpy` כבר תפוס.                |
| `azd up` נכשל עם שגיאת אימות               | הרץ את `az login` ו-`azd auth login`, וודא שהחוכר הנכון נבחר.                              |
| הפריסה תקועה בדחיפת ACR                 | בדוק ש-Docker Desktop פועל ושהמשתמש מחזיק ב-`AcrPush` ברישום.                              |
| המודל מחזיר 404 / deployment-not-found     | שם ההפריסה במודל ב-`agent.yaml` חייב להתאים לפריסה בפרויקט Foundry.              |
| סוכן מתארח תקוע ב-`Provisioning`         | בדוק שהאזור בפרויקט [תומך בסוכנים מתארחים](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) ושיש מכסה זמינה. |
| Playground מחזיר 401                       | אמת מחדש את תוסף Foundry מתוך סרגל הפעילות של VS Code.                                     |

עבור הדרכה מעמיקה יותר, כל מעבדה כוללת מסמך `08-troubleshooting.md` משלה - הפנה אליהם את הלומדים:

- מעבדה 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- מעבדה 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## התאמת המפגש הזה

אתם מוזמנים להתאים את הסדנה לקהל שלכם. וריאציות נפוצות:

- **קהל Backend:** להקדיש יותר זמן ל-`agent.yaml`, Docker, ו-ACR; לקצר את דמו השטח הניסיוני.
- **קהל מפתחים אזרחיים:** להישאר ב-UI של תוסף Foundry עבור scaffold; להפחית את שלבי CLI.
- **שיעור של 60 דקות במסלול יחיד:** להעביר רק מבוא, דמו, ומעבדה 01.
- **פורמט רק לסדנה (ללא שקפים):** פתח את שני ה-READMEs של המעבדות והשתמש בהם כסקריפט הראשי.

אם אתה מאריך את המעבדות, אנא תתרום את השינויים בחזרה דרך PR כדי שמאמנים אחרים יוכלו להפיק תועלת.

---

## משאבים נוספים

- [תיעוד Microsoft Foundry](https://learn.microsoft.com/azure/ai-foundry/)
- [סקירה כללית של סוכנים מתארחים](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [התחלה מהירה: פרוס את הסוכן המתארח הראשון שלך (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [פריסת סוכן מתארח (כיצד לעשות)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit עבור VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## אנשי קשר

אם יש לך שאלות לגבי העברת המפגש הזה, אנא פתח נושא ב-[מאגר הסדנה](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) וסמן את האחראי.

| תפקיד               | שם            | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| אחראי / איש קשר     | Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**כתב ויתור**:
מסמך זה תורגם באמצעות שירות תרגום אוטומטי [Co-op Translator](https://github.com/Azure/co-op-translator). למרות שאנו שואפים לדיוק, יש לקחת בחשבון שתרגומים אוטומטיים עלולים להכיל שגיאות או אי-דיוקים. יש להחשיב את המסמך המקורי בשפתו הטבעית כמקור הסמכות. למידע קריטי מומלץ להשתמש בתרגום מקצועי על ידי מתרגם אדם. אנו לא אחראים לכל אי-הבנה או פירוש שגוי הנובע מהשימוש בתרגום זה.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->