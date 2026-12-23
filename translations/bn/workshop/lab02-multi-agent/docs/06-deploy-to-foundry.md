# মডিউল ৬ - Foundry Agent Service-এ ডিপ্লয়

⏱️ ~১০ মিনিট

এই মডিউলে, আপনি স্থানীয়ভাবে পরীক্ষা করা আপনার মাল্টি-এজেন্ট ওয়ার্কফ্লোটি ডিপ্লয় করবেন [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) হিসেবে একটি **হোস্টেড এজেন্ট**. ডিপ্লয়মেন্ট প্রক্রিয়ায় একটি Docker কনটেইনার ইমেজ তৈরি হয়, সেটি পুশ করা হয় [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)এবং [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Lab 01-এর সঙ্গে মূল পার্থক্য:** ডিপ্লয়মেন্ট প্রক্রিয়া অভিন্ন। Foundry আপনার মাল্টি-এজেন্ট ওয়ার্কফ্লোকে একটি হোস্টেড এজেন্ট হিসেবে বিবেচনা করে—জটিলতা কনটেইনারের ভেতরে থাকে, কিন্তু ডিপ্লয়মেন্টের ধরন একই `/responses` এন্ডপয়েন্ট।

### ডিপ্লয়মেন্ট পাইপলাইন

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## পূর্বশর্ত যাচাই

ডিপ্লয় করার আগে, নিচের প্রতিটি বিষয় যাচাই করুন:

1. **এজেন্ট স্থানীয় স্মোক টেস্টে উত্তীর্ণ:**
   - আপনি উভয় স্মোক টেস্ট সম্পন্ন করেছেন [মডিউল ৫](05-test-locally.md) এবং ওয়ার্কফ্লোটি গ্যাপ কার্ড ও Microsoft Learn URL-সহ সম্পূর্ণ আউটপুট তৈরি করেছে।

2. **আপনার কাছে [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) ভূমিকা রয়েছে** (ডিপ্লয় করতে, অন্তত আপনার প্রয়োজন **Foundry Project Manager** প্রজেক্ট স্কোপে):

   > **দ্রষ্টব্য:** Foundry RBAC ভূমিকাগুলোর নাম সম্প্রতি পরিবর্তন করা হয়েছে— **Foundry User**, **Foundry Owner**, এবং **Foundry Project Manager** আগে এগুলোর নাম ছিল Azure AI User, Azure AI Owner এবং Azure AI Project Manager। ভূমিকার ID ও অনুমতিগুলো অপরিবর্তিত রয়েছে।

   - এখানে যাচাই করুন [Azure Portal](https://portal.azure.com) → আপনার Foundry **প্রজেক্ট** রিসোর্স → **অ্যাক্সেস নিয়ন্ত্রণ (IAM)** → **ভূমিকা বরাদ্দ** → নিশ্চিত করুন **Foundry User** (বা তার চেয়ে উচ্চতর ভূমিকা) আপনার অ্যাকাউন্টের জন্য তালিকাভুক্ত আছে।

3. **আপনি VS Code-এ Azure-এ সাইন ইন করেছেন:**
   - VS Code-এর নিচের-বাঁদিকের Accounts আইকনটি দেখুন। সেখানে আপনার অ্যাকাউন্টের নাম দেখা উচিত।

4. **`agent.yaml` এর মানগুলো সঠিক:**
   - খুলুন `PersonalCareerCopilot/agent.yaml` এবং যাচাই করুন:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` হলো **নয়** এখানে তালিকাভুক্ত—Foundry এটি রানটাইমে যোগ করে। শুধু `AZURE_AI_MODEL_DEPLOYMENT_NAME` ঘোষণা করা প্রয়োজন।

5. **`requirements.txt` এর সংস্করণগুলো সঠিক:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## ধাপ ১: ডিপ্লয়মেন্ট শুরু করুন

### বিকল্প A: Agent Inspector থেকে ডিপ্লয় করুন (প্রস্তাবিত)

Agent Inspector খোলা রেখে F5-এর মাধ্যমে এজেন্ট চালু থাকলে:

1. Agent Inspector প্যানেলের **ওপরের-ডান কোণে** দেখুন।
2. ক্লিক করুন **Deploy** বোতামটি (ওপরের দিকে তীরচিহ্ন ↑-সহ মেঘের আইকন).
3. ডিপ্লয়মেন্ট উইজার্ড খুলবে।

![Agent Inspector-এর ওপরের-ডান কোণে Deploy বোতাম দেখানো হয়েছে (মেঘের আইকন)](../../../../../translated_images/bn/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### বিকল্প B: Command Palette থেকে ডিপ্লয় করুন

1. চাপুন `Ctrl+Shift+P` খুলতে **Command Palette**.
2. লিখুন: **Foundry Toolkit: Deploy Hosted Agent** এবং এটি নির্বাচন করুন।
3. ডিপ্লয়মেন্ট উইজার্ড খুলবে।

---

## ধাপ ২: ডিপ্লয়মেন্ট কনফিগার করুন

### ২.১ লক্ষ্য প্রজেক্ট নির্বাচন করুন

1. একটি ড্রপডাউনে আপনার Foundry প্রজেক্টগুলো দেখানো হবে।
2. কর্মশালাজুড়ে যে প্রজেক্টটি ব্যবহার করেছেন, সেটি নির্বাচন করুন (যেমন, `workshop-agents`).

### ২.২ কনটেইনার এজেন্ট ফাইল নির্বাচন করুন

1. এজেন্ট এন্ট্রি পয়েন্ট নির্বাচন করতে বলা হবে।
2. এখানে যান `workshop/lab02-multi-agent/PersonalCareerCopilot/` এবং নির্বাচন করুন **`main.py`**.

### ২.৩ রিসোর্স কনফিগার করুন

| সেটিং | প্রস্তাবিত মান | নোট |
|---------|------------------|-------|
| **ডিপ্লয়মেন্ট পদ্ধতি** | **কনটেইনার** (প্রস্তাবিত) অথবা **কোড** | কনটেইনার একটি Docker ইমেজ তৈরি করে; কোড সোর্সকে ZIP হিসেবে আপলোড করে (প্রিভিউ) |
| **কনটেইনার রেজিস্ট্রি** | **ডিফল্ট ACR** | Foundry আপনার জন্য একটি তৈরি ও পরিচালনা করে |
| **CPU** | `0.5` | ডিফল্ট। মাল্টি-এজেন্ট ওয়ার্কফ্লোতে বেশি CPU লাগে না, কারণ মডেল কলগুলো/I/O-নির্ভর |
| **মেমরি** | `1.0Gi` | ডিফল্ট। বড় ডেটা প্রক্রিয়াকরণের টুল যোগ করলে বাড়ান |

---

## ধাপ ৩: নিশ্চিত করুন এবং ডিপ্লয় করুন

1. উইজার্ডে ডিপ্লয়মেন্টের সারাংশ দেখা যাবে।
2. পর্যালোচনা করে ক্লিক করুন **Confirm and Deploy**.
3. VS Code-এ অগ্রগতি দেখুন।

### ডিপ্লয়মেন্টের সময় কী ঘটে

VS Code-এর **Output** প্যানেলটি দেখুন (ড্রপডাউন থেকে "Microsoft Foundry" নির্বাচন করুন):

1. **Docker বিল্ড** - আপনার `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker পুশ** - ইমেজটি ACR-এ পুশ করে (প্রথমবার ডিপ্লয় করতে ১–৩ মিনিট).

3. **এজেন্ট নিবন্ধন** - Foundry ব্যবহার করে একটি হোস্টেড এজেন্ট তৈরি করে `agent.yaml` মেটাডেটা। এজেন্টের নাম `PersonalCareerCopilot`.

4. **কনটেইনার চালু** - Foundry-এর পরিচালিত অবকাঠামোতে সিস্টেম-পরিচালিত পরিচয় ব্যবহার করে কনটেইনারটি চালু হয়।

> **প্রথম ডিপ্লয়মেন্টে বেশি সময় লাগে** (Docker সব লেয়ার পুশ করে)। পরবর্তী ডিপ্লয়মেন্টে ক্যাশ করা লেয়ার পুনরায় ব্যবহার হয়, তাই দ্রুত হয়।

### মাল্টি-এজেন্ট সম্পর্কিত বিশেষ নোট

- **চারটি এজেন্টই একটি কনটেইনারের ভেতরে থাকে.** Foundry একটি একক হোস্টেড এজেন্ট দেখে। WorkflowBuilder গ্রাফটি ভেতরে চলে।
- **MCP কলগুলো আউটবাউন্ডে যায়.** কনটেইনারটির পৌঁছানোর জন্য ইন্টারনেট অ্যাক্সেস প্রয়োজন `https://learn.microsoft.com/api/mcp`। Foundry-এর পরিচালিত অবকাঠামোতে এটি ডিফল্টভাবে দেওয়া থাকে।
- **[Managed Identity](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry স্বয়ংক্রিয়ভাবে তৈরি করে একটি **প্রতিটি এজেন্টের জন্য নির্দিষ্ট Entra পরিচয়** ডিপ্লয় করার সময় প্রতিটি হোস্টেড এজেন্টের জন্য। হোস্টেড পরিবেশে, `DefaultAzureCredential` স্বয়ংক্রিয়ভাবে এই এজেন্ট পরিচয়ে রূপান্তরিত হয়—ম্যানুয়ালি managed identity কনফিগার করার প্রয়োজন নেই।

---

## ধাপ ৪: ডিপ্লয়মেন্টের অবস্থা যাচাই করুন

1. খুলুন **Foundry Toolkit** সাইডবার (Activity Bar-এ Foundry Toolkit আইকনে ক্লিক করুন).
2. আপনার প্রজেক্টের অধীনে **My Resources**, ক্লিক করুন **Agents**, তারপর নির্বাচন করুন **Hosted Agent** ট্যাবটি।
3. ক্লিক করুন **PersonalCareerCopilot** (অথবা আপনার এজেন্টের নাম).
4. এতে **Hosted agent playground** খুলবে **Details** ট্যাবে। দেখুন **Deployment Details** → **Status**:

![Details ট্যাব খোলা অবস্থায় Hosted agent playground; Deployment Details-এ এজেন্টের অবস্থা Running দেখানো হচ্ছে](../../../../../translated_images/bn/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| অবস্থা | অর্থ |
|--------|---------|
| **সক্রিয়** | এজেন্ট চলছে এবং অনুরোধ গ্রহণে প্রস্তুত |
| **তৈরি হচ্ছে** | কনটেইনার চালু হচ্ছে (৩০–৬০ সেকেন্ড অপেক্ষা করুন) |
| **ব্যর্থ** | কনটেইনার চালু হতে ব্যর্থ হয়েছে (লগ দেখুন—নিচে দেখুন) |

> **দ্রষ্টব্য:** এর **Details** ট্যাবে "Running" বা "Started"-এর মতো লেবেল দেখাতে পারে, যদিও অন্তর্নিহিত API-এর অবস্থা হলো `active`/`creating`। উভয় প্রদর্শনই একই অবস্থা নির্দেশ করে।

> **মাল্টি-এজেন্ট চালু হতে বেশি সময় লাগে** একক-এজেন্টের তুলনায়, কারণ কনটেইনারটি চালুর সময় ৪টি এজেন্ট ইনস্ট্যান্স তৈরি করে। `creating` সর্বোচ্চ ২ মিনিট পর্যন্ত স্বাভাবিক।

---

## সাধারণ ডিপ্লয়মেন্ট ত্রুটি ও সমাধান

### ত্রুটি ১: অনুমতি প্রত্যাখ্যাত - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**সমাধান:** বরাদ্দ করুন **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** ভূমিকা (আগে ছিল **Azure AI User**) এ **প্রজেক্ট** স্তরে। দেখুন [মডিউল ৮ - সমস্যা সমাধান](08-troubleshooting.md) ধাপে ধাপে নির্দেশনার জন্য।

### ত্রুটি ২: Docker চালু নেই

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**সমাধান:**
1. Docker Desktop চালু করুন।
2. "Docker Desktop is running" বার্তাটি আসা পর্যন্ত অপেক্ষা করুন।
3. যাচাই করুন: `docker info`
4. **Windows:** নিশ্চিত করুন Docker Desktop-এর সেটিংসে WSL 2 ব্যাকএন্ড সক্রিয় আছে।
5. আবার চেষ্টা করুন।

### ত্রুটি ৩: Docker বিল্ডের সময় pip install ব্যর্থ হয়

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**সমাধান:** যাচাই করুন যে `requirements.txt` মিলে যায়:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

বিল্ড তবুও ব্যর্থ হলে, আপনার Docker নেটওয়ার্ক PyPI-তে সংযোগ আটকে দিতে পারে। দেখুন `docker info` প্রক্সি সেটিংসের জন্য।

### ত্রুটি ৪: হোস্টেড এজেন্টে MCP টুল ব্যর্থ হয়

ডিপ্লয়মেন্টের পরে Gap Analyzer যদি Microsoft Learn URL তৈরি করা বন্ধ করে দেয়:

**মূল কারণ:** নেটওয়ার্ক নীতি কনটেইনার থেকে আউটবাউন্ড HTTPS ব্লক করতে পারে।

**সমাধান:**
1. সাধারণত Foundry-এর ডিফল্ট কনফিগারেশনে এটি কোনো সমস্যা নয়।
2. এটি ঘটলে, Foundry প্রজেক্টের ভার্চুয়াল নেটওয়ার্কে আউটবাউন্ড HTTPS ব্লক করে এমন NSG আছে কি না দেখুন।
3. MCP টুলে বিল্ট-ইন বিকল্প URL রয়েছে, তাই এজেন্ট তবুও আউটপুট তৈরি করবে (লাইভ URL ছাড়াই).

---

### যাচাই তালিকা

- [ ] VS Code-এ ডিপ্লয়মেন্ট কমান্ড কোনো ত্রুটি ছাড়াই সম্পন্ন হয়েছে
- [ ] এজেন্টটি দেখা যাচ্ছে **Hosted Agent** ক্লিক করলে ট্যাবে **Agents** Foundry Toolkit সাইডবারে আপনার প্রজেক্টের অধীনে
- [ ] এজেন্টের নাম `PersonalCareerCopilot` (অথবা আপনার বেছে নেওয়া নাম)
- [ ] কনটেইনারের অবস্থা দেখায় **Started** অথবা **Running**
- [ ] (ত্রুটি থাকলে) আপনি ত্রুটিটি শনাক্ত করেছেন, সমাধান প্রয়োগ করেছেন এবং সফলভাবে আবার ডিপ্লয় করেছেন

---

**পূর্ববর্তী:** [০৫ - স্থানীয়ভাবে পরীক্ষা করুন](05-test-locally.md) · **পরবর্তী:** [০৭ - Playground-এ যাচাই করুন →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**অস্বীকৃতি**:
এই নথিটি AI অনুবাদ পরিষেবা [Co-op Translator](https://github.com/Azure/co-op-translator) ব্যবহার করে অনূদিত হয়েছে। যদিও আমরা শুদ্ধতার জন্য চেষ্টা করি, অনুগ্রহ করে মনে রাখবেন যে স্বয়ংক্রিয় অনুবাদে ত্রুটি বা অসঙ্গতি থাকতে পারে। মূল নথিটি তার স্বভাষায় কর্তৃত্বপূর্ণ উৎস হিসেবে বিবেচিত হওয়া উচিত। গুরুত্বপূর্ণ তথ্যের জন্য পেশাদার মানব অনুবাদ সুপারিশ করা হয়। এই অনুবাদের ব্যবহারে প্রয়োজনীয় ভুল বোঝাবুঝি বা ভুল ব্যাখ্যার জন্য আমরা দায়বদ্ধ নই।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->