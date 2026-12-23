# ماژول ۴ - الگوهای ارکستراسیون

⏱️ ~حدود ۱۰ دقیقه

در این ماژول، الگوهای ارکستراسیونی را که در Resume Job Fit Evaluator به‌کار رفته‌اند بررسی می‌کنید و یاد می‌گیرید نمودار گردش‌کار را بخوانید، تغییر دهید و گسترش دهید. درک این الگوها برای اشکال‌زدایی مشکلات جریان داده و ساختن گردش‌کارهای [چندعاملی خودتان](https://learn.microsoft.com/agent-framework/workflows/).

---

## الگوی ۱: زنجیرهٔ ترتیبی

الگوی بنیادی در گردش‌کار، یک **زنجیرهٔ ترتیبی** است؛ خروجی هر عامل مستقیماً به عامل بعدی داده می‌شود.

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

در کد، هر `add_edge()` فراخوانی یک گام در زنجیره ایجاد می‌کند:

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **چرا ترتیبی، نه انشعاب و/ادغام؟?** `WorkflowBuilder` از **معنای OR** برای یال‌های ورودی استفاده می‌کند: یک اجراکنندهٔ پایین‌دستی به‌محض اینکه **هر** پیش‌نیازش تکمیل شود، اجرا می‌شود. اگر `matching_executor` دو یال ورودی داشت (از هر دوِ `resume_executor` و `jd_executor`)، دو بار اجرا می‌شد: یک بار با پایان کار ResumeParser و بار دیگر با پایان کار JD Agent؛ در نتیجه GapAnalyzer هم دو بار اجرا می‌شد و خروجی نیز دو بار ظاهر می‌شد. خط لولهٔ ترتیبی به‌طور کامل از این وضعیت جلوگیری می‌کند.

## الگوی ۲: انتقال محتوا

ازآنجاکه `context_mode="last_agent"` یعنی هر اجراکننده فقط خروجیِ **پیش‌نیاز مستقیم خود**, را می‌بیند، عامل‌های یک زنجیرهٔ ترتیبی باید هر داده‌ای را که عامل‌های پایین‌دستی نیاز دارند، صریحاً به مراحل بعد منتقل کنند.

در این گردش‌کار:
- **ResumeParser** متن JD را عیناً در `[JOB DESCRIPTION PASS-THROUGH]` (کپی می‌کند تا JD Agent بتواند آن را پیدا کند).
- **JD Agent** را `[PARSED RESUME]` عیناً در `[PARSED RESUME PASS-THROUGH]` (کپی می‌کند تا MatchingAgent بتواند هر دو نمایه را مقایسه کند).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

هر بخش انتقال داده باید عیناً کپی شود **بدون تغییر** ؛ خلاصه‌سازی یا بازنویسی آن، عامل پایین‌دستیِ وابسته به آن را از کار می‌اندازد.

---

## نمودار کامل

ترکیب الگوهای زنجیرهٔ ترتیبی و انتقال محتوا، گردش‌کار کامل را می‌سازد:

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

Agent Inspector هنگام اجرای محلی عامل، همین ساختار نمودار را نشان می‌دهد. برای تصاویر، به [ماژول ۵ - آزمایش محلی](05-test-locally.md) مراجعه کنید.

---

## خواندن کد WorkflowBuilder

نمودار گردش‌کار در تابع `main()` در [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py)ساخته می‌شود. سه فراخوانی `add_edge()` خط لولهٔ ترتیبی را می‌سازند:

| # | یال | اثر |
|---|------|--------|
| 1 | `resume_executor → jd_executor` | JD Agent دریافت می‌کند `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgent دریافت می‌کند `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzer گزارش تناسب + فهرست شکاف‌ها را دریافت می‌کند |

---

## تغییر نمودار

### افزودن عامل جدید

برای افزودن عامل پنجم، (برای مثال، **InterviewPrepAgent** پس از GapAnalyzer):

1. یک ثابت `INTERVIEW_PREP_INSTRUCTIONS` تعریف کنید.
2. اشیای `Agent` + `AgentExecutor` ایجاد کنید (با همان الگوی چهار عامل موجود).
3. اضافه کنید `.add_edge(gap_executor, interview_exec)` در `WorkflowBuilder`.
4. به‌روزرسانی کنید `output_executors=[interview_exec]`.

> **مهم:** `start_executor` تنها عاملی است که ورودی خام کاربر را دریافت می‌کند. همهٔ عامل‌های دیگر، خروجی را از یال بالادستی خود دریافت می‌کنند.

---

## اشتباه‌های رایج در نمودار

| اشتباه | نشانه | راه‌حل |
|---------|---------|-----|
| نبود یال به `output_executors` | عامل اجرا می‌شود، اما خروجی خالی است | مطمئن شوید مسیری از `start_executor` به همهٔ عامل‌های موجود در `output_executors` |
| وابستگی دوری | حلقهٔ بی‌نهایت یا پایان مهلت | بررسی کنید هیچ عاملی به عامل بالادستی بازخورد ندهد |
| عامل در `output_executors` بدون یال ورودی | خروجی خالی | حداقل یک مورد اضافه کنید `add_edge(source, that_agent)` |
| چندین `output_executors` بدون fan-in | خروجی فقط شامل پاسخ یک عامل است | از یک عامل خروجی استفاده کنید که پاسخ‌ها را تجمیع کند، یا چند خروجی را بپذیرید |
| نبود `start_executor` | `ValueError` هنگام ساخت | همیشه مشخص کنید `start_executor` در `WorkflowBuilder()` |

---

## اشکال‌زدایی نمودار

### استفاده از Agent Inspector

1. عامل را با F5 به‌صورت محلی اجرا کنید.
2. Agent Inspector را باز کنید (`Ctrl+Shift+P` → **Foundry Toolkit: باز کردن Agent Inspector**).
3. یک پیام آزمایشی بفرستید.
4. در پنل پاسخ Inspector، به‌دنبال **خروجی جریانی** بگردید؛ این خروجی سهم هر عامل را به‌ترتیب نشان می‌دهد.


### استفاده از ثبت گزارش

برای ردیابی جریان داده، به `main.py` ثبت گزارش اضافه کنید:

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

گزارش‌های سرور ترتیب اجرای عامل‌ها و فراخوانی‌های ابزار MCP را نشان می‌دهند:

```
INFO:agent_framework:Executing agent: ResumeParser
INFO:agent_framework:Executing agent: JobDescriptionAgent
INFO:agent_framework:Executing agent: MatchingAgent
INFO:agent_framework:Executing agent: GapAnalyzer
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Kubernetes")
POST https://learn.microsoft.com/api/mcp → 200
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Terraform")
POST https://learn.microsoft.com/api/mcp → 200
```

---

### نقطهٔ بررسی

- [ ] می‌توانید دو الگوی ارکستراسیونِ گردش‌کار را تشخیص دهید: زنجیرهٔ ترتیبی و انتقال محتوا
- [ ] می‌دانید چرا `context_mode="last_agent"` به انتقال صریح داده میان عامل‌ها نیاز دارد
- [ ] می‌توانید کد `WorkflowBuilder` را بخوانید و هر فراخوانی `add_edge()` را با نمودار بصری تطبیق دهید
- [ ] می‌دانید چگونه عاملی جدید به انتهای خط لوله اضافه کنید
- [ ] می‌توانید اشتباه‌های رایج نمودار و نشانه‌هایشان را تشخیص دهید

---

**قبلی:** [۰۳ - پیکربندی عامل‌ها و محیط](03-configure-agents.md) · **بعدی:** [۰۵ - آزمایش محلی ←](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**سلب مسئولیت**:
این سند با استفاده از سرویس ترجمه هوش مصنوعی [Co-op Translator](https://github.com/Azure/co-op-translator) ترجمه شده است. در حالی که ما در تلاش برای دقت هستیم، لطفاً توجه داشته باشید که ترجمه‌های خودکار ممکن است شامل خطاها یا نادرستی‌هایی باشند. سند اصلی به زبان مادری خود باید به عنوان منبع معتبر در نظر گرفته شود. برای اطلاعات حیاتی، ترجمه حرفه‌ای انسانی توصیه می‌شود. ما در قبال هرگونه سوء تفاهم یا برداشت نادرست ناشی از استفاده از این ترجمه مسئولیتی نداریم.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->