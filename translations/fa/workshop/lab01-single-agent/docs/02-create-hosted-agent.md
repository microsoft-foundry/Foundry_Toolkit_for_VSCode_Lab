# ماژول ۲ - ایجاد یک عامل میزبانی‌شدهٔ جدید

⏱️ ~۵ دقیقه

در این ماژول، از Foundry Toolkit برای **ایجاد اسکلت پروژهٔ یک عامل میزبانی‌شده**. استفاده می‌کنید. این اسکلت، ساختار کامل پروژه را تولید می‌کند - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`، و پیکربندی اشکال‌زدایی VS Code - تا بتوانید روی سفارشی‌سازی رفتار عامل تمرکز کنید.

> **مفهوم کلیدی:** پوشهٔ `agent/` در این آزمایشگاه نمونه‌ای از خروجی Foundry Toolkit است. نیازی نیست این فایل‌ها را از ابتدا ایجاد کنید.

### روند کار با جادوگر ایجاد اسکلت

```mermaid
flowchart LR
    A["Command Palette:
    Create new Hosted Agent"] --> B["Language:
    Python"]
    B --> C["Framework:
    Agent Framework"]
    C --> D["API type:
    Response API"]
    D --> E["Template:
    Basic"]
    E --> F["Workspace folder
    & agent name"]
    F --> G["Generated project"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#7B68EE,color:#fff
    style E fill:#7B68EE,color:#fff
    style F fill:#7B68EE,color:#fff
    style G fill:#27AE60,color:#fff
```

---

## مرحلهٔ ۱: باز کردن جادوگر ایجاد عامل میزبانی‌شده

1. برای باز کردن `Ctrl+Shift+P` ، **پالت فرمان**.
2. تایپ کنید: **Foundry Toolkit: Create new Hosted Agent** و آن را انتخاب کنید.

> **روش جایگزین: ایجاد از طریق Foundry Portal**
> اگر مرورگر را ترجیح می‌دهید، می‌توانید پروژه‌تان را در [https://ai.azure.com](https://ai.azure.com)ایجاد کنید. پس از آماده‌سازی پروژه، به VS Code برگردید و از نوار کناری **Foundry Toolkit** برای اتصال به آن استفاده کنید.

> **روش جایگزین:** در نوار کناری Foundry Toolkit، نشانگر را روی **Agents** در پروژهٔ خود ببرید، روی نماد **+** کلیک کنید و سپس **Create in Code With Template**.

## مرحلهٔ ۲: انتخاب تنظیمات

![ایجاد عامل میزبانی‌شده از نمونه - زبانهٔ Agent Details که فیلترهای Language، Framework، Protocol و Template را نشان می‌دهد](../../../../../translated_images/fa/02-hosted-agents-sample.0aabd1638936c591.webp)

1. در بخش پیمایش سمت چپ،/گزینه‌های بخش را انتخاب کنید:

| منو | انتخاب | یادداشت‌ها |
|--------|-----------|-------|
| **زبان** | Python | C# نیز پشتیبانی می‌شود |
| **چارچوب** | Agent Framework | نقطهٔ شروع ساده با استفاده از SDK مربوط به Agent Framework |
| **نوع API** | Response API | `POST /responses` - محاوره‌ای، با تاریخچه‌ای که پلتفرم مدیریت می‌کند |
| **قالب** | Basic | نقطهٔ شروع ساده با استفاده از SDK مربوط به Agent Framework |

2. پس از انتخاب، روی **Next**

![ایجاد عامل میزبانی‌شده - زبانهٔ Create که گزینه‌های Workspace Folder، Folder Name و Environment Setup را نشان می‌دهد](../../../../../translated_images/fa/02-create-hosted-agents.9f10b6a566df3053.webp)

3. در پنجرهٔ بعدی، موارد زیر را انتخاب کنید:

| منو | انتخاب | یادداشت‌ها |
|--------|-----------|-------|
| **پوشهٔ فضای کاری** | یک پوشهٔ مقصد انتخاب کنید | برای مثال، `/workspace/Foundry_Toolkit_for_VSCode_Lab/` یا یک زیرپوشه در این مخزن |
| **نام عامل** | یک نام وارد کنید | برای مثال، `executive-summary-agent` |
| **راه‌اندازی محیط** | فعلاً از راه‌اندازی صرف‌نظر کنید |  |

روی **ایجاد** کلیک کنید تا عامل ما ایجاد شود. پوشهٔ جدیدی با نام عامل میزبانی‌شده ایجاد خواهد شد.

## مرحلهٔ ۳: بررسی پروژهٔ تولیدشده

پس از تکمیل ایجاد اسکلت، بررسی کنید که این فایل‌ها را در Explorer می‌بینید (`Ctrl+Shift+E`):

```
📂 executive-summary-agent/
├── .env                ← Environment variables (placeholders)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Agent entry point (your main code)
└── requirements.txt    ← Python dependencies
```

### شرح فایل‌های کلیدی

| فایل | کاربرد |
|------|---------|
| `agent.yaml` | عامل را به‌عنوان `kind: hosted`اعلام می‌کند، متغیرهای محیطی را نگاشت می‌کند و `/responses` پروتکل را تعریف می‌کند |
| `main.py` | یک `FoundryChatClient` ایجاد می‌کند → آن را در یک `Agent` به‌همراه دستورالعمل‌ها می‌پیچد → از طریق `ResponsesHostServer` روی درگاه 8088 ارائه می‌کند |
| `Dockerfile` | از `python:3.12-slim`استفاده می‌کند، وابستگی‌ها را نصب می‌کند، درگاه 8088 را در دسترس قرار می‌دهد و اجرا می‌کند `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **مهم:** پوشهٔ عامل ایجادشده را مستقیماً در VS Code باز کنید (خودِ `agent/` پوشه) تا `.vscode/launch.json` و `tasks.json` برای اشکال‌زدایی با F5 به‌درستی کار کنند.

---

### ✅ نقطهٔ بررسی

- [ ] پروژهٔ ایجادشدهٔ اسکلت، با همهٔ فایل‌های مورد انتظار
- [ ] `agent.yaml` نمایش می‌دهد `kind: hosted` و `protocol: responses`
- [ ] `main.py` واردسازی‌ها `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] پوشهٔ عامل در VS Code به‌عنوان ریشهٔ فضای کاری باز است

---

**قبلی:** [۰۱ - راه‌اندازی](01-setup.md) · **بعدی:** [۰۳ - پیکربندی و کدنویسی →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**سلب مسئولیت**:
این سند با استفاده از سرویس ترجمه هوش مصنوعی [Co-op Translator](https://github.com/Azure/co-op-translator) ترجمه شده است. در حالی که ما در تلاش برای دقت هستیم، لطفاً توجه داشته باشید که ترجمه‌های خودکار ممکن است شامل خطاها یا نادرستی‌هایی باشند. سند اصلی به زبان مادری خود باید به عنوان منبع معتبر در نظر گرفته شود. برای اطلاعات حیاتی، ترجمه حرفه‌ای انسانی توصیه می‌شود. ما در قبال هرگونه سوء تفاهم یا برداشت نادرست ناشی از استفاده از این ترجمه مسئولیتی نداریم.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->