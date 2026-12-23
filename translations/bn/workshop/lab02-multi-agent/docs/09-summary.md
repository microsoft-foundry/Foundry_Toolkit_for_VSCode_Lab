# মডিউল ৯ - সারসংক্ষেপ ও পরবর্তী পদক্ষেপ

⏱️ ~৫ মিনিট

**অভিনন্দন!** আপনি তৈরি, পরীক্ষা এবং (Path A-তে থাকলে) Microsoft Foundry এবং VS Code-এর Foundry Toolkit ব্যবহার করে একটি মাল্টি-এজেন্ট workflow ডিপ্লয় করেছেন।

---

## আপনি যা তৈরি করেছেন

এই **Resume → Job Fit Evaluator** - একটি মাল্টি-এজেন্ট হোস্টেড workflow যা:
- HTTP-এর মাধ্যমে একটি জীবনবৃত্তান্ত + চাকরির বিবরণ গ্রহণ করে (`POST /responses`)
- একটি ক্রমিক pipeline-এ চারটি বিশেষায়িত agent চালায় - প্রতিটি agent তার পরবর্তী agent-এর প্রয়োজনীয় ডেটা পাঠায়
- একটি উপযুক্ততার স্কোর ফেরত দেয় (০–১০০-এর মধ্যে, বিশদ বিভাজনসহ), দক্ষতা ও সার্টিফিকেশনের ঘাটতির তালিকা এবং প্রতিটি ঘাটতির জন্য প্রকৃত Microsoft Learn লিংকসহ ব্যক্তিগতকৃত শেখার রোডম্যাপ
- Microsoft Learn MCP সার্ভারকে কল করে (`https://learn.microsoft.com/api/mcp`) শনাক্ত করা প্রতিটি দক্ষতার ঘাটতির জন্য আনুষ্ঠানিক শেখার উপকরণ পেতে
- Microsoft Foundry Agent Service-এ একটি একক কন্টেইনারাইজড হোস্টেড agent হিসেবে চলে

---

## শেখা মূল ধারণাগুলো

| ধারণা | আপনি যা অনুশীলন করেছেন |
|---------|-------------------|
| **মাল্টি-এজেন্ট অর্কেস্ট্রেশন** | `WorkflowBuilder` এর সঙ্গে ক্রমিক pipeline `add_edge()` |
| **Agent-এর বিশেষায়ন** | চারটি নির্দিষ্ট কাজে মনোযোগী agent একটি সাধারণ-উদ্দেশ্যের agent-এর চেয়ে ভালো ফল দেয় |
| **Content Router প্যাটার্ন** | ResumeParser একই সঙ্গে router-এর কাজ করে - এটি JD-এর পাঠ্য একটি `[JOB DESCRIPTION PASS-THROUGH]` বিভাগে সংরক্ষণ করে, যাতে পরবর্তী agent-গুলো তা ব্যবহার করতে পারে (প্রয়োজনীয়, কারণ `context_mode="last_agent"` মানে কেবল `start_executor` কাঁচা ব্যবহারকারীর বার্তা দেখে) |
| **Content Relay প্যাটার্ন** | JD Agent সামনের দিকে পাঠায় `[PARSED RESUME PASS-THROUGH]` যাতে MatchingAgent উভয় প্রোফাইলই পায়; fan-in গ্রাফের কারণে হওয়া OR-সেম্যান্টিক্সের ডাবল-ট্রিগার এড়ায় |
| **MCP টুল ইন্টিগ্রেশন** | `@tool` + `streamable_http_client` একটি বাহ্যিক MCP সার্ভার কল করা |
| **হোস্টেড Agent-এর জীবনচক্র** | স্ক্যাফোল্ড → কনফিগার → স্থানীয়ভাবে পরীক্ষা → ডিপ্লয় → ক্লাউডে যাচাই |
| **`context_mode="last_agent"`** | প্রতিটি executor কেবল তার সরাসরি পূর্বসূরির আউটপুট দেখে |
| **Foundry Toolkit workflow** | স্ক্যাফোল্ড উইজার্ড, Agent Inspector, Workflow Visualizer, এক-ক্লিকে ডিপ্লয় |

