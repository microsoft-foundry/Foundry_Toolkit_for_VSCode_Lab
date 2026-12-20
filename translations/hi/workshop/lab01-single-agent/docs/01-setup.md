# सेटअप: एक्सटेंशन, प्रोजेक्ट और मॉडल

⏱️ ~15 मिनट

इस मॉड्यूल में, आप Foundry Toolkit एक्सटेंशन इंस्टॉल और सत्यापित करेंगे, एक (या उससे कनेक्ट करेंगे) Foundry प्रोजेक्ट बनाएँगे और एक मॉडल डिप्लॉय करेंगे, जिसका उपयोग आपका एजेंट करेगा।

## चरण 1: Foundry Toolkit इंस्टॉल करें

**VS Code के लिए Foundry Toolkit** इस वर्कशॉप का मुख्य एक्सटेंशन है। यह प्रोजेक्ट बनाने, मॉडल डिप्लॉय करने, एजेंट का स्कैफ़ोल्ड तैयार करने, स्थानीय रूप से परीक्षण करने (Agent Inspector)और क्लाउड पर डिप्लॉय करने की सुविधा देता है — सब कुछ VS Code से।

1. VS Code खोलें, फिर `Ctrl+Shift+X` दबाकर **Extensions** पैनल खोलें।
2. खोजें **Foundry Toolkit**.
3. इंस्टॉल करें **VS Code के लिए Foundry Toolkit** (प्रकाशक: Microsoft, आईडी: `ms-windows-ai-studio.windows-ai-studio`).
4. इंस्टॉलेशन के बाद, **Foundry Toolkit** आइकन Activity Bar में दिखाई देगा (बाएँ साइडबार में).

> *ध्यान दें: पुराने एक्सटेंशन संस्करणों में Activity Bar पर "AI TOOLKIT" दिखाई दे सकता है। इसकी कार्यक्षमता समान है.*

