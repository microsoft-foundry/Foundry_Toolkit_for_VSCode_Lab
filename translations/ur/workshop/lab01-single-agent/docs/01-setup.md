# سیٹ اپ: ایکسٹینشن، پروجیکٹ اور ماڈل

⏱️ ~15 منٹ

اس ماڈیول میں، آپ Foundry Toolkit ایکسٹینشن انسٹال اور تصدیق کرتے ہیں، بناتے ہیں (یا اس سے منسلک ہوتے ہیں) ایک Foundry پروجیکٹ، اور ایسا ماڈل تعینات کرتے ہیں جسے آپ کا ایجنٹ استعمال کرے گا۔

## مرحلہ 1: Foundry Toolkit انسٹال کریں

**VS Code کے لیے Foundry Toolkit** اس ورکشاپ کے لیے بنیادی ایکسٹینشن ہے۔ یہ پروجیکٹ بنانے، ماڈل تعینات کرنے، ایجنٹ کا ڈھانچا تیار کرنے، مقامی طور پر جانچنے (Agent Inspector)اور کلاؤڈ پر تعینات کرنے کی سہولت دیتی ہے—یہ سب VS Code سے۔

1. VS Code کھولیں، پھر دبائیں `Ctrl+Shift+X` کھولنے کے لیے **ایکسٹینشنز** پینل۔
2. تلاش کریں **Foundry Toolkit**.
3. انسٹال کریں **VS Code کے لیے Foundry Toolkit** (ناشر: Microsoft، ID: `ms-windows-ai-studio.windows-ai-studio`).
4. انسٹال ہونے کے بعد، **Foundry Toolkit** آئیکن ایکٹیویٹی بار میں ظاہر ہوتا ہے (بائیں سائڈبار).

> *نوٹ: ایکسٹینشن کے پرانے ورژنز میں ایکٹیویٹی بار پر "AI TOOLKIT" دکھائی دے سکتا ہے۔ فعالیت یکساں ہے.*

