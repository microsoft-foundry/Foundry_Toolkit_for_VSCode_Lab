# الإعداد: الإضافة والمشروع والنموذج

⏱️ ~15 دقيقة

في هذه الوحدة، ستثبّت إضافة Foundry Toolkit وتتحقق منها، وتنشئ (أو تتصل بـ) مشروع Foundry، ثم تنشر نموذجًا سيستخدمه وكيلك.

## الخطوة 1: تثبيت Foundry Toolkit

**Foundry Toolkit for VS Code** هي الإضافة الأساسية لهذه الورشة. توفر إنشاء المشاريع ونشر النماذج وإعداد هياكل الوكلاء والاختبار المحلي (Agent Inspector)والنشر السحابي، كل ذلك من VS Code.

1. افتح VS Code ثم اضغط `Ctrl+Shift+X` لفتح لوحة **الإضافات** .
2. ابحث عن **Foundry Toolkit**.
3. ثبّت **Foundry Toolkit for VS Code** (الناشر: Microsoft، المعرّف: `ms-windows-ai-studio.windows-ai-studio`).
4. بعد التثبيت، يظهر رمز **Foundry Toolkit** في شريط النشاط (الشريط الجانبي الأيسر).

> *ملاحظة: قد يظهر في شريط النشاط النص «AI TOOLKIT» في الإصدارات الأقدم من الإضافة. الوظائف متطابقة.*

