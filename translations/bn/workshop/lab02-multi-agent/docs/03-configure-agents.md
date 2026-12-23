# মডিউল ৩ - নির্দেশাবলি কনফিগার করুন, পরিবেশ সেট আপ করুন ও নির্ভরতা ইনস্টল করুন

⏱️ ~১৫ মিনিট

এই মডিউলে, আপনি scaffold করা stub-টিকে রূপান্তর করবেন **আপনার** বহু-এজেন্ট কর্মপ্রবাহে—পরিবেশ ভেরিয়েবল সেট করে, এজেন্ট নির্দেশাবলি লিখে, MCP টুল যোগ করে, কর্মপ্রবাহের গ্রাফ সংযুক্ত করে এবং নির্ভরতা ইনস্টল করে।

> **রেফারেন্স:** সম্পূর্ণ কার্যকর কোডটি রয়েছে [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py)। নিজের কর্মপ্রবাহের গ্রাফ ও prompt blocks তৈরি করার সময় এটিকে রেফারেন্স হিসেবে ব্যবহার করুন।

---

## চারটি এজেন্ট কীভাবে একসঙ্গে কাজ করে

```mermaid
sequenceDiagram
    participant User
    participant Server as ResponsesHostServer
    participant RP as ResumeParser
    participant JD as JobDescriptionAgent
    participant MA as MatchingAgent
    participant GA as GapAnalyzer

    User->>Server: POST /responses
    Server->>RP: Forward input
    RP-->>JD: Parsed resume and JD relay
    JD-->>MA: JD requirements and resume relay
    MA-->>GA: Fit report and gaps
    GA->>GA: search_microsoft_learn_for_plan()
    GA-->>Server: Learning roadmap
    Server-->>User: Fit score + roadmap
```

---

## ধাপ ১: পরিবেশ ভেরিয়েবল কনফিগার করুন

1. খুলুন **`.env`** আপনার প্রজেক্টের root-এ থাকা ফাইলটি (যা scaffold wizard তৈরি করেছে).
2. Lab 01 থেকে পাওয়া আসল মান দিয়ে placeholder-গুলো প্রতিস্থাপন করুন।

<details open>
<summary><strong>🅰️ পথ A - Foundry সাবস্ক্রিপশন</strong></summary>

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

