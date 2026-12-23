# ماژول ۸ - عیب‌یابی

این ماژول خطاهای رایج، راهکارها و روش‌های اشکال‌زدایی ویژهٔ گردش‌کار چندعاملی را پوشش می‌دهد.

## مشکلات خروجی عامل

### GapAnalyzer می‌گوید «هنوز گزارش منطبق را ندارم»

**نشانه:** پاسخ GapAnalyzer از شما می‌خواهد گزارشی منطبق شامل «مهارت‌های مفقود» و «شکاف‌های گواهی‌نامه» ارائه کنید. این اتفاق حتی وقتی رخ می‌دهد که هم رزومه و هم شرح شغل را فرستاده‌اید.

**علت:** متن JD به JD Agent منتقل نشده است. با `context_mode="last_agent"`, `resume_executor` تنها اجراکننده‌ای است که پیام اصلی کاربر را می‌بیند. اگر `RESUME_PARSER_INSTRUCTIONS` متن JD را در خروجی خود نیاورد، JD Agent چیزی برای تجزیه‌وتحلیل ندارد، MatchingAgent نمی‌تواند امتیاز تناسب را محاسبه کند و GapAnalyzer ورودی بی‌معنایی دریافت می‌کند.

**تشخیص:**

در گزارش‌های سرور، به‌دنبال بازهٔ MatchingAgent بگردید. اگر این مورد را دربر داشت:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
انتقال مستقیم انجام نمی‌شود یا خراب است.