![VS Code ایکٹیویٹی بار میں منتخب Foundry Toolkit آئیکن، جس کی سائڈبار میں My Resources دکھائی دے رہا ہے (پروجیکٹ، جس میں Models، Agents، Tools، Knowledge اور Evaluations ہیں) اور Developer Tools](../../../../../translated_images/ur/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## مرحلہ 2: اپنی رسائی کے مطابق سیٹ اپ کریں

> **اپنا راستہ منتخب کریں:** ذیل میں وہ سیکشن کھولیں جو آپ کے سیٹ اپ سے مطابقت رکھتا ہو۔ آپ کو صرف **ایک** راستہ مکمل کرنا ہے۔

<details>
<summary><strong>🅰️ راستہ A—Azure کلاؤڈ (Azure سبسکرپشن درکار ہے)</strong></summary>

### Azure CLI

1. یہاں سے انسٹال کریں [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. تصدیق کریں: `az --version` (2.80.0+ متوقع ہے).
3. سائن ان کریں: `az login`

### توثیق کے اختیارات

یہ [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) استعمال کرتا ہے [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) جو باری باری توثیق کے متعدد طریقے آزماتا ہے۔ اپنے ماحول کے لیے موزوں طریقہ منتخب کریں:

#### اختیار 1: VS Code اکاؤنٹس (ورکشاپس کے لیے تجویز کردہ)
1. پر کلک کریں **اکاؤنٹس** آئیکن (شخص کا خاکہ) VS Code کے نیچے بائیں کونے میں۔
2. منتخب کریں **Microsoft Foundry استعمال کرنے کے لیے سائن ان کریں** (یا **Azure کے ساتھ سائن ان کریں**).
3. براؤزر کھلے گا—اس Azure اکاؤنٹ سے سائن ان کریں جسے آپ کی سبسکرپشن تک رسائی حاصل ہے۔
4. VS Code پر واپس جائیں۔ نیچے بائیں جانب آپ کو اپنے اکاؤنٹ کا نام نظر آنا چاہیے۔

#### اختیار 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### اختیار 3: سروس پرنسپل (انٹرپرائز/CI)
محدود رسائی والے ماحول یا CI/CD پائپ لائنز کے لیے، یہ ماحولیاتی متغیرات اپنی `.env` فائل میں سیٹ کریں:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **یہ کیسے `DefaultAzureCredential` کام کرتا ہے:** یہ پہلے ماحولیاتی متغیرات، پھر مینیجڈ شناخت، پھر VS Code سائن ان، اور آخر میں Azure CLI آزماتا ہے—اور جو پہلے کامیاب ہو اسے استعمال کرتا ہے۔ دیکھیں [کریڈینشل چین کی دستاویزات](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. انسٹال کریں: `winget install microsoft.azd` (Windows) یا دیکھیں [انسٹالیشن کی دستاویزات](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. تصدیق کریں: `azd version`
3. سائن ان کریں: `azd auth login`

### Docker Desktop (اختیاری)

Docker صرف اسی وقت درکار ہے جب آپ مقامی طور پر کنٹینرز بنانا چاہتے ہوں۔ تعیناتی کے دوران Foundry ایکسٹینشن خودکار طور پر انہیں بناتی ہے۔

1. یہاں سے انسٹال کریں [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. تصدیق کریں: `docker info`

### Azure سبسکرپشن اور RBAC

1. یہاں سائن ان کریں [portal.azure.com](https://portal.azure.com).
2. یہاں جائیں **سبسکرپشنز** اور تصدیق کریں کہ کم از کم ایک **فعال**.
3. اپنا نوٹ کریں **سبسکرپشن ID** —آپ کو Module 01 میں اس کی ضرورت ہوگی۔

![Azure Portal کا Subscriptions صفحہ، جس میں ایک فعال سبسکرپشن اور Subscription ID دکھائی گئی ہے](../../../../../translated_images/ur/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC منظرناموں کی جدول

[میزبان ایجنٹ](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) کی تعیناتی کے لیے **ڈیٹا ایکشن** کی اجازتیں درکار ہیں، جو معیاری Azure `Owner` اور `Contributor` کرداروں میں **شامل** نہیں۔ درکار کردار معلوم کرنے کے لیے ذیل کی جدول استعمال کریں:

| منظرنامہ | درکار کردار | انہیں کہاں تفویض کریں |
|----------|---------------|----------------------|
| نیا Foundry پروجیکٹ بنائیں | **Azure AI Owner** Foundry ریسورس پر | Azure Portal میں Foundry ریسورس |
| موجودہ پروجیکٹ پر تعینات کریں (نئے ریسورسز) | **Azure AI Owner** + **Contributor** سبسکرپشن پر | سبسکرپشن + Foundry ریسورس |
| مکمل طور پر ترتیب دیے گئے پروجیکٹ پر تعینات کریں | **Reader** اکاؤنٹ پر + **Azure AI User** پروجیکٹ پر | Azure Portal میں اکاؤنٹ + پروجیکٹ |
| صرف مقامی جانچ (تعیناتی نہیں) | **Azure AI User** پروجیکٹ پر | Azure Portal میں پروجیکٹ |

> **اہم بات:** Azure `Owner` اور `Contributor` کردار صرف *انتظامی* اجازتوں ((ARM آپریشنز))کا احاطہ کرتے ہیں۔ آپ کو [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (یا اس سے اعلیٰ کردار) درکار ہے *ڈیٹا ایکشنز* مثلاً `agents/write` جو ایجنٹس بنانے اور تعینات کرنے کے لیے ضروری ہے۔

## Foundry پروجیکٹ سے منسلک ہوں یا نیا بنائیں

![VS Code کمانڈ پیلیٹ میں Foundry Toolkit کے کمانڈز](../../../../../translated_images/ur/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. دبائیں `Ctrl+Shift+P` → ٹائپ کریں **Foundry Toolkit: Create Project** → اسے منتخب کریں۔
2. اپنی **Azure سبسکرپشن** ڈراپ ڈاؤن سے منتخب کریں۔
3. منتخب کریں یا بنائیں **ریسورس گروپ** (مثلاً، `rg-hosted-agents-workshop`).
4. منتخب کریں **ریجن** جو میزبان ایجنٹس کو سپورٹ کرتا ہو: `East US`, `West US 2`، یا `Sweden Central`۔ دیکھیں [ریجن کی دستیابی](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. پروجیکٹ کا نام درج کریں (مثلاً، `workshop-agents`).
6. فراہم کیے جانے کے لیے 2–5 منٹ انتظار کریں۔ VS Code میں پیش رفت کی اطلاع دکھائی دے گی۔
7. مکمل ہونے پر، آپ کا پروجیکٹ **Foundry Toolkit** سائڈبار میں **My Resources**.

![کے تحت ظاہر ہوگا۔](../../../../../translated_images/ur/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Foundry Toolkit سائڈبار، جس میں My Resources کے تحت پروجیکٹ اور اس کے Models اور Agents نوڈز دکھائے گئے ہیں

ماڈل تعینات کریں اور RBAC تفویض کریں

#### آپ کے میزبان ایجنٹ کو جوابات تیار کرنے کے لیے AI ماڈل درکار ہے۔
ماڈل کے انتخاب کی جدول

| ماڈل | بہترین استعمال | لاگت | نوٹس |
|-------|----------|------|-------|
| `gpt-4.1` | اعلیٰ معیار کے، باریک بینی والے جوابات | زیادہ | بہترین نتائج، حتمی جانچ کے لیے تجویز کردہ |
| `gpt-4.1-mini/gpt-5-mini` | تیز رفتار تکرار، کم لاگت | کم | ورکشاپ کی تیاری اور فوری جانچ کے لیے موزوں |
| `gpt-4.1-nano` | سادہ کام | سب سے کم | سب سے کفایتی، لیکن جوابات نسبتاً سادہ |

1. دبائیں `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (یا سائڈبار میں **Model Catalog** کے تحت **Developer Tools** → **منتخب کریں**).
2. تلاش کریں **gpt-4.1** کیٹلاگ میں۔
3. تلاش کریں **OpenAI GPT-4.1-mini** (یا `gpt-5-mini` بہتر معیار کے لیے) اور کلک کریں **تعینات کریں**.

![Model Catalog، جس میں Microsoft Foundry پر تعیناتی کے لیے دستیاب gpt-4.1 ماڈلز دکھائے گئے ہیں](../../../../../translated_images/ur/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. تعیناتی کی ترتیب میں:
   - **تعیناتی کا نام:** پہلے سے موجود نام رہنے دیں یا حسبِ ضرورت نام درج کریں۔ **یہ نام یاد رکھیں.**
   - **ہدف:** منتخب کریں **Foundry Toolkit پر تعینات کریں** → اپنا پروجیکٹ منتخب کریں۔
5. کلک کریں **تعینات کریں** اور 1–3 منٹ انتظار کریں۔

> **تجویز:** استعمال کریں `gpt-4.1-mini/gpt-5-mini` ورکشاپ کے لیے—تیز، کفایتی اور اچھے نتائج دیتا ہے۔

### اپنی قدریں نوٹ کریں

تعیناتی کے بعد، یہ دو قدریں نوٹ کریں (آپ کو Module 03 میں ان کی ضرورت ہوگی):

| قدر | کہاں ملے گی |
|-------|-----------------|
| **پروجیکٹ اینڈپوائنٹ** | سائڈبار میں اپنے پروجیکٹ پر کلک کریں → تفصیلی منظر میں URL دکھائی دے گا (مثلاً، `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **ماڈل کی تعیناتی کا نام** | پروجیکٹ کو پھیلائیں → **Models** → اپنے تعینات کردہ ماڈل کے ساتھ درج نام (مثلاً، `gpt-4.1-mini/gpt-5-mini`) |

### RBAC کردار تفویض کریں

> ⚠️ **یہ وہ مرحلہ ہے جو اکثر رہ جاتا ہے.** درست کردار کے بغیر، Module 05 میں تعیناتی ناکام ہو جائے گی۔

#### مجھے کس کردار کی ضرورت ہے؟
آپ کے منظرنامے کے مطابق، آپ کو درج ذیل کرداروں کے مجموعے درکار ہیں:

| منظرنامہ | درکار کردار | انہیں کہاں تفویض کریں |
|----------|---------------|----------------------|
| نیا Foundry پروجیکٹ بنائیں | **Azure AI Owner** Foundry ریسورس پر | Azure Portal میں Foundry ریسورس |
| موجودہ پروجیکٹ پر تعینات کریں (نئے ریسورسز) | **Azure AI Owner** + **Contributor** سبسکرپشن پر | سبسکرپشن + Foundry ریسورس |
| مکمل طور پر ترتیب دیے گئے پروجیکٹ پر تعینات کریں | **Reader** اکاؤنٹ پر + **Azure AI User** پروجیکٹ پر | Azure Portal میں اکاؤنٹ + پروجیکٹ |

**اہم بات:** Azure `Owner` اور `Contributor` کردار صرف *انتظامی* اجازتوں کا احاطہ کرتے ہیں۔ آپ کو **Azure AI User** (یا اس سے اعلیٰ کردار) درکار ہے *ڈیٹا ایکشنز* جیسا کہ `agents/write` ایجنٹس بنانے اور تعینات کرنے کے لیے ضروری ہے۔

1. کھولیں [portal.azure.com](https://portal.azure.com).
2. اپنے **Foundry پروجیکٹ** کا نام تلاش کریں → نتیجے پر کلک کریں جس کی قسم **"Foundry Toolkit project"** (والا ہو، پیرنٹ اکاؤنٹ والا نہیں).
3. کلک کریں **رسائی کنٹرول (IAM)** بائیں نیویگیشن میں۔
4. کلک کریں **+ شامل کریں** → **کردار کی تفویض شامل کریں**.
5. **Role ٹیب:** تلاش کریں **Azure AI User**, اسے منتخب کریں، پھر کلک کریں **اگلا**.
6. **Members ٹیب:** منتخب کریں **صارف، گروپ یا سروس پرنسپل** → کلک کریں **+ ممبرز منتخب کریں** → خود کو تلاش کر کے منتخب کریں → پھر کلک کریں **منتخب کریں**.
7. کلک کریں **جائزہ لیں + تفویض کریں** → **جائزہ لیں + تفویض کریں** دوبارہ۔
8. **1–2 منٹ انتظار کریں** تبدیلی لاگو ہونے کے لیے۔

> **اس کردار کی وجہ?** Azure `Owner`/`Contributor` صرف انتظامی اجازتیں دیتا ہے۔ **Azure AI User** کردار وہ `agents/write` ڈیٹا ایکشن کی اجازت دیتا ہے جو ایجنٹس بنانے اور تعینات کرنے کے لیے درکار ہے۔ دیکھیں [Foundry RBAC کی دستاویزات](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure Portal کا Access Control IAM صفحہ، جس میں Azure AI User کردار کی تفویض دکھائی گئی ہے](../../../../../translated_images/ur/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ راستہ B—مقامی / مفت درجے کا (Azure سبسکرپشن درکار نہیں)</strong></summary>

### Foundry Local

Foundry Local آپ کو اپنی مشین پر AI ماڈلز چلانے دیتا ہے—کلاؤڈ اکاؤنٹ کی ضرورت نہیں۔ آپ ذیل کے طریقے سے ماڈل کیٹلاگ کے ذریعے Foundry Toolkit میں Foundry Local ماڈلز تک رسائی حاصل کر سکتے ہیں:

1. Foundry Toolkit ایکسٹینشن پر جائیں۔
2. Foundry Toolkit نیویگیشن میں جائیں **Developer Tools** > اور منتخب کریں **Model Catalog**
3. نئی ونڈو میں منتخب کریں **local** نیویگیشن بار سے۔ 
4. نیچے اسکرول کریں **Phi 4 Mini,** اور کلک کریں **شامل کرنے کے بٹن پر** ایک پاپ اپ ظاہر ہوگا جو بتائے گا کہ ماڈل ڈاؤن لوڈ ہو رہا ہے۔
5. ماڈل ڈاؤن لوڈ ہونے کے بعد، آپ اگلے مرحلے پر جا سکتے ہیں۔

</details>

### ✅ پڑتال کا مرحلہ


- [ ] `Ctrl+Shift+P` → "Foundry Toolkit" میں دستیاب کمانڈز دکھائی دیتے ہیں
- [ ] Foundry Toolkit ایکسٹینشن انسٹال ہے اور سائڈبار بغیر کسی خرابی کے کھلتی ہے
- [ ] VS Code کھلتا ہے اور درست طور پر چلتا ہے
- [ ] `python --version` 3.12+ دکھاتا ہے
- [ ] VS Code ایکٹیویٹی بار میں Foundry Toolkit آئیکن نظر آتا ہے
- [ ] **راستہ A:** `az login` کامیاب ہوتا ہے، سبسکرپشن فعال ہے
- [ ] **راستہ B:** Foundry Local چل رہا ہے (`foundry local status`)
- [ ] **راستہ A:** سائڈبار میں Foundry پروجیکٹ نظر آتا ہے، ماڈل تعینات ہے، Azure AI User کردار تفویض ہے
- [ ] **راستہ B:** ماڈل کے ساتھ Foundry Local چل رہا ہے
- [ ] آپ نے نوٹ کر لیا ہے **اینڈپوائنٹ** اور **ماڈل کی تعیناتی کا نام**



**پچھلا:** [00 - ضروریات](00-prerequisites.md) · **اگلا:** [02 - میزبان ایجنٹ بنائیں →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ڈس کلیمر**:
یہ دستاویز AI ترجمہ سروس [Co-op Translator](https://github.com/Azure/co-op-translator) کے ذریعے ترجمہ کی گئی ہے۔ جبکہ ہم درستگی کے لیے کوشاں ہیں، براہ کرم اس بات سے آگاہ رہیں کہ خودکار ترجمے میں غلطیاں یا عدم درستیاں ہو سکتی ہیں۔ اصل دستاویز اپنے مادری زبان میں مستند ماخذ سمجھی جائے گی۔ حساس معلومات کے لیے پیشہ ور انسانی ترجمہ کی سفارش کی جاتی ہے۔ اس ترجمے کے استعمال سے پیدا ہونے والی کسی بھی غلط فہمی یا غلط تشریح کی ذمہ داری ہم قبول نہیں کرتے۔
<!-- CO-OP TRANSLATOR DISCLAIMER END -->