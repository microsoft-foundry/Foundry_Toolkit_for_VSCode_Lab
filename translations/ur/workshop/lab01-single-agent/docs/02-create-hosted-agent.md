# ماڈیول 2 - نیا ہوسٹڈ ایجنٹ بنائیں

⏱️ ~5 منٹ

اس ماڈیول میں، آپ Foundry Toolkit استعمال کرتے ہوئے **ہوسٹڈ ایجنٹ پروجیکٹ کا ابتدائی ڈھانچہ بناتے ہیں**. ابتدائی ڈھانچے میں پروجیکٹ کی مکمل ساخت شامل ہوتی ہے - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, اور VS Code کی ڈیبگ کنفیگریشن - تاکہ آپ ایجنٹ کے رویے کو اپنی ضروریات کے مطابق بنانے پر توجہ دے سکیں۔

> **اہم تصور:** اس لیب میں موجود `agent/` فولڈر اس کی مثال ہے کہ Foundry Toolkit کیا تیار کرتا ہے۔ آپ یہ فائلیں ابتدا سے نہیں بناتے۔

### ابتدائی ڈھانچہ بنانے کے وزرڈ کا طریقۂ کار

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

## مرحلہ 1: Create Hosted Agent وزرڈ کھولیں

1. دبائیں `Ctrl+Shift+P` کھولنے کے لیے **کمانڈ پیلیٹ**.
2. ٹائپ کریں: **Foundry Toolkit: Create new Hosted Agent** اور اسے منتخب کریں۔

> **متبادل: Foundry Portal کے ذریعے بنائیں**
> اگر آپ براؤزر استعمال کرنا پسند کرتے ہیں، تو آپ اپنا پروجیکٹ یہاں بنا سکتے ہیں [https://ai.azure.com](https://ai.azure.com)۔ پروجیکٹ تیار ہو جانے کے بعد، VS Code پر واپس آئیں اور اس سے منسلک ہونے کے لیے **Foundry Toolkit** سائیڈبار استعمال کریں۔

> **متبادل:** Foundry Toolkit کی سائیڈبار میں، اپنے پروجیکٹ کے تحت **Agents** پر ماؤس لے جائیں، **+** آئیکن پر کلک کریں، پھر **Create in Code With Template منتخب کریں**.

## مرحلہ 2: ترتیبات منتخب کریں

![نمونے سے ہوسٹڈ ایجنٹ بنائیں - Agent Details ٹیب، جس میں Language، Framework، Protocol اور Template کے فلٹر دکھائے گئے ہیں](../../../../../translated_images/ur/02-hosted-agents-sample.0aabd1638936c591.webp)

1. بائیں جانب نیویگیشن کے/اختیارات والے حصے میں درج ذیل منتخب کریں:

| مینو | انتخاب | نوٹس |
|--------|-----------|-------|
| **زبان** | Python | C# بھی معاون ہے |
| **فریم ورک** | Agent Framework | Agent Framework SDK استعمال کرتے ہوئے آغاز کا آسان طریقہ |
| **API کی قسم** | Response API | `POST /responses` - گفتگو کے لیے، پلیٹ فارم کے زیرِ انتظام ہسٹری کے ساتھ |
| **ٹیمپلیٹ** | Basic | Agent Framework SDK استعمال کرتے ہوئے آغاز کا آسان طریقہ |

2. منتخب کرنے کے بعد، کلک کریں **Next**

![ہوسٹڈ ایجنٹ بنائیں - Create ٹیب، جس میں Workspace Folder، Folder Name اور Environment Setup کے اختیارات دکھائے گئے ہیں](../../../../../translated_images/ur/02-create-hosted-agents.9f10b6a566df3053.webp)

3. اگلی ونڈو میں، درج ذیل منتخب کریں:

| مینو | انتخاب | نوٹس |
|--------|-----------|-------|
| **ورک اسپیس فولڈر** | منزل کا فولڈر منتخب کریں | مثلاً، `/workspace/Foundry_Toolkit_for_VSCode_Lab/` یا اس ریپو میں کوئی ذیلی فولڈر |
| **ایجنٹ کا نام** | ایک نام درج کریں | مثلاً، `executive-summary-agent` |
| **ماحول کی ترتیب** | ابھی ترتیب کو چھوڑ دیں |  |

کلک کریں **بنائیں** ہمارا ایجنٹ بنانے کے لیے۔ ہوسٹڈ ایجنٹ کے نام سے ایک نیا فولڈر بنایا جائے گا۔

## مرحلہ 3: تیار کردہ پروجیکٹ کا معائنہ کریں

ابتدائی ڈھانچہ بننے کے بعد، تصدیق کریں کہ Explorer میں یہ فائلیں نظر آ رہی ہیں (`Ctrl+Shift+E`):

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

### اہم فائلوں کی وضاحت

| فائل | مقصد |
|------|---------|
| `agent.yaml` | ایجنٹ کو بطور `kind: hosted`ظاہر کرتی ہے، ماحول کے متغیرات کو منسلک کرتی ہے، اور `/responses` پروٹوکول کی وضاحت کرتی ہے |
| `main.py` | ایک `FoundryChatClient` بناتی ہے → اسے ایک `Agent` میں لپیٹتی ہے، ہدایات شامل کرتی ہے → اور اسے `ResponsesHostServer` کے ذریعے پورٹ 8088 پر فراہم کرتی ہے |
| `Dockerfile` | استعمال کرتا ہے `python:3.12-slim`, انحصار انسٹال کرتا ہے، پورٹ 8088 ظاہر کرتا ہے، اور چلاتا ہے `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **اہم:** ابتدائی ڈھانچے سے بنے ایجنٹ فولڈر کو براہِ راست VS Code میں کھولیں (اس `agent/` فولڈر کو خود) تاکہ `.vscode/launch.json` اور `tasks.json` F5 ڈیبگنگ کے لیے درست طور پر کام کریں۔

---

### ✅ پڑتال کا مرحلہ

- [ ] تمام متوقع فائلوں کے ساتھ ابتدائی ڈھانچے والا پروجیکٹ بن گیا
- [ ] `agent.yaml` دکھاتا ہے `kind: hosted` اور `protocol: responses`
- [ ] `main.py` درآمد کرتا ہے `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] ایجنٹ فولڈر VS Code میں ورک اسپیس کی جڑ کے طور پر کھلا ہے

---

**پچھلا:** [01 - سیٹ اپ](01-setup.md) · **اگلا:** [03 - کنفیگر کریں اور کوڈ لکھیں →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ڈس کلیمر**:
یہ دستاویز AI ترجمہ سروس [Co-op Translator](https://github.com/Azure/co-op-translator) کے ذریعے ترجمہ کی گئی ہے۔ جبکہ ہم درستگی کے لیے کوشاں ہیں، براہ کرم اس بات سے آگاہ رہیں کہ خودکار ترجمے میں غلطیاں یا عدم درستیاں ہو سکتی ہیں۔ اصل دستاویز اپنے مادری زبان میں مستند ماخذ سمجھی جائے گی۔ حساس معلومات کے لیے پیشہ ور انسانی ترجمہ کی سفارش کی جاتی ہے۔ اس ترجمے کے استعمال سے پیدا ہونے والی کسی بھی غلط فہمی یا غلط تشریح کی ذمہ داری ہم قبول نہیں کرتے۔
<!-- CO-OP TRANSLATOR DISCLAIMER END -->