![VS Code Activity Bar में Foundry Toolkit आइकन चुना हुआ है और साइडबार में My Resources दिख रहा है (प्रोजेक्ट, जिसमें Models, Agents, Tools, Knowledge और Evaluations हैं) और Developer Tools](../../../../../translated_images/hi/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## चरण 2: अपनी पहुँच के आधार पर सेटअप करें

> **अपना पथ चुनें:** नीचे वह अनुभाग खोलें जो आपके सेटअप से मेल खाता हो। आपको केवल **एक** पथ पूरा करना है।

<details>
<summary><strong>🅰️ पथ A - Azure क्लाउड (के लिए Azure सदस्यता आवश्यक है)</strong></summary>

### Azure CLI

1. यहाँ से इंस्टॉल करें [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. सत्यापित करें: `az --version` (2.80.0+ अपेक्षित है).
3. साइन इन करें: `az login`

### प्रमाणीकरण विकल्प

यह [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) उपयोग करता है [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) जो क्रम से प्रमाणीकरण के कई तरीके आज़माता है। अपने परिवेश के लिए उपयुक्त तरीका चुनें:

#### विकल्प 1: VS Code खाते (वर्कशॉप के लिए अनुशंसित)
1. क्लिक करें **Accounts** आइकन पर (व्यक्ति की आकृति) VS Code के निचले-बाएँ कोने में।
2. चुनें **Microsoft Foundry का उपयोग करने के लिए साइन इन करें** (या **Azure से साइन इन करें**).
3. एक ब्राउज़र खुलेगा — उस Azure खाते से साइन इन करें जिसे आपकी सदस्यता तक पहुँच प्राप्त है।
4. VS Code पर लौटें। आपको निचले-बाएँ कोने में अपने खाते का नाम दिखना चाहिए।

#### विकल्प 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### विकल्प 3: सर्विस प्रिंसिपल (एंटरप्राइज़/CI)
प्रतिबंधित परिवेशों या CI/CD पाइपलाइनों के लिए, अपने `.env` फ़ाइल में ये परिवेश वेरिएबल सेट करें:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **यह कैसे `DefaultAzureCredential` काम करता है:** यह पहले परिवेश वेरिएबल, फिर मैनेज्ड आइडेंटिटी, फिर VS Code साइन-इन और फिर Azure CLI आज़माता है — और जो पहले सफल होता है, उसी का उपयोग करता है। देखें [क्रेडेंशियल चेन दस्तावेज़](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. इंस्टॉल करें: `winget install microsoft.azd` (Windows) या देखें [इंस्टॉलेशन दस्तावेज़](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. सत्यापित करें: `azd version`
3. साइन इन करें: `azd auth login`

### Docker Desktop (वैकल्पिक)

Docker की ज़रूरत केवल तभी है, जब आप स्थानीय रूप से कंटेनर बनाना चाहते हैं। डिप्लॉयमेंट के दौरान Foundry एक्सटेंशन अपने आप बिल्ड संभालता है।

1. यहाँ से इंस्टॉल करें [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. सत्यापित करें: `docker info`

### Azure सदस्यता और RBAC

1. यहाँ साइन इन करें [portal.azure.com](https://portal.azure.com).
2. यहाँ जाएँ **Subscriptions** और पुष्टि करें कि कम-से-कम एक **Active**.
3. हो। अपना **Subscription ID** लिख लें — आपको इसकी ज़रूरत मॉड्यूल 01 में होगी।

![Azure Portal का Subscriptions ब्लेड, जिसमें एक सक्रिय सदस्यता और उसका Subscription ID दिख रहा है](../../../../../translated_images/hi/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC परिदृश्य तालिका

[होस्ट किए गए एजेंट](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) डिप्लॉयमेंट के लिए **डेटा कार्रवाई** अनुमतियाँ आवश्यक हैं, जो मानक Azure `Owner` और `Contributor` भूमिकाओं में **शामिल** नहीं होतीं। आवश्यक भूमिकाएँ जानने के लिए नीचे दी गई तालिका का उपयोग करें:

| परिदृश्य | आवश्यक भूमिकाएँ | उन्हें कहाँ असाइन करें |
|----------|---------------|----------------------|
| नया Foundry प्रोजेक्ट बनाएँ | **Azure AI Owner** Foundry संसाधन पर | Azure Portal में Foundry संसाधन |
| मौजूदा प्रोजेक्ट पर डिप्लॉय करें (नए संसाधन) | **Azure AI Owner** + **Contributor** सदस्यता पर | सदस्यता + Foundry संसाधन |
| पूरी तरह कॉन्फ़िगर किए गए प्रोजेक्ट पर डिप्लॉय करें | **Reader** खाते पर + **Azure AI User** प्रोजेक्ट पर | Azure Portal में खाता + प्रोजेक्ट |
| केवल स्थानीय परीक्षण (कोई डिप्लॉयमेंट नहीं) | **Azure AI User** प्रोजेक्ट पर | Azure Portal में प्रोजेक्ट |

> **मुख्य बात:** Azure `Owner` और `Contributor` भूमिकाएँ केवल *प्रबंधन* अनुमतियाँ (ARM संचालन)को कवर करती हैं। आपको [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (या उससे उच्च भूमिका) की *डेटा कार्रवाइयों* जैसे `agents/write` के लिए ज़रूरत है, जो एजेंट बनाने और डिप्लॉय करने हेतु आवश्यक है।

## Foundry प्रोजेक्ट से कनेक्ट करें या बनाएँ

![VS Code Command Palette में Foundry Toolkit कमांड](../../../../../translated_images/hi/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. दबाएँ `Ctrl+Shift+P` → टाइप करें **Foundry Toolkit: Create Project** → इसे चुनें।
2. ड्रॉपडाउन से अपनी **Azure सदस्यता** चुनें।
3. एक **संसाधन समूह** (चुनें या बनाएँ, जैसे `rg-hosted-agents-workshop`).
4. एक **क्षेत्र** चुनें जो होस्ट किए गए एजेंट का समर्थन करता हो: `East US`, `West US 2`, या `Sweden Central`। देखें [क्षेत्र की उपलब्धता](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. प्रोजेक्ट का नाम दर्ज करें (जैसे, `workshop-agents`).
6. प्रावधान पूरा होने के लिए 2–5 मिनट प्रतीक्षा करें। VS Code में प्रगति की सूचना दिखाई देगी।
7. पूरा होने पर, आपका प्रोजेक्ट **Foundry Toolkit** साइडबार में **My Resources**.

![के अंतर्गत दिखाई देगा](../../../../../translated_images/hi/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## मॉडल डिप्लॉय करें और RBAC असाइन करें

आपके होस्ट किए गए एजेंट को जवाब तैयार करने के लिए AI मॉडल की ज़रूरत है।

#### मॉडल चयन मैट्रिक्स
अपनी ज़रूरतों के आधार पर, आप अलग-अलग मॉडल स्तरों में से चुन सकते हैं:

| मॉडल | किसके लिए सबसे अच्छा | लागत | टिप्पणियाँ |
|-------|----------|------|-------|
| `gpt-4.1` | उच्च-गुणवत्ता वाले, सूक्ष्म जवाब | अधिक | सबसे अच्छे परिणाम, अंतिम परीक्षण के लिए अनुशंसित |
| `gpt-4.1-mini/gpt-5-mini` | तेज़ पुनरावृत्ति, कम लागत | कम | वर्कशॉप डेवलपमेंट और तेज़ परीक्षण के लिए अच्छा |
| `gpt-4.1-nano` | हल्के कार्य | सबसे कम | सबसे किफ़ायती, लेकिन जवाब सरल होते हैं |

1. दबाएँ `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (या साइडबार में **Model Catalog** के अंतर्गत **Developer Tools** → **पर क्लिक करें**).
2. खोजें **gpt-4.1** कैटलॉग में।
3. ढूँढ़ें **OpenAI GPT-4.1-mini** (या `gpt-5-mini` बेहतर गुणवत्ता के लिए) और क्लिक करें **Deploy**.

![Model Catalog में Microsoft Foundry पर डिप्लॉयमेंट के लिए उपलब्ध gpt-4.1 मॉडल दिख रहे हैं](../../../../../translated_images/hi/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. डिप्लॉयमेंट कॉन्फ़िगरेशन में:
   - **डिप्लॉयमेंट का नाम:** डिफ़ॉल्ट नाम रहने दें या कोई कस्टम नाम दर्ज करें। **यह नाम याद रखें.**
   - **लक्ष्य:** चुनें **Deploy to Foundry Toolkit** → अपना प्रोजेक्ट चुनें।
5. क्लिक करें **Deploy** और 1–3 मिनट प्रतीक्षा करें।

> **सुझाव:** उपयोग करें `gpt-4.1-mini/gpt-5-mini` वर्कशॉप के लिए — तेज़, किफ़ायती और अच्छे परिणाम देता है।

### अपने मान लिख लें

डिप्लॉयमेंट के बाद, ये दो मान लिख लें (आपको इनकी ज़रूरत मॉड्यूल 03 में होगी):

| मान | इसे कहाँ ढूँढ़ें |
|-------|-----------------|
| **प्रोजेक्ट एंडपॉइंट** | साइडबार में अपने प्रोजेक्ट पर क्लिक करें → विवरण दृश्य में URL दिखाई देगा (जैसे, `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **मॉडल डिप्लॉयमेंट का नाम** | प्रोजेक्ट विस्तृत करें → **Models** → आपके डिप्लॉय किए गए मॉडल के आगे दिया गया नाम (जैसे, `gpt-4.1-mini/gpt-5-mini`) |

### RBAC भूमिका असाइन करें

> ⚠️ **यह वह चरण है जिसे अक्सर छोड़ दिया जाता है.** सही भूमिका के बिना, मॉड्यूल 05 में डिप्लॉयमेंट विफल हो जाएगा।

#### मुझे किस भूमिका की ज़रूरत है?
आपके परिदृश्य के आधार पर, आपको निम्नलिखित भूमिका संयोजनों की ज़रूरत होगी:

| परिदृश्य | आवश्यक भूमिकाएँ | उन्हें कहाँ असाइन करें |
|----------|---------------|----------------------|
| नया Foundry प्रोजेक्ट बनाएँ | **Azure AI Owner** Foundry संसाधन पर | Azure Portal में Foundry संसाधन |
| मौजूदा प्रोजेक्ट पर डिप्लॉय करें (नए संसाधन) | **Azure AI Owner** + **Contributor** सदस्यता पर | सदस्यता + Foundry संसाधन |
| पूरी तरह कॉन्फ़िगर किए गए प्रोजेक्ट पर डिप्लॉय करें | **Reader** खाते पर + **Azure AI User** प्रोजेक्ट पर | Azure Portal में खाता + प्रोजेक्ट |

**मुख्य बात:** Azure `Owner` और `Contributor` भूमिकाएँ केवल *प्रबंधन* अनुमतियों को कवर करती हैं। आपको **Azure AI User** (या उससे उच्च भूमिका) की *डेटा कार्रवाइयों* जैसे `agents/write` एजेंट बनाने और डिप्लॉय करने के लिए ज़रूरी है।

1. खोलें [portal.azure.com](https://portal.azure.com).
2. अपना **Foundry प्रोजेक्ट** खोजें → उस परिणाम पर क्लिक करें जिसका प्रकार **"Foundry Toolkit project"** (हो, मूल खाते पर नहीं).
3. क्लिक करें **Access control (IAM)** बाएँ नेविगेशन में।
4. क्लिक करें **+ Add** → **Add role assignment**.
5. **Role टैब:** खोजें **Azure AI User**, इसे चुनें, फिर क्लिक करें **Next**.
6. **Members टैब:** चुनें **User, group, or service principal** → क्लिक करें **+ Select members** → खुद को ढूँढ़कर चुनें → क्लिक करें **Select**.
7. क्लिक करें **Review + assign** → **Review + assign** फिर से।
8. **1–2 मिनट प्रतीक्षा करें** परिवर्तनों के लागू होने के लिए।

> **इस भूमिका की ज़रूरत क्यों है?** Azure `Owner`/`Contributor` केवल प्रबंधन अनुमतियाँ देता है। **Azure AI User** भूमिका एजेंट बनाने और डिप्लॉय करने के लिए आवश्यक `agents/write` डेटा कार्रवाई की अनुमति देती है। देखें [Foundry RBAC दस्तावेज़](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure Portal का Access Control IAM पृष्ठ, जिसमें Azure AI User भूमिका असाइनमेंट दिख रहा है](../../../../../translated_images/hi/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ पथ B - स्थानीय / निःशुल्क स्तर (Azure सदस्यता की ज़रूरत नहीं)</strong></summary>

### Foundry Local

Foundry Local आपको अपने ही कंप्यूटर पर AI मॉडल चलाने देता है — क्लाउड खाते की ज़रूरत नहीं। आप नीचे दिए तरीके से मॉडल कैटलॉग के माध्यम से Foundry Toolkit का उपयोग करके Foundry Local मॉडल तक पहुँच सकते हैं:

1. Foundry Toolkit एक्सटेंशन पर जाएँ।
2. Foundry Toolkit नेविगेशन में जाएँ **Developer Tools** > और चुनें **Model Catalog**
3. नई विंडो में, चुनें **local** नेविगेशन बार से। 
4. नीचे स्क्रॉल करके जाएँ **Phi 4 Mini,** और क्लिक करें **add बटन पर** एक पॉप-अप दिखाई देगा, जो बताएगा कि मॉडल डाउनलोड हो रहा है।
5. मॉडल डाउनलोड हो जाने पर, आप अगले चरण पर जा सकते हैं।

</details>

### ✅ जाँच बिंदु


- [ ] `Ctrl+Shift+P` → "Foundry Toolkit" में उपलब्ध कमांड दिखाई दे रहे हैं
- [ ] Foundry Toolkit एक्सटेंशन इंस्टॉल है और साइडबार बिना किसी त्रुटि के लोड होता है
- [ ] VS Code खुलता है और सही ढंग से चलता है
- [ ] `python --version` 3.12+ दिखाता है
- [ ] VS Code Activity Bar में Foundry Toolkit आइकन दिखाई देता है
- [ ] **पथ A:** `az login` सफल होता है, सदस्यता Active है
- [ ] **पथ B:** Foundry Local चल रहा है (`foundry local status`)
- [ ] **पथ A:** साइडबार में Foundry प्रोजेक्ट दिखाई देता है, मॉडल डिप्लॉय किया गया है और Azure AI User भूमिका असाइन की गई है
- [ ] **पथ B:** मॉडल के साथ Foundry Local चल रहा है
- [ ] आपने ये मान लिख लिए हैं: **एंडपॉइंट** और **मॉडल डिप्लॉयमेंट का नाम**



**पिछला:** [00 - पूर्वापेक्षाएँ](00-prerequisites.md) · **अगला:** [02 - होस्ट किया गया एजेंट बनाएँ →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
इस दस्तावेज़ का अनुवाद AI अनुवाद सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) का उपयोग करके किया गया है। जबकि हम सटीकता के लिए प्रयास करते हैं, कृपया ध्यान दें कि स्वचालित अनुवादों में त्रुटियाँ या अशुद्धियाँ हो सकती हैं। मूल दस्तावेज़ अपनी मूल भाषा में ही प्रामाणिक स्रोत माना जाना चाहिए। महत्वपूर्ण जानकारी के लिए, पेशेवर मानव अनुवाद की सिफारिश की जाती है। इस अनुवाद के उपयोग से उत्पन्न किसी भी गलतफहमी या गलत व्याख्या के लिए हम उत्तरदायी नहीं हैं।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->