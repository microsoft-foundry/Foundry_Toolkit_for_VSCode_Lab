# মডিউল ৫ - স্থানীয়ভাবে পরীক্ষা করুন

⏱️ ~১৫ মিনিট

এই মডিউলে আপনি মাল্টি-এজেন্ট ওয়ার্কফ্লোটি স্থানীয়ভাবে চালাবেন, Agent Inspector দিয়ে পরীক্ষা করবেন এবং ডেপ্লয় করার আগে যাচাই করবেন যে চারটি এজেন্ট ও MCP টুল—সবই ঠিকমতো কাজ করছে।

---

## ধাপ ১: এজেন্ট সার্ভার চালু করুন

### বিকল্প A: VS Code টাস্ক ব্যবহার করে (প্রস্তাবিত)

1. খুলুন `workshop/lab02-multi-agent/PersonalCareerCopilot/` আপনার VS Code ফোল্ডার হিসেবে।
2. চাপুন `Ctrl+Shift+P` → টাইপ করুন **Tasks: Run Task** → নির্বাচন করুন **Run Agent HTTP Server**.
3. টাস্কটি debugpy সংযুক্ত রেখে পোর্টে সার্ভার চালু করে `5679` এবং পোর্টে এজেন্ট চালু করে `8088`.
4. আউটপুটে স্টার্টআপ বার্তা, তারপরে সার্ভারের নিজস্ব প্রস্তুত-বার্তা না দেখা পর্যন্ত অপেক্ষা করুন (মাঝে অন্য লগ লাইন দেখা যেতে পারে):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### বিকল্প B: F5 ব্যবহার করে (ডিবাগ মোড)

1. চাপুন `F5` → নির্বাচন করুন **Debug Local Agent HTTP Server**.
2. সার্ভারটি সম্পূর্ণ ব্রেকপয়েন্ট সমর্থনসহ চালু হয়—MCP প্রতিক্রিয়া বা এজেন্টের আউটপুট পরীক্ষা করার জন্য এটি উপযোগী।

---

## ধাপ ২: Agent Inspector খুলুন

1. চাপুন `Ctrl+Shift+P` → টাইপ করুন **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector একটি VS Code প্যানেল হিসেবে খোলে, যা সংযুক্ত থাকে `http://localhost:8088`.
3. বার্তা গ্রহণের জন্য প্রস্তুত এজেন্ট ইন্টারফেসটি দেখতে পাবেন।

