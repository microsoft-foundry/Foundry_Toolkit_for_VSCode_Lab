# راه‌اندازی: افزونه، پروژه و مدل

⏱️ ~۱۵ دقیقه

در این ماژول، افزونه Foundry Toolkit را نصب و بررسی می‌کنید، (یا به آن متصل می‌شوید) یک پروژه Foundry ایجاد می‌کنید و مدلی را که عامل شما استفاده خواهد کرد، مستقر می‌کنید.

## مرحله ۱: نصب Foundry Toolkit

**Foundry Toolkit برای VS Code** افزونهٔ اصلی این کارگاه است. این افزونه امکان ایجاد پروژه، استقرار مدل، ایجاد اسکلت عامل، آزمایش محلی (Agent Inspector)و استقرار ابری را فراهم می‌کند؛ همه از داخل VS Code.

1. VS Code را باز کنید و سپس فشار دهید `Ctrl+Shift+X` تا پنل **افزونه‌ها** باز شود.
2. جست‌وجو کنید **Foundry Toolkit**.
3. نصب کنید **Foundry Toolkit برای VS Code** (ناشر: Microsoft، شناسه: `ms-windows-ai-studio.windows-ai-studio`).
4. پس از نصب، نماد **Foundry Toolkit** در نوار فعالیت (نوار کناری سمت چپ).

> *توجه: در نسخه‌های قدیمی‌تر افزونه، ممکن است نوار فعالیت «AI TOOLKIT» را نشان دهد. عملکرد یکسان است.*

