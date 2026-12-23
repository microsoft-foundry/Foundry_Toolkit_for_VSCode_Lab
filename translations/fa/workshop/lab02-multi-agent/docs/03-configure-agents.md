# ماژول ۳ - پیکربندی دستورالعمل‌ها، محیط و نصب وابستگی‌ها

⏱️ ~۱۵ دقیقه

در این ماژول، اسکلت اولیهٔ ایجادشده را به **جریان‌کار چندعاملیِ خود** تبدیل می‌کنید؛ با تنظیم متغیرهای محیطی، نوشتن دستورالعمل‌های عامل‌ها، افزودن ابزار MCP، متصل‌کردن گراف جریان‌کار و نصب وابستگی‌ها.

> **مرجع:** کد کامل و آمادهٔ اجرا در [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py)قرار دارد. هنگام ساخت گراف جریان‌کار و بلوک‌های پرامپت خود، از آن به‌عنوان مرجع استفاده کنید.

---

## نحوهٔ همکاری چهار عامل با یکدیگر

```mermaid
sequenceDiagram
    participant User
    participant Server as ResponsesHostServer
    participant RP as ResumeParser
    participant JD as JobDescriptionAgent
    participant MA as MatchingAgent
    participant GA as GapAnalyzer

    User->>Server: POST /responses
    Server->>RP: Forward input
    RP-->>JD: Parsed resume and JD relay
    JD-->>MA: JD requirements and resume relay
    MA-->>GA: Fit report and gaps
    GA->>GA: search_microsoft_learn_for_plan()
    GA-->>Server: Learning roadmap
    Server-->>User: Fit score + roadmap
```

---

## گام ۱: پیکربندی متغیرهای محیطی

1. فایل **`.env`** را در ریشهٔ پروژه‌تان باز کنید (که جادوگر ساخت پروژه ایجاد کرده است).
2. جای‌نگهدارها را با مقادیر واقعی خود از آزمایشگاه ۰۱ جایگزین کنید.

<details open>
<summary><strong>🅰️ مسیر A - اشتراک Foundry</strong></summary>

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