---

## আপনি যা সম্পন্ন করেছেন

<details open>
<summary><strong>🅰️ Path A - Foundry সাবস্ক্রিপশন</strong></summary>

- [x] Lab 01-এর সেটআপ যাচাই করেছেন: project, model এবং RBAC এখনও সক্রিয়
- [x] Workflows টেমপ্লেট ব্যবহার করে একটি মাল্টি-এজেন্ট project স্ক্যাফোল্ড করেছেন
- [x] চারটি agent-এর নির্দেশনা সেট লিখেছেন (ResumeParser, JD Agent, MatchingAgent, GapAnalyzer)
- [x] Microsoft Learn MCP টুল ইন্টিগ্রেট করেছেন `streamable_http_client`
- [x] workflow গ্রাফ সংযুক্ত করেছেন `WorkflowBuilder` (content relay-সহ ক্রমিক pipeline)
- [x] ২টি smoke test দিয়ে স্থানীয়ভাবে পরীক্ষা করেছেন (Agent Inspector) - উপযুক্ততার স্কোর, ঘাটতির কার্ড এবং MCP URL
- [x] Foundry Agent Service-এ ডিপ্লয় করেছেন (কন্টেইনারাইজড, managed identity)
- [x] ক্লাউড playground-এ যাচাই করেছেন - স্থানীয় ফলাফলের সঙ্গে কাঠামোগত সামঞ্জস্য রয়েছে

</details>

<details open>
<summary><strong>🅱️ Path B - Foundry Local</strong></summary>

- [x] Lab 01-এর সেটআপ যাচাই করেছেন: Foundry Local একটি স্থানীয় model-সহ চলছে
- [x] Workflows টেমপ্লেট ব্যবহার করে একটি মাল্টি-এজেন্ট project স্ক্যাফোল্ড করেছেন
- [x] চারটি agent-এর নির্দেশনা সেট লিখেছেন এবং workflow গ্রাফ সংযুক্ত করেছেন
- [x] Microsoft Learn MCP টুল ইন্টিগ্রেট করেছেন
- [x] ২টি smoke test দিয়ে স্থানীয়ভাবে পরীক্ষা করেছেন
- [x] ক্লাউড রিসোর্সের প্রয়োজন ছাড়াই মাল্টি-এজেন্ট আচরণ যাচাই করেছেন

</details>

---

## পরবর্তী পদক্ষেপ

### শেখা চালিয়ে যান

