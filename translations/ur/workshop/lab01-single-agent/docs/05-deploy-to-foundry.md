# ماڈیول 5 - Foundry Agent Service پر تعیناتی

⏱️ ~10 منٹ

> ⚠️ **پاتھ B کے صارفین:** اس ماڈیول کے لیے Foundry سبسکرپشن درکار ہے۔ اگر آپ Foundry Local استعمال کر رہے ہیں، تو آگے جائیں [ماڈیول 07 - خلاصہ](07-summary.md). آپ نے مقامی ترقی کا ورک فلو کامیابی سے مکمل کر لیا ہے!

اس ماڈیول میں، آپ اپنے مقامی طور پر آزمودہ ایجنٹ کو Microsoft Foundry میں بطور **Hosted Agent**. تعیناتی سے ایک کنٹینر امیج بنتی ہے، اسے Azure Container Registry پر بھیجا جاتا ہے، اور ایجنٹ Foundry کے زیرِ انتظام انفراسٹرکچر میں شروع ہوتا ہے۔

### تعیناتی کا عمل

```mermaid
flowchart LR
    A["Dockerfile
    main.py"] -->|docker build| B["Container
    Image"]
    B -->|docker push| C["Azure Container
    Registry (ACR)"]
    C -->|register agent| D["Foundry Agent
    Service"]
    D -->|start container| E["/responses
    endpoint ready"]

    style A fill:#9B59B6,color:#fff
    style B fill:#9B59B6,color:#fff
    style C fill:#E67E22,color:#fff
    style D fill:#3498DB,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## ضروریات کی جانچ

تعیناتی سے پہلے، تصدیق کریں:

- [ ] ایجنٹ کے تمام 3 مقامی منظرنامے کامیابی سے چلتے ہیں، جو یہاں ہیں [ماڈیول 04](04-test-locally.md)
- [ ] آپ کے پاس پروجیکٹ کی سطح پر **Azure AI User** کا کردار موجود ہے ([ماڈیول 01، RBAC تفویض کریں](01-setup.md#deploy-a-model--assign-rbac))
- [ ] آپ VS Code میں Azure میں سائن اِن ہیں (Accounts آئیکن پر آپ کا نام دکھائی دیتا ہے)

---

## مرحلہ 1: تعیناتی شروع کریں

### اختیار A: Agent Inspector سے تعینات کریں (تجویز کردہ)

اگر Agent Inspector کھلا ہے (جانچ کے دوران):
1. اوپر دائیں کونے میں موجود **Deploy** بٹن پر کلک کریں (کلاؤڈ آئیکن ↑).

### اختیار B: Command Palette سے تعینات کریں

1. دبائیں `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent**.

---

## مرحلہ 2: تعیناتی ترتیب دیں

وزرڈ آپ سے یہ معلومات طلب کرے گا:

![پروجیکٹ کی ترتیب](../../../../../translated_images/ur/05-foundry-project-setup.ca6ad16a6484e054.webp)

| اشارہ | انتخاب |
|--------|-----------|
| **سبسکرپشن** | آپ کی Azure سبسکرپشن |
| **ہدف پروجیکٹ** | آپ کا Foundry پروجیکٹ (مثلاً، `workshop-agents`) |

اپنے ایجنٹ کو ترتیب دینے کے لیے **اگلا** پر کلک کریں۔

![بنیادی ترتیبات](../../../../../translated_images/ur/05-configure-basics.4d5f3d6b0d96f033.webp)

| اشارہ | انتخاب |
|--------|-----------|
| **تعیناتی کا طریقہ** | کنٹینر |
| **کنٹینر رجسٹری** | **پہلے سے طے شدہ ACR** (Microsoft Foundry آپ کے لیے ایک بناتا اور اس کا انتظام کرتا ہے) |
| **تعینات کریں** | نیا ایجنٹ (نام، `executive-summary-agent`) |

اپنے ایجنٹ کا جائزہ لینے اور اسے تعینات کرنے کے لیے **اگلا** پر کلک کریں۔

![جائزہ لیں اور تعینات کریں](../../../../../translated_images/ur/05-review-deploy.12b449d426bff886.webp)

