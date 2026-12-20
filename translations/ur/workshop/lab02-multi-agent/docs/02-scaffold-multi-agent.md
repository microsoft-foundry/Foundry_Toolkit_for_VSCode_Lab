# ماڈیول 2 - ملٹی ایجنٹ پروجیکٹ کا ابتدائی ڈھانچہ تیار کریں

⏱️ ~5 منٹ

اس ماڈیول میں آپ استعمال کریں گے [Foundry Toolkit for VS Code](https://aka.ms/foundrytk) کے ذریعے **ملٹی ایجنٹ پروجیکٹ کا ابتدائی ڈھانچہ تیار کریں**. وزرڈ تیار کرتا ہے `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`، اور VS Code کی ڈیبگ کنفیگریشن بھی بناتا ہے—تاکہ آپ ماڈیول 3 میں 4 ایجنٹوں کے ورک فلو کو جوڑنے پر توجہ دے سکیں۔

> **اہم تصور:** یہ ابتدائی ڈھانچہ ایک ایجنٹ کے ساتھ کام کرنے والا نمونہ ہے۔ آپ عارضی منطق کی جگہ `WorkflowBuilder` ماڈیول 3 کا گراف رکھیں گے۔ آپ کو بنیادی کوڈ شروع سے لکھنے کی ضرورت نہیں۔

> **حوالہ جاتی نفاذ:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) ایک مکمل اور کام کرنے والی مثال ہے۔ کام کے دوران اپنے کام کا اس سے موازنہ کریں۔

### ابتدائی ڈھانچہ تیار کرنے کے وزرڈ کا طریقۂ کار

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

## مرحلہ 1: Create Hosted Agent وزرڈ کھولیں

1. دبائیں `Ctrl+Shift+P` کھولنے کے لیے **کمانڈ پیلیٹ**.
2. لکھیں: **Foundry Toolkit: Create new Hosted Agent** اور اسے منتخب کریں۔
3. وزرڈ اس ٹیب پر کھلتا ہے: **ایجنٹ کی تفصیلات** .

> **متبادل طریقہ:** کلک کریں **Foundry Toolkit** ایکٹیویٹی بار میں آئیکن پر → پھر اس آئیکن پر کلک کریں جو ساتھ ہے **+** کے **Hosted Agents** → **نیا Hosted Agent بنائیں**.

---

## مرحلہ 2: ترتیبات منتخب کریں

