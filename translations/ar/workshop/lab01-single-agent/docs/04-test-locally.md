# الوحدة 4 - الاختبار محليًا

⏱️ ~10 دقائق

في هذه الوحدة، ستشغّل وكيلك محليًا وتتحقق من عمله على النحو الصحيح باستخدام **اختبارات وظيفية لمسار النجاح**. ستستخدم Agent Inspector (واجهة مرئية) أو طلبات HTTP مباشرة للتأكد من أن الوكيل ينتج استجابات دقيقة ومنظمة.

### سير عمل الاختبار المحلي

```mermaid
flowchart TD
    A["Start agent server"] --> B["Open Agent Inspector"]
    B --> C["Send test input"]
    C --> D["Agent produces 
    structured output"]
    D --> E["Validate output 
    against expected behavior"]
    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## الخيار 1: اضغط F5 - تصحيح الأخطاء باستخدام Agent Inspector (موصى به)

### بدء مصحح الأخطاء

1. افتح مجلد **executive-summary-agent/** مباشرةً في VS Code (`File → Open Folder`).
2. افتح لوحة **Run and Debug** التشغيل وتصحيح الأخطاء (`Ctrl+Shift+D`).
3. اختر **Debug Local Agent HTTP Server** من القائمة المنسدلة.
4. اضغط **F5** (أو انقر على ▶ بدء تصحيح الأخطاء).

> ⚠️ **مهم: اختر مفسّر Python**
> إذا ظهرت لك الرسالة "ModuleNotFoundError" أو تعذّر بدء مصحح الأخطاء، فيجب أن تطلب من VS Code استخدام بيئتك الافتراضية:
  > 1. اضغط `Ctrl+Shift+P` $\سهم لليمين$ اكتب **Python: Select Interpreter**.
  > 2. اختر المفسّر الموجود داخل مجلد `.venv` في مشروعك (على سبيل المثال، `.\.venv\Scripts\python.exe` على Windows).
  > 3. أعد تشغيل جلسة تصحيح الأخطاء.
> إذا استمرت الأخطاء في الظهور، فحدّث ملفك يدويًا `tasks.json` على النحو التالي:
  > 1. انتقل إلى `.vscode/tasks.json` الملف
  > 2. انتقل إلى المهمة المعنونة: `Run Agent HTTP Server`
  > 3. حدّث قيمة الأمر على النحو التالي:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### ما الذي يحدث

1. يبدأ خادم HTTP على `http://localhost:8088/responses`.
2. تُفتح لوحة **Agent Inspector** تلقائيًا - وهي واجهة دردشة مرئية للاختبار.
3. تكون نقاط التوقف مفعّلة في `main.py`.

راقب Terminal بحثًا عن:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **إذا لم تفتح Agent Inspector:** اضغط `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector متصل بـ localhost:8088 ويعرض استجابة ملخص تنفيذي](../../../../../translated_images/ar/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *قد تعرض لقطة الشاشة العلامة التجارية الأقدم «AI TOOLKIT» من إصدار سابق للإضافة.*

---

## الخيار 2: الاختبار عبر Terminal (بديل)

شغّل الوكيل في نافذة طرفية، وأرسل الطلبات من نافذة أخرى:

```bash
# Terminal 1: Start agent
cd executive-summary-agent/
source .venv/bin/activate
python main.py
```

```bash
# Terminal 2: Send test (curl)
curl -sS -X POST http://localhost:8088/responses \
  -H "Content-Type: application/json" \
  -d '{"input": "The API latency increased due to thread pool exhaustion caused by sync calls in v3.2.", "stream": false}'
