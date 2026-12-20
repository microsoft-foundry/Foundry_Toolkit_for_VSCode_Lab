# ماڈیول 6 - Foundry Agent Service پر تعیناتی

⏱️ ~10 منٹ

اس ماڈیول میں، آپ اپنے مقامی طور پر آزمودہ ملٹی ایجنٹ ورک فلو کو [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) کے بطور **Hosted Agent**. تعیناتی کا عمل Docker کنٹینر امیج بناتا ہے، اسے [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)میں بھیجتا ہے، اور [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Lab 01 سے اہم فرق:** تعیناتی کا عمل یکساں ہے۔ Foundry آپ کے ملٹی ایجنٹ ورک فلو کو ایک واحد ہوسٹڈ ایجنٹ سمجھتا ہے—پیچیدگی کنٹینر کے اندر ہوتی ہے، لیکن تعیناتی کا طریقہ وہی رہتا ہے `/responses` اینڈپوائنٹ۔

### تعیناتی پائپ لائن

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## پیشگی تقاضوں کی جانچ

تعیناتی سے پہلے، نیچے دی گئی ہر چیز کی تصدیق کریں:

1. **ایجنٹ کے مقامی اسموک ٹیسٹ کامیاب ہیں:**
   - آپ نے دونوں اسموک ٹیسٹ مکمل کیے ہیں [ماڈیول 5](05-test-locally.md) اور ورک فلو نے گیپ کارڈز اور Microsoft Learn URLs کے ساتھ مکمل آؤٹ پٹ تیار کیا ہے۔

2. **آپ کے پاس [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) کا کردار ہے** (تعیناتی کے لیے، کم از کم یہ درکار ہے **Foundry Project Manager** پروجیکٹ کی سطح پر):

   > **نوٹ:** Foundry کے RBAC کرداروں کے نام حال ہی میں تبدیل کیے گئے ہیں— **Foundry User**, **Foundry Owner**, اور **Foundry Project Manager** کے سابقہ نام بالترتیب Azure AI User، Azure AI Owner، اور Azure AI Project Manager تھے۔ کردار کی IDs اور اجازتیں تبدیل نہیں ہوئیں۔

   - یہاں تصدیق کریں: [Azure Portal](https://portal.azure.com) → اپنا Foundry **پروجیکٹ** ریسورس → **رسائی کا کنٹرول (IAM)** → **کردار کی تفویضیں** → تصدیق کریں کہ **Foundry User** (یا اس سے اعلیٰ کردار) آپ کے اکاؤنٹ کے لیے درج ہے۔

3. **آپ VS Code میں Azure میں سائن ان ہیں:**
   - VS Code کے نیچے بائیں جانب Accounts آئیکن دیکھیں۔ آپ کے اکاؤنٹ کا نام نظر آنا چاہیے۔

4. **`agent.yaml` میں درست قدریں ہیں:**
   - کھولیں `PersonalCareerCopilot/agent.yaml` اور تصدیق کریں:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` ہے **نہیں** یہاں درج ہے—Foundry اسے رن ٹائم پر شامل کرتا ہے۔ صرف `AZURE_AI_MODEL_DEPLOYMENT_NAME` کا اعلان کرنا ضروری ہے۔

5. **`requirements.txt` میں درست ورژنز ہیں:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## مرحلہ 1: تعیناتی شروع کریں

### آپشن A: Agent Inspector سے تعیناتی (تجویز کردہ)

اگر ایجنٹ Agent Inspector کھول کر F5 کے ذریعے چل رہا ہے:

1. Agent Inspector پینل کے **اوپری دائیں کونے** کو دیکھیں۔
2. پر کلک کریں **Deploy** بٹن (اوپر تیر ↑ والے کلاؤڈ آئیکن).
3. تعیناتی کا وزرڈ کھل جائے گا۔

![Agent Inspector کا اوپری دایاں کونا، جس میں Deploy بٹن دکھائی دے رہا ہے (کلاؤڈ آئیکن)](../../../../../translated_images/ur/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### آپشن B: Command Palette سے تعیناتی

1. دبائیں `Ctrl+Shift+P` کھولنے کے لیے **Command Palette**.
2. یہ ٹائپ کریں: **Foundry Toolkit: Deploy Hosted Agent** اور اسے منتخب کریں۔
3. تعیناتی کا وزرڈ کھل جائے گا۔

---

## مرحلہ 2: تعیناتی ترتیب دیں

### 2.1 ہدف پروجیکٹ منتخب کریں

1. ایک ڈراپ ڈاؤن میں آپ کے Foundry پروجیکٹس دکھائی دیں گے۔
2. وہ پروجیکٹ منتخب کریں جو آپ نے پوری ورکشاپ کے دوران استعمال کیا (مثلاً، `workshop-agents`).

### 2.2 کنٹینر ایجنٹ فائل منتخب کریں

1. آپ سے ایجنٹ کا انٹری پوائنٹ منتخب کرنے کو کہا جائے گا۔
2. پر جائیں `workshop/lab02-multi-agent/PersonalCareerCopilot/` اور منتخب کریں **`main.py`**.

### 2.3 وسائل ترتیب دیں

| ترتیب | تجویز کردہ قدر | نوٹس |
|---------|------------------|-------|
| **تعیناتی کا طریقہ** | **کنٹینر** (تجویز کردہ) یا **کوڈ** | Container ایک Docker امیج بناتا ہے؛ Code سورس کو ZIP کے طور پر اپ لوڈ کرتا ہے (پیش نظارہ) |
| **کنٹینر رجسٹری** | **ڈیفالٹ ACR** | Foundry آپ کے لیے ایک بناتا اور اس کا انتظام کرتا ہے |
| **CPU** | `0.5` | ڈیفالٹ۔ ملٹی ایجنٹ ورک فلوز کو زیادہ CPU درکار نہیں، کیونکہ ماڈل کالز/I/O پر منحصر ہیں |
| **میموری** | `1.0Gi` | ڈیفالٹ۔ اگر آپ بڑے ڈیٹا پروسیسنگ ٹولز شامل کریں تو اسے بڑھائیں |

---

## مرحلہ 3: تصدیق کریں اور تعینات کریں

1. وزرڈ تعیناتی کا خلاصہ دکھاتا ہے۔
2. جائزہ لیں اور کلک کریں **Confirm and Deploy**.
3. VS Code میں پیش رفت دیکھیں۔

### تعیناتی کے دوران کیا ہوتا ہے

VS Code کے **Output** پینل کو دیکھیں (ڈراپ ڈاؤن میں "Microsoft Foundry" منتخب کریں):

1. **Docker کی تعمیر** - آپ کی `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker پر پش** - امیج کو ACR پر بھیجتا ہے (پہلی تعیناتی پر 1-3 منٹ).

3. **ایجنٹ کی رجسٹریشن** - Foundry، `agent.yaml` میٹا ڈیٹا استعمال کرتے ہوئے ایک ہوسٹڈ ایجنٹ بناتا ہے۔ ایجنٹ کا نام `PersonalCareerCopilot`.

4. **کنٹینر کا آغاز** - کنٹینر Foundry کے زیرِ انتظام انفراسٹرکچر میں سسٹم کے زیرِ انتظام شناخت کے ساتھ شروع ہوتا ہے۔

> **پہلی تعیناتی میں زیادہ وقت لگتا ہے** (Docker تمام لیئرز پش کرتا ہے)۔ بعد کی تعیناتیاں کیش شدہ لیئرز دوبارہ استعمال کرتی ہیں اور تیز ہوتی ہیں۔

### ملٹی ایجنٹ سے متعلق اہم نوٹس

- **چاروں ایجنٹس ایک ہی کنٹینر میں ہیں.** Foundry کو ایک واحد ہوسٹڈ ایجنٹ نظر آتا ہے۔ WorkflowBuilder گراف اندرونی طور پر چلتا ہے۔
- **MCP کالز باہر جاتی ہیں.** کنٹینر کو `https://learn.microsoft.com/api/mcp`تک پہنچنے کے لیے انٹرنیٹ رسائی درکار ہے۔ Foundry کا زیرِ انتظام انفراسٹرکچر یہ سہولت بطورِ ڈیفالٹ فراہم کرتا ہے۔
- **[منظم شناخت](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry خودکار طور پر ایک **ہر ایجنٹ کے لیے مخصوص Entra شناخت** تعیناتی کے وقت ہر Hosted agent کے لیے بناتا ہے۔ ہوسٹڈ ماحول میں، `DefaultAzureCredential` خودکار طور پر اس ایجنٹ کی شناخت پر حل ہوتا ہے—منظم شناخت کی دستی ترتیب درکار نہیں۔

---

## مرحلہ 4: تعیناتی کی حالت کی تصدیق کریں

1. کھولیں **Foundry Toolkit** سائیڈبار (Activity Bar میں Foundry Toolkit آئیکن پر کلک کریں).
2. اپنے پروجیکٹ کے تحت **My Resources**, میں کلک کریں **Agents**, پھر منتخب کریں **Hosted Agent** ٹیب۔
3. کلک کریں **PersonalCareerCopilot** (یا اپنے ایجنٹ کا نام).
4. Hosted agent playground **کھلتا ہے** Details **ٹیب پر۔ دیکھیں** Deployment Details **کی حالت** → **کی حیثیت**:

![Hosted agent playground، Details ٹیب پر کھلا ہوا ہے، جہاں Deployment Details میں ایجنٹ کی حالت Running دکھائی دے رہی ہے](../../../../../translated_images/ur/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| حالت | مطلب |
|--------|---------|
| **فعال** | ایجنٹ چل رہا ہے اور درخواستیں قبول کرنے کے لیے تیار ہے |
| **بن رہا ہے** | کنٹینر شروع ہو رہا ہے (30–60 سیکنڈ انتظار کریں) |
| **ناکام** | کنٹینر شروع نہیں ہو سکا (لاگز دیکھیں—نیچے ملاحظہ کریں) |

> **نوٹ:** Details **ٹیب پر** "Running" یا "Started" جیسے لیبل دکھائی دے سکتے ہیں، جبکہ بنیادی API کی حالت یہ استعمال کرتی ہے `active`/`creating`۔ دونوں میں سے کوئی بھی ڈسپلے ایک ہی حالت ظاہر کرتا ہے۔

> **ملٹی ایجنٹ کو شروع ہونے میں زیادہ وقت لگتا ہے** کیونکہ آغاز کے وقت کنٹینر 4 ایجنٹ انسٹینسز بناتا ہے۔ `creating` 2 منٹ تک معمول کی بات ہے۔

---

## تعیناتی کی عام خرابیاں اور ان کے حل

### خرابی 1: اجازت سے انکار - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**حل:** یہ کردار تفویض کریں **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** کا (سابقہ نام **Azure AI User**) کو **پروجیکٹ** کی سطح پر۔ ہدایات دیکھیں [ماڈیول 8 - خرابیوں کا سراغ لگانا](08-troubleshooting.md) مرحلہ وار ہدایات کے لیے۔

### خرابی 2: Docker نہیں چل رہا

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**حل:**
1. Docker Desktop شروع کریں۔
2. "Docker Desktop is running" آنے تک انتظار کریں۔
3. تصدیق کریں: `docker info`
4. **Windows:** یقینی بنائیں کہ Docker Desktop کی ترتیبات میں WSL 2 بیک اینڈ فعال ہے۔
5. دوبارہ کوشش کریں۔

### خرابی 3: Docker کی تعمیر کے دوران pip install ناکام ہو جاتا ہے

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**حل:** تصدیق کریں کہ `requirements.txt` سے مطابقت رکھتا ہے:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

اگر تعمیر پھر بھی ناکام ہو تو ممکن ہے کہ آپ کا Docker نیٹ ورک PyPI کو بلاک کر رہا ہو۔ پراکسی کی ترتیبات کے لیے `docker info` دیکھیں۔

### خرابی 4: ہوسٹڈ ایجنٹ میں MCP ٹول ناکام ہو جاتا ہے

اگر تعیناتی کے بعد Gap Analyzer، Microsoft Learn URLs بنانا بند کر دے:

**بنیادی وجہ:** نیٹ ورک پالیسی کنٹینر سے باہر جانے والے HTTPS کو بلاک کر سکتی ہے۔

**حل:**
1. عام طور پر یہ Foundry کی ڈیفالٹ ترتیب کا مسئلہ نہیں ہوتا۔
2. اگر ایسا ہو تو دیکھیں کہ آیا Foundry پروجیکٹ کا ورچوئل نیٹ ورک NSG کے ذریعے باہر جانے والے HTTPS کو بلاک کر رہا ہے۔
3. MCP ٹول میں متبادل URLs موجود ہیں، اس لیے ایجنٹ پھر بھی آؤٹ پٹ تیار کرے گا (براہِ راست URLs کے بغیر).

---

### جانچ پڑتال

- [ ] VS Code میں تعیناتی کی کمانڈ بغیر کسی خرابی کے مکمل ہوئی
- [ ] ایجنٹ **Hosted Agent** ٹیب پر دکھائی دیتا ہے، جب آپ کلک کرتے ہیں **Agents** پر، Foundry Toolkit سائیڈبار میں اپنے پروجیکٹ کے تحت
- [ ] ایجنٹ کا نام `PersonalCareerCopilot` (یا آپ کا منتخب کردہ نام ہے)
- [ ] کنٹینر کی حالت **Started** یا **Running**
- [ ] (اگر خرابیاں ہوں) آپ نے خرابی کی شناخت کی، حل لاگو کیا، اور کامیابی سے دوبارہ تعیناتی کی

---

**پچھلا:** [05 - مقامی طور پر ٹیسٹ کریں](05-test-locally.md) · **اگلا:** [07 - Playground میں تصدیق کریں →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ڈس کلیمر**:
یہ دستاویز AI ترجمہ سروس [Co-op Translator](https://github.com/Azure/co-op-translator) کے ذریعے ترجمہ کی گئی ہے۔ جبکہ ہم درستگی کے لیے کوشاں ہیں، براہ کرم اس بات سے آگاہ رہیں کہ خودکار ترجمے میں غلطیاں یا عدم درستیاں ہو سکتی ہیں۔ اصل دستاویز اپنے مادری زبان میں مستند ماخذ سمجھی جائے گی۔ حساس معلومات کے لیے پیشہ ور انسانی ترجمہ کی سفارش کی جاتی ہے۔ اس ترجمے کے استعمال سے پیدا ہونے والی کسی بھی غلط فہمی یا غلط تشریح کی ذمہ داری ہم قبول نہیں کرتے۔
<!-- CO-OP TRANSLATOR DISCLAIMER END -->