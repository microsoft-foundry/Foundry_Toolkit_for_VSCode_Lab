# মডিউল ২ - নতুন হোস্টেড এজেন্ট তৈরি করুন

⏱️ ~৫ মিনিট

এই মডিউলে, আপনি Foundry Toolkit ব্যবহার করে **একটি হোস্টেড এজেন্ট প্রকল্পের প্রাথমিক কাঠামো তৈরি করবেন**. প্রাথমিক কাঠামোটি পুরো প্রকল্পের কাঠামো তৈরি করে - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, এবং VS Code ডিবাগ কনফিগারেশন - যাতে আপনি এজেন্টের আচরণ নিজের মতো করে সাজানোর ওপর মনোযোগ দিতে পারেন।

> **মূল ধারণা:** এই ল্যাবের `agent/` ফোল্ডারটি Foundry Toolkit কী তৈরি করে তার একটি উদাহরণ। আপনি এই ফাইলগুলো একেবারে শুরু থেকে তৈরি করবেন না।

### প্রাথমিক কাঠামো তৈরির উইজার্ডের ধাপ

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

## ধাপ ১: Create Hosted Agent উইজার্ড খুলুন

1. চাপুন `Ctrl+Shift+P` খুলতে **Command Palette**.
2. টাইপ করুন: **Foundry Toolkit: Create new Hosted Agent** এবং এটি নির্বাচন করুন।

> **বিকল্প: Foundry Portal দিয়ে তৈরি করুন**
> আপনি ব্রাউজার ব্যবহার করতে চাইলে, এখানে আপনার প্রকল্প তৈরি করতে পারেন [https://ai.azure.com](https://ai.azure.com)। প্রকল্পটি প্রস্তুত হয়ে গেলে, VS Code-এ ফিরে এসে **Foundry Toolkit** সাইডবার ব্যবহার করে এতে সংযোগ করুন।

> **বিকল্প:** Foundry Toolkit সাইডবারে, আপনার প্রকল্পের অধীনে **Agents** এর ওপর মাউস রাখুন, **+** আইকনে ক্লিক করুন, তারপর নির্বাচন করুন **Create in Code With Template**.

## ধাপ ২: সেটিংস নির্বাচন করুন

![নমুনা থেকে হোস্টেড এজেন্ট তৈরি করুন - Language, Framework, Protocol এবং Template ফিল্টার দেখানো Agent Details ট্যাব](../../../../../translated_images/bn/02-hosted-agents-sample.0aabd1638936c591.webp)

1. বামদিকের নেভিগেশনের/বিকল্প বিভাগে নিচেরগুলো নির্বাচন করুন:

| মেনু | নির্বাচন | নোট |
|--------|-----------|-------|
| **ভাষা** | Python | C# এটিও সমর্থিত |
| **ফ্রেমওয়ার্ক** | Agent Framework | Agent Framework SDK ব্যবহার করে সহজ সূচনাবিন্দু |
| **API-এর ধরন** | Response API | `POST /responses` - কথোপকথনভিত্তিক, যেখানে প্ল্যাটফর্ম ইতিহাস পরিচালনা করে |
| **টেমপ্লেট** | Basic | Agent Framework SDK ব্যবহার করে সহজ সূচনাবিন্দু |

2. নির্বাচন করার পর, ক্লিক করুন **পরবর্তী**

![হোস্টেড এজেন্ট তৈরি করুন - Workspace Folder, Folder Name এবং Environment Setup বিকল্প দেখানো Create ট্যাব](../../../../../translated_images/bn/02-create-hosted-agents.9f10b6a566df3053.webp)

3. পরের উইন্ডোতে, নিচেরগুলো নির্বাচন করুন:

| মেনু | নির্বাচন | নোট |
|--------|-----------|-------|
| **ওয়ার্কস্পেস ফোল্ডার** | একটি লক্ষ্য ফোল্ডার বেছে নিন | যেমন, `/workspace/Foundry_Toolkit_for_VSCode_Lab/` অথবা এই রিপোজিটরির একটি সাবফোল্ডার |
| **এজেন্টের নাম** | একটি নাম লিখুন | যেমন, `executive-summary-agent` |
| **Environment Setup** | আপাতত সেটআপ এড়িয়ে যান |  |

ক্লিক করুন **তৈরি করুন** আমাদের এজেন্ট তৈরি করতে। হোস্টেড এজেন্টের নামে একটি নতুন ফোল্ডার তৈরি হবে।

## ধাপ ৩: তৈরি করা প্রকল্পটি পরীক্ষা করুন

প্রাথমিক কাঠামো তৈরি সম্পন্ন হলে, Explorer-এ এই ফাইলগুলো আছে কি না যাচাই করুন (`Ctrl+Shift+E`):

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

### গুরুত্বপূর্ণ ফাইলের ব্যাখ্যা

| ফাইল | উদ্দেশ্য |
|------|---------|
| `agent.yaml` | এজেন্টটিকে ঘোষণা করে `kind: hosted`, পরিবেশ ভেরিয়েবল ম্যাপ করে, এবং `/responses` প্রোটোকল নির্ধারণ করে |
| `main.py` | একটি তৈরি করে `FoundryChatClient` → এটিকে একটি `Agent` নির্দেশনাসহ মোড়কবদ্ধ করে → এর মাধ্যমে পরিবেশন করে `ResponsesHostServer` পোর্ট 8088-এ |
| `Dockerfile` | ব্যবহার করে `python:3.12-slim`, নির্ভরতাগুলো ইনস্টল করে, পোর্ট 8088 প্রকাশ করে, চালায় `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **গুরুত্বপূর্ণ:** প্রাথমিক কাঠামো তৈরি করা এজেন্ট ফোল্ডারটি সরাসরি VS Code-এ খুলুন (এর `agent/` ফোল্ডারটিই) যাতে `.vscode/launch.json` এবং `tasks.json` F5 ডিবাগিংয়ের জন্য সঠিকভাবে কাজ করে।

---

### ✅ যাচাইপর্ব

- [ ] প্রত্যাশিত সব ফাইলসহ প্রাথমিক কাঠামো তৈরি করা প্রকল্প প্রস্তুত
- [ ] `agent.yaml` দেখায় `kind: hosted` এবং `protocol: responses`
- [ ] `main.py` ইমপোর্ট করে `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] এজেন্ট ফোল্ডারটি VS Code-এ ওয়ার্কস্পেস রুট হিসেবে খোলা আছে

---

**পূর্ববর্তী:** [০১ - সেটআপ](01-setup.md) · **পরবর্তী:** [০৩ - কনফিগার ও কোড →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**অস্বীকৃতি**:
এই নথিটি AI অনুবাদ পরিষেবা [Co-op Translator](https://github.com/Azure/co-op-translator) ব্যবহার করে অনূদিত হয়েছে। যদিও আমরা শুদ্ধতার জন্য চেষ্টা করি, অনুগ্রহ করে মনে রাখবেন যে স্বয়ংক্রিয় অনুবাদে ত্রুটি বা অসঙ্গতি থাকতে পারে। মূল নথিটি তার স্বভাষায় কর্তৃত্বপূর্ণ উৎস হিসেবে বিবেচিত হওয়া উচিত। গুরুত্বপূর্ণ তথ্যের জন্য পেশাদার মানব অনুবাদ সুপারিশ করা হয়। এই অনুবাদের ব্যবহারে প্রয়োজনীয় ভুল বোঝাবুঝি বা ভুল ব্যাখ্যার জন্য আমরা দায়বদ্ধ নই।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->