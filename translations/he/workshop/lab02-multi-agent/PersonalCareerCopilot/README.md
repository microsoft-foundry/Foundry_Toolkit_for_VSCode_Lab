# PersonalCareerCopilot - מעריך התאמת קורות חיים למשרה

אפליקציית רב-סוכנים בכורת עבודה שמעריכה עד כמה קורות חיים מתאימים לתיאור משרה, ואז יוצרת מפת דרכים אישית ללמידה לסגירת הפערים.

---

## סוכנים

| סוכן | תפקיד | כלים |
|-------|------|-------|
| **ResumeParser** | מחלץ מיומנויות, ניסיון, הסמכות מסודרות מטקסט קורות חיים | - |
| **JobDescriptionAgent** | מחלץ מיומנויות דרושות/מועדפות, ניסיון, הסמכות מתיאור משרה | - |
| **MatchingAgent** | משווה פרופיל לדרישות → ציון התאמה (0-100) + מיומנויות תואמות/חסרות | - |
| **GapAnalyzer** | בונה מפת דרכים אישית ללמידה עם משאבי Microsoft Learn | `search_microsoft_learn_for_plan` (MCP) |

## תהליך עבודה

```mermaid
flowchart LR
    UserInput["User Input: Resume + Job Description"] --> ResumeParser
    ResumeParser -- "parsed resume + JD relay" --> JobDescriptionAgent
    JobDescriptionAgent -- "JD requirements + resume relay" --> MatchingAgent
    MatchingAgent -- "fit report + gaps" --> GapAnalyzerMCP["Gap Analyzer +\nMicrosoft Learn MCP"]
    GapAnalyzerMCP --> FinalOutput["Final Output:\nFit Score + Roadmap"]
```

---

## התחלה מהירה

### 1. הגדרת סביבה

תיקיית העבודה הזו היא המימוש ההתייחסותי עבור תבנית התהליך של מעבדת 02. הקובץ `main.py` משתמש בבלוקים קיימים של השאילתות בנוסף ל-`WorkflowBuilder` לקישור ארבעת הסוכנים יחד.

```powershell
cd workshop\lab02-multi-agent\PersonalCareerCopilot
python -m venv .venv
.\.venv\Scripts\Activate.ps1          # Windows PowerShell
# source .venv/bin/activate            # macOS / Linux
pip install -r requirements.txt
```

### 2. קביעת האישורים

צור קובץ `.env` בתיקייה זו:

```powershell
copy .env .env.bak 2>$null; echo $null > .env
```

ערוך את `.env`:

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

| ערך | היכן למצוא |
|-------|------------------|
| `FOUNDRY_PROJECT_ENDPOINT` | סרגל צד Foundry Toolkit → לחיצה ימנית על הפרויקט שלך → **העתק נקודת קצה פרויקט** |
| `AZURE_AI_MODEL_DEPLOYMENT_NAME` | סרגל צד Foundry → הרחבת הפרויקט → **דגמים + נקודות קצה** → שם הפריסה |

### 3. הרצה מקומית

```powershell
python -m debugpy --listen 127.0.0.1:5679 main.py --port 8088
```

או השתמש במשימת VS Code: `Ctrl+Shift+P` → **משימות: הרצת משימה** → **הפעל שרת סוכן HTTP**.

לניפוי שגיאות ב-F5, השתמש ב-**Debug Local Agent HTTP Server**.

### 4. בדיקה עם Agent Inspector

פתח את Agent Inspector: `Ctrl+Shift+P` → **Foundry Toolkit: פתח Agent Inspector**.

הדבק את הפקודה הזו לבדיקה:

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

**צפוי:** ציון התאמה (0-100), מיומנויות תואמות/חסרות, ומפת דרכים אישית ללמידה עם כתובות Microsoft Learn.

### 5. פריסה ל-Foundry

`Ctrl+Shift+P` → **Foundry Toolkit: פרוס סוכן מאוחסן** → בחר את הפרויקט שלך → אשר.

---

## מבנה הפרויקט

