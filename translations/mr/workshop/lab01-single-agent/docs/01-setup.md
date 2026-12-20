# सेटअप: एक्स्टेंशन, प्रोजेक्ट आणि मॉडेल

⏱️ ~१५ मिनिटे

या मॉड्यूलमध्ये, तुम्ही Foundry Toolkit एक्स्टेंशन इंस्टॉल आणि पडताळता, (किंवा कनेक्ट करता) Foundry प्रोजेक्टशी आणि तुमचा एजंट वापरणार असलेले मॉडेल डिप्लॉय करता.

## पायरी १: Foundry Toolkit इंस्टॉल करा

**VS Code साठी Foundry Toolkit** हे या कार्यशाळेसाठीचे मुख्य एक्स्टेंशन आहे. यात प्रोजेक्ट तयार करणे, मॉडेल डिप्लॉय करणे, एजंटची संरचना तयार करणे, स्थानिक चाचणी (Agent Inspector)आणि क्लाउड डिप्लॉयमेंट या सुविधा थेट VS Code मधून मिळतात.

1. VS Code उघडा आणि नंतर दाबा `Ctrl+Shift+X` उघडण्यासाठी **एक्स्टेंशन्स** पॅनल.
2. शोधा **Foundry Toolkit**.
3. इंस्टॉल करा **VS Code साठी Foundry Toolkit** (प्रकाशक: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. इंस्टॉलेशननंतर, **Foundry Toolkit** आयकॉन Activity Bar मध्ये दिसतो (डाव्या साइडबारमध्ये).

> *टीप: जुन्या एक्स्टेंशन आवृत्त्यांमध्ये Activity Bar वर "AI TOOLKIT" दिसू शकते. कार्यक्षमता तीच आहे.*

![VS Code Activity Bar मध्ये Foundry Toolkit आयकॉन निवडलेला असून, साइडबारमध्ये My Resources दिसत आहे (Models, Agents, Tools, Knowledge आणि Evaluations असलेला प्रोजेक्ट) आणि Developer Tools](../../../../../translated_images/mr/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## पायरी २: तुमच्या प्रवेशानुसार सेटअप करा

> **तुमचा मार्ग निवडा:** तुमच्या सेटअपशी जुळणारा खालील विभाग विस्तृत करा. तुम्हाला फक्त **एक** मार्ग पूर्ण करायचा आहे.

<details>
<summary><strong>🅰️ मार्ग A - Azure क्लाउड (यासाठी Azure सदस्यता आवश्यक आहे)</strong></summary>

### Azure CLI

1. येथून इंस्टॉल करा [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. पडताळा: `az --version` (2.80.0+ अपेक्षित).
3. साइन इन करा: `az login`

### प्रमाणीकरणाचे पर्याय

द [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) वापरते [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) जे क्रमाने अनेक प्रमाणीकरण पद्धती वापरून पाहते. तुमच्या वातावरणाला योग्य असलेली पद्धत निवडा:

#### पर्याय १: VS Code खाती (कार्यशाळांसाठी शिफारस केलेले)
1. क्लिक करा **खाती** आयकॉन (व्यक्तीची आकृती) VS Code च्या खालच्या डाव्या कोपऱ्यात.
2. निवडा **Microsoft Foundry वापरण्यासाठी साइन इन करा** (किंवा **Azure सह साइन इन करा**).
3. ब्राउझर उघडेल - तुमच्या सदस्यतेचा प्रवेश असलेल्या Azure खात्याने साइन इन करा.
4. VS Code वर परत या. खालच्या डाव्या कोपऱ्यात तुमच्या खात्याचे नाव दिसले पाहिजे.

#### पर्याय २: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### पर्याय ३: सेवा प्रमुख (एंटरप्राइझ/CI)
प्रतिबंधित वातावरणांसाठी किंवा CI/CD पाइपलाइन्ससाठी, तुमच्या `.env` फाइलमध्ये ही पर्यावरण चल सेट करा:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **कसे `DefaultAzureCredential` कार्य करते:** ते आधी पर्यावरण चल, त्यानंतर व्यवस्थापित ओळख, मग VS Code साइन-इन आणि शेवटी Azure CLI वापरून पाहते - आणि जी पद्धत प्रथम यशस्वी होते ती वापरते. पहा [क्रेडेन्शियल चेन दस्तऐवज](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. इंस्टॉल करा: `winget install microsoft.azd` (Windows) किंवा पहा [इंस्टॉलेशन दस्तऐवज](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. पडताळा: `azd version`
3. साइन इन करा: `azd auth login`

### Docker Desktop (पर्यायी)

तुम्हाला कंटेनर स्थानिकरीत्या तयार करायचे असल्यासच Docker आवश्यक आहे. डिप्लॉयमेंटदरम्यान Foundry एक्स्टेंशन बिल्ड आपोआप हाताळते.

1. येथून इंस्टॉल करा [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. पडताळा: `docker info`

### Azure सदस्यता आणि RBAC

1. येथे साइन इन करा [portal.azure.com](https://portal.azure.com).
2. येथे जा **सदस्यता** आणि किमान एक सदस्यता **सक्रिय**.
3. आहे याची खात्री करा. तुमचा **सदस्यता ID** नोंदवा - तो मॉड्यूल 01 मध्ये लागेल.

![सक्रिय सदस्यता आणि सदस्यता ID दाखवणारा Azure Portal मधील Subscriptions विभाग](../../../../../translated_images/mr/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC परिस्थिती तक्ता

[होस्ट केलेल्या एजंटच्या](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) डिप्लॉयमेंटसाठी **डेटा कृती** परवानग्या आवश्यक आहेत, ज्या मानक Azure `Owner` आणि `Contributor` भूमिकांमध्ये **समाविष्ट** नसतात. तुम्हाला कोणत्या भूमिका हव्या आहेत हे ठरवण्यासाठी खालील तक्ता वापरा:

| परिस्थिती | आवश्यक भूमिका | त्या कुठे नियुक्त करायच्या |
|----------|---------------|----------------------|
| नवीन Foundry प्रोजेक्ट तयार करा | **Azure AI Owner** Foundry संसाधनावर | Azure Portal मधील Foundry संसाधन |
| अस्तित्वात असलेल्या प्रोजेक्टवर डिप्लॉय करा (नवीन संसाधने) | **Azure AI Owner** + **Contributor** सदस्यतेवर | सदस्यता + Foundry संसाधन |
| पूर्णपणे कॉन्फिगर केलेल्या प्रोजेक्टवर डिप्लॉय करा | **Reader** खात्यावर + **Azure AI User** प्रोजेक्टवर | Azure Portal मधील खाते + प्रोजेक्ट |
| फक्त स्थानिक चाचणी (डिप्लॉयमेंट नाही) | **Azure AI User** प्रोजेक्टवर | Azure Portal मधील प्रोजेक्ट |

> **महत्त्वाचा मुद्दा:** Azure `Owner` आणि `Contributor` भूमिका फक्त *व्यवस्थापन* परवानग्या (ARM ऑपरेशन्स)यांसाठीच आहेत. तुम्हाला [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (किंवा त्यावरील भूमिका) यासाठी *डेटा कृती* जसे की `agents/write` आवश्यक आहे, जी एजंट तयार करण्यासाठी आणि डिप्लॉय करण्यासाठी लागते.

## Foundry प्रोजेक्टशी कनेक्ट करा किंवा तयार करा

![VS Code Command Palette मधील Foundry Toolkit कमांड](../../../../../translated_images/mr/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. दाबा `Ctrl+Shift+P` → टाइप करा **Foundry Toolkit: Create Project** → ते निवडा.
2. तुमची **Azure सदस्यता** ड्रॉपडाउनमधून निवडा.
3. निवडा किंवा तयार करा **संसाधन गट** (उदा., `rg-hosted-agents-workshop`).
4. निवडा **प्रदेश** जो होस्ट केलेल्या एजंटना समर्थन देतो: `East US`, `West US 2`, किंवा `Sweden Central`. पहा [प्रदेश उपलब्धता](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. प्रोजेक्टचे नाव प्रविष्ट करा (उदा., `workshop-agents`).
6. तरतूद पूर्ण होण्यासाठी २–५ मिनिटे थांबा. VS Code मध्ये प्रगतीची सूचना दिसेल.
7. पूर्ण झाल्यावर, तुमचा प्रोजेक्ट **Foundry Toolkit** साइडबारमध्ये **My Resources अंतर्गत दिसेल**.

![My Resources अंतर्गत Models आणि Agents नोड्ससह प्रोजेक्ट दाखवणारा Foundry Toolkit साइडबार](../../../../../translated_images/mr/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## मॉडेल डिप्लॉय करा आणि RBAC नियुक्त करा

तुमच्या होस्ट केलेल्या एजंटला प्रतिसाद तयार करण्यासाठी AI मॉडेल आवश्यक आहे.

#### मॉडेल निवड मॅट्रिक्स
तुमच्या गरजांनुसार, तुम्ही वेगवेगळ्या मॉडेल स्तरांमधून निवड करू शकता:

| मॉडेल | कशासाठी सर्वोत्तम | खर्च | टिपा |
|-------|----------|------|-------|
| `gpt-4.1` | उच्च दर्जाचे, सूक्ष्म प्रतिसाद | जास्त | सर्वोत्तम परिणाम, अंतिम चाचणीसाठी शिफारस केलेले |
| `gpt-4.1-mini/gpt-5-mini` | जलद पुनरावृत्ती, कमी खर्च | कमी | कार्यशाळेतील विकास आणि जलद चाचणीसाठी चांगले |
| `gpt-4.1-nano` | हलकी कामे | सर्वात कमी | सर्वाधिक किफायतशीर, पण प्रतिसाद साधे |

1. दाबा `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (किंवा क्लिक करा **Model Catalog** साइडबारमधील **Developer Tools अंतर्गत** → **Discover**).
2. शोधा **gpt-4.1** कॅटलॉगमध्ये.
3. शोधा **OpenAI GPT-4.1-mini** (किंवा `gpt-5-mini` अधिक चांगल्या गुणवत्तेसाठी) आणि क्लिक करा **डिप्लॉय करा**.

![Microsoft Foundry वर डिप्लॉयमेंटसाठी उपलब्ध gpt-4.1 मॉडेल दाखवणारा Model Catalog](../../../../../translated_images/mr/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. डिप्लॉयमेंट कॉन्फिगरेशनमध्ये:
   - **डिप्लॉयमेंटचे नाव:** डीफॉल्ट नाव ठेवा किंवा सानुकूल नाव प्रविष्ट करा. **हे नाव लक्षात ठेवा.**
   - **लक्ष्य:** निवडा **Foundry Toolkit वर डिप्लॉय करा** → तुमचा प्रोजेक्ट निवडा.
5. क्लिक करा **डिप्लॉय करा** आणि १–३ मिनिटे थांबा.

> **शिफारस:** वापरा `gpt-4.1-mini/gpt-5-mini` कार्यशाळेसाठी - जलद, परवडणारे आणि चांगले परिणाम देते.

### तुमची मूल्ये नोंदवा

डिप्लॉयमेंटनंतर, ही दोन मूल्ये नोंदवा (ती मॉड्यूल 03 मध्ये लागतील):

| मूल्य | ते कुठे मिळेल |
|-------|-----------------|
| **प्रोजेक्ट एंडपॉइंट** | साइडबारमध्ये तुमच्या प्रोजेक्टवर क्लिक करा → तपशील दृश्यात URL दिसतो (उदा., `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **मॉडेल डिप्लॉयमेंटचे नाव** | प्रोजेक्ट विस्तृत करा → **Models** → तुमच्या डिप्लॉय केलेल्या मॉडेलच्या शेजारील नाव (उदा., `gpt-4.1-mini/gpt-5-mini`) |

### RBAC भूमिका नियुक्त करा

> ⚠️ **ही सर्वाधिक वेळा चुकणारी पायरी आहे.** योग्य भूमिकेशिवाय मॉड्यूल 05 मधील डिप्लॉयमेंट अयशस्वी होईल.

#### मला कोणती भूमिका हवी?
तुमच्या परिस्थितीनुसार, तुम्हाला खालील भूमिका-संयोजन आवश्यक आहे:

| परिस्थिती | आवश्यक भूमिका | त्या कुठे नियुक्त करायच्या |
|----------|---------------|----------------------|
| नवीन Foundry प्रोजेक्ट तयार करा | **Azure AI Owner** Foundry संसाधनावर | Azure Portal मधील Foundry संसाधन |
| अस्तित्वात असलेल्या प्रोजेक्टवर डिप्लॉय करा (नवीन संसाधने) | **Azure AI Owner** + **Contributor** सदस्यतेवर | सदस्यता + Foundry संसाधन |
| पूर्णपणे कॉन्फिगर केलेल्या प्रोजेक्टवर डिप्लॉय करा | **Reader** खात्यावर + **Azure AI User** प्रोजेक्टवर | Azure Portal मधील खाते + प्रोजेक्ट |

**महत्त्वाचा मुद्दा:** Azure `Owner` आणि `Contributor` भूमिका फक्त *व्यवस्थापन* परवानग्यांसाठी आहेत. तुम्हाला **Azure AI User** (किंवा त्यावरील भूमिका) यासाठी *डेटा कृती* जसे की `agents/write` एजंट तयार करणे आणि डिप्लॉय करणे आवश्यक आहे.

1. उघडा [portal.azure.com](https://portal.azure.com).
2. तुमच्या **Foundry प्रोजेक्टचे** नाव शोधा → प्रकार म्हणून **"Foundry Toolkit project"** (निवडून निकालावर क्लिक करा, पालक खात्यावर नाही).
3. क्लिक करा **प्रवेश नियंत्रण (IAM)** डाव्या नेव्हिगेशनमध्ये.
4. क्लिक करा **+ जोडा** → **भूमिका नियुक्ती जोडा**.
5. **भूमिका टॅब:** शोधा **Azure AI User**, ते निवडा, क्लिक करा **पुढे**.
6. **सदस्य टॅब:** निवडा **वापरकर्ता, गट किंवा सेवा प्रमुख** → क्लिक करा **+ सदस्य निवडा** → स्वतःला शोधून निवडा → क्लिक करा **निवडा**.
7. क्लिक करा **पुनरावलोकन करा + नियुक्त करा** → **पुनरावलोकन करा + नियुक्त करा** पुन्हा.
8. **प्रसारासाठी १–२ मिनिटे थांबा** होण्यासाठी.

> **ही भूमिका का?** Azure `Owner`/`Contributor` फक्त व्यवस्थापन परवानग्या देते. ही **Azure AI User** भूमिका `agents/write` एजंट तयार करण्यासाठी आणि डिप्लॉय करण्यासाठी आवश्यक डेटा कृतीची परवानगी देते. पहा [Foundry RBAC दस्तऐवज](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure AI User भूमिका नियुक्ती दाखवणारे Azure Portal Access Control IAM पृष्ठ](../../../../../translated_images/mr/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ मार्ग B - स्थानिक / मोफत स्तर (Azure सदस्यता आवश्यक नाही)</strong></summary>

### Foundry Local

Foundry Local तुम्हाला तुमच्या स्वतःच्या मशीनवर AI मॉडेल चालवू देते - क्लाउड खाते आवश्यक नाही. खालीलप्रमाणे मॉडेल कॅटलॉगद्वारे Foundry Toolkit वापरून Foundry Local मॉडेल्समध्ये प्रवेश करू शकता:

1. Foundry Toolkit एक्स्टेंशनवर जा.
2. Foundry Toolkit नेव्हिगेशनमध्ये जा **Developer Tools** > आणि निवडा **Model Catalog**
3. नवीन विंडोमध्ये निवडा **local** नेव्हिगेशन बारमधून. 
4. खाली स्क्रोल करा **Phi 4 Mini,** आणि क्लिक करा **जोडा बटण** मॉडेल डाउनलोड होत असल्याची सूचना देणारी पॉप-अप विंडो दिसेल.
5. मॉडेल डाउनलोड झाल्यावर, तुम्ही पुढील पायरीकडे जाऊ शकता.

</details>

### ✅ तपासणी बिंदू


- [ ] `Ctrl+Shift+P` → "Foundry Toolkit" मध्ये उपलब्ध कमांड दिसतात
- [ ] Foundry Toolkit एक्स्टेंशन इंस्टॉल केलेले आहे आणि साइडबार त्रुटींशिवाय लोड होतो
- [ ] VS Code उघडते आणि योग्यरीत्या चालते
- [ ] `python --version` 3.12+ दाखवते
- [ ] VS Code Activity Bar मध्ये Foundry Toolkit आयकॉन दिसतो
- [ ] **मार्ग A:** `az login` यशस्वी होतो, सदस्यता सक्रिय आहे
- [ ] **मार्ग B:** Foundry Local चालू आहे (`foundry local status`)
- [ ] **मार्ग A:** साइडबारमध्ये Foundry प्रोजेक्ट दिसतो, मॉडेल डिप्लॉय केलेले आहे, Azure AI User भूमिका नियुक्त केलेली आहे
- [ ] **मार्ग B:** मॉडेलसह Foundry Local चालू आहे
- [ ] तुम्ही नोंदवली आहेत **एंडपॉइंट** आणि **मॉडेल डिप्लॉयमेंटचे नाव**



**मागील:** [00 - पूर्वतयारी](00-prerequisites.md) · **पुढील:** [02 - होस्ट केलेला एजंट तयार करा →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
हा दस्तऐवज AI भाषांतर सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) चा वापर करून अनुवादित केला आहे. जरी आम्ही अचूकतेसाठी प्रयत्न करतो, तरी कृपया लक्षात घ्या की स्वयंचलित भाषांतरांमध्ये त्रुटी किंवा अचूकतेची कमतरता असू शकते. मूळ दस्तऐवज त्याच्या मूळ भाषेत अधिकृत स्रोत मानला पाहिजे. महत्त्वाची माहिती असल्यास, व्यावसायिक मानवी भाषांतराची शिफारस केली जाते. या भाषांतराच्या वापरामुळे उद्भवणाऱ्या कोणत्याही गैरसमज किंवा चुकीच्या अर्थलावणीसाठी आम्ही जबाबदार नाही.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->