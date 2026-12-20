# الوحدة 5 - الاختبار محليًا

⏱️ ~15 دقيقة

في هذه الوحدة، ستشغّل سير عمل الوكلاء المتعددين محليًا، وتختبره باستخدام Agent Inspector، وتتحقق من أن الوكلاء الأربعة وأداة MCP تعمل جميعها بشكل صحيح قبل النشر.

---

## الخطوة 1: بدء تشغيل خادم الوكلاء

### الخيار أ: استخدام مهمة VS Code (موصى به)

1. افتح `workshop/lab02-multi-agent/PersonalCareerCopilot/` كمجلد في VS Code.
2. اضغط `Ctrl+Shift+P` → اكتب **Tasks: Run Task** → اختر **Run Agent HTTP Server**.
3. تبدأ المهمة تشغيل الخادم مع إرفاق debugpy على المنفذ `5679` وتشغيل الوكيل على المنفذ `8088`.
4. انتظر حتى يعرض الإخراج رسالة بدء التشغيل، تليها رسالة الجاهزية الخاصة بالخادم (قد تظهر أسطر سجل أخرى بينهما):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### الخيار ب: استخدام F5 (وضع التصحيح)

1. اضغط `F5` → اختر **Debug Local Agent HTTP Server**.
2. يبدأ الخادم مع دعم كامل لنقاط التوقف، وهو مفيد لفحص استجابات MCP أو مخرجات الوكيل.

---

## الخطوة 2: فتح Agent Inspector

1. اضغط `Ctrl+Shift+P` → اكتب **Foundry Toolkit: Open Agent Inspector**.
2. يفتح Agent Inspector كلوحة في VS Code متصلة بـ `http://localhost:8088`.
3. ينبغي أن ترى واجهة الوكيل جاهزة لتلقي الرسائل.