```
PersonalCareerCopilot/
├── .env                ← Your credentials (git-ignored)
├── agent.yaml          ← Hosted agent definition (name, resources, env vars)
├── Dockerfile          ← Container image for Foundry deployment
├── main.py             ← 4-agent workflow (instructions, MCP tool, WorkflowBuilder)
└── requirements.txt    ← Python dependencies
```

## קבצים עיקריים

### `agent.yaml`

מגדיר את הסוכן המאוחסן לשירות סוכני Foundry:
- `kind: hosted` - פועל כמכולה מנוהלת
- `protocols` - פרוטוקול `responses` עם `version: 2.0.0`, חושף את נקודת הקצה HTTP של `/responses`
- `environment_variables` - `AZURE_AI_MODEL_DEPLOYMENT_NAME` מוגדר כאן; `FOUNDRY_PROJECT_ENDPOINT` מוזרק אוטומטית בזמן הפריסה

### `main.py`

מכיל:
- **הוראות לסוכן** - ארבעה קבועים `*_INSTRUCTIONS`, אחד לכל סוכן
- **כלי MCP** - `search_microsoft_learn_for_plan()` קורא ל-`https://learn.microsoft.com/api/mcp` דרך HTTP זרם
- **יצירת סוכן** - ארבעה מופעי `Agent()` + `AgentExecutor()` שמשתפים מופע אחד של `FoundryChatClient`
- **גרף תהליך העבודה** - `WorkflowBuilder` מחבר סוכנים כקו צינור רציף: ResumeParser → JD Agent → MatchingAgent → GapAnalyzer
- **אתחול שרת** - `ResponsesHostServer` רץ על פורט 8088

### `requirements.txt`

| חבילה | מטרה |
|---------|----------|
| `agent-framework-foundry` | ליבת ריצה: `Agent`, `AgentExecutor`, `WorkflowBuilder`, `@tool`, `FoundryChatClient` |
| `agent-framework-foundry-hosting` | אינטגרציה לאירוח Foundry + `ResponsesHostServer` |
| `mcp<2,>=1.24.0` | לקוח MCP עבור GapAnalyzer (`streamable_http_client`) |
| `debugpy` | ניפוי שגיאות בפייתון (F5 ב-VS Code) |

---

## פתרון בעיות

| בעיה | תיקון |
|-------|-----|
| `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` או `KeyError: 'AZURE_AI_MODEL_DEPLOYMENT_NAME'` | צור `.env` עם שני `FOUNDRY_PROJECT_ENDPOINT` ו-`AZURE_AI_MODEL_DEPLOYMENT_NAME` מוגדרים |
| `ModuleNotFoundError: No module named 'agent_framework'` | הפעל את ה-venv והרץ את `pip install -r requirements.txt` |
| אין כתובות Microsoft Learn בתוצר | בדוק את חיבור האינטרנט ל-`https://learn.microsoft.com/api/mcp` |
| יש רק כרטיס פער אחד (מקוצר) | ודא ש-`GAP_ANALYZER_INSTRUCTIONS` כולל את בלוק `CRITICAL:` |
| פורט 8088 בשימוש | עצור שרתים אחרים: `netstat -ano \| findstr :8088` |

לפרטי פתרון בעיות, ראה [מודול 8 - פתרון בעיות](../docs/08-troubleshooting.md).

---

**מדריך מלא:** [מסמכי מעבדה 02](../docs/README.md) · **חזרה אל:** [README של מעבדה 02](../README.md) · [דף הבית של הסדנה](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**כתב ויתור**:
מסמך זה תורגם באמצעות שירות תרגום אוטומטי [Co-op Translator](https://github.com/Azure/co-op-translator). למרות שאנו שואפים לדיוק, יש לקחת בחשבון שתרגומים אוטומטיים עלולים להכיל שגיאות או אי-דיוקים. יש להחשיב את המסמך המקורי בשפתו הטבעית כמקור הסמכות. למידע קריטי מומלץ להשתמש בתרגום מקצועי על ידי מתרגם אדם. אנו לא אחראים לכל אי-הבנה או פירוש שגוי הנובע מהשימוש בתרגום זה.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->