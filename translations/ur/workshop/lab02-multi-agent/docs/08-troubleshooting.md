# ماڈیول 8 - خرابیوں کا ازالہ

یہ ماڈیول ملٹی ایجنٹ ورک فلو سے متعلق عام غلطیوں، ان کے حل اور ڈیبگنگ کی حکمتِ عملیوں کا احاطہ کرتا ہے۔

## ایجنٹ کے آؤٹ پٹ کے مسائل

### GapAnalyzer کہتا ہے: “میرے پاس اب بھی مماثل رپورٹ نہیں ہے”

**علامت:** GapAnalyzer کا جواب آپ سے “Missing Skills” اور “Certification Gaps” والی مماثل رپورٹ پیسٹ کرنے کو کہتا ہے۔ ایسا تب بھی ہوتا ہے جب آپ نے ریزیومے اور ملازمت کی تفصیل، دونوں بھیجی ہوں۔

**وجہ:** JD کا متن آگے JD Agent کو نہیں بھیجا گیا۔ `context_mode="last_agent"`, `resume_executor` ہی واحد executor ہے جو صارف کا اصل پیغام دیکھتا ہے۔ اگر `RESUME_PARSER_INSTRUCTIONS` اپنے آؤٹ پٹ میں JD کا متن شامل نہیں کرتا، تو JD Agent کے پاس تجزیے کے لیے کوئی JD نہیں ہوگا، MatchingAgent مطابقت کا اسکور نہیں نکال سکے گا، اور GapAnalyzer کو بے معنی اِن پٹ ملے گا۔

**تشخیص:**

سرور لاگز میں MatchingAgent span تلاش کریں۔ اگر اس میں یہ ہو:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
تو آگے بھیجنے کا عمل غائب ہے یا خراب ہے۔

