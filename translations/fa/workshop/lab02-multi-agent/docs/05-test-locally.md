# ماژول ۵ - آزمایش محلی

⏱️ ~۱۵ دقیقه

در این ماژول، گردش‌کار چندعاملی را به‌صورت محلی اجرا می‌کنید، آن را با Agent Inspector آزمایش می‌کنید و پیش از استقرار، از عملکرد صحیح هر چهار عامل و ابزار MCP مطمئن می‌شوید.

---

## مرحله ۱: راه‌اندازی سرور عامل

### گزینه A: استفاده از وظیفه VS Code (پیشنهادی)

1. باز کنید `workshop/lab02-multi-agent/PersonalCareerCopilot/` را به‌عنوان پوشه VS Code خود.
2. فشار دهید `Ctrl+Shift+P` → تایپ کنید **Tasks: Run Task** → انتخاب کنید **Run Agent HTTP Server**.
3. این وظیفه سرور را با debugpy فعال در درگاه `5679` و عامل را در درگاه `8088`.
4. منتظر بمانید تا پیام راه‌اندازی و سپس پیام آماده‌بودن خود سرور نمایش داده شود (ممکن است در این میان خط‌های گزارش دیگری نمایش داده شوند):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### گزینه B: استفاده از F5 (حالت اشکال‌زدایی)

1. فشار دهید `F5` → انتخاب کنید **Debug Local Agent HTTP Server**.
2. سرور با پشتیبانی کامل از نقاط توقف راه‌اندازی می‌شود؛ این گزینه برای بررسی پاسخ‌های MCP یا خروجی عامل‌ها مفید است.

---

## مرحله ۲: باز کردن Agent Inspector

1. فشار دهید `Ctrl+Shift+P` → تایپ کنید **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector به‌صورت یک پنل VS Code متصل به `http://localhost:8088`.
3. باز می‌شود. باید رابط عامل را ببینید که آماده دریافت پیام است.

