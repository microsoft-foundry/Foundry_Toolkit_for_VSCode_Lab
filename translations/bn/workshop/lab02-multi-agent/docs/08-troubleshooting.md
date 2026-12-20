# মডিউল 8 - সমস্যা সমাধান

এই মডিউলে মাল্টি-এজেন্ট ওয়ার্কফ্লোর জন্য নির্দিষ্ট সাধারণ ত্রুটি, সমাধান এবং ডিবাগিং কৌশল আলোচনা করা হয়েছে।

## এজেন্ট আউটপুটের সমস্যা

### GapAnalyzer বলে “মিলযুক্ত রিপোর্টটি এখনও আমার কাছে নেই”

**লক্ষণ:** GapAnalyzer-এর উত্তরে “Missing Skills” এবং “Certification Gaps”-সহ একটি মিলযুক্ত রিপোর্ট পেস্ট করতে বলা হয়। আপনি রিজিউমে এবং চাকরির বিবরণ—দুটিই পাঠালেও এটি ঘটে।

**কারণ:** JD Agent-এ JD-এর লেখা পাঠানো হয়নি। `context_mode="last_agent"`, `resume_executor` একমাত্র উপাদান যা ব্যবহারকারীর মূল বার্তা পায়। যদি `RESUME_PARSER_INSTRUCTIONS` আউটপুটে JD-এর লেখা অন্তর্ভুক্ত না করে, তাহলে JD Agent-এর পার্স করার মতো কোনো JD থাকে না, MatchingAgent ফিট স্কোর হিসাব করতে পারে না, এবং GapAnalyzer অর্থহীন ইনপুট পায়।

**নির্ণয়:**

সার্ভার লগে MatchingAgent span খুঁজুন। এতে যদি থাকে:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
তাহলে পাস-থ্রু অনুপস্থিত বা ত্রুটিপূর্ণ।