> **مقادیر را از کجا پیدا کنید:** به [آزمایشگاه ۰۱، ماژول ۱](../../lab01-single-agent/docs/01-setup.md#deploy-a-model--assign-rbac).

</details>

<details open>
<summary><strong>🅱️ مسیر B - Foundry Local</strong></summary>

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> تمام استنتاج‌ها روی دستگاه شما اجرا می‌شوند و هیچ داده‌ای از دستگاه خارج نمی‌شود. اجرا کنید `foundry model list` تا نام مستعار دقیق مدل را تأیید کنید. تنها درخواست خروجی، فراخوانی ابزار MCP به `https://learn.microsoft.com/api/mcp`.

> **مقادیر را از کجا پیدا کنید:** به [آزمایشگاه ۰۱، ماژول ۱ - مسیر محلی](../../lab01-single-agent/docs/01-setup.md#step-2-set-up-based-on-your-access).

</details>

> **امنیت:** هرگز `.env` را در سیستم کنترل نسخه ثبت نکنید. این فایل باید از قبل در `.gitignore`.

---

## گام ۲: نوشتن دستورالعمل‌های عامل‌ها

دستورالعمل‌ها نقش، قالب خروجی و قوانین هر عامل را مشخص می‌کنند. باز کنید `main.py` و تعریف کنید (یا جایگزین کنید) چهار ثابت دستورالعمل را؛ رشته‌های کامل در [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### 2.1 `RESUME_PARSER_INSTRUCTIONS`
رزومه را به یک نمایهٔ ساختاریافته از نامزد تبدیل می‌کند **و** شرح شغل را عیناً در `[JOB DESCRIPTION PASS-THROUGH]`کپی می‌کند. هر دو بخشِ برچسب‌گذاری‌شده باید در خروجی وجود داشته باشند.

> **چرا متن را بدون تغییر منتقل می‌کنیم؟?** با `context_mode="last_agent"`، ResumeParser تنها **عامل** است که پیام اصلی کاربر را می‌بیند. اگر شرح شغل را منتقل نکند، عامل‌های بعدی هرگز آن را نمی‌بینند.

### 2.2 `JOB_DESCRIPTION_INSTRUCTIONS`
می‌خواند `[PARSED RESUME]` و `[JOB DESCRIPTION PASS-THROUGH]` از خروجی ResumeParser. خروجی شامل `[JD REQUIREMENTS]` (الزامات ساختاریافته) و `[PARSED RESUME PASS-THROUGH]` (رونوشت عین‌به‌عین رزومه برای MatchingAgent است).

### 2.3 `MATCHING_AGENT_INSTRUCTIONS`
می‌خواند `[JD REQUIREMENTS]` و `[PARSED RESUME PASS-THROUGH]`. گزارشی از میزان تناسب همراه با امتیاز تولید می‌کند (0–100) که شامل محاسبات جزئی، مهارت‌های منطبق، مهارت‌های فاقد انطباق و هم‌راستایی تجربه است.

### 2.4 `GAP_ANALYZER_INSTRUCTIONS`
گزارش میزان تناسب را می‌خواند. برای **هر** مهارتِ فاقد انطباق، فراخوانی می‌کند `search_microsoft_learn_for_plan` تا منابع Microsoft Learn را دریافت کند. برای هر مهارت، یک کارت شکافِ مفصل به‌علاوهٔ نقشه‌راه یادگیریِ هفته‌به‌هفته تولید می‌کند.

---

## گام ۳: افزودن ابزار MCP

GapAnalyzer فراخوانی می‌کند [سرور MCP مربوط به Microsoft Learn را](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol) تا برای هر شکاف مهارتی، منابع یادگیری واقعی دریافت کند. تابع کامل `search_microsoft_learn_for_plan` در [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

هنگام ساخت عامل، ابزار را در GapAnalyzer ثبت کنید:

```python
gap_analyzer = Agent(
    client=client,
    instructions=GAP_ANALYZER_INSTRUCTIONS,
    name="GapAnalyzer",
    tools=[search_microsoft_learn_for_plan],
)
```

> برای [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) گراف کامل همراه با `WorkflowBuilder` به `FoundryChatClient`, `AgentExecutor`و همهٔ فراخوانی‌های `add_edge()` مراجعه کنید.

---

## گام ۴: ایجاد محیط مجازی و نصب وابستگی‌ها

> ⚠️ **از این گام صرف‌نظر نکنید.** اگر وابستگی‌ها نصب نشده باشند، اشکال‌زدایی با F5 ناموفق خواهد بود.

### ۴.۱ ایجاد محیط مجازی

```powershell
python -m venv .venv
```

### ۴.۲ فعال‌سازی آن

| سیستم‌عامل | دستور |
|----|---------|
| **ویندوز (PowerShell)** | `.\.venv\Scripts\Activate.ps1` |
| **ویندوز (CMD)** | `.venv\Scripts\activate.bat` |
| **macOS / Linux** | `source .venv/bin/activate` |

باید `(.venv)` را در اعلان ترمینال خود ببینید.

### ۴.۳ نصب وابستگی‌ها

```powershell
pip install -r requirements.txt
```

### ۴.۴ تأیید

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

مورد انتظار: `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`، و `debugpy` در فهرست هستند.

---

## گام ۵: تأیید احراز هویت

<details open>
<summary><strong>🅰️ مسیر A - اعتبارنامهٔ Azure</strong></summary>

```powershell
az account show --query "{name:name, id:id}" --output table
```

اگر این کار ناموفق بود، اجرا کنید [`az login`](https://learn.microsoft.com/cli/azure/authenticate-azure-cli-interactively).

هر چهار عامل از یک `FoundryChatClient` و یک `DefaultAzureCredential`مشترک استفاده می‌کنند. اگر احراز هویت برای یکی کار کند، برای همه کار می‌کند.

</details>

<details open>
<summary><strong>🅱️ مسیر B - Foundry Local</strong></summary>

برای آزمایش محلی نیازی به احراز هویت نیست.

</details>

---

### ✅ نقطهٔ بررسی

> تا زمانی که موارد زیر برقرار نشده‌اند، **ادامه** ندهید و به ماژول ۰۴ نروید: **(1)** `(.venv)` در پرامپت شما قابل مشاهده باشد و **(2)** `pip install -r requirements.txt` با موفقیت انجام شده باشد.

- [ ] `.env` دارای نقطهٔ پایانی معتبر و نام استقرار مدل باشد (و جای‌نگهدار نباشند)
- [ ] همهٔ ۴ ثابت دستورالعمل عامل در `main.py` (برای ResumeParser، JD Agent، MatchingAgent و GapAnalyzer)
- [ ] `search_microsoft_learn_for_plan` ابزار MCP تعریف و در GapAnalyzer ثبت شده باشد
- [ ] `FoundryChatClient` + 4 `Agent` + 4 `AgentExecutor` اشیاء در `main()`
- [ ] `WorkflowBuilder` گراف ترتیبی درست را با هر ۳ فراخوانی `add_edge()` ایجاد کند
- [ ] محیط مجازی ایجاد و فعال شده باشد (`(.venv)` در پرامپت قابل مشاهده باشد)
- [ ] `pip install -r requirements.txt` بدون خطا انجام شده باشد
- [ ] **مسیر A:** `az account show` با موفقیت انجام شود، یا آیکون Accounts در VS Code حسابِ واردشده را نشان دهد

---

**قبلی:** [۰۲ - ساخت اسکلت پروژهٔ چندعاملی](02-scaffold-multi-agent.md) · **بعدی:** [۰۴ - الگوهای ارکستراسیون ←](04-orchestration-patterns.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**سلب مسئولیت**:
این سند با استفاده از سرویس ترجمه هوش مصنوعی [Co-op Translator](https://github.com/Azure/co-op-translator) ترجمه شده است. در حالی که ما در تلاش برای دقت هستیم، لطفاً توجه داشته باشید که ترجمه‌های خودکار ممکن است شامل خطاها یا نادرستی‌هایی باشند. سند اصلی به زبان مادری خود باید به عنوان منبع معتبر در نظر گرفته شود. برای اطلاعات حیاتی، ترجمه حرفه‌ای انسانی توصیه می‌شود. ما در قبال هرگونه سوء تفاهم یا برداشت نادرست ناشی از استفاده از این ترجمه مسئولیتی نداریم.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->