![نمونے سے Hosted Agent بنائیں - Workflows ٹیمپلیٹ منتخب کیے ہوئے Agent Details ٹیب](../../../../../translated_images/ur/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. بائیں جانب نیویگیشن کے/اختیارات والے حصے میں یہ منتخب کریں:

| مینو | انتخاب | نوٹس |
|--------|-----------|-------|
| **زبان** | Python | C# (.NET) بھی معاون ہے |
| **فریم ورک** | Agent Framework | فراہم کرتا ہے `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **API کی قسم** | Response API | `POST /responses` - پلیٹ فارم کے زیرِ انتظام ہسٹری، اسٹریمینگ کی معاونت |
| **ٹیمپلیٹ** | **Workflows** | درخواستوں کو متعدد ایجنٹوں کے ذریعے سلسلہ وار پروسیس کرتا ہے |

2. منتخب کرنے کے بعد، کلک کریں **اگلا**

![نمونے سے Hosted Agent بنائیں - Create ٹیب، فولڈر کے نام کے طور پر PersonalCareerCopilot دکھاتا ہوا](../../../../../translated_images/ur/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. اگلی ونڈو میں، یہ منتخب کریں:

| مینو | انتخاب | نوٹس |
|--------|-----------|-------|
| **ورک اسپیس فولڈر** | مطلوبہ فولڈر تک براؤز کریں | مثلاً `workshop/lab02-multi-agent/` اس ریپو میں |
| **ایجنٹ کا نام** | `PersonalCareerCopilot` | یہ پروجیکٹ ڈائریکٹری کا نام بن جائے گا |
| **ماڈل کی تعیناتی** | اپنا تعینات کردہ ماڈل منتخب کریں | مثلاً `gpt-4.1-mini` Lab 01 سے |

4. کلک کریں **بنائیں** پروجیکٹ کا ابتدائی ڈھانچہ تیار کرنے کے لیے۔ VS Code فائلیں بناتا ہے اور فولڈر کھولتا ہے۔

> **مشورہ:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) ملٹی ایجنٹ ڈیولپمنٹ کے لیے رفتار اور معیار کے درمیان اچھا توازن فراہم کرتا ہے۔

---

## مرحلہ 3: تیار کردہ پروجیکٹ کا جائزہ لیں

ابتدائی ڈھانچہ تیار ہونے کے بعد، تصدیق کریں کہ Explorer میں یہ فائلیں نظر آ رہی ہیں (`Ctrl+Shift+E`):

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

> **اہم:** اس تیار کردہ فولڈر کو براہِ راست VS Code میں کھولیں تاکہ `.vscode/launch.json` اور `tasks.json` F5 سے ڈیبگ کرتے وقت درست طور پر لاگو ہوں۔

### اہم فائلوں کی وضاحت

| فائل | مقصد |
|------|---------|
| `agent.yaml` | اعلان کرتا ہے `kind: hosted`، env vars کی نقشہ بندی کرتا ہے، اور `/responses` پروٹوکول کی وضاحت کرتا ہے |
| `main.py` | نمونہ: ایک `FoundryChatClient` → `Agent` → `ResponsesHostServer`. آپ اسے ماڈیول 3 میں 4 ایجنٹوں اور `WorkflowBuilder` سے بدلیں گے |
| `Dockerfile` | `python:3.12-slim`، انسٹال کرتا ہے `requirements.txt`، پورٹ 8088 کھولتا ہے، چلاتا ہے `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **حوالہ:** دیکھیں [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) اور [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) مکمل تیار کردہ مواد کے لیے۔

---

### ✅ پڑاؤ

- [ ] وزرڈ سے ابتدائی ڈھانچہ تیار ہو گیا - نیا پروجیکٹ فولڈر Explorer میں دکھائی دے رہا ہے
- [ ] تمام متوقع فائلیں موجود ہیں: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` دکھاتا ہے `kind: hosted` اور `protocol: responses`
- [ ] `main.py` امپورٹ کرتا ہے `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] تیار کردہ فولڈر VS Code ورک اسپیس کی جڑ کے طور پر کھلا ہے
- [ ] آپ سمجھتے ہیں کہ `main.py` ایک نمونہ ہے - `WorkflowBuilder` ماڈیول 3 میں شامل کیا جائے گا

---

**پچھلا:** [01 - ملٹی ایجنٹ آرکیٹیکچر کو سمجھیں](01-understand-multi-agent.md) · **اگلا:** [03 - ایجنٹوں اور ماحول کو کنفیگر کریں →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ڈس کلیمر**:
یہ دستاویز AI ترجمہ سروس [Co-op Translator](https://github.com/Azure/co-op-translator) کے ذریعے ترجمہ کی گئی ہے۔ جبکہ ہم درستگی کے لیے کوشاں ہیں، براہ کرم اس بات سے آگاہ رہیں کہ خودکار ترجمے میں غلطیاں یا عدم درستیاں ہو سکتی ہیں۔ اصل دستاویز اپنے مادری زبان میں مستند ماخذ سمجھی جائے گی۔ حساس معلومات کے لیے پیشہ ور انسانی ترجمہ کی سفارش کی جاتی ہے۔ اس ترجمے کے استعمال سے پیدا ہونے والی کسی بھی غلط فہمی یا غلط تشریح کی ذمہ داری ہم قبول نہیں کرتے۔
<!-- CO-OP TRANSLATOR DISCLAIMER END -->