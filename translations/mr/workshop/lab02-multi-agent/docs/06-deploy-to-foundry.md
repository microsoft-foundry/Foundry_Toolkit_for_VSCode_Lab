# मॉड्यूल 6 - Foundry Agent Service वर तैनात करा

⏱️ ~10 मिनिटे

या मॉड्यूलमध्ये, तुम्ही स्थानिकरीत्या तपासलेला multi-agent workflow तैनात करता [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) म्हणून एक **Hosted Agent**. तैनाती प्रक्रियेत Docker container image तयार होते, ती येथे पुश केली जाते [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro), आणि येथे hosted agent ची आवृत्ती तयार केली जाते [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Lab 01 मधील मुख्य फरक:** तैनातीची प्रक्रिया सारखीच आहे. Foundry तुमच्या multi-agent workflow ला एकाच hosted agent म्हणून हाताळते - गुंतागुंत container मध्ये असते, पण तैनातीची पद्धत तीच असते `/responses` endpoint.

### तैनातीची प्रक्रिया

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## पूर्वतयारीची तपासणी

तैनाती करण्यापूर्वी, खालील प्रत्येक बाबीची खात्री करा:

1. **Agent स्थानिक smoke tests मध्ये यशस्वी झाला आहे:**
   - तुम्ही दोन्ही smoke tests पूर्ण केले आहेत [मॉड्यूल 5](05-test-locally.md) आणि workflow ने gap cards व Microsoft Learn URLs सह संपूर्ण आउटपुट तयार केले.

2. **तुमच्याकडे [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) भूमिका** (तैनाती करण्यासाठी, किमान ही भूमिका आवश्यक आहे **Foundry Project Manager** project scope वर):

   > **टीप:** Foundry RBAC भूमिकांची नावे अलीकडेच बदलली आहेत - **Foundry User**, **Foundry Owner**, आणि **Foundry Project Manager** यांची पूर्वीची नावे Azure AI User, Azure AI Owner आणि Azure AI Project Manager अशी होती. भूमिका IDs आणि परवानग्या बदललेल्या नाहीत.

   - येथे तपासा [Azure Portal](https://portal.azure.com) → तुमचा Foundry **project** resource → **Access control (IAM)** → **Role assignments** → खात्री करा की **Foundry User** (किंवा त्याहून उच्च भूमिका) तुमच्या खात्यासाठी सूचीबद्ध आहे.

3. **तुम्ही VS Code मध्ये Azure मध्ये साइन इन केले आहे:**
   - VS Code च्या तळाशी डावीकडील Accounts चिन्ह तपासा. तुमच्या खात्याचे नाव दिसले पाहिजे.

4. **`agent.yaml` योग्य मूल्ये आहेत:**
   - उघडा `PersonalCareerCopilot/agent.yaml` आणि तपासा:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` आहे **नाही** येथे सूचीबद्ध आहे - Foundry ते runtime मध्ये inject करते. फक्त `AZURE_AI_MODEL_DEPLOYMENT_NAME` घोषित करणे आवश्यक आहे.

5. **`requirements.txt` योग्य आवृत्त्या आहेत:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## पायरी 1: तैनाती सुरू करा

### पर्याय A: Agent Inspector मधून तैनात करा (शिफारस केलेले)

Agent Inspector उघडे असताना F5 वापरून agent चालू असल्यास:

1. Agent Inspector पॅनेलच्या **वरच्या उजव्या कोपऱ्यात** पाहा.
2. क्लिक करा **Deploy** बटणावर (वरच्या दिशेने बाण असलेल्या cloud चिन्हावर ↑).
3. तैनातीचा wizard उघडेल.

![Deploy बटण दाखवणारा Agent Inspector चा वरचा उजवा कोपरा (cloud चिन्ह)](../../../../../translated_images/mr/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### पर्याय B: Command Palette मधून तैनात करा

1. दाबा `Ctrl+Shift+P` उघडण्यासाठी **Command Palette**.
2. टाइप करा: **Foundry Toolkit: Deploy Hosted Agent** आणि तो पर्याय निवडा.
3. तैनातीचा wizard उघडेल.

---

## पायरी 2: तैनाती कॉन्फिगर करा

### 2.1 लक्ष्य project निवडा

1. ड्रॉपडाउनमध्ये तुमचे Foundry projects दिसतील.
2. कार्यशाळेदरम्यान वापरलेला project निवडा (उदा., `workshop-agents`).

### 2.2 container agent फाइल निवडा

1. तुम्हाला agent entry point निवडण्यास सांगितले जाईल.
2. येथे जा `workshop/lab02-multi-agent/PersonalCareerCopilot/` आणि निवडा **`main.py`**.

### 2.3 संसाधने कॉन्फिगर करा

| सेटिंग | शिफारस केलेले मूल्य | टीपा |
|---------|------------------|-------|
| **Deployment Method** | **Container** (शिफारस केलेले) किंवा **Code** | Container मध्ये Docker image तयार होते; Code मध्ये source ZIP म्हणून अपलोड होतो (preview) |
| **Container Registry** | **Default ACR** | Foundry तुमच्यासाठी एक तयार करून व्यवस्थापित करते |
| **CPU** | `0.5` | डीफॉल्ट. model calls या I/O-bound असल्यामुळे multi-agent workflows ना अधिक CPU ची गरज नसते |
| **Memory** | `1.0Gi` | डीफॉल्ट. मोठ्या data processing tools जोडल्यास वाढवा |

---

## पायरी 3: पुष्टी करा आणि तैनात करा

1. wizard तैनातीचा सारांश दाखवेल.
2. पुनरावलोकन करा आणि क्लिक करा **Confirm and Deploy**.
3. VS Code मध्ये प्रगती पाहा.

### तैनातीदरम्यान काय होते

VS Code मधील **Output** पॅनेल पाहा (ड्रॉपडाउनमध्ये "Microsoft Foundry" निवडा):

1. **Docker build** - तुमच्या `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker push** - image ACR मध्ये पुश करते (पहिल्या तैनातीसाठी 1-3 मिनिटे).

3. **Agent नोंदणी** - Foundry वापरून hosted agent तयार करते `agent.yaml` metadata. Agent चे नाव `PersonalCareerCopilot`.

4. **Container सुरू होणे** - container Foundry च्या व्यवस्थापित पायाभूत सुविधेत system-managed identity सह सुरू होतो.

> **पहिली तैनाती अधिक वेळ घेते** (Docker सर्व layers पुश करते). पुढील तैनातींमध्ये cache केलेले layers पुन्हा वापरले जातात, त्यामुळे त्या जलद होतात.

### multi-agent बाबींसाठीच्या खास नोंदी

- **चारही agents एकाच container मध्ये आहेत.** Foundry ला एकच hosted agent दिसतो. WorkflowBuilder graph अंतर्गत चालतो.
- **MCP calls बाहेरच्या दिशेने जातात.** container ला येथे पोहोचण्यासाठी internet access आवश्यक आहे `https://learn.microsoft.com/api/mcp`. Foundry ची व्यवस्थापित पायाभूत सुविधा हे डीफॉल्टनुसार उपलब्ध करून देते.
- **[Managed Identity](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry आपोआप तयार करते **प्रत्येक agent साठी स्वतंत्र Entra identity** प्रत्येक Hosted agent साठी तैनातीच्या वेळी. hosted environment मध्ये, `DefaultAzureCredential` हे आपोआप या agent identity कडे निर्देशित होते - managed identity चे कॉन्फिगरेशन हाताने करण्याची गरज नाही.

---

## पायरी 4: तैनातीची स्थिती तपासा

1. उघडा **Foundry Toolkit** साइडबार (Activity Bar मधील Foundry Toolkit चिन्हावर क्लिक करा).
2. तुमच्या project अंतर्गत **My Resources**, क्लिक करा **Agents**, त्यानंतर निवडा **Hosted Agent** टॅब.
3. क्लिक करा **PersonalCareerCopilot** (किंवा तुमच्या agent चे नाव).
4. Hosted agent playground **उघडेल** Details **टॅबवर. तपासा** Deployment Details **Status** → **स्थिती**:

![Details टॅब उघडलेले Hosted agent playground; Deployment Details मध्ये agent ची स्थिती Running दाखवली आहे](../../../../../translated_images/mr/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| स्थिती | अर्थ |
|--------|---------|
| **active** | Agent चालू आहे आणि विनंत्या स्वीकारण्यासाठी तयार आहे |
| **creating** | Container सुरू होत आहे (30–60 सेकंद प्रतीक्षा करा) |
| **failed** | Container सुरू होऊ शकला नाही (logs तपासा - खाली पहा) |

> **टीप:** Details **टॅबवर** "Running" किंवा "Started" अशी लेबले दिसू शकतात, तर अंतर्गत API status मध्ये `active`/`creating`असे दिसते. दोन्ही प्रदर्शनांमध्ये तीच स्थिती दर्शवली जाते.

> **multi-agent सुरू होण्यास अधिक वेळ लागतो** single-agent पेक्षा, कारण सुरू होताना container 4 agent instances तयार करतो. `creating` 2 मिनिटांपर्यंतचा वेळ सामान्य आहे.

---

## तैनातीतील सामान्य चुका आणि उपाय

### चूक 1: परवानगी नाकारली - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**उपाय:** ही भूमिका द्या **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** भूमिका (पूर्वीची भूमिका **Azure AI User**) येथे **project** पातळीवर. पहा [मॉड्यूल 8 - समस्यानिवारण](08-troubleshooting.md) टप्प्याटप्प्याच्या सूचनांसाठी.

### चूक 2: Docker चालू नाही

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**उपाय:**
1. Docker Desktop सुरू करा.
2. "Docker Desktop is running" असा संदेश येईपर्यंत थांबा.
3. तपासा: `docker info`
4. **Windows:** Docker Desktop च्या settings मध्ये WSL 2 backend सुरू असल्याची खात्री करा.
5. पुन्हा प्रयत्न करा.

### चूक 3: Docker build दरम्यान pip install अयशस्वी होते

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**उपाय:** खात्री करा की `requirements.txt` जुळते:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

build अजूनही अयशस्वी होत असल्यास, तुमचे Docker network PyPI ला ब्लॉक करत असू शकते. तपासा `docker info` proxy settings साठी.

### चूक 4: MCP tool hosted agent मध्ये अयशस्वी होते

तैनातीनंतर Gap Analyzer Microsoft Learn URLs तयार करणे थांबवत असल्यास:

**मूळ कारण:** Network policy container मधून बाहेर जाणारा HTTPS ट्रॅफिक ब्लॉक करू शकते.

**उपाय:**
1. Foundry च्या डीफॉल्ट कॉन्फिगरेशनमध्ये सहसा ही समस्या नसते.
2. असे झाल्यास, Foundry project च्या virtual network मध्ये बाहेर जाणारा HTTPS ब्लॉक करणारा NSG आहे का ते तपासा.
3. MCP tool मध्ये fallback URLs अंगभूत आहेत, त्यामुळे agent तरीही आउटपुट तयार करेल (थेट URLs शिवाय).

---

### तपासणी बिंदू

- [ ] VS Code मध्ये तैनातीची command त्रुटींशिवाय पूर्ण झाली
- [ ] तुमच्या Foundry Toolkit साइडबारमधील project अंतर्गत **Hosted Agent** टॅबमध्ये agent दिसतो, जेव्हा तुम्ही क्लिक करता **Agents** तेव्हा
- [ ] Agent चे नाव आहे `PersonalCareerCopilot` (किंवा तुम्ही निवडलेले नाव)
- [ ] Container ची स्थिती **Started** किंवा **Running**
- [ ] (त्रुटी असल्यास) तुम्ही त्रुटी ओळखली, उपाय लागू केला आणि यशस्वीपणे पुन्हा तैनात केले

---

**मागील:** [05 - स्थानिकरीत्या चाचणी करा](05-test-locally.md) · **पुढील:** [07 - Playground मध्ये पडताळणी करा →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
हा दस्तऐवज AI भाषांतर सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) चा वापर करून अनुवादित केला आहे. जरी आम्ही अचूकतेसाठी प्रयत्न करतो, तरी कृपया लक्षात घ्या की स्वयंचलित भाषांतरांमध्ये त्रुटी किंवा अचूकतेची कमतरता असू शकते. मूळ दस्तऐवज त्याच्या मूळ भाषेत अधिकृत स्रोत मानला पाहिजे. महत्त्वाची माहिती असल्यास, व्यावसायिक मानवी भाषांतराची शिफारस केली जाते. या भाषांतराच्या वापरामुळे उद्भवणाऱ्या कोणत्याही गैरसमज किंवा चुकीच्या अर्थलावणीसाठी आम्ही जबाबदार नाही.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->