**راهکار:** تأیید کنید که `RESUME_PARSER_INSTRUCTIONS` در `main.py` شامل یک بخش `[JOB DESCRIPTION PASS-THROUGH]` و این قاعده باشد:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
همچنین تأیید کنید که `JOB_DESCRIPTION_INSTRUCTIONS` شامل یک `[PARSED RESUME PASS-THROUGH]` قاعدهٔ انتقال باشد:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
اگر یکی از بلوک‌های دستورالعمل، نسخهٔ ناقصِ ایجادشده توسط راهنمای ساخت است، آن را با نسخهٔ کامل موجود در [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent خروجی «نمی‌توان امتیاز تناسب را محاسبه کرد - JD ارائه نشده است» می‌دهد

این همان علت اصلی مورد بالاست. MatchingAgent خروجی JD Agent را دریافت کرده، اما بخش `[PARSED RESUME PASS-THROUGH]` مفقود یا خالی بوده است؛ بنابراین نتوانسته دو پروفایل را مقایسه کند. تأیید کنید که:
1. `JOB_DESCRIPTION_INSTRUCTIONS` شامل قاعدهٔ انتقال باشد: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` به عامل می‌گوید دنبال `[JD REQUIREMENTS]` و `[PARSED RESUME PASS-THROUGH]` بخش‌ها بگردد.

هر دو بلوک دستورالعمل را با نسخه‌های کامل موجود در [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### پاسخ دو بار ظاهر می‌شود

**نشانه:** خروجی GapAnalyzer (یا خروجی کل خط لوله) در پاسخ Agent Inspector دو بار ظاهر می‌شود.

**علت:** `WorkflowBuilder` از معناشناسی OR برای یال‌های ورودی استفاده می‌کند؛ یعنی اجراکنندهٔ پایین‌دستی به‌محض اینکه **هرکدام از** اجدادش کامل شود، اجرا می‌شود. اگر `matching_executor` دو یال ورودی داشته باشد (یکی از `resume_executor` و یکی از `jd_executor`)، دو بار اجرا می‌شود: یک بار با پایان‌یافتن ResumeParser و بار دیگر با پایان‌یافتن JD Agent. در نتیجه GapAnalyzer نیز دو بار اجرا می‌شود.

**راهکار:** مطمئن شوید که نمودار `WorkflowBuilder` یک خط لولهٔ کاملاً ترتیبی، بدون همگرایی ورودی‌ها، باشد:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

اگر یک خط `.add_edge(resume_executor, matching_executor)` اضافی دارید، آن را حذف کنید. انتقال مستقیم `[PARSED RESUME PASS-THROUGH]` در خروجی JD Agent از قبل دسترسی MatchingAgent به رزومه را فراهم می‌کند.

---

## مشکلات محیط و پیکربندی

### مقادیر `.env` گمشده یا نادرست

فایل `.env` باید در `PersonalCareerCopilot/` پوشه باشد (هم‌سطح با `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

محتوای `.env` مورد انتظار:

**مسیر A - Foundry ابری:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**مسیر B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> هر دو مسیر از `FOUNDRY_PROJECT_ENDPOINT`استفاده می‌کنند؛ تفاوت در مقدار است: مسیر ابری از یک نقطهٔ پایانی `https://` Foundry استفاده می‌کند؛ مسیر محلی از `http://localhost:5273/v1`استفاده می‌کند. برای تأیید نام مستعار دقیق مدل در مسیر B، اجرا کنید `foundry model list` .

> **یافتن `FOUNDRY_PROJECT_ENDPOINT`:** 
- نوار کناری **Foundry Toolkit را** در VS Code باز کنید → روی پروژه‌تان کلیک راست کنید → **رونوشت نقطهٔ پایانی پروژه**. 
- یا به [Azure Portal](https://portal.azure.com) → پروژهٔ Foundry خود → **نمای کلی** → **نقطهٔ پایانی پروژه**.

> **یافتن `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** در نوار کناری Foundry Toolkit، پروژه‌تان را باز کنید → **مدل‌ها** → نام مدل مستقرشده‌تان را پیدا کنید (برای مثال، `gpt-4.1-mini`).

### اولویت‌بندی متغیرهای محیطی

`main.py` از `load_dotenv(override=True)`استفاده می‌کند؛ یعنی:

| اولویت | منبع | اگر هر دو تنظیم شده باشند، کدام برنده است؟ |
|----------|--------|------------------------|
| 1 (بالاترین) | `.env` فایل | بله |
| 2 | پوسته / متغیر محیطی کانتینر | وقتی همان کلید در `.env` |

وجود نداشته باشد، استفاده می‌شود `.env` در توسعهٔ محلی، این باعث می‌شود (منبع اصلی حقیقت باشد `.env` ویرایش)بلافاصله بر اجراها اثر بگذارد. در استقرار میزبانی‌شده، Foundry متغیرهای محیطی را در سطح کانتینر تزریق می‌کند؛ چون `.env` در این راه‌اندازی آزمایشگاه جزئی از تصویر مستقرشده نیست، از مقادیر تزریق‌شده به کانتینر استفاده می‌شود.

---

## سازگاری نسخه‌ها

### جدول نسخه‌های بسته‌ها

گردش‌کار چندعاملی به نسخه‌های مشخصی از بسته‌ها نیاز دارد. نسخه‌های ناسازگار باعث خطاهای زمان اجرا می‌شوند.

| بسته | نسخهٔ موردنیاز | دستور بررسی |
|---------|-----------------|---------------|
| `agent-framework-foundry` | جدیدترین | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | جدیدترین | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | جدیدترین | `pip show debugpy` |
| پایتون | 3.12+ | `python --version` |

### خطاهای رایج نسخه

**`ImportError: cannot import name 'WorkflowBuilder' from 'agent_framework'`**

```powershell
# Fix: reinstall agent-framework-foundry
pip install agent-framework-foundry agent-framework-foundry-hosting
```

**`AttributeError: module 'mcp.client' has no attribute 'streamable_http'`**

```powershell
# Fix: upgrade mcp package
pip install mcp --upgrade
```

### بررسی هم‌زمان همهٔ نسخه‌ها

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

خروجی مورد انتظار:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## مشکلات استقرار

### کانتینر پس از استقرار راه‌اندازی نمی‌شود

1. **گزارش‌های کانتینر را بررسی کنید:**
   - نوار کناری **Foundry Toolkit را** باز کنید → زیر پروژه‌تان، روی **عامل‌ها** → **عامل میزبانی‌شده** بزنید → روی عامل‌تان کلیک کنید. وضعیت را در **وضعیت** در زبانهٔ **جزئیات** بررسی کنید، سپس زبانهٔ **محیط آزمایشی** را باز کنید و از زبانهٔ **گزارش‌ها** در پنل **جزئیات نشست** برای مشاهدهٔ خروجی کانتینر استفاده کنید.
   - به‌دنبال رد پشتهٔ Python یا خطاهای ماژولِ مفقود بگردید.

2. **خطاهای رایج هنگام راه‌اندازی کانتینر:**

   | خطا در گزارش‌ها | علت | راهکار |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` فاقد یک بسته است | بسته را اضافه و دوباره مستقر کنید |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` یا `.env` متغیرهای محیطی تنظیم نشده‌اند | بخش `agent.yaml` → `environment_variables` را به‌روزرسانی کنید (میزبانی‌شده) یا `.env` (محلی) |
   | `azure.identity.CredentialUnavailableError` | Managed Identity پیکربندی نشده است | Foundry این مورد را خودکار تنظیم می‌کند؛ مطمئن شوید که از طریق افزونه مستقر می‌کنید |
   | `OSError: port 8088 already in use` | Dockerfile درگاه اشتباهی را در معرض قرار داده یا تداخل درگاه وجود دارد | مقدار `EXPOSE 8088` را در Dockerfile بررسی کنید و `CMD ["python", "main.py"]` |
   | کانتینر با کد ۱ خارج می‌شود | استثنای مدیریت‌نشده در `main()` | ابتدا به‌صورت محلی آزمایش کنید ([ماژول ۵](05-test-locally.md)) تا پیش از استقرار خطاها را پیدا کنید |

3. **پس از رفع مشکل دوباره مستقر کنید:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: استقرار عامل میزبانی‌شده** → همان عامل را انتخاب کنید → نسخهٔ جدیدی مستقر کنید.

### استقرار بیش‌ازحد طول می‌کشد

راه‌اندازی کانتینرهای چندعاملی بیشتر طول می‌کشد، چون هنگام راه‌اندازی ۴ نمونهٔ عامل ایجاد می‌کنند. زمان‌های عادی راه‌اندازی:

| مرحله | مدت‌زمان مورد انتظار |
|-------|------------------|
| ساخت تصویر کانتینر | ۱ تا ۳ دقیقه |
| ارسال تصویر به ACR | ۳۰ تا ۶۰ ثانیه |
| راه‌اندازی کانتینر (تک‌عامل) | ۱۵ تا ۳۰ ثانیه |
| راه‌اندازی کانتینر (چندعاملی) | ۳۰ تا ۱۲۰ ثانیه |
| عامل در محیط آزمایشی در دسترس است | ۱ تا ۲ دقیقه پس از «Started» |

> اگر وضعیت «Pending» بیش از ۵ دقیقه ادامه داشت، گزارش‌های کانتینر را برای یافتن خطا بررسی کنید.

---

## مشکلات RBAC و مجوزها

### `403 Forbidden` یا `AuthorizationFailed`

باید نقش **[Foundry User](https://aka.ms/foundry-ext-project-role)** را در پروژهٔ Foundry خود داشته باشید (که پیش‌تر نامش **Azure AI User** بود؛ شناسهٔ نقش تغییر نکرده است):

1. به [Azure Portal](https://portal.azure.com) → منبع **پروژه** Foundry خود بروید.
2. روی **کنترل دسترسی (IAM)** → **تکالیف نقش**.
3. کلیک کنید. نام‌تان را جست‌وجو کنید و تأیید کنید که **Foundry User** (یا نام قدیمی **Azure AI User**) در فهرست باشد.
4. اگر وجود ندارد: **افزودن** → **افزودن تکلیف نقش** → جست‌وجوی **Foundry User** → تخصیص به حساب‌تان.

برای جزئیات، به مستندات [RBAC برای Microsoft Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) مراجعه کنید.

### استقرار مدل قابل‌دسترسی نیست

اگر عامل خطاهای مرتبط با مدل برمی‌گرداند:

1. مطمئن شوید مدل مستقر شده است: نوار کناری Foundry → پروژه را باز کنید → **مدل‌ها** → وجود `gpt-4.1-mini` (یا مدل‌تان را بررسی کنید) که وضعیتش **Succeeded**.
2. است. مطمئن شوید نام استقرار مطابقت دارد: مقدار `AZURE_AI_MODEL_DEPLOYMENT_NAME` را در `.env` (یا `agent.yaml`) با نام واقعی استقرار در نوار کناری مقایسه کنید.
3. اگر استقرار منقضی شده است (سطح رایگان): از [کاتالوگ مدل](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: باز کردن کاتالوگ مدل**).

---

## مشکلات Foundry Local (مسیر B)

### سرویس Foundry Local اجرا نمی‌شود

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| نشانه | علت | راهکار |
|---------|-------|-----|
| بررسی سلامت این را برمی‌گرداند: `503` | سرویس شروع نشده است | `foundry local start` یا روی **شروع** در نوار کناری Foundry Toolkit کلیک کنید |
| بررسی سلامت به پایان زمان انتظار می‌رسد | مدل هنوز در حال بارگذاری است | پس از شروع ۳۰ تا ۶۰ ثانیه صبر کنید؛ بارگذاری مدل‌های بزرگ‌تر زمان بیشتری می‌برد |
| `StatusCode: 404` روی `/v1/health` | درگاه اشتباه است | مقدار پیش‌فرض `5273`است. مقدار واقعی درگاه را در `foundry local status` بررسی کنید |
| منابع کافی نیست | Foundry Local به ~۴ گیگابایت RAM آزاد | نیاز دارد. برنامه‌های دیگر را ببندید |
| بارگیری مدل ناموفق است | فضای دیسک کم است | اندازهٔ مدل‌ها ۲ تا ۸ گیگابایت است. فضا آزاد کنید، سپس `foundry model pull <name>` |

### نام مدل مطابقت ندارد

```powershell
# List downloaded models and their exact aliases
foundry model list
```

مقدار `AZURE_AI_MODEL_DEPLOYMENT_NAME` را در `.env` روی نام مستعار دقیقِ نمایش‌داده‌شده تنظیم کنید (برای مثال، `phi-4-mini`، نه `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` در اجرای محلی (مسیر B)

در آزمایشگاه، `main.py` از `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`استفاده می‌کند. Foundry Local به این متغیر نیاز دارد تا به سرویس محلی اشاره کند؛ **نه به** `AZURE_AI_PROJECT_ENDPOINT`. مطمئن شوید که `.env` شامل این مورد است:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### ابزار MCP همچنان تماس خروجی برقرار می‌کند (مسیر B)

این رفتار مورد انتظار است. ابزار `search_microsoft_learn_for_plan` منابع آموزشی را از `https://learn.microsoft.com/api/mcp`. **فقط پرس‌وجوی نام مهارت** از طریق شبکه ارسال می‌شود؛ متن رزومه و JD کاملاً روی دستگاه شما پردازش می‌شوند و هرگز منتقل نمی‌شوند. اگر کارکرد کاملاً آفلاین لازم است، یک `try/except` جایگزین در ابزار اضافه کنید که یک `learn.microsoft.com` نشانی اینترنتی ثابت برگرداند، اگر نقطهٔ پایانی در دسترس نبود.

---

## دریافت راهنمایی

اگر پس از امتحان راهکارهای بالا همچنان گیر کرده‌اید:

1. **گزارش‌های سرور را بررسی کنید** - بیشتر خطاها در ترمینال رد پشته‌ای از Python ایجاد می‌کنند. رد کامل خطا را بخوانید.
2. **پیام خطا را جست‌وجو کنید** - متن خطا را کپی کنید و در [Microsoft Q&A for Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **یک مورد ثبت کنید** - در [مخزن کارگاه](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) یک مورد ثبت کنید و این موارد را بیاورید:
   - پیام خطا یا تصویر صفحه
   - نسخه‌های بسته‌های شما (`pip list | Select-String "agent-framework"`)
   - نسخهٔ Python شما (`python --version`)
   - این‌که مشکل محلی است یا پس از استقرار رخ می‌دهد

---

### نقطهٔ بررسی

- [ ] می‌دانید چطور مشکلات پیکربندی `.env` را بررسی و رفع کنید
- [ ] می‌توانید مطابقت نسخه‌های بسته‌ها با جدول نسخه‌های موردنیاز را بررسی کنید
- [ ] می‌دانید چطور گزارش‌های کانتینر را برای خطاهای استقرار بررسی کنید
- [ ] می‌توانید نقش‌های RBAC را در Azure Portal بررسی کنید

---

**قبلی:** [۰۷ - تأیید در محیط آزمایشی](07-verify-in-playground.md) · **بعدی:** [۰۹ - خلاصه →](09-summary.md) · **صفحهٔ اصلی:** [فایل README آزمایشگاه ۰۲](../README.md) · [صفحهٔ اصلی کارگاه](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**سلب مسئولیت**:
این سند با استفاده از سرویس ترجمه هوش مصنوعی [Co-op Translator](https://github.com/Azure/co-op-translator) ترجمه شده است. در حالی که ما در تلاش برای دقت هستیم، لطفاً توجه داشته باشید که ترجمه‌های خودکار ممکن است شامل خطاها یا نادرستی‌هایی باشند. سند اصلی به زبان مادری خود باید به عنوان منبع معتبر در نظر گرفته شود. برای اطلاعات حیاتی، ترجمه حرفه‌ای انسانی توصیه می‌شود. ما در قبال هرگونه سوء تفاهم یا برداشت نادرست ناشی از استفاده از این ترجمه مسئولیتی نداریم.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->