| اشارہ | انتخاب |
|--------|-----------|
| **CPU اور میموری** | **0.5 CPU کور، 1.0 Gi میموری** (پہلے سے طے شدہ ترتیب—ورکشاپ کے لیے کافی) |

---

## مرحلہ 3: تعینات کریں اور نگرانی کریں

1. پر کلک کریں **Deploy**.
2. اس پینل کو دیکھیں **Output** پینل (منتخب کریں **Microsoft Foundry** ڈراپ ڈاؤن مینو سے).
3. تعیناتی ان مراحل سے گزرتی ہے:
   - **Docker build** - آپ کی Dockerfile سے کنٹینر بناتا ہے
   - **Docker push** - امیج کو ACR پر بھیجتا ہے (پہلی تعیناتی میں 1–3 منٹ)
   - **ایجنٹ کی رجسٹریشن** - Foundry میں Hosted Agent بناتا ہے
   - **کنٹینر کا آغاز** - سسٹم کے زیرِ انتظام شناخت کے ساتھ شروع ہوتا ہے

4. مکمل ہونے پر ایک اطلاع ظاہر ہوتی ہے:
   > **executive-summary-agent کامیابی سے تعینات ہو گیا.** `View logs` `Run agent`

5. پر کلک کریں **Run agent** Agent Playground کھولنے کے لیے۔

![تعیناتی کی کامیابی، جس میں Agent Playground پر Running کی حالت دکھائی گئی ہے](../../../../../translated_images/ur/05-deployed-asset.b59e6a5eef31c0b1.webp)

### تعیناتی کی حالتیں

| حالت | مطلب |
|--------|---------|
| **Running** | کنٹینر تیار ہے، ایجنٹ جواب دے رہا ہے |
| **Pending** | کنٹینر شروع ہو رہا ہے—30–60 سیکنڈ انتظار کریں |
| **Failed** | لاگز دیکھیں (مسائل حل کرنے کے لیے نیچے دیکھیں) |

---

## تعیناتی کی عام خرابیاں

| خرابی | بنیادی وجہ | حل |
|-------|-----------|-----|
| `agents/write` اجازت سے انکار | غائب ہے **Azure AI User** پروجیکٹ کی سطح پر کردار | [ماڈیول 01، RBAC تفویض کریں](01-setup.md#deploy-a-model--assign-rbac) |
| Docker نہیں چل رہا | Docker Desktop شروع نہیں کیا گیا | Docker Desktop شروع کریں → تصدیق کریں `docker info` |
| ACR کی اجازت | Managed identity امیج حاصل نہیں کر سکتی | دیکھیں [ماڈیول 08 - مسائل کا حل](08-troubleshooting.md) |

---

### ✅ پڑاؤ

- [ ] تعیناتی بغیر کسی خرابی کے مکمل ہوئی
- [ ] ایجنٹ، Foundry Toolkit سائڈبار میں اپنے پروجیکٹ کے تحت **Hosted Agent** ٹیب پر نظر آتا ہے، جب آپ **Agents** پر کلک کرتے ہیں
- [ ] کنٹینر کی حالت **Running**
- [ ] Agent Playground ٹیب کھلا ہے، جس میں ایجنٹ کی تفصیلات اور endpoint URL دکھائی دے رہے ہیں

---

**پچھلا:** [04 - مقامی طور پر جانچیں](04-test-locally.md) · **اگلا:** [06 - Playground میں تصدیق کریں →](06-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ڈس کلیمر**:
یہ دستاویز AI ترجمہ سروس [Co-op Translator](https://github.com/Azure/co-op-translator) کے ذریعے ترجمہ کی گئی ہے۔ جبکہ ہم درستگی کے لیے کوشاں ہیں، براہ کرم اس بات سے آگاہ رہیں کہ خودکار ترجمے میں غلطیاں یا عدم درستیاں ہو سکتی ہیں۔ اصل دستاویز اپنے مادری زبان میں مستند ماخذ سمجھی جائے گی۔ حساس معلومات کے لیے پیشہ ور انسانی ترجمہ کی سفارش کی جاتی ہے۔ اس ترجمے کے استعمال سے پیدا ہونے والی کسی بھی غلط فہمی یا غلط تشریح کی ذمہ داری ہم قبول نہیں کرتے۔
<!-- CO-OP TRANSLATOR DISCLAIMER END -->