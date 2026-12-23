# آزمایشگاه ۰۲ - گردش‌کار چندعاملی: ارزیابی تناسب رزومه با شغل

## نمای کلی

در این آزمایشگاه عملی، یک **برنامه چندعاملی مبتنی بر گردش‌کار** با استفاده از Foundry Toolkit در VS Code می‌سازید و آن را در Microsoft Foundry Agent Service مستقر می‌کنید.

**آنچه خواهید ساخت:** یک ارزیاب تناسب رزومه با شغل که رزومه و شرح شغل را تجزیه‌وتحلیل می‌کند، میزان تطابق را امتیازدهی می‌کند و با استفاده از منابع Microsoft Learn یک نقشه راه یادگیری شخصی‌سازی‌شده ارائه می‌دهد.

---

## معماری

```mermaid
flowchart TD
    A["User Input"] --> B["Resume Parser"]
    B -->|"[PARSED RESUME] + [JOB DESCRIPTION PASS-THROUGH]"| C["Job Description Agent"]
    C -->|"[JD REQUIREMENTS] + [PARSED RESUME PASS-THROUGH]"| D["Matching Agent"]
    D -->|fit report + gaps| E["Gap Analyzer + Microsoft Learn MCP"]
    E -->|fit score + roadmap| F["Output"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
    style F fill:#4A90D9,color:#fff
```

**نحوه کار:**
1. کاربر یک رزومه و شرح شغل را جای‌گذاری می‌کند.
2. **ResumeParser** رزومه را تجزیه‌وتحلیل می‌کند و متن JD را عیناً در یک بخش `[JOB DESCRIPTION PASS-THROUGH]` کپی می‌کند.
3. **JD Agent** نیازمندی‌های ساختاریافته را از متن عبوری استخراج می‌کند، سپس `[PARSED RESUME]` را به‌عنوان `[PARSED RESUME PASS-THROUGH]`.
4. **MatchingAgent** مقایسه می‌کند `[PARSED RESUME PASS-THROUGH]` در برابر `[JD REQUIREMENTS]` و امتیاز تناسب را ارائه می‌دهد.
5. **GapAnalyzer** شکاف‌ها را به یک نقشه راه عملی تبدیل می‌کند و از طریق MCP پیوندهای واقعی Microsoft Learn را دریافت می‌کند.

---

## پیش‌نیازها

ابتدا آزمایشگاه ۰۱ را کامل کنید:

- [آزمایشگاه ۰۱ - عامل تکی](../lab01-single-agent/README.md)

---

## بخش ۱: ماژول‌ها را به‌ترتیب بخوانید

مسیر کامل یادگیری را در اینجا ببینید:

- [مستندات آزمایشگاه ۲ - پیش‌نیازها](docs/00-prerequisites.md)
- [مستندات آزمایشگاه ۲ - مسیر کامل یادگیری](docs/README.md)
- [راهنمای اجرای PersonalCareerCopilot](PersonalCareerCopilot/README.md)

---

## بخش ۲: ساخت و آزمایش گردش‌کار

1. برای ایجاد چارچوب اولیه پروژه مبتنی بر گردش‌کار، از جادوگر Foundry Toolkit استفاده کنید.
2. بلوک‌های اعلان و نمودار گردش‌کار را از `PersonalCareerCopilot/main.py` در فضای کاری خود کپی کنید.
3. آن را به‌صورت محلی با Agent Inspector اجرا کنید و وجود هر چهار عامل و ابزار MCP را بررسی کنید.
4. پس از موفقیت‌آمیز بودن آزمایش محلی، عامل میزبانی‌شده را در Foundry مستقر کنید.

---

## الگوهای ارکستراسیون

در آزمایشگاه ۰۲ از یک **خط لوله ترتیبی**: استفاده می‌شود؛ خروجی هر عامل به عامل بعدی داده می‌شود و گردش‌کار پاسخ عامل نهایی را برمی‌گرداند. دو الگو این کار را ممکن می‌کنند:

- **زنجیره ترتیبی** - `WorkflowBuilder` ResumeParser → JD Agent → MatchingAgent → GapAnalyzer را با یک `add_edge()` فراخوانی در هر مرحله
- **وصل می‌کند** — چون هر عامل فقط خروجی عامل قبلیِ مستقیم خود را می‌بیند، ResumeParser و JD Agent داده‌های موردنیاز عامل‌های پایین‌دستی را در بخش‌های عبوریِ برچسب‌گذاری‌شده کپی می‌کنند

مستندات همچنین توضیح می‌دهند چرا این آزمایشگاه از الگوی fan-out/fan-in استفاده نمی‌کند و چگونه می‌توان نمودار را با افزودن عامل دیگری گسترش داد.

به [مستندات/04-orchestration-patterns.md](docs/04-orchestration-patterns.md).

---

**قبلی:** [آزمایشگاه ۰۱ - عامل تکی](../lab01-single-agent/README.md) · **بازگشت به:** [صفحه اصلی کارگاه](../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**سلب مسئولیت**:
این سند با استفاده از سرویس ترجمه هوش مصنوعی [Co-op Translator](https://github.com/Azure/co-op-translator) ترجمه شده است. در حالی که ما در تلاش برای دقت هستیم، لطفاً توجه داشته باشید که ترجمه‌های خودکار ممکن است شامل خطاها یا نادرستی‌هایی باشند. سند اصلی به زبان مادری خود باید به عنوان منبع معتبر در نظر گرفته شود. برای اطلاعات حیاتی، ترجمه حرفه‌ای انسانی توصیه می‌شود. ما در قبال هرگونه سوء تفاهم یا برداشت نادرست ناشی از استفاده از این ترجمه مسئولیتی نداریم.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->