![Agent Inspector مفتوح وجاهز - تعرض Playground رسالة الترحيب](../../../../../translated_images/ar/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **إذا لم يفتح Agent Inspector:** تأكد من بدء تشغيل الخادم بالكامل (وأنك ترى `Running on http://0.0.0.0:8088` السجل). إذا كان المنفذ 5679 مشغولًا، فراجع [الوحدة 8 - استكشاف الأخطاء وإصلاحها](08-troubleshooting.md).

---

## الخطوة 2ب: (اختياري) فتح عارض سير العمل

تتضمن Foundry Toolkit أداة **Workflow Visualizer** في الوقت الفعلي، تعرض كيفية تفاعل الوكلاء أثناء تنفيذ الرسم البياني. وهذا مفيد خصوصًا لتصحيح أخطاء الوكلاء المتعددين.

1. اضغط `Ctrl+Shift+P` → اكتب **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. ستُفتح علامة تبويب جديدة في VS Code تعرض رسم التنفيذ البياني المباشر.
3. أثناء إرسال الرسائل في Agent Inspector، يُحدّث العارض تلقائيًا؛ إذ تشير العقد الخضراء إلى اكتمال الوكلاء، وتُظهر الحواف المتحركة تدفق البيانات بينها.

> **تعارض في المنفذ:** إذا كان منفذ العارض قيد الاستخدام بالفعل، فغيّره في إعدادات VS Code ← **Extensions** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## الخطوة 3: تشغيل اختبارات أولية

شغّل هذين الاختبارين بالترتيب. يختبر كل منهما أجزاءً أكبر تدريجيًا من سير العمل.

### الاختبار 1: سيرة ذاتية أساسية + وصف وظيفي

الصق النص التالي في Agent Inspector:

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

**بنية المخرجات المتوقعة:**

ينبغي أن يتضمن الرد مخرجات الوكلاء الأربعة بالتتابع:

1. **مخرجات Resume Parser** - قسمان معنَونان: `[PARSED RESUME]` (ملف المرشح الشخصي مع تجميع المهارات) و `[JOB DESCRIPTION PASS-THROUGH]` (نص JD الحرفي الذي يُمرَّر إلى JD Agent)
2. **مخرجات JD Agent** - متطلبات منظَّمة تفصل بين المهارات المطلوبة والمفضلة
3. **مخرجات Matching Agent** - درجة الملاءمة (0-100) مع تفصيلها والمهارات المتطابقة والمهارات الناقصة والفجوات
4. **مخرجات Gap Analyzer** - بطاقات فجوات فردية لكل مهارة ناقصة، تتضمن روابط Microsoft Learn

![يعرض Agent Inspector ردًا كاملًا يتضمن درجة الملاءمة وبطاقات الفجوات وروابط Microsoft Learn](../../../../../translated_images/ar/05-inspector-test1-complete-response.8c63a52995899333.webp)

![لوحة رد Agent Inspector تعرض موارد التعلم مع روابط Microsoft Learn](../../../../../translated_images/ar/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### ما يجب التحقق منه في الاختبار 1

| التحقق | المتوقع | اجتاز؟ |
|-------|----------|-------|
| يتضمن الرد درجة ملاءمة | رقم بين 0 و100 مع تفصيل الدرجة | |
| المهارات المتطابقة مدرجة | Python وCI/وCD (جزئي)، وما إلى ذلك. | |
| المهارات الناقصة مدرجة | Azure وKubernetes وTerraform، وما إلى ذلك. | |
| توجد بطاقة فجوة لكل مهارة ناقصة | بطاقة واحدة لكل مهارة | |
| روابط Microsoft Learn موجودة | روابط `learn.microsoft.com` حقيقية | |
| لا توجد رسائل خطأ في الرد | مخرجات منظَّمة وواضحة | |

### الاختبار 2: حالة حدية - مرشح ذو ملاءمة عالية

الصق سيرة ذاتية تتطابق بدرجة كبيرة مع JD للتحقق من تعامل GapAnalyzer مع حالات الملاءمة العالية:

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

**السلوك المتوقع:**
- ينبغي أن تكون درجة الملاءمة **80+** (80 أو أكثر (تتطابق معظم المهارات))
- ينبغي أن تركّز بطاقات الفجوات على التحسين/والاستعداد للمقابلة بدلًا من التعلم التأسيسي
- تنص تعليمات GapAnalyzer على ما يلي: «إذا كانت درجة الملاءمة >80، فركّز على التحسين/والاستعداد للمقابلة»

---

## الخطوة 4: الاختبار باستخدام بياناتك (اختياري)

جرّب لصق سيرتك الذاتية ووصف وظيفي حقيقي. يساعدك ذلك على التحقق مما يلي:

- يتعامل الوكلاء مع تنسيقات السير الذاتية المختلفة (الزمني والوظيفي والهجين)
- يتعامل JD Agent مع أنماط JD المختلفة (النقاط والعناوين والفقرات المنظَّمة)
- تعيد أداة MCP موارد ذات صلة بالمهارات الفعلية
- تُخصَّص بطاقات الفجوات لتناسب خلفيتك تحديدًا

> **الخصوصية - المسار أ (سحابة Foundry):** يُرسل نص السيرة الذاتية وJD إلى نشر Azure OpenAI الخاص بك لإجراء الاستدلال. ولا تسجّله البنية التحتية لورشة العمل أو تخزّنه. استخدم أسماءً بديلة (مثل «Jane Doe») إذا كنت تفضّل ذلك.
>
> **الخصوصية - المسار ب (Foundry Local):** تُنفّذ عمليات الاستدلال للوكلاء الأربعة بالكامل على جهازك. ولا يغادر نص سيرتك الذاتية ووصفك الوظيفي **جهازك مطلقًا**. الاتصال الخارجي الوحيد هو أن أداة MCP تجلب الموارد من `https://learn.microsoft.com/api/mcp`؛ ولا يتضمن هذا الاستعلام سوى اسم المهارة، وليس بياناتك الشخصية.

---

### نقطة التحقق

- [ ] بدأ الخادم بنجاح على المنفذ `8088` (يُظهر السجل `Running on http://0.0.0.0:8088`)
- [ ] تم فتح Agent Inspector والاتصال بالوكيل
- [ ] الاختبار 1: رد كامل يتضمن درجة الملاءمة والمهارات المتطابقة/والمهارات الناقصة وبطاقات الفجوات وروابط Microsoft Learn
- [ ] الاختبار 2: يحصل المرشح ذو الملاءمة العالية على درجة 80 أو أكثر مع توصيات تركّز على التحسين
- [ ] جميع بطاقات الفجوات موجودة (بطاقة واحدة لكل مهارة ناقصة، دون اقتطاع)
- [ ] لا توجد أخطاء أو آثار مكدس في طرفية الخادم

---

**السابق:** [04 - أنماط التنسيق](04-orchestration-patterns.md) · **التالي:** [06 - النشر إلى Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**تنويه**:
تمت ترجمة هذا المستند باستخدام خدمة الترجمة بالذكاء الاصطناعي [Co-op Translator](https://github.com/Azure/co-op-translator). بينما نسعى للدقة، يرجى العلم أن الترجمات الآلية قد تحتوي على أخطاء أو عدم دقة. يجب اعتبار المستند الأصلي بلغته الأصلية المصدر الرسمي والمعتمد. للمعلومات الهامة، يُنصح بالاستعانة بترجمة بشرية محترفة. نحن غير مسؤولين عن أي سوء فهم أو تفسير ناتج عن استخدام هذه الترجمة.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->