![Agent Inspector খোলা ও প্রস্তুত—Playground-এ স্বাগতম বার্তাটি দেখা যাচ্ছে](../../../../../translated_images/bn/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Agent Inspector না খুললে:** নিশ্চিত করুন যে সার্ভারটি সম্পূর্ণভাবে চালু হয়েছে (আপনি দেখতে পাচ্ছেন `Running on http://0.0.0.0:8088` লগ)। পোর্ট 5679 ব্যস্ত থাকলে দেখুন [মডিউল ৮ - সমস্যা সমাধান](08-troubleshooting.md).

---

## ধাপ ২খ: (ঐচ্ছিক) Workflow Visualizer খুলুন

Foundry Toolkit-এ রয়েছে রিয়েল-টাইম **Workflow Visualizer** যা গ্রাফ চলার সময় এজেন্টদের পারস্পরিক যোগাযোগ দেখায়। মাল্টি-এজেন্ট ডিবাগিংয়ের জন্য এটি বিশেষভাবে উপযোগী।

1. চাপুন `Ctrl+Shift+P` → টাইপ করুন **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. লাইভ এক্সিকিউশন গ্রাফ দেখানো একটি নতুন VS Code ট্যাব খুলবে।
3. Agent Inspector-এ বার্তা পাঠানোর সঙ্গে সঙ্গে ভিজুয়ালাইজারটি স্বয়ংক্রিয়ভাবে আপডেট হয়—সবুজ নোড সম্পন্ন এজেন্ট নির্দেশ করে, আর অ্যানিমেটেড এজগুলো ডেটার প্রবাহ দেখায়।

> **পোর্ট সংঘাত:** ভিজুয়ালাইজারের পোর্টটি আগে থেকেই ব্যবহৃত হলে, VS Code Settings →-এ এটি পরিবর্তন করুন **এক্সটেনশন** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## ধাপ ৩: স্মোক টেস্ট চালান

এই দুটি পরীক্ষা ক্রমানুসারে চালান। প্রতিটি পরীক্ষায় ওয়ার্কফ্লোর ক্রমশ আরও বেশি অংশ যাচাই করা হয়।

### পরীক্ষা ১: সাধারণ রিজিউম + চাকরির বিবরণ

Agent Inspector-এ নিচের লেখাটি পেস্ট করুন:

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**প্রত্যাশিত আউটপুটের গঠন:**

প্রতিক্রিয়ায় ক্রমানুসারে চারটি এজেন্টেরই আউটপুট থাকা উচিত:

1. **Resume Parser-এর আউটপুট** - দুটি লেবেলযুক্ত অংশ: `[PARSED RESUME]` (দক্ষতাগুলো বিভাগ অনুযায়ী সাজানো প্রার্থীর প্রোফাইল) এবং `[JOB DESCRIPTION PASS-THROUGH]` (JD Agent-এ পাঠানো JD-এর হুবহু মূল লেখা)
2. **JD Agent-এর আউটপুট** - প্রয়োজনীয় ও পছন্দনীয় দক্ষতা আলাদা করে দেখানো কাঠামোবদ্ধ শর্তাবলি
3. **Matching Agent-এর আউটপুট** - উপযুক্ততার স্কোর (0-100) বিভাজন, মিলে যাওয়া দক্ষতা, অনুপস্থিত দক্ষতা ও ঘাটতিসহ
4. **Gap Analyzer-এর আউটপুট** - প্রতিটি অনুপস্থিত দক্ষতার জন্য আলাদা ঘাটতি কার্ড, প্রতিটিতে Microsoft Learn URL-সহ

![Agent Inspector-এ উপযুক্ততার স্কোর, ঘাটতি কার্ড ও Microsoft Learn URL-সহ সম্পূর্ণ প্রতিক্রিয়া দেখা যাচ্ছে](../../../../../translated_images/bn/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Microsoft Learn লিংকসহ শেখার সংস্থান দেখানো Agent Inspector-এর প্রতিক্রিয়া প্যানেল](../../../../../translated_images/bn/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### পরীক্ষা ১-এ যা যাচাই করবেন

| যাচাইয়ের বিষয় | প্রত্যাশিত ফলাফল | পাস? |
|-------|----------|-------|
| প্রতিক্রিয়ায় উপযুক্ততার স্কোর রয়েছে | বিভাজনসহ ০-১০০-এর মধ্যে সংখ্যা | |
| মিলে যাওয়া দক্ষতাগুলো তালিকাভুক্ত আছে | Python, CI/CD (আংশিক), ইত্যাদি। | |
| অনুপস্থিত দক্ষতাগুলো তালিকাভুক্ত আছে | Azure, Kubernetes, Terraform, ইত্যাদি। | |
| প্রতিটি অনুপস্থিত দক্ষতার জন্য ঘাটতি কার্ড রয়েছে | প্রতি দক্ষতার জন্য একটি কার্ড | |
| Microsoft Learn URL রয়েছে | আসল `learn.microsoft.com` লিংক | |
| প্রতিক্রিয়ায় কোনো ত্রুটির বার্তা নেই | পরিষ্কার, কাঠামোবদ্ধ আউটপুট | |

### পরীক্ষা ২: প্রান্তিক পরিস্থিতি - উচ্চ-উপযুক্ততার প্রার্থী

উচ্চ-উপযুক্ততার পরিস্থিতি GapAnalyzer ঠিকভাবে সামলায় কি না যাচাই করতে JD-এর সঙ্গে ঘনিষ্ঠভাবে মেলে এমন একটি রিজিউম পেস্ট করুন:

```
Resume:
Alex Chen
Senior Cloud Engineer with 7 years of experience.
Skills: Python, Azure (AKS, Functions, DevOps), Kubernetes, Terraform, CI/CD (GitHub Actions, Azure Pipelines), Go, Prometheus, Grafana, cost optimization.
Certifications: Azure Solutions Architect Expert, Azure DevOps Engineer Expert.
Led infrastructure migration to Azure for 3 enterprise clients.
Education: M.S. Computer Science, Tech University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**প্রত্যাশিত আচরণ:**
- উপযুক্ততার স্কোর হওয়া উচিত **80+** (বেশিরভাগ দক্ষতা মিলে যায়)
- ঘাটতি কার্ডগুলোতে গুরুত্ব দেওয়া উচিত পরিমার্জনের ওপর/ভিত্তিগত শেখার পরিবর্তে সাক্ষাৎকারের প্রস্তুতিতে
- GapAnalyzer-এর নির্দেশনায় বলা আছে: "উপযুক্ততার স্কোর >= 80 হলে, পরিমার্জনে গুরুত্ব দিন/সাক্ষাৎকারের প্রস্তুতিতে"

---

## ধাপ ৪: নিজের ডেটা দিয়ে পরীক্ষা করুন (ঐচ্ছিক)

নিজের রিজিউম এবং একটি আসল চাকরির বিবরণ পেস্ট করে দেখুন। এতে যাচাই করতে সাহায্য হবে:

- এজেন্টগুলো বিভিন্ন রিজিউম ফরম্যাট সামলাতে পারে কি না (কালানুক্রমিক, কার্যভিত্তিক, হাইব্রিড)
- JD Agent বিভিন্ন ধরনের JD সামলাতে পারে কি না (বুলেট পয়েন্ট, অনুচ্ছেদ, কাঠামোবদ্ধ)
- MCP টুল বাস্তব দক্ষতার জন্য প্রাসঙ্গিক সংস্থান ফেরত দেয় কি না
- ঘাটতি কার্ডগুলো আপনার নির্দিষ্ট অভিজ্ঞতা অনুযায়ী তৈরি হয় কি না

> **গোপনীয়তা - পথ A (Foundry cloud):** অনুমানের জন্য রিজিউম ও JD-এর লেখা আপনার Azure OpenAI ডেপ্লয়মেন্টে পাঠানো হয়। ওয়ার্কশপের অবকাঠামোতে এটি লগ করা বা সংরক্ষণ করা হয় না। ছদ্মনাম ব্যবহার করুন (যেমন, "Jane Doe") আপনি চাইলে।
>
> **গোপনীয়তা - পথ B (Foundry Local):** চারটি এজেন্টের অনুমানই সম্পূর্ণভাবে আপনার ডিভাইসে চলে। আপনার রিজিউম ও চাকরির বিবরণের লেখা **কখনোই আপনার ডিভাইসের বাইরে যায় না**. একমাত্র বহির্মুখী কলটি হলো MCP টুলের মাধ্যমে সংস্থান আনা, এখান থেকে `https://learn.microsoft.com/api/mcp`; সেই অনুসন্ধানে শুধু দক্ষতার নাম থাকে, আপনার ব্যক্তিগত ডেটা নয়।

---

### যাচাইয়ের তালিকা

- [ ] পোর্টে সার্ভার সফলভাবে চালু হয়েছে `8088` (লগে দেখা যাচ্ছে `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector খোলা হয়েছে এবং এজেন্টের সঙ্গে সংযুক্ত
- [ ] পরীক্ষা ১: উপযুক্ততার স্কোর, মিলে যাওয়া/ও অনুপস্থিত দক্ষতা, ঘাটতি কার্ড এবং Microsoft Learn URL-সহ সম্পূর্ণ প্রতিক্রিয়া
- [ ] পরীক্ষা ২: উচ্চ-উপযুক্ততার প্রার্থী ৮০+ স্কোর পায় এবং পরিমার্জনকেন্দ্রিক সুপারিশ পায়
- [ ] সব ঘাটতি কার্ড রয়েছে (প্রতি অনুপস্থিত দক্ষতার জন্য একটি, কোনো অংশ ছাঁটাই হয়নি)
- [ ] সার্ভার টার্মিনালে কোনো ত্রুটি বা স্ট্যাক ট্রেস নেই

---

**পূর্ববর্তী:** [০৪ - অর্কেস্ট্রেশন প্যাটার্ন](04-orchestration-patterns.md) · **পরবর্তী:** [০৬ - Foundry-তে ডেপ্লয় করুন →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**অস্বীকৃতি**:
এই নথিটি AI অনুবাদ পরিষেবা [Co-op Translator](https://github.com/Azure/co-op-translator) ব্যবহার করে অনূদিত হয়েছে। যদিও আমরা শুদ্ধতার জন্য চেষ্টা করি, অনুগ্রহ করে মনে রাখবেন যে স্বয়ংক্রিয় অনুবাদে ত্রুটি বা অসঙ্গতি থাকতে পারে। মূল নথিটি তার স্বভাষায় কর্তৃত্বপূর্ণ উৎস হিসেবে বিবেচিত হওয়া উচিত। গুরুত্বপূর্ণ তথ্যের জন্য পেশাদার মানব অনুবাদ সুপারিশ করা হয়। এই অনুবাদের ব্যবহারে প্রয়োজনীয় ভুল বোঝাবুঝি বা ভুল ব্যাখ্যার জন্য আমরা দায়বদ্ধ নই।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->