![نماد Foundry Toolkit انتخاب‌شده در نوار فعالیت VS Code، با نوار کناری که My Resources را نشان می‌دهد (پروژه با Models، Agents، Tools، Knowledge و Evaluations) و Developer Tools](../../../../../translated_images/fa/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## مرحله ۲: بر اساس سطح دسترسی خود راه‌اندازی کنید

> **مسیر خود را انتخاب کنید:** بخشی را در زیر باز کنید که با راه‌اندازی شما مطابقت دارد. فقط لازم است **یک** مسیر را تکمیل کنید.

<details>
<summary><strong>🅰️ مسیر A - ابر Azure (به اشتراک Azure نیاز دارد)</strong></summary>

### Azure CLI

1. نصب از [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. بررسی کنید: `az --version` (انتظار می‌رود نسخهٔ 2.80.0 یا بالاتر باشد).
3. وارد شوید: `az login`

### گزینه‌های احراز هویت

چارچوب [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) از [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) استفاده می‌کند که چندین روش احراز هویت را به‌ترتیب امتحان می‌کند. روشی را انتخاب کنید که با محیط شما سازگار است:

#### گزینهٔ ۱: حساب‌های VS Code (برای کارگاه‌ها پیشنهاد می‌شود)
1. روی نماد **حساب‌ها** کلیک کنید (شمایل آدمک) در گوشهٔ پایین سمت چپ VS Code.
2. انتخاب کنید **برای استفاده از Microsoft Foundry وارد شوید** (یا **با Azure وارد شوید**).
3. مرورگری باز می‌شود؛ با حساب Azureای که به اشتراک شما دسترسی دارد وارد شوید.
4. به VS Code برگردید. نام حسابتان باید در گوشهٔ پایین سمت چپ دیده شود.

#### گزینهٔ ۲: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### گزینهٔ ۳: سرویس پرینسیپال (سازمانی/CI)
برای محیط‌های محدودشده یا CI/و خط‌لوله‌های CD، این متغیرهای محیطی را در فایل `.env` تنظیم کنید:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **نحوهٔ `DefaultAzureCredential` کارکرد:** ابتدا متغیرهای محیطی را امتحان می‌کند، سپس هویت مدیریت‌شده، بعد ورود به VS Code و در آخر Azure CLI را؛ و از هرکدام که زودتر موفق شود استفاده می‌کند. به [مستندات زنجیرهٔ اعتبارنامه](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. نصب: `winget install microsoft.azd` (Windows) یا مستندات [نصب را ببینید](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. بررسی کنید: `azd version`
3. وارد شوید: `azd auth login`

### Docker Desktop (اختیاری)

Docker فقط زمانی لازم است که بخواهید کانتینرها را به‌صورت محلی بسازید. افزونهٔ Foundry هنگام استقرار، ساخت را خودکار انجام می‌دهد.

1. نصب از [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. بررسی کنید: `docker info`

### اشتراک Azure و RBAC

1. در [portal.azure.com](https://portal.azure.com).
2. به بخش **اشتراک‌ها** بروید و تأیید کنید که دست‌کم یک مورد **فعال**.
3. است. شناسهٔ **اشتراک** را یادداشت کنید؛ در ماژول ۰۱ به آن نیاز دارید.

![صفحهٔ اشتراک‌های Azure Portal که یک اشتراک فعال به همراه شناسهٔ اشتراک را نشان می‌دهد](../../../../../translated_images/fa/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### جدول سناریوهای RBAC

[عامل میزبانی‌شده](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) استقرار به **مجوزهای کنش داده** نیاز دارد که نقش‌های استاندارد Azure `Owner` و `Contributor` دارای آن‌ها **نیستند. از جدول زیر برای تعیین نقش‌های موردنیاز استفاده کنید:** شامل

| سناریو | نقش‌های لازم | محل اختصاص نقش‌ها |
|----------|---------------|----------------------|
| ایجاد پروژهٔ جدید Foundry | **Azure AI Owner** برای منبع Foundry | منبع Foundry در Azure Portal |
| استقرار در پروژهٔ موجود (منابع جدید) | **Azure AI Owner** + **Contributor** برای اشتراک | اشتراک + منبع Foundry |
| استقرار در پروژهٔ کاملاً پیکربندی‌شده | **Reader** برای حساب + **Azure AI User** برای پروژه | حساب + پروژه در Azure Portal |
| فقط آزمایش محلی (بدون استقرار) | **Azure AI User** برای پروژه | پروژه در Azure Portal |

> **نکتهٔ کلیدی:** نقش‌های Azure `Owner` و `Contributor` فقط مجوزهای *مدیریتی* را پوشش می‌دهند (عملیات ARM). برای [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (یا بالاتر) جهت *کنش‌های داده* مانند `agents/write` که برای ایجاد و استقرار عامل‌ها لازم است، نیاز دارید.

## اتصال به پروژهٔ Foundry یا ایجاد آن

![دستورات Foundry Toolkit در Command Palette ویژوال استودیو کد](../../../../../translated_images/fa/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. فشار دهید `Ctrl+Shift+P` → تایپ کنید **Foundry Toolkit: Create Project** → آن را انتخاب کنید.
2. اشتراک **Azure** خود را از فهرست کشویی انتخاب کنید.
3. یک گروه منبع **انتخاب یا ایجاد کنید** (برای مثال، `rg-hosted-agents-workshop`).
4. یک منطقهٔ **انتخاب کنید** که از عامل‌های میزبانی‌شده پشتیبانی کند: `East US`, `West US 2`، یا `Sweden Central`. به [دسترس‌پذیری منطقه‌ای](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. مراجعه کنید (نام پروژه را وارد کنید `workshop-agents`).
6. برای فراهم‌سازی، ۲ تا ۵ دقیقه صبر کنید. اعلان پیشرفت در VS Code ظاهر می‌شود.
7. پس از تکمیل، پروژهٔ شما در نوار کناری **Foundry Toolkit** و در بخش **My Resources**.

![نوار کناری Foundry Toolkit که پروژه را زیر My Resources و گره‌های Models و Agents آن نشان می‌دهد](../../../../../translated_images/fa/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## استقرار مدل و اختصاص RBAC

عامل میزبانی‌شدهٔ شما برای تولید پاسخ به یک مدل هوش مصنوعی نیاز دارد.

#### ماتریس انتخاب مدل
بسته به نیازتان، می‌توانید از میان رده‌های مختلف مدل انتخاب کنید:

| مدل | مناسب برای | هزینه | یادداشت‌ها |
|-------|----------|------|-------|
| `gpt-4.1` | پاسخ‌های باکیفیت و دقیق | بیشتر | بهترین نتایج؛ برای آزمایش نهایی پیشنهاد می‌شود |
| `gpt-4.1-mini/gpt-5-mini` | تکرار سریع با هزینهٔ کمتر | کمتر | برای توسعهٔ کارگاه و آزمایش سریع مناسب است |
| `gpt-4.1-nano` | کارهای سبک | کمترین | مقرون‌به‌صرفه‌ترین گزینه، اما پاسخ‌های ساده‌تری دارد |

1. فشار دهید `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (یا در نوار کناری روی **Model Catalog** در بخش **Developer Tools** → **کلیک کنید**).
2. جست‌وجو کنید **gpt-4.1** در فهرست مدل‌ها.
3. پیدا کنید **OpenAI GPT-4.1-mini** (یا `gpt-5-mini` برای کیفیت بهتر) و کلیک کنید **استقرار**.

![فهرست مدل‌ها که مدل‌های gpt-4.1 موجود برای استقرار در Microsoft Foundry را نشان می‌دهد](../../../../../translated_images/fa/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. در پیکربندی استقرار:
   - **نام استقرار:** مقدار پیش‌فرض را نگه دارید یا نام دلخواهی وارد کنید. **این نام را به خاطر بسپارید.**
   - **مقصد:** انتخاب کنید **Deploy to Foundry Toolkit** → پروژهٔ خود را انتخاب کنید.
5. کلیک کنید **استقرار** و ۱ تا ۳ دقیقه صبر کنید.

> **پیشنهاد:** برای کارگاه از `gpt-4.1-mini/gpt-5-mini` استفاده کنید؛ سریع، مقرون‌به‌صرفه و دارای نتایج خوب است.

### مقادیر خود را یادداشت کنید

پس از استقرار، این دو مقدار را یادداشت کنید (در ماژول ۰۳ به آن‌ها نیاز دارید):

| مقدار | محل یافتن |
|-------|-----------------|
| **نقطهٔ پایانی پروژه** | روی پروژهٔ خود در نوار کناری کلیک کنید ← نمای جزئیات، نشانی اینترنتی را نشان می‌دهد (برای مثال، `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **نام استقرار مدل** | پروژه را باز کنید ← **Models** ← نام کنار مدل مستقرشده (برای مثال، `gpt-4.1-mini/gpt-5-mini`) |

### اختصاص نقش RBAC

> ⚠️ **این مرحله بیش از همه از قلم می‌افتد.** بدون نقش درست، استقرار در ماژول ۰۵ ناموفق خواهد بود.

#### به کدام نقش نیاز دارم؟
بسته به سناریویتان، به ترکیب نقش‌های زیر نیاز دارید:

| سناریو | نقش‌های لازم | محل اختصاص نقش‌ها |
|----------|---------------|----------------------|
| ایجاد پروژهٔ جدید Foundry | **Azure AI Owner** برای منبع Foundry | منبع Foundry در Azure Portal |
| استقرار در پروژهٔ موجود (منابع جدید) | **Azure AI Owner** + **Contributor** برای اشتراک | اشتراک + منبع Foundry |
| استقرار در پروژهٔ کاملاً پیکربندی‌شده | **Reader** برای حساب + **Azure AI User** برای پروژه | حساب + پروژه در Azure Portal |

**نکتهٔ کلیدی:** نقش‌های Azure `Owner` و `Contributor` فقط مجوزهای *مدیریتی* را پوشش می‌دهند. به **Azure AI User** (یا بالاتر) برای *کنش‌های داده* مانند `agents/write` که برای ایجاد و استقرار عامل‌ها لازم است، نیاز دارید.

1. باز کنید [portal.azure.com](https://portal.azure.com).
2. پروژهٔ **Foundry** خود را جست‌وجو کنید؛ روی نتیجه‌ای با نوع **"پروژهٔ Foundry Toolkit"** (کلیک کنید، نه حساب والد).
3. کلیک کنید **کنترل دسترسی (IAM)** در نوار پیمایش سمت چپ.
4. کلیک کنید **+ افزودن** → **افزودن تخصیص نقش**.
5. **زبانهٔ Role:** جست‌وجو کنید **Azure AI User**, آن را انتخاب کنید و روی **بعدی**.
6. **زبانهٔ Members:** انتخاب کنید **کاربر، گروه یا سرویس پرینسیپال** ← کلیک کنید **+ انتخاب اعضا** ← خودتان را پیدا و انتخاب کنید ← روی **انتخاب**.
7. کلیک کنید **بازبینی و اختصاص** → **بازبینی و اختصاص** را دوباره کلیک کنید.
8. **۱ تا ۲ دقیقه صبر کنید** تا تغییر اعمال شود.

> **چرا این نقش؟?** نقش‌های Azure `Owner`/`Contributor` فقط مجوزهای مدیریتی اعطا می‌کنند. نقش **Azure AI User** مجوز `agents/write` کنش دادهٔ لازم برای ایجاد و استقرار عامل‌ها را اعطا می‌کند. به [مستندات RBAC مربوط به Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![صفحهٔ کنترل دسترسی IAM در Azure Portal که تخصیص نقش Azure AI User را نشان می‌دهد](../../../../../translated_images/fa/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ مسیر B - محلی / ردهٔ رایگان (بدون نیاز به اشتراک Azure)</strong></summary>

### Foundry Local

Foundry Local به شما امکان می‌دهد مدل‌های هوش مصنوعی را روی دستگاه خود اجرا کنید؛ بدون نیاز به حساب ابری. می‌توانید از طریق فهرست مدل‌ها و با Foundry Toolkit به مدل‌های Foundry Local دسترسی داشته باشید، به این صورت:

1. به افزونهٔ Foundry Toolkit بروید.
2. در پیمایش Foundry Toolkit به بخش **Developer Tools** > بروید و **Model Catalog**
3. را انتخاب کنید **در پنجرهٔ جدید، از نوار پیمایش** local 
4. را انتخاب کنید. **به پایین پیمایش کنید تا به,** Phi 4 Mini **برسید و روی دکمهٔ** افزودن
5. کلیک کنید؛ پنجره‌ای باز می‌شود که نشان می‌دهد مدل در حال بارگیری است. پس از بارگیری مدل، می‌توانید به مرحلهٔ بعد بروید.

</details>

### ✅ نقطهٔ بررسی


- [ ] `Ctrl+Shift+P` → «Foundry Toolkit» دستورات موجود را نشان می‌دهد
- [ ] افزونهٔ Foundry Toolkit نصب شده و نوار کناری بدون خطا بارگیری می‌شود
- [ ] VS Code باز می‌شود و درست اجرا می‌شود
- [ ] `python --version` نسخهٔ 3.12 یا بالاتر را نشان می‌دهد
- [ ] نماد Foundry Toolkit در نوار فعالیت VS Code قابل مشاهده است
- [ ] **مسیر A:** `az login` با موفقیت انجام می‌شود و اشتراک فعال است
- [ ] **مسیر B:** Foundry Local در حال اجرا است (`foundry local status`)
- [ ] **مسیر A:** پروژهٔ Foundry در نوار کناری قابل مشاهده است، مدل مستقر شده و نقش Azure AI User اختصاص یافته است
- [ ] **مسیر B:** Foundry Local به همراه یک مدل در حال اجرا است
- [ ] این موارد را یادداشت کرده‌اید: **نقطهٔ پایانی** و **نام استقرار مدل**



**قبلی:** [۰۰ - پیش‌نیازها](00-prerequisites.md) · **بعدی:** [۰۲ - ایجاد عامل میزبانی‌شده →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**سلب مسئولیت**:
این سند با استفاده از سرویس ترجمه هوش مصنوعی [Co-op Translator](https://github.com/Azure/co-op-translator) ترجمه شده است. در حالی که ما در تلاش برای دقت هستیم، لطفاً توجه داشته باشید که ترجمه‌های خودکار ممکن است شامل خطاها یا نادرستی‌هایی باشند. سند اصلی به زبان مادری خود باید به عنوان منبع معتبر در نظر گرفته شود. برای اطلاعات حیاتی، ترجمه حرفه‌ای انسانی توصیه می‌شود. ما در قبال هرگونه سوء تفاهم یا برداشت نادرست ناشی از استفاده از این ترجمه مسئولیتی نداریم.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->