**সমাধান:** নিশ্চিত করুন যে `RESUME_PARSER_INSTRUCTIONS` -এ `main.py` একটি `[JOB DESCRIPTION PASS-THROUGH]` বিভাগ এবং নিয়ম আছে:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
এটিও নিশ্চিত করুন যে `JOB_DESCRIPTION_INSTRUCTIONS` একটি `[PARSED RESUME PASS-THROUGH]` রিলে নিয়ম আছে:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
যদি কোনো নির্দেশনা ব্লক scaffold wizard-এর অসম্পূর্ণ সংস্করণ হয়, তাহলে সেটিকে এর সম্পূর্ণ সংস্করণ দিয়ে প্রতিস্থাপন করুন [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent আউটপুট দেয় “Cannot compute fit score - no JD provided”

এটি উপরের একই মূল কারণ। MatchingAgent JD Agent-এর আউটপুট পেয়েছে, কিন্তু `[PARSED RESUME PASS-THROUGH]` বিভাগটি অনুপস্থিত বা ফাঁকা ছিল, তাই এটি দুটি প্রোফাইলের তুলনা করতে পারেনি। নিশ্চিত করুন:
1. `JOB_DESCRIPTION_INSTRUCTIONS` রিলে নিয়মটি অন্তর্ভুক্ত করে: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` এজেন্টকে খুঁজতে বলে `[JD REQUIREMENTS]` এবং `[PARSED RESUME PASS-THROUGH]` বিভাগ।

দুটি নির্দেশনা ব্লকই এর সম্পূর্ণ সংস্করণ দিয়ে প্রতিস্থাপন করুন [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### প্রতিক্রিয়া দুবার দেখা যায়

**লক্ষণ:** GapAnalyzer-এর আউটপুট (অথবা পুরো পাইপলাইন আউটপুট) Agent Inspector প্রতিক্রিয়ায় দুবার দেখা যায়।

**কারণ:** `WorkflowBuilder` ইনকামিং এজের জন্য OR-সেম্যান্টিক্স ব্যবহার করে—ডাউনস্ট্রিম executor চালু হয় যখনই **যেকোনো** পূর্বসূরি সম্পন্ন হয়। যদি `matching_executor` এর দুটি ইনকামিং এজ থাকে (একটি `resume_executor` থেকে এবং একটি `jd_executor`)থেকে, তাহলে এটি দুবার চলে: একবার ResumeParser শেষ হলে এবং আবার JD Agent শেষ হলে। এরপর GapAnalyzer-ও দুবার চলে।

**সমাধান:** নিশ্চিত করুন যে `WorkflowBuilder` গ্রাফটি কোনো fan-in ছাড়া কঠোরভাবে ক্রমিক পাইপলাইন:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

যদি কোনো অতিরিক্ত `.add_edge(resume_executor, matching_executor)` লাইন থাকে, সেটি সরিয়ে দিন। `[PARSED RESUME PASS-THROUGH]` JD Agent-এর আউটপুটে থাকা রিলেই ইতিমধ্যে MatchingAgent-কে রিজিউমেতে প্রবেশাধিকার দেয়।

---

## পরিবেশ ও কনফিগারেশনের সমস্যা

### অনুপস্থিত বা ভুল `.env` মান

ফাইলটি অবশ্যই `.env` ডিরেক্টরিতে থাকতে হবে `PersonalCareerCopilot/` এর সমান স্তরে (একই স্তরে `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

প্রত্যাশিত `.env` বিষয়বস্তু:

**পথ A - Foundry cloud:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**পথ B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> উভয় পথেই ব্যবহৃত হয় `FOUNDRY_PROJECT_ENDPOINT`. মানটি ভিন্ন: cloud-এ ব্যবহৃত হয় একটি `https://` Foundry endpoint; local-এ ব্যবহৃত হয় `http://localhost:5273/v1`. Path B-এর সঠিক model alias নিশ্চিত করতে চালান `foundry model list` ।

> **আপনার `FOUNDRY_PROJECT_ENDPOINT`:** 
- খুলুন **Foundry Toolkit** VS Code-এর সাইডবারে → আপনার প্রকল্পে ডান-ক্লিক করুন → **Copy Project Endpoint**. 
- অথবা এখানে যান [Azure Portal](https://portal.azure.com) → আপনার Foundry প্রকল্প → **Overview** → **Project endpoint**.

> **আপনার `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** Foundry Toolkit সাইডবারে, আপনার প্রকল্পটি প্রসারিত করুন → **Models** → আপনার deployed model-এর নাম খুঁজুন (যেমন, `gpt-4.1-mini`).

### Env var-এর অগ্রাধিকার

`main.py` ব্যবহার করে `load_dotenv(override=True)`, যার অর্থ:

| অগ্রাধিকার | উৎস | দুটিই সেট থাকলে কোনটি কার্যকর হবে? |
|----------|--------|------------------------|
| 1 (সর্বোচ্চ) | `.env` ফাইল | হ্যাঁ |
| 2 | Shell / কনটেইনার এনভায়রনমেন্ট ভেরিয়েবল | একই কী এখানে উপস্থিত না থাকলে ব্যবহৃত হয় `.env` |

স্থানীয় ডেভেলপমেন্টে, এর ফলে `.env` সত্যের উৎস (সম্পাদনা `.env` সঙ্গে সঙ্গে রানকে প্রভাবিত করে)। হোস্টেড ডিপ্লয়মেন্টে Foundry কনটেইনার-স্তরে এনভায়রনমেন্ট ভেরিয়েবল ইনজেক্ট করে; এই ল্যাব সেটআপে `.env` ডিপ্লয় করা ইমেজের অংশ নয় বলে, ইনজেক্ট করা কনটেইনারের মানগুলো ব্যবহৃত হয়।

---

## সংস্করণের সামঞ্জস্য

### প্যাকেজ সংস্করণ ম্যাট্রিক্স

মাল্টি-এজেন্ট ওয়ার্কফ্লোর জন্য নির্দিষ্ট প্যাকেজ সংস্করণ প্রয়োজন। সংস্করণে অমিল হলে রানটাইম ত্রুটি দেখা দেয়।

| প্যাকেজ | প্রয়োজনীয় সংস্করণ | যাচাই কমান্ড |
|---------|-----------------|---------------|
| `agent-framework-foundry` | সর্বশেষ | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | সর্বশেষ | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | সর্বশেষ | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### সাধারণ সংস্করণজনিত ত্রুটি

**`ImportError: cannot import name 'WorkflowBuilder' from 'agent_framework'`**

```powershell
# Fix: reinstall agent-framework-foundry
pip install agent-framework-foundry agent-framework-foundry-hosting
```

**`AttributeError: module 'mcp.client' has no attribute 'streamable_http'`**

```powershell
# Fix: upgrade mcp package
pip install mcp --upgrade
```

### একসঙ্গে সব সংস্করণ যাচাই করুন

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

প্রত্যাশিত আউটপুট:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## ডিপ্লয়মেন্টের সমস্যা

### ডিপ্লয়মেন্টের পর কনটেইনার চালু হতে ব্যর্থ

1. **কনটেইনার লগ পরীক্ষা করুন:**
   - খুলুন **Foundry Toolkit** সাইডবার → আপনার প্রকল্পের অধীনে, ক্লিক করুন **Agents** → **Hosted Agent** ট্যাব → আপনার এজেন্টে ক্লিক করুন। পরীক্ষা করুন **Status** এর **Details** ট্যাবে, তারপর খুলুন **Playground** ট্যাব এবং ব্যবহার করুন **Logs** ট্যাবটি **Session Details** প্যানেলে, কনটেইনারের আউটপুট দেখতে।
   - Python stack trace বা অনুপস্থিত মডিউল-সংক্রান্ত ত্রুটি খুঁজুন।

2. **কনটেইনার চালু হওয়ার সময়ের সাধারণ ব্যর্থতা:**

   | লগে ত্রুটি | কারণ | সমাধান |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` একটি প্যাকেজ অনুপস্থিত | প্যাকেজটি যোগ করে পুনরায় ডিপ্লয় করুন |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` অথবা `.env` env vars সেট করা নেই | আপডেট করুন `agent.yaml` → `environment_variables` বিভাগ (হোস্টেড) অথবা `.env` (local) |
   | `azure.identity.CredentialUnavailableError` | Managed Identity কনফিগার করা নেই | Foundry এটি স্বয়ংক্রিয়ভাবে সেট করে—নিশ্চিত করুন যে আপনি extension-এর মাধ্যমে ডিপ্লয় করছেন |
   | `OSError: port 8088 already in use` | Dockerfile-এ ভুল পোর্ট নির্দিষ্ট করা হয়েছে অথবা পোর্টে দ্বন্দ্ব রয়েছে | যাচাই করুন `EXPOSE 8088` Dockerfile-এ এবং `CMD ["python", "main.py"]` |
   | কনটেইনার 1 কোড দিয়ে বন্ধ হয়ে যায় | এতে অমীমাংসিত exception `main()` | আগে স্থানীয়ভাবে পরীক্ষা করুন ([মডিউল 5](05-test-locally.md)) ডিপ্লয় করার আগে ত্রুটি ধরতে |

3. **সমাধানের পর পুনরায় ডিপ্লয় করুন:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent** → একই এজেন্ট নির্বাচন করুন → নতুন সংস্করণ ডিপ্লয় করুন।

### ডিপ্লয়মেন্টে অতিরিক্ত সময় লাগে

মাল্টি-এজেন্ট কনটেইনার চালু হতে বেশি সময় নেয়, কারণ স্টার্টআপের সময় এগুলো 4টি এজেন্ট ইনস্ট্যান্স তৈরি করে। স্বাভাবিক স্টার্টআপ সময়:

| ধাপ | প্রত্যাশিত সময়কাল |
|-------|------------------|
| কনটেইনার ইমেজ তৈরি | 1-3 মিনিট |
| ACR-এ ইমেজ পুশ | 30-60 সেকেন্ড |
| কনটেইনার চালু (একক এজেন্ট) | 15-30 সেকেন্ড |
| কনটেইনার চালু (মাল্টি-এজেন্ট) | 30-120 সেকেন্ড |
| Playground-এ এজেন্ট উপলভ্য | "Started" হওয়ার পর 1-2 মিনিট |

> "Pending" অবস্থা 5 মিনিটের বেশি থাকলে, ত্রুটির জন্য কনটেইনার লগ পরীক্ষা করুন।

---

## RBAC ও অনুমতিসংক্রান্ত সমস্যা

### `403 Forbidden` অথবা `AuthorizationFailed`

আপনার প্রয়োজন **[Foundry User](https://aka.ms/foundry-ext-project-role)** আপনার Foundry প্রকল্পে ভূমিকা (আগে এর নাম ছিল **Azure AI User** - ভূমিকা ID অপরিবর্তিত):

1. এখানে যান [Azure Portal](https://portal.azure.com) → আপনার Foundry **প্রকল্প** রিসোর্স।
2. ক্লিক করুন **Access control (IAM)** → **Role assignments**.
3. আপনার নাম খুঁজুন → নিশ্চিত করুন **Foundry User** (অথবা পুরোনো নাম **Azure AI User**) তালিকাভুক্ত আছে।
4. না থাকলে: **যোগ করুন** → **Add role assignment** → খুঁজুন **Foundry User** → আপনার অ্যাকাউন্টে বরাদ্দ করুন।

বিস্তারিত জানতে দেখুন [RBAC for Microsoft Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) ডকুমেন্টেশন।

### মডেল ডিপ্লয়মেন্টে প্রবেশাধিকার নেই

এজেন্ট মডেল-সংক্রান্ত ত্রুটি দিলে:

1. মডেল ডিপ্লয় করা আছে কি না যাচাই করুন: Foundry সাইডবার → প্রকল্প প্রসারিত করুন → **Models** → খুঁজুন `gpt-4.1-mini` (অথবা আপনার মডেল) যার অবস্থা **Succeeded**.
2. ডিপ্লয়মেন্টের নাম মেলে কি না যাচাই করুন: তুলনা করুন `AZURE_AI_MODEL_DEPLOYMENT_NAME` এ `.env` (অথবা `agent.yaml`) সাইডবারে থাকা প্রকৃত ডিপ্লয়মেন্টের নামের সঙ্গে।
3. ডিপ্লয়মেন্টের মেয়াদ শেষ হয়ে গেলে (ফ্রি টিয়ার): এখান থেকে পুনরায় ডিপ্লয় করুন [Model Catalog](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog**).

---

## Foundry Local-এর সমস্যা (পথ B)

### Foundry Local পরিষেবা চলছে না

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| লক্ষণ | কারণ | সমাধান |
|---------|-------|-----|
| স্বাস্থ্য পরীক্ষা ফল দেয় `503` | পরিষেবা চালু করা হয়নি | `foundry local start` অথবা ক্লিক করুন **Start** Foundry Toolkit সাইডবারে |
| স্বাস্থ্য পরীক্ষা সময়সীমা অতিক্রম করে | মডেল এখনও লোড হচ্ছে | চালু করার পর 30–60 সেকেন্ড অপেক্ষা করুন; বড় মডেলে আরও সময় লাগে |
| `StatusCode: 404` এ `/v1/health` | ভুল পোর্ট | ডিফল্ট হলো `5273`. প্রকৃত পোর্টের জন্য পরীক্ষা করুন `foundry local status` প্রকৃত পোর্টের জন্য |
| পর্যাপ্ত রিসোর্স নেই | Foundry Local-এর প্রয়োজন ~4 GB RAM ফাঁকা | অন্য অ্যাপ্লিকেশন বন্ধ করুন |
| মডেল ডাউনলোড ব্যর্থ | ডিস্কে জায়গা কম | মডেলগুলো 2–8 GB। জায়গা খালি করুন, তারপর `foundry model pull <name>` |

### মডেলের নাম মেলে না

```powershell
# List downloaded models and their exact aliases
foundry model list
```

সেট করুন `AZURE_AI_MODEL_DEPLOYMENT_NAME` এ `.env` দেখানো সঠিক alias-এ (যেমন, `phi-4-mini`, নয় `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` local রান-এ (পথ B)

ল্যাবের `main.py` ব্যবহার করে `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`. Foundry Local-এর জন্য এই ভেরিয়েবলটি local পরিষেবার ঠিকানায় নির্দেশ করা আবশ্যক— **নয়** `AZURE_AI_PROJECT_ENDPOINT`. নিশ্চিত করুন যে আপনার `.env` এ রয়েছে:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP tool এখনও outbound call করছে (পথ B)

এটি প্রত্যাশিত। `search_microsoft_learn_for_plan` টুলটি এখান থেকে শেখার রিসোর্স সংগ্রহ করে `https://learn.microsoft.com/api/mcp`. **শুধু skill-name query-ই** নেটওয়ার্কে পাঠানো হয়—রিজিউমে এবং JD-এর লেখা সম্পূর্ণরূপে আপনার ডিভাইসেই প্রক্রিয়াকৃত হয় এবং কখনোই পাঠানো হয় না। সম্পূর্ণ অফলাইন কার্যক্রম প্রয়োজন হলে, টুলে একটি `try/except` fallback যোগ করুন, যা endpoint-এ সংযোগ করা না গেলে একটি স্থির `learn.microsoft.com` URL ফেরত দেয়।

---

## সহায়তা নেওয়া

উপরের সমাধানগুলো চেষ্টা করার পরও সমস্যায় থাকলে:

1. **সার্ভার লগ পরীক্ষা করুন** - বেশিরভাগ ত্রুটির ক্ষেত্রে টার্মিনালে Python stack trace দেখা যায়। সম্পূর্ণ traceback পড়ুন।
2. **ত্রুটির বার্তা খুঁজুন** - ত্রুটির লেখা কপি করে এখানে খুঁজুন [Microsoft Q&A for Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **সমস্যা রিপোর্ট করুন** - এখানে একটি issue জমা দিন [ওয়ার্কশপ রিপোজিটরি](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) সহ:
   - ত্রুটির বার্তা বা স্ক্রিনশট
   - আপনার প্যাকেজের সংস্করণ (`pip list | Select-String "agent-framework"`)
   - আপনার Python সংস্করণ (`python --version`)
   - সমস্যাটি local-এ, নাকি ডিপ্লয়মেন্টের পরে ঘটে

---

### চেকপয়েন্ট

- [ ] আপনি জানেন কীভাবে পরীক্ষা ও সমাধান করতে হয় `.env` কনফিগারেশন সমস্যা
- [ ] আপনি যাচাই করতে পারেন প্যাকেজের সংস্করণগুলো প্রয়োজনীয় ম্যাট্রিক্সের সঙ্গে মেলে কি না
- [ ] আপনি জানেন কীভাবে ডিপ্লয়মেন্ট ব্যর্থতার জন্য কনটেইনার লগ পরীক্ষা করতে হয়
- [ ] আপনি Azure Portal-এ RBAC ভূমিকা যাচাই করতে পারেন

---

**পূর্ববর্তী:** [07 - Playground-এ যাচাই](07-verify-in-playground.md) · **পরবর্তী:** [09 - সারাংশ →](09-summary.md) · **হোম:** [Lab 02 README](../README.md) · [ওয়ার্কশপের হোম](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**অস্বীকৃতি**:
এই নথিটি AI অনুবাদ পরিষেবা [Co-op Translator](https://github.com/Azure/co-op-translator) ব্যবহার করে অনূদিত হয়েছে। যদিও আমরা শুদ্ধতার জন্য চেষ্টা করি, অনুগ্রহ করে মনে রাখবেন যে স্বয়ংক্রিয় অনুবাদে ত্রুটি বা অসঙ্গতি থাকতে পারে। মূল নথিটি তার স্বভাষায় কর্তৃত্বপূর্ণ উৎস হিসেবে বিবেচিত হওয়া উচিত। গুরুত্বপূর্ণ তথ্যের জন্য পেশাদার মানব অনুবাদ সুপারিশ করা হয়। এই অনুবাদের ব্যবহারে প্রয়োজনীয় ভুল বোঝাবুঝি বা ভুল ব্যাখ্যার জন্য আমরা দায়বদ্ধ নই।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->