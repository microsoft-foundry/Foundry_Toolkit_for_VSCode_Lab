# মডিউল ২ - মাল্টি-এজেন্ট প্রজেক্টের কাঠামো তৈরি করুন

⏱️ ~৫ মিনিট

এই মডিউলে আপনি ব্যবহার করবেন [VS Code-এর জন্য Foundry Toolkit](https://aka.ms/foundrytk) দিয়ে **একটি মাল্টি-এজেন্ট প্রজেক্টের কাঠামো তৈরি করতে**. উইজার্ডটি তৈরি করে `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`এবং VS Code ডিবাগ কনফিগারেশন—যাতে আপনি মডিউল ৩-এ ৪-এজেন্টের কর্মপ্রবাহ সংযুক্ত করার দিকে মনোযোগ দিতে পারেন।

> **মূল ধারণা:** কাঠামোটিতে একটি এজেন্টসহ কার্যকর প্রাথমিক কোড রয়েছে। আপনি প্লেসহোল্ডার লজিকের বদলে `WorkflowBuilder` মডিউল ৩-এর গ্রাফ বসাবেন। একেবারে শুরু থেকে বয়লারপ্লেট লিখতে হবে না।

> **রেফারেন্স বাস্তবায়ন:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) একটি সম্পূর্ণ কার্যকর উদাহরণ। কাজ করার সময় নিজের কাজের সঙ্গে মিলিয়ে দেখতে এটি ব্যবহার করুন।

### কাঠামো তৈরির উইজার্ডের ধাপ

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

## ধাপ ১: Create Hosted Agent উইজার্ড খুলুন

1. চাপুন `Ctrl+Shift+P` খুলতে **কমান্ড প্যালেট**.
2. টাইপ করুন: **Foundry Toolkit: Create new Hosted Agent** এটি নির্বাচন করুন।
3. উইজার্ডটি খুলবে **Agent Details** ট্যাবে।

> **বিকল্প:** ক্লিক করুন **Foundry Toolkit** Activity Bar-এ থাকা আইকনে → পাশের আইকনে ক্লিক করুন **+** এর **Hosted Agents** → **Create New Hosted Agent**.

---

## ধাপ ২: সেটিংস বেছে নিন

