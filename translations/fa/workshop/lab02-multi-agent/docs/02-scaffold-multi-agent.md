# ماژول ۲ - ایجاد ساختار اولیهٔ پروژهٔ چندعاملی

⏱️ ~۵ دقیقه

در این ماژول، از [Foundry Toolkit for VS Code](https://aka.ms/foundrytk) برای **ایجاد ساختار اولیهٔ یک پروژهٔ چندعاملی**. جادوگر تولید می‌کند `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`، و پیکربندی اشکال‌زدایی VS Code را ایجاد می‌کند؛ بنابراین می‌توانید روی اتصال جریان کاری ۴ عاملی در ماژول ۳ تمرکز کنید.

> **مفهوم کلیدی:** ساختار اولیه، یک نمونهٔ قابل‌اجرا با یک عامل است. منطق جای‌نگهدار را با `WorkflowBuilder` گراف در ماژول ۳ جایگزین می‌کنید. نیازی نیست کدهای زیرساختی را از ابتدا بنویسید.

> **پیاده‌سازی مرجع:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) یک نمونهٔ کامل و قابل‌اجرا است. برای مقایسهٔ کارتان در طول مسیر از آن استفاده کنید.

### روند کار جادوگر ایجاد ساختار اولیه

```mermaid
flowchart LR
    A[Command Palette: Create New Hosted Agent] --> B[Language: Python]
    B --> C[API Type: Response API]
    C --> D[Template: Workflows]
    D --> E[Select Model]
    E --> F[Workspace Folder and Agent Name]
    F --> G[Generated Project]
```

---

## مرحلهٔ ۱: باز کردن جادوگر ایجاد عامل میزبانی‌شده

1. فشار دهید `Ctrl+Shift+P` تا باز شود **پالت فرمان**.
2. بنویسید: **Foundry Toolkit: Create new Hosted Agent** و آن را انتخاب کنید.
3. جادوگر در زبانهٔ **جزئیات عامل** باز می‌شود.

> **روش جایگزین:** روی نماد **Foundry Toolkit** در نوار فعالیت کلیک کنید ← روی نماد **+** کنار **عامل‌های میزبانی‌شده** → **ایجاد عامل میزبانی‌شدهٔ جدید**.

---

## مرحلهٔ ۲: انتخاب تنظیمات

![ایجاد عامل میزبانی‌شده از نمونه - زبانهٔ جزئیات عامل با الگوی Workflows انتخاب‌شده](../../../../../translated_images/fa/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. در بخش گزینه‌های/پیمایش سمت چپ، موارد زیر را انتخاب کنید:

| منو | انتخاب | یادداشت‌ها |
|--------|-----------|-------|
| **زبان** | Python | C# (.NET) نیز پشتیبانی می‌شود |
| **چارچوب** | Agent Framework | ارائه می‌کند `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **نوع API** | Response API | `POST /responses` - تاریخچهٔ مدیریت‌شده توسط پلتفرم، پشتیبانی از جریان داده |
| **الگو** | **Workflows** | درخواست‌ها را به‌ترتیب از چند عامل عبور می‌دهد |

2. پس از انتخاب، روی **بعدی**

![ایجاد عامل میزبانی‌شده از نمونه - زبانهٔ ایجاد که PersonalCareerCopilot را به‌عنوان نام پوشه نشان می‌دهد](../../../../../translated_images/fa/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. در پنجرهٔ بعدی، موارد زیر را انتخاب کنید:

| منو | انتخاب | یادداشت‌ها |
|--------|-----------|-------|
| **پوشهٔ فضای کاری** | به پوشهٔ مقصد بروید | برای مثال، `workshop/lab02-multi-agent/` در این مخزن |
| **نام عامل** | `PersonalCareerCopilot` | این نام، نام پوشهٔ پروژه خواهد بود |
| **استقرار مدل** | مدل مستقرشدهٔ خود را انتخاب کنید | برای مثال، `gpt-4.1-mini` از آزمایشگاه ۰۱ |

4. روی **ایجاد** کلیک کنید تا ساختار اولیهٔ پروژه ایجاد شود. VS Code فایل‌ها را تولید می‌کند و پوشه را باز می‌کند.

> **نکته:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) تعادل خوبی میان سرعت و کیفیت برای توسعهٔ چندعاملی برقرار می‌کند.

---

## مرحلهٔ ۳: بررسی پروژهٔ تولیدشده

پس از پایان ایجاد ساختار اولیه، بررسی کنید که این فایل‌ها را در اکسپلورر می‌بینید (`Ctrl+Shift+E`):

```
📂 <your-agent-name>/
├── .azdignore          ← Files excluded from Azure Developer CLI deployments
├── .dockerignore       ← Files excluded from Docker builds
├── .env                ← Environment variables (placeholders - fill in Module 3)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted, protocol: responses)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Stub agent entry point (replace with WorkflowBuilder in Module 3)
└── requirements.txt    ← Python dependencies
```

> **مهم:** این پوشهٔ ایجادشده را مستقیماً در VS Code باز کنید تا `.vscode/launch.json` و `tasks.json` برای اشکال‌زدایی با F5 به‌درستی اعمال شوند.

### شرح فایل‌های کلیدی

| فایل | کاربرد |
|------|---------|
| `agent.yaml` | اعلان می‌کند `kind: hosted`، متغیرهای محیطی را نگاشت می‌کند و `/responses` پروتکل را تعریف می‌کند |
| `main.py` | نمونهٔ اولیه: یک `FoundryChatClient` → `Agent` → `ResponsesHostServer`؛ این را با ۴ عامل به‌علاوهٔ `WorkflowBuilder` در ماژول ۳ جایگزین می‌کنید |
| `Dockerfile` | `python:3.12-slim`، نصب می‌کند `requirements.txt`، درگاه 8088 را در دسترس قرار می‌دهد و اجرا می‌کند `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **مرجع:** ببینید [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) و [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) برای مشاهدهٔ محتوای کامل تولیدشده.

---

### ✅ نقطهٔ بررسی

- [ ] جادوگر ایجاد ساختار اولیه تکمیل شده است - پوشهٔ پروژهٔ جدید در اکسپلورر دیده می‌شود
- [ ] همهٔ فایل‌های مورد انتظار موجودند: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` نمایش می‌دهد `kind: hosted` و `protocol: responses`
- [ ] `main.py` وارد می‌کند `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] پوشهٔ ایجادشده به‌عنوان ریشهٔ فضای کاری VS Code باز است
- [ ] می‌دانید که `main.py` یک نمونهٔ اولیه است - `WorkflowBuilder` در ماژول ۳ اضافه می‌شود

---

**قبلی:** [۰۱ - آشنایی با معماری چندعاملی](01-understand-multi-agent.md) · **بعدی:** [۰۳ - پیکربندی عامل‌ها و محیط →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**سلب مسئولیت**:
این سند با استفاده از سرویس ترجمه هوش مصنوعی [Co-op Translator](https://github.com/Azure/co-op-translator) ترجمه شده است. در حالی که ما در تلاش برای دقت هستیم، لطفاً توجه داشته باشید که ترجمه‌های خودکار ممکن است شامل خطاها یا نادرستی‌هایی باشند. سند اصلی به زبان مادری خود باید به عنوان منبع معتبر در نظر گرفته شود. برای اطلاعات حیاتی، ترجمه حرفه‌ای انسانی توصیه می‌شود. ما در قبال هرگونه سوء تفاهم یا برداشت نادرست ناشی از استفاده از این ترجمه مسئولیتی نداریم.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->