**حل:** تصدیق کریں کہ `RESUME_PARSER_INSTRUCTIONS` میں `main.py` ایک `[JOB DESCRIPTION PASS-THROUGH]` سیکشن اور یہ اصول موجود ہیں:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
یہ بھی تصدیق کریں کہ `JOB_DESCRIPTION_INSTRUCTIONS` میں ایک `[PARSED RESUME PASS-THROUGH]` relay اصول موجود ہے:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
اگر ان میں سے کوئی ہدایتی بلاک scaffold wizard کا عارضی نمونہ ہے، تو اسے مکمل ورژن سے بدل دیں جو [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent کا آؤٹ پٹ ہے: “Cannot compute fit score - no JD provided”

یہ وہی بنیادی وجہ ہے جو اوپر بیان ہوئی ہے۔ MatchingAgent کو JD Agent کا آؤٹ پٹ تو ملا، لیکن `[PARSED RESUME PASS-THROUGH]` سیکشن غائب تھا یا خالی تھا، اس لیے یہ دونوں پروفائلز کا موازنہ نہیں کر سکا۔ تصدیق کریں کہ:
1. `JOB_DESCRIPTION_INSTRUCTIONS` میں relay اصول شامل ہے: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` ایجنٹ کو ہدایت ہے کہ وہ `[JD REQUIREMENTS]` اور `[PARSED RESUME PASS-THROUGH]` سیکشنز تلاش کرے۔

دونوں ہدایتی بلاکس کو مکمل ورژنز سے بدل دیں جو [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### جواب دو بار ظاہر ہوتا ہے

**علامت:** GapAnalyzer کا آؤٹ پٹ (یا پوری پائپ لائن کا آؤٹ پٹ) Agent Inspector کے جواب میں دو بار ظاہر ہوتا ہے۔

**وجہ:** `WorkflowBuilder` incoming edges کے لیے OR semantics استعمال کرتا ہے—downstream executor جیسے ہی **کسی بھی** پیش رو کام کی تکمیل پر چل پڑتا ہے۔ اگر `matching_executor` کے پاس آنے والے دو edges ہوں (ایک `resume_executor` سے اور ایک `jd_executor`)سے، تو یہ دو بار چلتا ہے: ایک بار ResumeParser کے مکمل ہونے پر اور پھر JD Agent کے مکمل ہونے پر۔ اس کے بعد GapAnalyzer بھی دو بار چلتا ہے۔

**حل:** یقینی بنائیں کہ `WorkflowBuilder` گراف ایک سختی سے ترتیب وار پائپ لائن ہو، جس میں fan-in نہ ہو:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

اگر کوئی اضافی `.add_edge(resume_executor, matching_executor)` لائن موجود ہو، تو اسے ہٹا دیں۔ JD Agent کے آؤٹ پٹ میں موجود `[PARSED RESUME PASS-THROUGH]` relay پہلے ہی MatchingAgent کو ریزیومے تک رسائی دیتا ہے۔

---

## ماحول اور کنفیگریشن کے مسائل

### غائب یا غلط `.env` قدریں

فائل `.env` فائل `PersonalCareerCopilot/` ڈائریکٹری میں ہونی چاہیے (اسی سطح پر جہاں `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

متوقع `.env` مواد:

**راستہ A - Foundry cloud:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**راستہ B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> دونوں راستے استعمال کرتے ہیں `FOUNDRY_PROJECT_ENDPOINT`۔ قدر مختلف ہوتی ہے: cloud میں `https://` Foundry endpoint استعمال ہوتا ہے؛ local میں `http://localhost:5273/v1`چلائیں `foundry model list` تاکہ راستہ B کے لیے ماڈل کا بالکل درست alias معلوم ہو سکے۔

> **اپنا `FOUNDRY_PROJECT_ENDPOINT`:** 
- کھولیں **Foundry Toolkit** VS Code میں sidebar → اپنے project پر دایاں کلک کریں → **Copy Project Endpoint**. 
- یا جائیں [Azure Portal](https://portal.azure.com) → اپنے Foundry project میں → **Overview** → **Project endpoint**.

> **اپنا `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** Foundry Toolkit sidebar میں اپنے project کو پھیلائیں → **Models** → اپنے deployed model کا نام تلاش کریں (مثلاً، `gpt-4.1-mini`).

### ماحولیاتی متغیرات کی ترجیح

`main.py` استعمال کرتا ہے `load_dotenv(override=True)`، جس کا مطلب ہے:

| ترجیح | ماخذ | دونوں سیٹ ہوں تو کون سی قدر مؤثر ہوگی؟ |
|----------|--------|------------------------|
| 1 (سب سے زیادہ) | `.env` فائل | ہاں |
| 2 | شیل / container کا ماحولیاتی متغیر | تب استعمال ہوتا ہے جب یہی کلید `.env` |

مقامی ڈیولپمنٹ میں، اس کا مطلب ہے کہ `.env` اصل ماخذ ہے (ترمیم سے `.env` رنز فوراً متاثر ہوتے ہیں)۔ hosted deployment میں، Foundry container کی سطح پر ماحولیاتی متغیرات شامل کرتا ہے؛ چونکہ `.env` اس lab setup کے deployed image کا حصہ نہیں ہے، اس لیے container میں شامل کردہ قدریں استعمال ہوتی ہیں۔

---

## ورژن کی مطابقت

### پیکیج ورژنز کا جدول

ملٹی ایجنٹ ورک فلو کے لیے مخصوص پیکیج ورژنز درکار ہیں۔ غیر مماثل ورژنز رن ٹائم کی غلطیوں کا سبب بنتے ہیں۔

| پیکیج | مطلوبہ ورژن | جانچنے کی کمانڈ |
|---------|-----------------|---------------|
| `agent-framework-foundry` | تازہ ترین | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | تازہ ترین | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | تازہ ترین | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### عام ورژن کی غلطیاں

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

### تمام ورژنز ایک ساتھ تصدیق کریں

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

متوقع آؤٹ پٹ:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## تعیناتی کے مسائل

### تعیناتی کے بعد container شروع نہیں ہوتا

1. **container کے لاگز دیکھیں:**
   - کھولیں **Foundry Toolkit** sidebar → اپنے project کے تحت، کلک کریں **Agents** → **Hosted Agent** ٹیب → اپنے agent پر کلک کریں۔ **Status** کو **Details** ٹیب پر دیکھیں، پھر کھولیں **Playground** ٹیب اور استعمال کریں **Logs** ٹیب، جو **Session Details** پینل میں ہے، تاکہ container کا آؤٹ پٹ دیکھا جا سکے۔
   - Python stack traces یا غائب module کی غلطیاں تلاش کریں۔

2. **container شروع ہونے میں ناکامی کی عام وجوہات:**

   | لاگز میں خرابی | وجہ | حل |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` ایک پیکیج غائب ہے | پیکیج شامل کریں، پھر دوبارہ تعینات کریں |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` یا `.env` env vars سیٹ نہیں ہیں | اپ ڈیٹ کریں `agent.yaml` → `environment_variables` سیکشن (hosted) یا `.env` (local) |
   | `azure.identity.CredentialUnavailableError` | Managed Identity کنفیگر نہیں ہے | Foundry اسے خودکار طور پر سیٹ کرتا ہے—یقینی بنائیں کہ آپ extension کے ذریعے تعینات کر رہے ہیں |
   | `OSError: port 8088 already in use` | Dockerfile میں غلط port دیا گیا ہے یا port کا تصادم ہے | تصدیق کریں `EXPOSE 8088` Dockerfile میں اور `CMD ["python", "main.py"]` |
   | container کوڈ 1 کے ساتھ بند ہو جاتا ہے | میں غیر ہینڈل شدہ exception `main()` | تعیناتی سے پہلے مقامی طور پر ٹیسٹ کریں ([ماڈیول 5](05-test-locally.md)) تاکہ تعیناتی سے پہلے غلطیاں پکڑی جا سکیں |

3. **درست کرنے کے بعد دوبارہ تعینات کریں:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent** → وہی agent منتخب کریں → نیا ورژن تعینات کریں۔

### تعیناتی میں بہت زیادہ وقت لگتا ہے

ملٹی ایجنٹ containers کو شروع ہونے میں زیادہ وقت لگتا ہے کیونکہ آغاز کے وقت یہ 4 agent instances بناتے ہیں۔ آغاز کا معمول کا وقت:

| مرحلہ | متوقع دورانیہ |
|-------|------------------|
| container image کی تیاری | 1-3 منٹ |
| image کو ACR پر بھیجنا | 30-60 سیکنڈ |
| container کا آغاز (ایک agent) | 15-30 سیکنڈ |
| container کا آغاز (ملٹی ایجنٹ) | 30-120 سیکنڈ |
| Playground میں agent دستیاب ہونا | "Started" کے بعد 1-2 منٹ |

> اگر "Pending" کی حالت 5 منٹ سے زیادہ برقرار رہے، تو غلطیوں کے لیے container لاگز دیکھیں۔

---

## RBAC اور اجازت کے مسائل

### `403 Forbidden` یا `AuthorizationFailed`

آپ کو اپنے Foundry project پر **[Foundry User](https://aka.ms/foundry-ext-project-role)** رول درکار ہے (جسے پہلے کہا جاتا تھا **Azure AI User** — رول ID تبدیل نہیں ہوئی):

1. جائیں [Azure Portal](https://portal.azure.com) → اپنے Foundry **project** resource میں۔
2. کلک کریں **Access control (IAM)** → **Role assignments**.
3. اپنا نام تلاش کریں → تصدیق کریں کہ **Foundry User** (یا پرانا لیبل **Azure AI User**) درج ہے۔
4. اگر موجود نہ ہو: **شامل کریں** → **Add role assignment** → تلاش کریں **Foundry User** → اسے اپنے اکاؤنٹ کو تفویض کریں۔

تفصیلات کے لیے دیکھیں [RBAC for Microsoft Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) دستاویزات۔

### ماڈل کی تعیناتی تک رسائی نہیں

اگر agent ماڈل سے متعلق غلطیاں دے:

1. تصدیق کریں کہ ماڈل تعینات ہے: Foundry sidebar → project پھیلائیں → **Models** → تلاش کریں `gpt-4.1-mini` (یا اپنا ماڈل) جس کی حالت **Succeeded**.
2. تصدیق کریں کہ deployment کا نام مماثل ہے: موازنہ کریں `AZURE_AI_MODEL_DEPLOYMENT_NAME` میں `.env` (یا `agent.yaml`) اور sidebar میں موجود اصل deployment نام کا۔
3. اگر deployment کی میعاد ختم ہو گئی ہو (مفت درجے میں): دوبارہ تعینات کریں [Model Catalog](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog**).

---

## Foundry Local کے مسائل (راستہ B)

### Foundry Local سروس نہیں چل رہی

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| علامت | وجہ | حل |
|---------|-------|-----|
| صحت کی جانچ میں یہ آتا ہے `503` | سروس شروع نہیں ہوئی | `foundry local start` یا کلک کریں **Start** Foundry Toolkit sidebar میں |
| صحت کی جانچ کا وقت ختم ہو جاتا ہے | ماڈل ابھی لوڈ ہو رہا ہے | شروع کرنے کے بعد 30–60 سیکنڈ انتظار کریں؛ بڑے ماڈلز کو زیادہ وقت لگتا ہے |
| `StatusCode: 404` پر `/v1/health` | غلط port | طے شدہ قدر یہ ہے `5273`۔ دیکھیں `foundry local status` اصل port معلوم کرنے کے لیے |
| وسائل ناکافی ہیں | Foundry Local کو درکار ہے ~4 GB RAM خالی | دیگر ایپلیکیشنز بند کریں |
| ماڈل ڈاؤن لوڈ ناکام ہوتا ہے | ڈسک کی جگہ کم ہے | ماڈلز 2–8 GB کے ہوتے ہیں۔ جگہ خالی کریں، پھر `foundry model pull <name>` |

### ماڈل کا نام مماثل نہیں

```powershell
# List downloaded models and their exact aliases
foundry model list
```

سیٹ کریں `AZURE_AI_MODEL_DEPLOYMENT_NAME` میں `.env` بالکل اسی alias پر جو دکھایا گیا ہے (مثلاً، `phi-4-mini`، نہ کہ `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` مقامی طور پر چلانے پر (راستہ B)

lab کا `main.py` استعمال کرتا ہے `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`۔ Foundry Local کے لیے ضروری ہے کہ یہ متغیر مقامی سروس کی طرف اشارہ کرے— **نہ کہ** `AZURE_AI_PROJECT_ENDPOINT`۔ یقینی بنائیں کہ آپ کے `.env` میں یہ موجود ہے:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP ٹول اب بھی باہر کی سروس کو کال کرتا ہے (راستہ B)

یہ متوقع ہے۔ `search_microsoft_learn_for_plan` ٹول سیکھنے کے وسائل حاصل کرتا ہے `https://learn.microsoft.com/api/mcp`. **صرف مہارت کے نام کی تلاش** نیٹ ورک پر جاتی ہے—ریزیومے اور JD کا متن مکمل طور پر آپ کے آلے پر پراسیس ہوتا ہے اور کبھی منتقل نہیں کیا جاتا۔ اگر مکمل طور پر آف لائن کام کرنا ضروری ہو، تو ٹول میں ایک `try/except` متبادل شامل کریں جو ایک جامد `learn.microsoft.com` URL واپس کرے، جب endpoint دستیاب نہ ہو۔

---

## مدد حاصل کرنا

اگر اوپر دیے گئے حل آزمانے کے بعد بھی مسئلہ حل نہ ہو:

1. **سرور کے لاگز دیکھیں** - زیادہ تر غلطیوں کے ساتھ ٹرمینل میں Python stack trace آتی ہے۔ مکمل traceback پڑھیں۔
2. **غلطی کا پیغام تلاش کریں** - غلطی کا متن کاپی کرکے یہاں تلاش کریں [Microsoft Q&A for Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **مسئلہ رپورٹ کریں** - یہاں مسئلے کی رپورٹ درج کریں [workshop repository](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) اور یہ معلومات شامل کریں:
   - غلطی کا پیغام یا اسکرین شاٹ
   - آپ کے پیکیج ورژنز (`pip list | Select-String "agent-framework"`)
   - آپ کا Python ورژن (`python --version`)
   - آیا مسئلہ مقامی ہے یا تعیناتی کے بعد پیش آیا

---

### چیک پوائنٹ

- [ ] آپ جانتے ہیں کہ کیسے جانچنا اور درست کرنا ہے `.env` کنفیگریشن کے مسائل
- [ ] آپ تصدیق کر سکتے ہیں کہ پیکیج ورژنز مطلوبہ جدول کے مطابق ہیں
- [ ] آپ جانتے ہیں کہ تعیناتی کی ناکامیوں کے لیے container لاگز کیسے دیکھنے ہیں
- [ ] آپ Azure Portal میں RBAC رولز کی تصدیق کر سکتے ہیں

---

**پچھلا:** [07 - Playground میں تصدیق کریں](07-verify-in-playground.md) · **اگلا:** [09 - خلاصہ →](09-summary.md) · **ہوم:** [Lab 02 README](../README.md) · [ورکشاپ کا ہوم](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ڈس کلیمر**:
یہ دستاویز AI ترجمہ سروس [Co-op Translator](https://github.com/Azure/co-op-translator) کے ذریعے ترجمہ کی گئی ہے۔ جبکہ ہم درستگی کے لیے کوشاں ہیں، براہ کرم اس بات سے آگاہ رہیں کہ خودکار ترجمے میں غلطیاں یا عدم درستیاں ہو سکتی ہیں۔ اصل دستاویز اپنے مادری زبان میں مستند ماخذ سمجھی جائے گی۔ حساس معلومات کے لیے پیشہ ور انسانی ترجمہ کی سفارش کی جاتی ہے۔ اس ترجمے کے استعمال سے پیدا ہونے والی کسی بھی غلط فہمی یا غلط تشریح کی ذمہ داری ہم قبول نہیں کرتے۔
<!-- CO-OP TRANSLATOR DISCLAIMER END -->