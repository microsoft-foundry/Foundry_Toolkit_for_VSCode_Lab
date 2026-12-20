# सेटअप: Extension, Project र Model

⏱️ ~१५ मिनेट

यस मोड्युलमा, तपाईं Foundry Toolkit extension स्थापना र पुष्टि गर्नुहुन्छ, एउटा (जडान गर्नुहुन्छ) Foundry project बनाउनुहुन्छ, र तपाईंको agent ले प्रयोग गर्ने model deploy गर्नुहुन्छ।

## चरण १: Foundry Toolkit स्थापना गर्नुहोस्

**VS Code का लागि Foundry Toolkit** यस कार्यशालाको मुख्य extension हो। यसले project सिर्जना, model deployment, agent scaffolding, स्थानीय परीक्षण (Agent Inspector)र क्लाउड deployment—सबै VS Code बाटै उपलब्ध गराउँछ।

1. VS Code खोल्नुहोस्, त्यसपछि थिच्नुहोस् `Ctrl+Shift+X` खोल्न **Extensions** प्यानल।
2. खोज्नुहोस् **Foundry Toolkit**.
3. स्थापना गर्नुहोस् **VS Code का लागि Foundry Toolkit** (प्रकाशक: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. स्थापनापछि **Foundry Toolkit** आइकन Activity Bar मा देखिन्छ (बायाँ साइडबार).

> *नोट: पुराना extension संस्करणहरूमा Activity Bar ले “AI TOOLKIT” देखाउन सक्छ। यसको कार्यक्षमता उस्तै हुन्छ.*

![VS Code Activity Bar मा चयन गरिएको Foundry Toolkit आइकन, र साइडबारमा My Resources देखिएको (Models, Agents, Tools, Knowledge र Evaluations भएको project) र Developer Tools](../../../../../translated_images/ne/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## चरण २: आफ्नो पहुँचअनुसार सेटअप गर्नुहोस्

> **आफ्नो मार्ग छान्नुहोस्:** तपाईंको सेटअपसँग मेल खाने तलको खण्ड विस्तार गर्नुहोस्। तपाईंले पूरा गर्नुपर्ने हुन्छ **एउटा** मार्ग।

<details>
<summary><strong>🅰️ मार्ग A - Azure क्लाउड (Azure सदस्यता आवश्यक पर्छ)</strong></summary>

### Azure CLI

1. यहाँबाट स्थापना गर्नुहोस् [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. पुष्टि गर्नुहोस्: `az --version` (२.८०.० वा माथिको अपेक्षा गर्नुहोस्).
3. साइन इन गर्नुहोस्: `az login`

### प्रमाणीकरण विकल्पहरू

यो [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) प्रयोग गर्छ [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) जसले क्रमैसँग धेरै प्रमाणीकरण विधिहरू प्रयास गर्छ। तपाईंको वातावरणसँग मिल्ने विधि छान्नुहोस्:

#### विकल्प १: VS Code खाताहरू (कार्यशालाहरूका लागि सिफारिस गरिएको)
1. क्लिक गर्नुहोस् **खाताहरू** आइकन (व्यक्तिको छायाचित्र) VS Code को तल-बायाँ कुनामा।
2. छान्नुहोस् **Microsoft Foundry प्रयोग गर्न साइन इन गर्नुहोस्** (वा **Azure बाट साइन इन गर्नुहोस्**).
3. ब्राउजर खुल्छ—आफ्नो सदस्यतामा पहुँच भएको Azure खाताबाट साइन इन गर्नुहोस्।
4. VS Code मा फर्कनुहोस्। तल-बायाँ कुनामा आफ्नो खाताको नाम देखिनुपर्छ।

#### विकल्प २: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### विकल्प ३: Service Principal (इन्टरप्राइज/CI)
प्रतिबन्धित वातावरण वा CI का लागि/CD पाइपलाइनहरू, आफ्नो `.env` फाइलमा यी वातावरणीय चरहरू सेट गर्नुहोस्:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **कसरी `DefaultAzureCredential` काम गर्छ:** यसले पहिले वातावरणीय चरहरू, त्यसपछि managed identity, त्यसपछि VS Code साइन-इन, र त्यसपछि Azure CLI प्रयास गर्छ—र सबैभन्दा पहिले सफल हुने विधि प्रयोग गर्छ। हेर्नुहोस् [क्रेडेन्शियल चेनसम्बन्धी कागजात](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. स्थापना गर्नुहोस्: `winget install microsoft.azd` (Windows) वा हेर्नुहोस् [स्थापना कागजात](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. पुष्टि गर्नुहोस्: `azd version`
3. साइन इन गर्नुहोस्: `azd auth login`

### Docker Desktop (वैकल्पिक)

यदि तपाईं स्थानीय रूपमा कन्टेनरहरू बनाउन चाहनुहुन्छ भने मात्र Docker आवश्यक हुन्छ। deployment गर्दा Foundry extension ले निर्माण प्रक्रिया स्वतः सम्हाल्छ।

1. यहाँबाट स्थापना गर्नुहोस् [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. पुष्टि गर्नुहोस्: `docker info`

### Azure सदस्यता र RBAC

1. यहाँ साइन इन गर्नुहोस् [portal.azure.com](https://portal.azure.com).
2. यहाँ जानुहोस् **Subscriptions** र कम्तीमा एउटा **सक्रिय**.
3. आफ्नो **Subscription ID** नोट गर्नुहोस्—मोड्युल ०१ मा आवश्यक पर्छ।

![सक्रिय सदस्यता र Subscription ID देखाइएको Azure Portal को Subscriptions पृष्ठ](../../../../../translated_images/ne/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC परिदृश्य तालिका

[Hosted Agent](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) deployment का लागि **data action** अनुमतिहरू आवश्यक पर्छ, जुन मानक Azure `Owner` र `Contributor` भूमिकाहरूमा **समावेश** हुँदैनन्। तपाईंलाई कुन भूमिका चाहिन्छ भनेर निर्धारण गर्न तलको तालिका प्रयोग गर्नुहोस्:

| परिदृश्य | आवश्यक भूमिकाहरू | कहाँ तोक्ने |
|----------|---------------|----------------------|
| नयाँ Foundry project सिर्जना गर्नुहोस् | **Azure AI Owner** Foundry स्रोतमा | Azure Portal मा Foundry स्रोत |
| अवस्थित project मा deploy गर्नुहोस् (नयाँ स्रोतहरू) | **Azure AI Owner** + **Contributor** सदस्यतामा | सदस्यता + Foundry स्रोत |
| पूर्ण रूपमा कन्फिगर गरिएको project मा deploy गर्नुहोस् | **Reader** खातामा + **Azure AI User** project मा | Azure Portal मा खाता + Project |
| स्थानीय परीक्षण मात्र (deployment छैन) | **Azure AI User** project मा | Azure Portal मा Project |

> **मुख्य कुरा:** Azure `Owner` र `Contributor` भूमिकाहरूले मात्र *व्यवस्थापनसम्बन्धी* अनुमतिहरू (ARM सञ्चालनहरू)समेट्छन्। तपाईंलाई आवश्यक हुन्छ [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (वा सोभन्दा माथिको भूमिका) का लागि *data action हरू* जस्तै `agents/write` agent सिर्जना र deploy गर्न आवश्यक पर्ने।

## Foundry project मा जडान गर्नुहोस् वा सिर्जना गर्नुहोस्

![VS Code Command Palette मा Foundry Toolkit का आदेशहरू](../../../../../translated_images/ne/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. थिच्नुहोस् `Ctrl+Shift+P` → टाइप गर्नुहोस् **Foundry Toolkit: Create Project** → त्यसलाई छान्नुहोस्।
2. आफ्नो **Azure सदस्यता** ड्रपडाउनबाट छान्नुहोस्।
3. एउटा **resource group** (जस्तै, `rg-hosted-agents-workshop`).
4. एउटा **क्षेत्र** hosted agents समर्थन गर्ने छान्नुहोस्: `East US`, `West US 2`, वा `Sweden Central`. हेर्नुहोस् [क्षेत्रीय उपलब्धता](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. project को नाम प्रविष्ट गर्नुहोस् (जस्तै, `workshop-agents`).
6. प्रावधान हुन २–५ मिनेट पर्खनुहोस्। VS Code मा प्रगति सूचना देखिन्छ।
7. पूरा भएपछि, तपाईंको project **Foundry Toolkit** साइडबारको **My Resources**.

![My Resources अन्तर्गत project र त्यसका Models तथा Agents नोडहरू देखाइएको Foundry Toolkit साइडबार](../../../../../translated_images/ne/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Model deploy गर्नुहोस् र RBAC तोक्नुहोस्

तपाईंको hosted agent लाई प्रतिक्रिया सिर्जना गर्न AI model चाहिन्छ।

#### Model छनोट तालिका
आफ्ना आवश्यकताअनुसार विभिन्न स्तरका model छान्न सक्नुहुन्छ:

| Model | उपयुक्त प्रयोग | लागत | टिप्पणीहरू |
|-------|----------|------|-------|
| `gpt-4.1` | उच्च गुणस्तरका, सूक्ष्म प्रतिक्रियाहरू | उच्च | उत्कृष्ट नतिजा, अन्तिम परीक्षणका लागि सिफारिस गरिएको |
| `gpt-4.1-mini/gpt-5-mini` | छिटो दोहोर्याउने काम, कम लागत | कम | कार्यशाला विकास र द्रुत परीक्षणका लागि राम्रो |
| `gpt-4.1-nano` | हल्का कामहरू | सबैभन्दा कम | सबैभन्दा किफायती, तर प्रतिक्रियाहरू सरल हुन्छन् |

1. थिच्नुहोस् `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (वा क्लिक गर्नुहोस् **Model Catalog** साइडबारको **Developer Tools** → **अन्तर्गतको Discover**).
2. खोज्नुहोस् **gpt-4.1** क्याटलगमा।
3. खोज्नुहोस् **OpenAI GPT-4.1-mini** (वा `gpt-5-mini` अझ राम्रो गुणस्तरका लागि) र क्लिक गर्नुहोस् **Deploy**.

![Microsoft Foundry मा deploy गर्न उपलब्ध gpt-4.1 model हरू देखाइएको Model Catalog](../../../../../translated_images/ne/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. deployment कन्फिगरेसनमा:
   - **Deployment नाम:** पूर्वनिर्धारित नाम राख्नुहोस् वा आफूले चाहेको नाम प्रविष्ट गर्नुहोस्। **यो नाम सम्झनुहोस्.**
   - **लक्ष्य:** छान्नुहोस् **Foundry Toolkit मा deploy गर्नुहोस्** → आफ्नो project छान्नुहोस्।
5. क्लिक गर्नुहोस् **Deploy** र १–३ मिनेट पर्खनुहोस्।

> **सिफारिस:** प्रयोग गर्नुहोस् `gpt-4.1-mini/gpt-5-mini` कार्यशालाका लागि—छिटो, किफायती र राम्रो नतिजा दिने।

### आफ्ना मानहरू टिप्नुहोस्

deployment पछि, यी दुई मान टिप्नुहोस् (मोड्युल ०३ मा आवश्यक पर्नेछन्):

| मान | कहाँ फेला पार्ने |
|-------|-----------------|
| **Project endpoint** | साइडबारमा आफ्नो project क्लिक गर्नुहोस् → विवरण दृश्यमा URL देखिन्छ (जस्तै, `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Model deployment नाम** | Project विस्तार गर्नुहोस् → **Models** → deploy गरिएको model छेउको नाम (जस्तै, `gpt-4.1-mini/gpt-5-mini`) |

### RBAC भूमिका तोक्नुहोस्

> ⚠️ **यो सबैभन्दा धेरै छुट्ने चरण हो.** सही भूमिका नभएमा, मोड्युल ०५ को deployment असफल हुनेछ।

#### मलाई कुन भूमिका चाहिन्छ?
तपाईंको परिदृश्यअनुसार निम्न भूमिका संयोजनहरू आवश्यक हुन्छन्:

| परिदृश्य | आवश्यक भूमिकाहरू | कहाँ तोक्ने |
|----------|---------------|----------------------|
| नयाँ Foundry project सिर्जना गर्नुहोस् | **Azure AI Owner** Foundry स्रोतमा | Azure Portal मा Foundry स्रोत |
| अवस्थित project मा deploy गर्नुहोस् (नयाँ स्रोतहरू) | **Azure AI Owner** + **Contributor** सदस्यतामा | सदस्यता + Foundry स्रोत |
| पूर्ण रूपमा कन्फिगर गरिएको project मा deploy गर्नुहोस् | **Reader** खातामा + **Azure AI User** project मा | Azure Portal मा खाता + Project |

**मुख्य कुरा:** Azure `Owner` र `Contributor` भूमिकाहरूले मात्र *व्यवस्थापनसम्बन्धी* अनुमतिहरू समेट्छन्। तपाईंलाई आवश्यक हुन्छ **Azure AI User** (वा सोभन्दा माथिको भूमिका) का लागि *data action हरू* जस्तै `agents/write` agent सिर्जना र deploy गर्न आवश्यक पर्ने।

1. खोल्नुहोस् [portal.azure.com](https://portal.azure.com).
2. आफ्नो खोज्नुहोस् **Foundry project** नाम → प्रकार **"Foundry Toolkit project"** (भएको नतिजा क्लिक गर्नुहोस्, मूल account होइन).
3. क्लिक गर्नुहोस् **Access control (IAM)** बायाँ नेभिगेसनमा।
4. क्लिक गर्नुहोस् **+ Add** → **Add role assignment**.
5. **Role ट्याब:** खोज्नुहोस् **Azure AI User**, त्यसलाई छान्नुहोस्, क्लिक गर्नुहोस् **Next**.
6. **Members ट्याब:** छान्नुहोस् **प्रयोगकर्ता, समूह वा service principal** → क्लिक गर्नुहोस् **+ Select members** → आफूलाई खोजेर छान्नुहोस् → क्लिक गर्नुहोस् **Select**.
7. क्लिक गर्नुहोस् **Review + assign** → **Review + assign** फेरि।
8. **१–२ मिनेट पर्खनुहोस्** लागू हुन।

> **यो भूमिका किन?** Azure `Owner`/`Contributor` ले व्यवस्थापनसम्बन्धी अनुमतिहरू मात्र दिन्छ। **Azure AI User** भूमिकाले `agents/write` agent सिर्जना र deploy गर्न आवश्यक data action दिन्छ। हेर्नुहोस् [Foundry RBAC कागजात](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure AI User भूमिका तोकिएको देखाउने Azure Portal को Access Control IAM पृष्ठ](../../../../../translated_images/ne/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ मार्ग B - स्थानीय / निःशुल्क तह (Azure सदस्यता आवश्यक पर्दैन)</strong></summary>

### Foundry Local

Foundry Local ले आफ्नै कम्प्युटरमा AI model चलाउन दिन्छ—क्लाउड खाता आवश्यक पर्दैन। Foundry Toolkit मार्फत model catalog प्रयोग गरेर Foundry Local model हरू यसरी पहुँच गर्न सक्नुहुन्छ:

1. Foundry Toolkit extension मा जानुहोस्।
2. Foundry Toolkit नेभिगेसनमा **Developer Tools** > मा जानुहोस् र छान्नुहोस् **Model Catalog**
3. नयाँ विन्डोमा, नेभिगेसन बारबाट **local** छान्नुहोस्। 
4. तलतिर स्क्रोल गरेर जानुहोस् **Phi 4 Mini,** र क्लिक गर्नुहोस् **थप्ने बटन** model डाउनलोड भइरहेको छ भन्ने सूचना पप-अपमा देखिनेछ।
5. Model डाउनलोड भएपछि, अर्को चरणमा जान सक्नुहुन्छ।

</details>

### ✅ जाँचबिन्दु


- [ ] `Ctrl+Shift+P` → “Foundry Toolkit” मा उपलब्ध आदेशहरू देखिन्छन्
- [ ] Foundry Toolkit extension स्थापना भएको छ र साइडबार त्रुटिबिना खुल्छ
- [ ] VS Code खुल्छ र ठीकसँग चल्छ
- [ ] `python --version` ३.१२ वा माथिको देखिन्छ
- [ ] VS Code Activity Bar मा Foundry Toolkit आइकन देखिन्छ
- [ ] **मार्ग A:** `az login` सफल हुन्छ, सदस्यता Active हुन्छ
- [ ] **मार्ग B:** Foundry Local चलिरहेको हुन्छ (`foundry local status`)
- [ ] **मार्ग A:** साइडबारमा Foundry project देखिन्छ, model deploy भएको हुन्छ, Azure AI User भूमिका तोकिएको हुन्छ
- [ ] **मार्ग B:** Foundry Local मा model चलिरहेको हुन्छ
- [ ] तपाईंले आफ्नो **endpoint** र **model deployment नाम**



**अघिल्लो:** [00 - पूर्वआवश्यकताहरू](00-prerequisites.md) · **अर्को:** [02 - Hosted Agent सिर्जना गर्नुहोस् →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
यो दस्तावेज़ AI अनुवाद सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) प्रयोग गरेर अनुवाद गरिएको हो। हामी सही हुन प्रयास गर्छौं, तर कृपया जानकार हुनुस् कि स्वचालित अनुवादमा त्रुटिहरू वा अशुद्धताहरू हुन सक्छन्। मूल दस्तावेज़ यसको मूल भाषामा आधिकारिक स्रोत मानिनुपर्छ। महत्वपूर्ण जानकारीका लागि व्यावसायिक मानव अनुवाद सिफारिस गरिन्छ। यस अनुवादको प्रयोगबाट उत्पन्न कुनै पनि गलत बुझाइ वा त्रुटिको लागि हामी जिम्मेवार छैनौं।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->