![رمز Foundry Toolkit محدد في شريط النشاط في VS Code، ويعرض الشريط الجانبي مواردي (المشروع مع النماذج والوكلاء والأدوات والمعرفة والتقييمات) وأدوات المطور](../../../../../translated_images/ar/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## الخطوة 2: الإعداد وفقًا لنوع وصولك

> **اختر المسار المناسب:** وسّع القسم أدناه الذي يطابق إعدادك. ما عليك سوى إكمال **مسار واحد** .

<details>
<summary><strong>🅰️ المسار A - سحابة Azure (يتطلب اشتراك Azure)</strong></summary>

### Azure CLI

1. ثبّته من [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. تحقق من الإصدار: `az --version` (توقّع الإصدار 2.80.0 أو أحدث).
3. سجّل الدخول: `az login`

### خيارات المصادقة

يستخدم [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) الطريقة [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) التي تجرّب عدة أساليب مصادقة بالترتيب. اختر ما يناسب بيئتك:

#### الخيار 1: حسابات VS Code (موصى به للورش)
1. انقر رمز **الحسابات** على شكل (شخص) في الزاوية السفلية اليسرى من VS Code.
2. اختر **تسجيل الدخول لاستخدام Microsoft Foundry** (أو **تسجيل الدخول باستخدام Azure**).
3. سيُفتح متصفح؛ سجّل الدخول باستخدام حساب Azure الذي لديه حق الوصول إلى اشتراكك.
4. ارجع إلى VS Code. ينبغي أن يظهر اسم حسابك في الزاوية السفلية اليسرى.

#### الخيار 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### الخيار 3: كيان الخدمة (مؤسسة/CI)
في البيئات المقيّدة أو CI/وCD، عيّن متغيرات البيئة هذه في ملف `.env` :
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **كيف `DefaultAzureCredential` تعمل:** تجرّب متغيرات البيئة أولًا، ثم الهوية المُدارة، ثم تسجيل الدخول إلى VS Code، ثم Azure CLI، وتستخدم أول طريقة تنجح. راجع [مستندات سلسلة بيانات الاعتماد](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. التثبيت: `winget install microsoft.azd` (Windows) أو راجع [مستندات التثبيت](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. تحقق من الإصدار: `azd version`
3. سجّل الدخول: `azd auth login`

### Docker Desktop (اختياري)

لا تحتاج إلى Docker إلا إذا أردت إنشاء الحاويات محليًا. تتولى إضافة Foundry إنشاءها تلقائيًا أثناء النشر.

1. ثبّته من [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. تحقق من الإصدار: `docker info`

### اشتراك Azure وRBAC

1. سجّل الدخول إلى [portal.azure.com](https://portal.azure.com).
2. انتقل إلى **الاشتراكات** وتأكد من أن اشتراكًا واحدًا على الأقل **نشط**.
3. دوّن **معرّف الاشتراك** فستحتاج إليه في الوحدة 01.

![جزء الاشتراكات في مدخل Azure، ويعرض اشتراكًا نشطًا مع معرّف الاشتراك](../../../../../translated_images/ar/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### جدول سيناريوهات RBAC

[الوكيل المستضاف](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) يتطلب النشر **أذونات إجراءات البيانات** التي لا تتضمنها أدوار Azure القياسية `Owner` و `Contributor` الأدوار **لا** استخدم الجدول أدناه لتحديد الأدوار المطلوبة:

| السيناريو | الأدوار المطلوبة | موضع تعيينها |
|----------|---------------|----------------------|
| إنشاء مشروع Foundry جديد | **Azure AI Owner** على مورد Foundry | مورد Foundry في مدخل Azure |
| النشر إلى مشروع موجود (موارد جديدة) | **Azure AI Owner** + **Contributor** على الاشتراك | الاشتراك ومورد Foundry |
| النشر إلى مشروع مُهيأ بالكامل | **Reader** على الحساب و **Azure AI User** على المشروع | الحساب والمشروع في مدخل Azure |
| الاختبار المحلي فقط (دون نشر) | **Azure AI User** على المشروع | المشروع في مدخل Azure |

> **النقطة الأساسية:** أدوار Azure `Owner` و `Contributor` لا تغطي إلا *الإدارة* والأذونات (عمليات ARM). تحتاج إلى [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (أو دور أعلى) لـ *إجراءات البيانات* مثل `agents/write` إنشاء الوكلاء ونشرهم، وهي صلاحية مطلوبة لذلك.

## الاتصال بمشروع Foundry أو إنشاؤه

![أوامر Foundry Toolkit في لوحة أوامر VS Code](../../../../../translated_images/ar/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. اضغط `Ctrl+Shift+P` ← اكتب **Foundry Toolkit: Create Project** ← حدده.
2. اختر **اشتراك Azure** من القائمة المنسدلة.
3. اختر مجموعة موارد أو أنشئ **مجموعة موارد** (مثلًا، `rg-hosted-agents-workshop`).
4. اختر **منطقة** تدعم الوكلاء المستضافين: `East US`, `West US 2`، أو `Sweden Central`. راجع [توفر المناطق](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. أدخل اسم المشروع (مثلًا، `workshop-agents`).
6. انتظر من دقيقتين إلى 5 دقائق حتى يكتمل التوفير. سيظهر إشعار بالتقدم في VS Code.
7. عند اكتمال العملية، سيظهر مشروعك في الشريط الجانبي **Foundry Toolkit** ضمن **مواردي**.

![الشريط الجانبي لـ Foundry Toolkit، ويعرض المشروع ضمن مواردي مع عقدتي النماذج والوكلاء](../../../../../translated_images/ar/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## نشر نموذج وتعيين RBAC

يحتاج وكيلك المستضاف إلى نموذج ذكاء اصطناعي لإنشاء الردود.

#### مصفوفة اختيار النماذج
يمكنك الاختيار من بين مستويات مختلفة للنماذج وفقًا لاحتياجاتك:

| النموذج | الأنسب لـ | التكلفة | ملاحظات |
|-------|----------|------|-------|
| `gpt-4.1` | ردود عالية الجودة ودقيقة | أعلى | أفضل النتائج، موصى به للاختبار النهائي |
| `gpt-4.1-mini/gpt-5-mini` | تكرار سريع وتكلفة أقل | أقل | مناسب للتطوير في الورش والاختبار السريع |
| `gpt-4.1-nano` | مهام بسيطة | الأدنى | الأكثر توفيرًا، لكن ردوده أبسط |

1. اضغط `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (أو انقر **كتالوج النماذج** في الشريط الجانبي ضمن **أدوات المطور** → **استكشاف**).
2. ابحث عن **gpt-4.1** في الكتالوج.
3. اعثر على **OpenAI GPT-4.1-mini** (أو `gpt-5-mini` للحصول على جودة أفضل) وانقر **نشر**.

![كتالوج النماذج، ويعرض نماذج gpt-4.1 المتاحة للنشر في Microsoft Foundry](../../../../../translated_images/ar/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. في إعدادات النشر:
   - **اسم النشر:** اترك الاسم الافتراضي أو أدخل اسمًا مخصصًا. **تذكّر هذا الاسم.**
   - **الوجهة:** اختر **النشر إلى Foundry Toolkit** ← اختر مشروعك.
5. انقر **نشر** وانتظر من دقيقة إلى 3 دقائق.

> **توصية:** استخدم `gpt-4.1-mini/gpt-5-mini` للوَرشة؛ فهو سريع وميسور التكلفة ويقدّم نتائج جيدة.

### دوّن قيمك

بعد النشر، دوّن هاتين القيمتين (فستحتاج إليهما في الوحدة 03):

| القيمة | مكان العثور عليها |
|-------|-----------------|
| **عنوان المشروع** | انقر مشروعك في الشريط الجانبي ← يعرض جزء التفاصيل عنوان URL (مثلًا، `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **اسم نشر النموذج** | وسّع المشروع ← **النماذج** ← الاسم المجاور للنموذج الذي نشرته (مثلًا، `gpt-4.1-mini/gpt-5-mini`) |

### تعيين دور RBAC

> ⚠️ **هذه هي الخطوة التي تُنسى غالبًا.** من دون الدور الصحيح، سيفشل النشر في الوحدة 05.

#### ما الدور الذي أحتاج إليه؟
بحسب سيناريوك، تحتاج إلى مجموعات الأدوار التالية:

| السيناريو | الأدوار المطلوبة | موضع تعيينها |
|----------|---------------|----------------------|
| إنشاء مشروع Foundry جديد | **Azure AI Owner** على مورد Foundry | مورد Foundry في مدخل Azure |
| النشر إلى مشروع موجود (موارد جديدة) | **Azure AI Owner** + **Contributor** على الاشتراك | الاشتراك ومورد Foundry |
| النشر إلى مشروع مُهيأ بالكامل | **Reader** على الحساب و **Azure AI User** على المشروع | الحساب والمشروع في مدخل Azure |

**النقطة الأساسية:** أدوار Azure `Owner` و `Contributor` لا تغطي إلا *الإدارة* والأذونات. تحتاج إلى **Azure AI User** (أو دور أعلى) لـ *إجراءات البيانات* مثل `agents/write` المطلوبة لإنشاء الوكلاء ونشرهم.

1. افتح [portal.azure.com](https://portal.azure.com).
2. ابحث عن **اسم مشروع Foundry** ← انقر النتيجة من النوع **"مشروع Foundry Toolkit"** (وليس الحساب الأصلي).
3. انقر **التحكم في الوصول (IAM)** في جزء التنقل الأيسر.
4. انقر **+ إضافة** → **إضافة تعيين دور**.
5. **علامة تبويب الدور:** ابحث عن **Azure AI User**, حدده، ثم انقر **التالي**.
6. **علامة تبويب الأعضاء:** اختر **مستخدم أو مجموعة أو كيان خدمة** ← انقر **+ تحديد الأعضاء** ← اعثر على نفسك وحددها ← انقر **تحديد**.
7. انقر **مراجعة وتعيين** → **مراجعة وتعيين** مرة أخرى.
8. **انتظر دقيقة أو دقيقتين** حتى ينتشر التغيير.

> **سبب الحاجة إلى هذا الدور?** أدوار Azure `Owner`/`Contributor` لا تمنح إلا أذونات الإدارة. أما دور **Azure AI User** فيمنح `agents/write` إجراء البيانات اللازم لإنشاء الوكلاء ونشرهم. راجع [مستندات RBAC في Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![صفحة التحكم في الوصول IAM في مدخل Azure، وتعرض تعيين دور Azure AI User](../../../../../translated_images/ar/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ المسار B - محلي / المستوى المجاني (لا حاجة إلى اشتراك Azure)</strong></summary>

### Foundry Local

يتيح لك Foundry Local تشغيل نماذج الذكاء الاصطناعي على جهازك، دون الحاجة إلى حساب سحابي. يمكنك الوصول إلى نماذج Foundry Local باستخدام Foundry Toolkit عبر كتالوج النماذج كما يلي:

1. انتقل إلى إضافة Foundry Toolkit.
2. في التنقل ضمن Foundry Toolkit، انتقل إلى **أدوات المطور** > واختر **كتالوج النماذج**
3. في النافذة الجديدة، اختر **محلي** من شريط التنقل. 
4. مرّر إلى **Phi 4 Mini,** وانقر **زر الإضافة** ستظهر نافذة منبثقة تشير إلى أن النموذج قيد التنزيل.
5. بعد تنزيل النموذج، يمكنك الانتقال إلى الخطوة التالية.

</details>

### ✅ نقطة تحقق


- [ ] `Ctrl+Shift+P` ← يعرض «Foundry Toolkit» الأوامر المتاحة
- [ ] إضافة Foundry Toolkit مثبتة والشريط الجانبي يُحمّل دون أخطاء
- [ ] يفتح VS Code ويعمل بشكل صحيح
- [ ] `python --version` يعرض الإصدار 3.12 أو أحدث
- [ ] رمز Foundry Toolkit ظاهر في شريط النشاط في VS Code
- [ ] **المسار A:** `az login` يعمل بنجاح، والاشتراك نشط
- [ ] **المسار B:** يعمل Foundry Local (`foundry local status`)
- [ ] **المسار A:** مشروع Foundry ظاهر في الشريط الجانبي، والنموذج منشور، ودور Azure AI User معيّن
- [ ] **المسار B:** يعمل Foundry Local مع نموذج
- [ ] دوّنت **عنوان** و **اسم نشر النموذج**



**السابق:** [00 - المتطلبات الأساسية](00-prerequisites.md) · **التالي:** [02 - إنشاء وكيل مستضاف →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**تنويه**:
تمت ترجمة هذا المستند باستخدام خدمة الترجمة بالذكاء الاصطناعي [Co-op Translator](https://github.com/Azure/co-op-translator). بينما نسعى للدقة، يرجى العلم أن الترجمات الآلية قد تحتوي على أخطاء أو عدم دقة. يجب اعتبار المستند الأصلي بلغته الأصلية المصدر الرسمي والمعتمد. للمعلومات الهامة، يُنصح بالاستعانة بترجمة بشرية محترفة. نحن غير مسؤولين عن أي سوء فهم أو تفسير ناتج عن استخدام هذه الترجمة.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->