![Agent Inspector باز و آماده است - Playground پیام خوشامدگویی را نشان می‌دهد](../../../../../translated_images/fa/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **اگر Agent Inspector باز نشد:** مطمئن شوید سرور کاملاً راه‌اندازی شده است (باید `Running on http://0.0.0.0:8088` گزارش)را ببینید. اگر درگاه 5679 مشغول است، به [ماژول ۸ - عیب‌یابی](08-troubleshooting.md).

---

## مرحله ۲ب: (اختیاری) باز کردن Workflow Visualizer

Foundry Toolkit شامل یک **Workflow Visualizer** بلادرنگ است که نحوه تعامل عامل‌ها را هنگام اجرای گراف نشان می‌دهد. این ابزار به‌ویژه برای اشکال‌زدایی چندعاملی مفید است.

1. فشار دهید `Ctrl+Shift+P` → تایپ کنید **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. یک زبانه جدید VS Code باز می‌شود که گراف اجرای زنده را نشان می‌دهد.
3. با فرستادن پیام در Agent Inspector، مصورساز به‌طور خودکار به‌روزرسانی می‌شود؛ گره‌های سبز نشان‌دهنده عامل‌های تکمیل‌شده‌اند و یال‌های متحرک جریان داده را نشان می‌دهند.

> **تداخل درگاه:** اگر درگاه مصورساز از قبل در حال استفاده است، آن را در تنظیمات VS Code تغییر دهید → **Extensions** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## مرحله ۳: اجرای آزمون‌های دود

این دو آزمون را به‌ترتیب اجرا کنید. هر آزمون بخش بیشتری از گردش‌کار را می‌سنجد.

### آزمون ۱: رزومه پایه + شرح شغل

متن زیر را در Agent Inspector جای‌گذاری کنید:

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

**ساختار مورد انتظار خروجی:**

پاسخ باید خروجی هر چهار عامل را به‌ترتیب دربر داشته باشد:

1. **خروجی Resume Parser** - دو بخش دارای عنوان: `[PARSED RESUME]` (نمایه داوطلب به‌همراه مهارت‌های دسته‌بندی‌شده) و `[JOB DESCRIPTION PASS-THROUGH]` (متن عیناً نقل‌شده JD که به JD Agent داده می‌شود)
2. **خروجی JD Agent** - الزامات ساختاریافته با تفکیک مهارت‌های الزامی از مهارت‌های ترجیحی
3. **خروجی Matching Agent** - امتیاز تناسب (0-100) به‌همراه جزئیات امتیاز، مهارت‌های منطبق، مهارت‌های کمبود و شکاف‌ها
4. **خروجی Gap Analyzer** - کارت جداگانه برای هر مهارت کمبود، هرکدام همراه با نشانی‌های Microsoft Learn

![Agent Inspector پاسخ کامل را با امتیاز تناسب، کارت‌های شکاف و نشانی‌های Microsoft Learn نشان می‌دهد](../../../../../translated_images/fa/05-inspector-test1-complete-response.8c63a52995899333.webp)

![پنل پاسخ Agent Inspector منابع یادگیری را با پیوندهای Microsoft Learn نشان می‌دهد](../../../../../translated_images/fa/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### مواردی که باید در آزمون ۱ بررسی کنید

| مورد بررسی | مورد انتظار | قبول؟ |
|-------|----------|-------|
| پاسخ شامل امتیاز تناسب است | عددی بین 0 تا 100 به‌همراه جزئیات امتیاز | |
| مهارت‌های منطبق فهرست شده‌اند | Python، CI/CD (تاحدی)و غیره. | |
| مهارت‌های کمبود فهرست شده‌اند | Azure، Kubernetes، Terraform و غیره. | |
| برای هر مهارت کمبود، کارت شکاف وجود دارد | یک کارت برای هر مهارت | |
| نشانی‌های Microsoft Learn موجودند | پیوندهای `learn.microsoft.com` واقعی | |
| هیچ پیام خطایی در پاسخ وجود ندارد | خروجی ساختاریافته و بدون ایراد | |

### آزمون ۲: حالت خاص - داوطلب با تناسب بالا

رزومه‌ای را جای‌گذاری کنید که با JD تطابق نزدیکی دارد تا مطمئن شوید GapAnalyzer از عهده سناریوهای تناسب بالا برمی‌آید:

```
Resume:
Alex Chen
Senior Cloud Engineer with 7 years of experience.
Skills: Python, Azure (AKS, Functions, DevOps), Kubernetes, Terraform, CI/CD (GitHub Actions, Azure Pipelines), Go, Prometheus, Grafana, cost optimization.
Certifications: Azure Solutions Architect Expert, Azure DevOps Engineer Expert.
Led infrastructure migration to Azure for 3 enterprise clients.
Education: M.S. Computer Science, Tech University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**رفتار مورد انتظار:**
- امتیاز تناسب باید **80+** (بیشتر مهارت‌ها منطبق باشند)
- کارت‌های شکاف باید بر بهبود جزئیات تمرکز کنند/و نه آمادگی برای مصاحبه به‌جای یادگیری مبانی
- دستورالعمل‌های GapAnalyzer می‌گویند: «اگر امتیاز تناسب >= 80، بر بهبود جزئیات تمرکز کنید/و آمادگی برای مصاحبه»

---

## مرحله ۴: آزمایش با داده‌های خودتان (اختیاری)

رزومه خود و یک شرح شغل واقعی را جای‌گذاری کنید. این کار به بررسی موارد زیر کمک می‌کند:

- عامل‌ها با قالب‌های مختلف رزومه کار می‌کنند (زمانی، کارکردی، ترکیبی)
- JD Agent با سبک‌های مختلف JD کار می‌کند (نکته‌ای، پاراگرافی، ساختاریافته)
- ابزار MCP منابع مرتبط با مهارت‌های واقعی را برمی‌گرداند
- کارت‌های شکاف با پیشینه خاص شما شخصی‌سازی شده‌اند

> **حریم خصوصی - مسیر A (Foundry ابری):** متن رزومه و JD برای استنتاج به استقرار Azure OpenAI شما فرستاده می‌شود. زیرساخت کارگاه آن را ثبت یا ذخیره نمی‌کند. از نام‌های جایگزین استفاده کنید (برای مثال، «Jane Doe») اگر ترجیح می‌دهید.
>
> **حریم خصوصی - مسیر B (Foundry Local):** استنتاج هر چهار عامل کاملاً روی دستگاه شما انجام می‌شود. متن رزومه و شرح شغل شما **هرگز از دستگاهتان خارج نمی‌شود**. تنها تماس خروجی، فراخوانی ابزار MCP برای دریافت منابع از `https://learn.microsoft.com/api/mcp`است؛ این پرس‌وجو فقط شامل نام مهارت است، نه اطلاعات شخصی شما.

---

### نقطه بررسی

- [ ] سرور با موفقیت در درگاه راه‌اندازی شد `8088` (گزارش نشان می‌دهد `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector باز شده و به عامل متصل است
- [ ] آزمون ۱: پاسخ کامل شامل امتیاز تناسب، مهارت‌های منطبق و/مهارت‌های کمبود، کارت‌های شکاف و نشانی‌های Microsoft Learn
- [ ] آزمون ۲: داوطلب با تناسب بالا امتیاز 80+ می‌گیرد و پیشنهادهایی برای بهبود جزئیات دریافت می‌کند
- [ ] همه کارت‌های شکاف موجودند (یکی برای هر مهارت کمبود، بدون کوتاه‌شدن)
- [ ] در ترمینال سرور هیچ خطا یا رد پشته‌ای وجود ندارد

---

**قبلی:** [۰۴ - الگوهای ارکستراسیون](04-orchestration-patterns.md) · **بعدی:** [۰۶ - استقرار در Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**سلب مسئولیت**:
این سند با استفاده از سرویس ترجمه هوش مصنوعی [Co-op Translator](https://github.com/Azure/co-op-translator) ترجمه شده است. در حالی که ما در تلاش برای دقت هستیم، لطفاً توجه داشته باشید که ترجمه‌های خودکار ممکن است شامل خطاها یا نادرستی‌هایی باشند. سند اصلی به زبان مادری خود باید به عنوان منبع معتبر در نظر گرفته شود. برای اطلاعات حیاتی، ترجمه حرفه‌ای انسانی توصیه می‌شود. ما در قبال هرگونه سوء تفاهم یا برداشت نادرست ناشی از استفاده از این ترجمه مسئولیتی نداریم.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->