```

---

## اختبارات السيناريوهات: التحقق الوظيفي لمسار النجاح

شغّل **السيناريوهات الثلاثة** أدناه. تتحقق هذه السيناريوهات من أن وكيلك ينتج مخرجات صحيحة ومنظمة للمدخلات الواقعية.

![لوحة Run and Debug في VS Code تعرض Agent Inspector قيد التشغيل مع استجابة ملخص تنفيذي](../../../../../translated_images/ar/04-local-testing.0c9b1b37b14b0b25.webp)

### السيناريو 1: حادثة تقنية المعلومات - ارتفاع زمن استجابة واجهة API

**المدخلات:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**السلوك المتوقع:**
- ✅ يتبع بنية «الملخص التنفيذي» (ما الذي حدث / الأثر على الأعمال / الخطوة التالية)
- ✅ لا يستخدم مصطلحات تقنية (لا «thread pool»، ولا «/orders»، ولا «v3.2»)
- ✅ يوضح الأثر على الأعمال بوضوح (مثلًا، واجه المستخدمون تأخيرات)
- ✅ يتضمن خطوة تالية (مثلًا، نُشر الإصلاح وأُجريَت مراقبة)

---

### السيناريو 2: خط أنابيب البيانات - فشل ETL

**المدخلات:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**السلوك المتوقع:**
- ✅ يلخّص فشل تحديث البيانات بلغة واضحة
- ✅ يذكر أثر ذلك على لوحة معلومات APAC
- ✅ يتضمن خطوة تالية للمعالجة
- ✅ لا يذكر «ETL» أو «schema» أو أي مصطلحات تقنية أخرى

---

### السيناريو 3: الأمان - بيانات اعتماد مكشوفة

**المدخلات:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**السلوك المتوقع:**
- ✅ يصف مشكلة أمان/بيانات الاعتماد بلغة مناسبة للمديرين التنفيذيين
- ✅ يوضح المخاطر المحتملة (الوصول غير المصرح به)
- ✅ يذكر إجراء المعالجة (تدوير بيانات الاعتماد والتدقيق)
- ✅ لا يتضمن مصطلحات مثل «static analysis» أو «commit history» أو «hardcoded»

---

## معايير التحقق

تحقق مما يلي لكل سيناريو:

| # | المعيار | شرط النجاح |
|---|----------|---------------|
| 1 | **البنية** | تستخدم الاستجابة تنسيق «الملخص التنفيذي» مع النقاط الثلاث كلها |
| 2 | **اللغة الواضحة** | لا توجد مصطلحات تقنية قد لا يفهمها أحد المديرين التنفيذيين |
| 3 | **الدقة** | يعكس الملخص المدخلات، دون تفاصيل مختلقة |
| 4 | **الإيجاز** | يقل طول الاستجابة عن 100 كلمة |
| 5 | **الخطوة التالية** | يُذكر إجراء أو تدبير واضح |

---

## تلميحات لتصحيح الأخطاء

| المشكلة | الحل |
|-------|-----|
| لا يبدأ الوكيل | تحقق من `.env` القيم، وتأكد من تفعيل البيئة الافتراضية، وشغّل `pip install -r requirements.txt` |
| استجابة فارغة أو عامة | راجع التعليمات في `main.py` - تأكد من تحديد تنسيق المخرجات |
| تتضمن الاستجابة مصطلحات تقنية | عزّز قواعد «إزالة المصطلحات التقنية» في التعليمات |
| لا تفتح Agent Inspector | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| أخطاء النموذج في Terminal | تحقق من أن `AZURE_AI_MODEL_DEPLOYMENT_NAME` مطابق تمامًا (مع مراعاة حالة الأحرف) |

---

### ✅ نقطة تحقق

- [ ] يبدأ الوكيل محليًا دون أخطاء
- [ ] تفتح Agent Inspector وتعرض واجهة دردشة (إذا كنت تستخدم F5)
- [ ] **السيناريو 1** (حادثة تقنية المعلومات) - ملخص تنفيذي منظم وخالٍ من المصطلحات التقنية
- [ ] **السيناريو 2** (خط أنابيب البيانات) - ملخص مناسب يوضح الأثر على الأعمال
- [ ] **السيناريو 3** (تنبيه أمني) - توضيح مناسب للمخاطر
- [ ] تتبع جميع الاستجابات بنية المخرجات المحددة

> **احفظ استجاباتك** (انسخها أو التقط صورة للشاشة) - ستقارنها بنتائج السحابة في الوحدة 06.

---

**السابق:** [03 - الإعداد وكتابة التعليمات البرمجية](03-configure-and-code.md) · **التالي:** [05 - النشر إلى Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**تنويه**:
تمت ترجمة هذا المستند باستخدام خدمة الترجمة بالذكاء الاصطناعي [Co-op Translator](https://github.com/Azure/co-op-translator). بينما نسعى للدقة، يرجى العلم أن الترجمات الآلية قد تحتوي على أخطاء أو عدم دقة. يجب اعتبار المستند الأصلي بلغته الأصلية المصدر الرسمي والمعتمد. للمعلومات الهامة، يُنصح بالاستعانة بترجمة بشرية محترفة. نحن غير مسؤولين عن أي سوء فهم أو تفسير ناتج عن استخدام هذه الترجمة.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->