| রিসোর্স | বিবরণ |
|----------|-------------|
| **[Agent Framework SDK রেফারেন্স](https://learn.microsoft.com/agent-framework/)** | এর API ডকুমেন্টেশন `agent-framework-foundry`, `WorkflowBuilder`, `AgentExecutor` |
| **[MCP টুল ক্যাটালগ](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)** | অন্য MCP সার্ভারের সঙ্গে agent সংযুক্ত করুন (Bing, GitHub, কাস্টম) |
| **[জ্ঞান যোগ করুন (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | নথি, vector store অথবা Bing অনুসন্ধানের মাধ্যমে agent-কে প্রাসঙ্গিক তথ্য দিন |
| **[Foundry Evaluations](https://learn.microsoft.com/azure/foundry/concepts/evaluation-overview)** | স্বয়ংক্রিয় evaluator দিয়ে বৃহৎ পরিসরে agent-এর গুণমান পরিমাপ করুন |
| **[Microsoft Foundry ডকুমেন্টেশন](https://learn.microsoft.com/azure/foundry/)** | সম্পূর্ণ প্ল্যাটফর্মের রেফারেন্স |
| **[Foundry Toolkit - নতুন কী আছে](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | এক্সটেনশনের রিলিজ নোট ও পরিবর্তন-তালিকা |

### এই workflow আরও সম্প্রসারণের ধারণা

- **৫ম একটি agent যোগ করুন** - একজন interview coach, যে ঘাটতির প্রতিবেদন অনুসারে সম্ভাব্য interview প্রশ্ন তৈরি করবে
- **একটি Bing grounding টুল যোগ করুন** - JD Agent-কে অনুরূপ চাকরির বিজ্ঞপ্তি খুঁজে requirements সমৃদ্ধ করতে দিন
- **একটি জীবনবৃত্তান্তের ডেটাবেসের সঙ্গে সংযোগ করুন** - একটি কাস্টমের মাধ্যমে ডেটাবেস থেকে প্রার্থীদের প্রোফাইল আনুন `@tool`
- **ভিন্ন model চেষ্টা করুন** - তুলনা করুন `gpt-4.1` বনাম `gpt-4.1-mini` আউটপুটের গুণমান ও লেটেন্সি
- **Foundry দিয়ে মূল্যায়ন করুন** - সোনালি ডেটাসেটের সঙ্গে উপযুক্ততার প্রতিবেদন মিলিয়ে স্কোর করতে Evaluations ফিচারটি ব্যবহার করুন

### Path B ব্যবহারকারীদের জন্য: ক্লাউড ডিপ্লয়মেন্টে আপগ্রেড করুন

ক্লাউডে ডিপ্লয় করার জন্য প্রস্তুত হলে:
1. একটি Azure সাবস্ক্রিপশন নিন ([azure.microsoft.com/বিনামূল্যে](https://azure.microsoft.com/free/))
2. সম্পন্ন করুন [Lab 01, Module 01](../../lab01-single-agent/docs/01-setup.md) (project তৈরি করুন, model ডিপ্লয় করুন, RBAC নির্ধারণ করুন)
3. আপনার `.env` Foundry project-এর endpoint এবং model deployment-এর নাম দিয়ে আপডেট করুন
4. এখান থেকে চালিয়ে যান [Module 06 - Foundry-তে ডিপ্লয়](06-deploy-to-foundry.md)

---

## রিসোর্স পরিষ্কার করুন (ঐচ্ছিক)

এই কর্মশালার সময় তৈরি Azure রিসোর্সগুলো সরাতে চাইলে:

### বিকল্প ১: resource group মুছে ফেলুন (সবকিছু সরিয়ে দেয়)

```powershell
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### বিকল্প ২: শুধু হোস্টেড agent মুছে ফেলুন

1. খুলুন [ai.azure.com](https://ai.azure.com) → আপনার project → **Build** → **Agents**.
2. খুঁজুন **PersonalCareerCopilot** → ক্লিক করুন **Delete**.

### বিকল্প ৩: model deployment মুছে ফেলুন

1. Foundry sidebar-এ, আপনার project প্রসারিত করুন → **Models**.
2. model deployment-এ ডান-ক্লিক করুন → **Delete**.

> **খরচের নোট:** হোস্টেড agent চালু থাকলেই কেবল খরচ হয়। Agent থামালে বা মুছে ফেললে চলমান কোনো চার্জ থাকে না। সংরক্ষিত ক্ষমতার জন্য model deployment-এ সামান্য চার্জ হতে পারে - কাজ শেষ হলে এটি মুছে ফেলুন।

---

**পূর্ববর্তী:** [০৮ - সমস্যা সমাধান](08-troubleshooting.md) · **হোম:** [Lab 02 README](../README.md) · [কর্মশালার হোম](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**অস্বীকৃতি**:
এই নথিটি AI অনুবাদ পরিষেবা [Co-op Translator](https://github.com/Azure/co-op-translator) ব্যবহার করে অনূদিত হয়েছে। যদিও আমরা শুদ্ধতার জন্য চেষ্টা করি, অনুগ্রহ করে মনে রাখবেন যে স্বয়ংক্রিয় অনুবাদে ত্রুটি বা অসঙ্গতি থাকতে পারে। মূল নথিটি তার স্বভাষায় কর্তৃত্বপূর্ণ উৎস হিসেবে বিবেচিত হওয়া উচিত। গুরুত্বপূর্ণ তথ্যের জন্য পেশাদার মানব অনুবাদ সুপারিশ করা হয়। এই অনুবাদের ব্যবহারে প্রয়োজনীয় ভুল বোঝাবুঝি বা ভুল ব্যাখ্যার জন্য আমরা দায়বদ্ধ নই।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->