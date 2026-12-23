# মডিউল ১ - আর্কিটেকচার বুঝুন

⏱️ ~৫ মিনিট

কোনো কোড লেখার আগে, আপনি কী তৈরি করছেন এবং এটি কীভাবে কাজ করে তার একটি সংক্ষিপ্ত ধারণা দেওয়া হলো।

---

## আপনি যা তৈরি করছেন

আপনি একটি **জীবনবৃত্তান্ত** এবং একটি **চাকরির বিবরণ**. পেস্ট করবেন। ওয়ার্কফ্লো যা ফেরত দেয়:

- মিলের স্কোর (বিশ্লেষণসহ ০–১০০)
- দক্ষতা ও সার্টিফিকেশনের ঘাটতির তালিকা
- প্রতিটি ঘাটতির জন্য Microsoft Learn-এর লিংকসহ ব্যক্তিগতকৃত শেখার রোডম্যাপ

---

## চারটি এজেন্ট

সব কাজ একসঙ্গে বিশ্লেষণ, স্কোর এবং পরিকল্পনা করার চেষ্টা করা একক এজেন্ট সাধারণত তাড়াহুড়ো করে এবং উপর উপর ফলাফল দেয়। কাজটি চারটি বিশেষায়িত এজেন্টে ভাগ করলে ভালো ফল পাওয়া যায়:

| এজেন্ট | এর কাজ |
|-------|-------------|
| **ResumeParser** | জীবনবৃত্তান্ত বিশ্লেষণ করে; JD হুবহু কপি করে `[JOB DESCRIPTION PASS-THROUGH]` পরবর্তী এজেন্টদের জন্য |
| **JobDescriptionAgent** | পাস-থ্রু থেকে JD-এর শর্তাবলি বের করে; সেগুলো `[PARSED RESUME]` পরবর্তী ধাপে পাঠায় এভাবে `[PARSED RESUME PASS-THROUGH]` |
| **MatchingAgent** | উভয় লেবেলযুক্ত অংশের তুলনা করে; ০–১০০ মিলের স্কোর ও ঘাটতির তালিকা তৈরি করে |
| **GapAnalyzer** | শেখার রোডম্যাপ তৈরি করে; প্রতিটি ঘাটতির জন্য Microsoft Learn-এ অনুসন্ধান করে |

---

## অর্কেস্ট্রেশন গ্রাফ

ওয়ার্কফ্লোটি একটি **ধারাবাহিক পাইপলাইন** - প্রতিটি এজেন্ট তার আউটপুট পরেরটিকে দেয়:

```mermaid
flowchart LR
    A["User Input"] --> B["Resume Parser"]
    B -- "parsed resume + JD relay" --> C["Job Description Agent"]
    C -- "JD requirements + resume relay" --> D["Matching Agent"]
    D -- "fit report + gaps" --> E["Gap Analyzer + MCP"]
    E --> F["Final Output"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
    style F fill:#4A90D9,color:#fff
```

1. **ResumeParser** ব্যবহারকারীর ইনপুট পায়, জীবনবৃত্তান্ত বিশ্লেষণ করে এবং JD কপি করে `[JOB DESCRIPTION PASS-THROUGH]`.
2. **JD Agent** গঠনবদ্ধ শর্তাবলি বের করে এবং সেগুলো `[PARSED RESUME PASS-THROUGH]` পরবর্তী ধাপে পাঠায়।
3. **MatchingAgent** উভয় অংশের তুলনা করে এবং মিলের স্কোর ও ঘাটতির তালিকা তৈরি করে।
4. **GapAnalyzer** রোডম্যাপ তৈরি করে এবং প্রতিটি ঘাটতির জন্য Microsoft Learn MCP টুল চালায়।

---

## কোডে এর রূপ

নিম্নলিখিত `main.py`-এ, আপনি এই গ্রাফটি বর্ণনা করেন `WorkflowBuilder`:

```python
workflow_agent = (
    WorkflowBuilder(
        start_executor=resume_executor,       # first agent to receive user input
        output_executors=[gap_executor],      # last agent - its output is the response
    )
    .add_edge(resume_executor, jd_executor)       # ResumeParser → JD Agent
    .add_edge(jd_executor, matching_executor)     # JD Agent → MatchingAgent
    .add_edge(matching_executor, gap_executor)    # MatchingAgent → GapAnalyzer
    .build()
    .as_agent()
)
```

প্রতিটি `Agent` একটি `AgentExecutor`দিয়ে মোড়ানো হয়। `add_edge()` কলগুলো একটি কঠোরভাবে ধারাবাহিক পাইপলাইন নির্ধারণ করে - প্রতিটি এজেন্ট তার ঠিক আগের এজেন্টের আউটপুটই পায়।

> `context_mode="last_agent"` এর অর্থ, প্রতিটি এক্সিকিউটর শুধু তার ঠিক আগের এজেন্টের আউটপুটই দেখে। ResumeParser এবং JD Agent লেবেলযুক্ত অংশে ডেটা সামনে পাঠায়, যাতে পরবর্তী প্রতিটি এজেন্টের প্রয়োজনীয় তথ্য ঠিকঠাক থাকে।

---

## MCP টুল

GapAnalyzer-এর একটি টুল আছে: `search_microsoft_learn_for_plan`। এটি সংযুক্ত হয় `https://learn.microsoft.com/api/mcp` এবং প্রতিটি দক্ষতার ঘাটতির জন্য Microsoft Learn-এর আসল লিংক ফেরত দেয়।

টুলটি চলার সময় এই লগগুলো দেখবেন - সবই প্রত্যাশিত:

```
GET  https://learn.microsoft.com/api/mcp → 405   ← connection probe, normal
POST https://learn.microsoft.com/api/mcp → 200   ← actual tool call
DELETE https://learn.microsoft.com/api/mcp → 405 ← cleanup probe, normal
```

শুধু তখনই চিন্তা করুন, যদি `POST` ত্রুটি ফেরত দেয়।

---

**পূর্ববর্তী:** [০০ - পূর্বশর্ত](00-prerequisites.md) · **পরবর্তী:** [০২ - প্রজেক্টের কাঠামো তৈরি করুন →](02-scaffold-multi-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**অস্বীকৃতি**:
এই নথিটি AI অনুবাদ পরিষেবা [Co-op Translator](https://github.com/Azure/co-op-translator) ব্যবহার করে অনূদিত হয়েছে। যদিও আমরা শুদ্ধতার জন্য চেষ্টা করি, অনুগ্রহ করে মনে রাখবেন যে স্বয়ংক্রিয় অনুবাদে ত্রুটি বা অসঙ্গতি থাকতে পারে। মূল নথিটি তার স্বভাষায় কর্তৃত্বপূর্ণ উৎস হিসেবে বিবেচিত হওয়া উচিত। গুরুত্বপূর্ণ তথ্যের জন্য পেশাদার মানব অনুবাদ সুপারিশ করা হয়। এই অনুবাদের ব্যবহারে প্রয়োজনীয় ভুল বোঝাবুঝি বা ভুল ব্যাখ্যার জন্য আমরা দায়বদ্ধ নই।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->