> **মানগুলো কোথায় পাবেন:** দেখুন [Lab 01, Module 1](../../lab01-single-agent/docs/01-setup.md#deploy-a-model--assign-rbac).

</details>

<details open>
<summary><strong>🅱️ পথ B - Foundry Local</strong></summary>

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> সমস্ত inference আপনার মেশিনেই চলে—কোনো ডেটা আপনার ডিভাইসের বাইরে যায় না। চালান `foundry model list` সঠিক model alias নিশ্চিত করতে। বাইরে যাওয়া একমাত্র অনুরোধটি হলো MCP tool-এ করা কল `https://learn.microsoft.com/api/mcp`.

> **মানগুলো কোথায় পাবেন:** দেখুন [Lab 01, Module 1 - স্থানীয় পথ](../../lab01-single-agent/docs/01-setup.md#step-2-set-up-based-on-your-access).

</details>

> **নিরাপত্তা:** কখনোই commit করবেন না `.env` version control-এ। এটি ইতিমধ্যেই থাকার কথা `.gitignore`.

---

## ধাপ ২: এজেন্ট নির্দেশাবলি লিখুন

নির্দেশাবলিতে প্রতিটি এজেন্টের ভূমিকা, আউটপুট ফরম্যাট ও নিয়ম নির্ধারণ করা হয়। খুলুন `main.py` এবং সংজ্ঞায়িত করুন (অথবা প্রতিস্থাপন করুন) চারটি নির্দেশনা ধ্রুবক—সম্পূর্ণ string-গুলো রয়েছে [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### 2.1 `RESUME_PARSER_INSTRUCTIONS`
রিজিউমকে একটি কাঠামোবদ্ধ প্রার্থী প্রোফাইলে পার্স করে **এবং** কাজের বিবরণটি হুবহু কপি করে `[JOB DESCRIPTION PASS-THROUGH]`। আউটপুটে উভয় লেবেলযুক্ত বিভাগ অবশ্যই থাকতে হবে।

> **পাস-থ্রু কেন?** এর ক্ষেত্রে `context_mode="last_agent"`ResumeParser হলো **একমাত্র** এজেন্ট, যে মূল ব্যবহারকারী বার্তাটি দেখতে পায়। এটি যদি JD-টি পরবর্তী ধাপে পাঠানোর জন্য কপি না করে, তাহলে পরবর্তী এজেন্টরা কখনোই সেটি দেখতে পাবে না।

### 2.2 `JOB_DESCRIPTION_INSTRUCTIONS`
পড়ে `[PARSED RESUME]` এবং `[JOB DESCRIPTION PASS-THROUGH]` ResumeParser-এর আউটপুট থেকে। আউটপুট দেয় `[JD REQUIREMENTS]` (কাঠামোবদ্ধ চাহিদা) এবং `[PARSED RESUME PASS-THROUGH]` (MatchingAgent-এর জন্য হুবহু কপি করা রিজিউম).

### 2.3 `MATCHING_AGENT_INSTRUCTIONS`
পড়ে `[JD REQUIREMENTS]` এবং `[PARSED RESUME PASS-THROUGH]`। স্কোরসহ উপযুক্ততার প্রতিবেদন তৈরি করে (0–100) যাতে থাকে হিসাবের বিশ্লেষণ, মিলে যাওয়া দক্ষতা, অনুপস্থিত দক্ষতা এবং অভিজ্ঞতার সামঞ্জস্য।

### 2.4 `GAP_ANALYZER_INSTRUCTIONS`
উপযুক্ততার প্রতিবেদন পড়ে। **প্রতিটি** অনুপস্থিত দক্ষতার জন্য, কল করে `search_microsoft_learn_for_plan` Microsoft Learn-এর রিসোর্স সংগ্রহ করতে। প্রতিটি দক্ষতার জন্য একটি বিস্তারিত gap card এবং সপ্তাহভিত্তিক শেখার রোডম্যাপ তৈরি করে।

---

## ধাপ ৩: MCP টুল যোগ করুন

GapAnalyzer কল করে [Microsoft Learn MCP server-কে](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol) প্রতিটি দক্ষতার ঘাটতির জন্য বাস্তব শেখার রিসোর্স সংগ্রহ করতে। সম্পূর্ণ `search_microsoft_learn_for_plan` ফাংশনটি রয়েছে [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

এজেন্ট তৈরি করার সময় GapAnalyzer-এ টুলটি নিবন্ধন করুন:

```python
gap_analyzer = Agent(
    client=client,
    instructions=GAP_ANALYZER_INSTRUCTIONS,
    name="GapAnalyzer",
    tools=[search_microsoft_learn_for_plan],
)
```

> দেখুন [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) সম্পূর্ণ `WorkflowBuilder` গ্রাফটি, যেখানে রয়েছে `FoundryChatClient`, `AgentExecutor`এবং সব `add_edge()` কল।

---

## ধাপ ৪: ভার্চুয়াল পরিবেশ তৈরি ও নির্ভরতা ইনস্টল করুন

> ⚠️ **এই ধাপটি এড়িয়ে যাবেন না.** নির্ভরতা ইনস্টল না থাকলে, F5 দিয়ে debugging ব্যর্থ হবে।

### ৪.১ ভার্চুয়াল পরিবেশ তৈরি করুন

```powershell
python -m venv .venv
```

### ৪.২ এটি সক্রিয় করুন

| অপারেটিং সিস্টেম | কমান্ড |
|----|---------|
| **Windows (PowerShell)** | `.\.venv\Scripts\Activate.ps1` |
| **Windows (CMD)** | `.venv\Scripts\activate.bat` |
| **macOS / Linux** | `source .venv/bin/activate` |

আপনার টার্মিনাল prompt-এ `(.venv)` দেখতে পাবেন।

### ৪.৩ নির্ভরতা ইনস্টল করুন

```powershell
pip install -r requirements.txt
```

### ৪.৪ যাচাই করুন

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

প্রত্যাশিত: `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, এবং `debugpy` তালিকাভুক্ত থাকবে।

---

## ধাপ ৫: প্রমাণীকরণ যাচাই করুন

<details open>
<summary><strong>🅰️ পথ A - Azure credential</strong></summary>

```powershell
az account show --query "{name:name, id:id}" --output table
```

এটি ব্যর্থ হলে, চালান [`az login`](https://learn.microsoft.com/cli/azure/authenticate-azure-cli-interactively).

চারটি এজেন্টই একই `FoundryChatClient` এবং একটি `DefaultAzureCredential`ব্যবহার করে। একটির জন্য প্রমাণীকরণ কাজ করলে, সবগুলোর জন্যই কাজ করে।

</details>

<details open>
<summary><strong>🅱️ পথ B - Foundry Local</strong></summary>

স্থানীয় পরীক্ষার জন্য প্রমাণীকরণের প্রয়োজন নেই।

</details>

---

### ✅ যাচাই-ধাপ

> অগ্রসর হবেন **না** মডিউল ০৪-এ, যতক্ষণ না: **(1)** `(.venv)` আপনার prompt-এ দেখা যাচ্ছে এবং **(2)** `pip install -r requirements.txt` সফলভাবে সম্পন্ন হয়েছে।

- [ ] `.env` বৈধ endpoint এবং model deployment name আছে (placeholder নয়)
- [ ] এখানে চারটি এজেন্টের নির্দেশনা ধ্রুবকই সংজ্ঞায়িত করা হয়েছে `main.py` (ResumeParser, JD Agent, MatchingAgent, GapAnalyzer)
- [ ] `search_microsoft_learn_for_plan` MCP tool সংজ্ঞায়িত এবং GapAnalyzer-এ নিবন্ধিত
- [ ] `FoundryChatClient` + 4 `Agent` + 4 `AgentExecutor` অবজেক্ট তৈরি করা হয়েছে `main()`
- [ ] `WorkflowBuilder` সব ৩টি নিয়ে সঠিক ক্রমিক গ্রাফ তৈরি করে `add_edge()` কল
- [ ] ভার্চুয়াল পরিবেশ তৈরি ও সক্রিয় করা হয়েছে (`(.venv)` prompt-এ দেখা যাচ্ছে)
- [ ] `pip install -r requirements.txt` কোনো ত্রুটি ছাড়াই সম্পন্ন হয়েছে
- [ ] **পথ A:** `az account show` সফল হয়, অথবা VS Code Accounts আইকনে সাইন-ইন করা অ্যাকাউন্ট দেখা যায়

---

**পূর্ববর্তী:** [০২ - বহু-এজেন্ট প্রজেক্টের কাঠামো তৈরি করুন](02-scaffold-multi-agent.md) · **পরবর্তী:** [০৪ - অর্কেস্ট্রেশন প্যাটার্ন →](04-orchestration-patterns.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**অস্বীকৃতি**:
এই নথিটি AI অনুবাদ পরিষেবা [Co-op Translator](https://github.com/Azure/co-op-translator) ব্যবহার করে অনূদিত হয়েছে। যদিও আমরা শুদ্ধতার জন্য চেষ্টা করি, অনুগ্রহ করে মনে রাখবেন যে স্বয়ংক্রিয় অনুবাদে ত্রুটি বা অসঙ্গতি থাকতে পারে। মূল নথিটি তার স্বভাষায় কর্তৃত্বপূর্ণ উৎস হিসেবে বিবেচিত হওয়া উচিত। গুরুত্বপূর্ণ তথ্যের জন্য পেশাদার মানব অনুবাদ সুপারিশ করা হয়। এই অনুবাদের ব্যবহারে প্রয়োজনীয় ভুল বোঝাবুঝি বা ভুল ব্যাখ্যার জন্য আমরা দায়বদ্ধ নই।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->