![নমুনা থেকে Create Hosted Agent — Workflows টেমপ্লেট নির্বাচিতসহ Agent Details ট্যাব](../../../../../translated_images/bn/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. বামদিকের নেভিগেশন/অপশন বিভাগে নিচেরগুলো নির্বাচন করুন:

| মেনু | নির্বাচন | নোট |
|--------|-----------|-------|
| **ভাষা** | Python | C# (.NET) এটিও সমর্থিত |
| **ফ্রেমওয়ার্ক** | Agent Framework | সরবরাহ করে `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **API-এর ধরন** | Response API | `POST /responses` — প্ল্যাটফর্ম-পরিচালিত ইতিহাস, স্ট্রিমিং সমর্থন |
| **টেমপ্লেট** | **Workflows** | একাধিক এজেন্টের মাধ্যমে ধারাবাহিকভাবে অনুরোধ প্রক্রিয়া করে |

2. নির্বাচন করার পর ক্লিক করুন **পরবর্তী**

![নমুনা থেকে Create Hosted Agent — Create ট্যাবে ফোল্ডারের নাম হিসেবে PersonalCareerCopilot দেখানো হয়েছে](../../../../../translated_images/bn/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. পরের উইন্ডোতে নিচেরগুলো নির্বাচন করুন:

| মেনু | নির্বাচন | নোট |
|--------|-----------|-------|
| **ওয়ার্কস্পেস ফোল্ডার** | লক্ষ্য ফোল্ডারে ব্রাউজ করুন | যেমন, `workshop/lab02-multi-agent/` এই রিপোজিটরিতে |
| **এজেন্টের নাম** | `PersonalCareerCopilot` | এটি প্রজেক্ট ডিরেক্টরির নাম হবে |
| **মডেল ডিপ্লয়মেন্ট** | আপনার ডিপ্লয় করা মডেল নির্বাচন করুন | যেমন, `gpt-4.1-mini` Lab 01 থেকে |

4. ক্লিক করুন **তৈরি করুন** প্রজেক্টের কাঠামো তৈরি করতে। VS Code ফাইলগুলো তৈরি করে ফোল্ডারটি খুলবে।

> **পরামর্শ:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) মাল্টি-এজেন্ট ডেভেলপমেন্টে গতি ও মানের মধ্যে ভালো ভারসাম্য রাখে।

---

## ধাপ ৩: তৈরি করা প্রজেক্ট পরিদর্শন করুন

কাঠামো তৈরি সম্পন্ন হলে, Explorer-এ এই ফাইলগুলো দেখা যাচ্ছে কি না যাচাই করুন (`Ctrl+Shift+E`):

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

> **গুরুত্বপূর্ণ:** এই কাঠামো তৈরি করা ফোল্ডারটি সরাসরি VS Code-এ খুলুন, যাতে `.vscode/launch.json` এবং `tasks.json` F5 ডিবাগিংয়ের ক্ষেত্রে সঠিকভাবে প্রয়োগ হয়।

### গুরুত্বপূর্ণ ফাইলগুলোর ব্যাখ্যা

| ফাইল | উদ্দেশ্য |
|------|---------|
| `agent.yaml` | ঘোষণা করে `kind: hosted`, env vars ম্যাপ করে, এবং নির্ধারণ করে `/responses` প্রোটোকল |
| `main.py` | স্টাব: একটি `FoundryChatClient` → `Agent` → `ResponsesHostServer`. মডিউল ৩-এ এটিকে ৪টি এজেন্ট + দিয়ে প্রতিস্থাপন করবেন `WorkflowBuilder` মডিউল ৩-এ |
| `Dockerfile` | `python:3.12-slim`, ইনস্টল করে `requirements.txt`, 8088 পোর্ট উন্মুক্ত করে, চালায় `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **রেফারেন্স:** দেখুন [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) এবং [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) তৈরি করা সম্পূর্ণ কনটেন্টের জন্য।

---

### ✅ অগ্রগতি যাচাই

- [ ] কাঠামো তৈরির উইজার্ড সম্পন্ন হয়েছে—নতুন প্রজেক্ট ফোল্ডার Explorer-এ দেখা যাচ্ছে
- [ ] প্রত্যাশিত সব ফাইল উপস্থিত: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` দেখায় `kind: hosted` এবং `protocol: responses`
- [ ] `main.py` ইমপোর্ট করে `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] কাঠামো তৈরি করা ফোল্ডারটি VS Code ওয়ার্কস্পেসের রুট হিসেবে খোলা আছে
- [ ] আপনি বুঝতে পেরেছেন `main.py` একটি স্টাব— `WorkflowBuilder` মডিউল ৩-এ যোগ করা হবে

---

**আগেরটি:** [০১ - মাল্টি-এজেন্ট আর্কিটেকচার বুঝুন](01-understand-multi-agent.md) · **পরবর্তী:** [০৩ - এজেন্ট ও পরিবেশ কনফিগার করুন →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**অস্বীকৃতি**:
এই নথিটি AI অনুবাদ পরিষেবা [Co-op Translator](https://github.com/Azure/co-op-translator) ব্যবহার করে অনূদিত হয়েছে। যদিও আমরা শুদ্ধতার জন্য চেষ্টা করি, অনুগ্রহ করে মনে রাখবেন যে স্বয়ংক্রিয় অনুবাদে ত্রুটি বা অসঙ্গতি থাকতে পারে। মূল নথিটি তার স্বভাষায় কর্তৃত্বপূর্ণ উৎস হিসেবে বিবেচিত হওয়া উচিত। গুরুত্বপূর্ণ তথ্যের জন্য পেশাদার মানব অনুবাদ সুপারিশ করা হয়। এই অনুবাদের ব্যবহারে প্রয়োজনীয় ভুল বোঝাবুঝি বা ভুল ব্যাখ্যার জন্য আমরা দায়বদ্ধ নই।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->