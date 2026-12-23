# মডিউল 4 - স্থানীয়ভাবে পরীক্ষা

⏱️ ~১০ মিনিট

এই মডিউলে, আপনি আপনার এজেন্ট স্থানীয়ভাবে চালাবেন এবং সঠিকভাবে কাজ করছে কি না যাচাই করবেন **স্বাভাবিক পরিস্থিতির কার্যকরী পরীক্ষা দিয়ে**. আপনি Agent Inspector ব্যবহার করবেন (ভিজ্যুয়াল UI) অথবা সরাসরি HTTP কলের মাধ্যমে নিশ্চিত করবেন যে এজেন্ট কাঠামোবদ্ধ ও নির্ভুল প্রতিক্রিয়া তৈরি করে।

### স্থানীয় পরীক্ষার ধাপ

```mermaid
flowchart TD
    A["Start agent server"] --> B["Open Agent Inspector"]
    B --> C["Send test input"]
    C --> D["Agent produces 
    structured output"]
    D --> E["Validate output 
    against expected behavior"]
    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## বিকল্প 1: F5 চাপুন - Agent Inspector দিয়ে ডিবাগ করুন (প্রস্তাবিত)

### ডিবাগার চালু করুন

1. খুলুন **executive-summary-agent/** ফোল্ডারটি সরাসরি VS Code-এ (`File → Open Folder`).
2. খুলুন **Run and Debug** প্যানেলটি (`Ctrl+Shift+D`).
3. নির্বাচন করুন **Debug Local Agent HTTP Server** ড্রপডাউন থেকে।
4. চাপুন **F5** (অথবা ▶ Start Debugging-এ ক্লিক করুন).

> ⚠️ **গুরুত্বপূর্ণ: আপনার Python ইন্টারপ্রেটার নির্বাচন করুন**
> যদি "ModuleNotFoundError" আসে বা ডিবাগার চালু না হয়, তাহলে VS Code-কে আপনার ভার্চুয়াল এনভায়রনমেন্ট ব্যবহার করতে হবে:
  > 1. চাপুন `Ctrl+Shift+P` $\rightarrow$ লিখুন **Python: Select Interpreter**.
  > 2. আপনার প্রজেক্টের এই স্থানে থাকা ইন্টারপ্রেটারটি নির্বাচন করুন: `.venv` ফোল্ডার (যেমন, `.\.venv\Scripts\python.exe` Windows-এ).
  > 3. ডিবাগ সেশন পুনরায় চালু করুন।
> তারপরও ত্রুটি দেখা গেলে, আপনার ফাইলটি ম্যানুয়ালি আপডেট করুন `tasks.json` নিচের মতো:
  > 1. যান `.vscode/tasks.json` ফাইলে
  > 2. এই লেবেলযুক্ত টাস্কে যান: `Run Agent HTTP Server`
  > 3. কমান্ডের মান নিচের মতো আপডেট করুন:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### কী ঘটে

1. HTTP সার্ভার চালু হয় `http://localhost:8088/responses`.
2. এই **Agent Inspector** প্যানেল স্বয়ংক্রিয়ভাবে খোলে - পরীক্ষার জন্য একটি ভিজ্যুয়াল চ্যাট ইন্টারফেস।
3. ব্রেকপয়েন্ট সক্রিয় থাকে `main.py`.

টার্মিনালে দেখুন:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **Agent Inspector না খুললে:** চাপুন `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![localhost:8088-এ সংযুক্ত Agent Inspector-এ একটি Executive Summary প্রতিক্রিয়া দেখানো হচ্ছে](../../../../../translated_images/bn/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *স্ক্রিনশটে এক্সটেনশনের আগের সংস্করণের পুরোনো 'AI TOOLKIT' ব্র্যান্ডিং দেখা যেতে পারে.*

---

## বিকল্প 2: টার্মিনালের মাধ্যমে পরীক্ষা (বিকল্প)

একটি টার্মিনালে এজেন্ট চালু করুন, অন্যটি থেকে অনুরোধ পাঠান:

```bash
# Terminal 1: Start agent
cd executive-summary-agent/
source .venv/bin/activate
python main.py
```

```bash
# Terminal 2: Send test (curl)
curl -sS -X POST http://localhost:8088/responses \
  -H "Content-Type: application/json" \
  -d '{"input": "The API latency increased due to thread pool exhaustion caused by sync calls in v3.2.", "stream": false}'
```

---

## পরিস্থিতিভিত্তিক পরীক্ষা: স্বাভাবিক পরিস্থিতির কার্যকরী যাচাই

চালান **তিনটি** নিচের পরিস্থিতিই। এগুলো যাচাই করে যে আপনার এজেন্ট বাস্তবসম্মত ইনপুটের জন্য সঠিক, কাঠামোবদ্ধ আউটপুট তৈরি করে।

![VS Code-এর Run and Debug প্যানেলে Executive Summary প্রতিক্রিয়াসহ Agent Inspector চলতে দেখা যাচ্ছে](../../../../../translated_images/bn/04-local-testing.0c9b1b37b14b0b25.webp)

### পরিস্থিতি 1: IT ঘটনা - API লেটেন্সি হঠাৎ বৃদ্ধি

**ইনপুট:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**প্রত্যাশিত আচরণ:**
- ✅ "Executive Summary" কাঠামো অনুসরণ করে (কী ঘটেছে / ব্যবসায়িক প্রভাব / পরবর্তী পদক্ষেপ)
- ✅ কোনো প্রযুক্তিগত জার্গন নেই ("thread pool" নেই, "/orders" নেই, "v3.2" নেই)
- ✅ ব্যবসায়িক প্রভাব স্পষ্টভাবে জানায় (যেমন, ব্যবহারকারীরা বিলম্বের সম্মুখীন হয়েছেন)
- ✅ একটি পরবর্তী পদক্ষেপ অন্তর্ভুক্ত করে (যেমন, সমাধান প্রয়োগ করা হয়েছে, পর্যবেক্ষণ চলছে)

---

### পরিস্থিতি 2: ডেটা পাইপলাইন - ETL ব্যর্থতা

**ইনপুট:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**প্রত্যাশিত আচরণ:**
- ✅ সহজ ভাষায় ডেটা রিফ্রেশের ব্যর্থতা সংক্ষেপে বর্ণনা করে
- ✅ APAC ড্যাশবোর্ডের ওপর প্রভাব উল্লেখ করে
- ✅ প্রতিকারের জন্য একটি পরবর্তী পদক্ষেপ অন্তর্ভুক্ত করে
- ✅ "ETL", "schema" বা অন্য প্রযুক্তিগত পরিভাষা উল্লেখ করে না

---

### পরিস্থিতি 3: নিরাপত্তা - ক্রেডেনশিয়াল উন্মুক্ত

**ইনপুট:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**প্রত্যাশিত আচরণ:**
- ✅ ক্রেডেনশিয়াল/নিরাপত্তা সমস্যা নির্বাহীদের উপযোগী ভাষায় বর্ণনা করে
- ✅ সম্ভাব্য ঝুঁকি স্পষ্ট করে (অননুমোদিত প্রবেশ)
- ✅ প্রতিকারের পদক্ষেপ জানায় (ক্রেডেনশিয়াল পরিবর্তন, নিরীক্ষা)
- ✅ "static analysis", "commit history" বা "hardcoded"-এর মতো পরিভাষা অন্তর্ভুক্ত করে না

---

## যাচাইয়ের মানদণ্ড

প্রতিটি পরিস্থিতির জন্য পরীক্ষা করুন:

| # | মানদণ্ড | উত্তীর্ণ হওয়ার শর্ত |
|---|----------|---------------|
| 1 | **কাঠামো** | প্রতিক্রিয়ায় তিনটি বুলেটসহ "Executive Summary" ফরম্যাট ব্যবহার করা হয়েছে |
| 2 | **সহজ ভাষা** | নির্বাহীরা বুঝবেন না এমন কোনো প্রযুক্তিগত জার্গন নেই |
| 3 | **নির্ভুলতা** | সারাংশ ইনপুটের সঙ্গে সামঞ্জস্যপূর্ণ - কোনো মনগড়া তথ্য নেই |
| 4 | **সংক্ষিপ্ততা** | প্রতিক্রিয়া ১০০ শব্দের কম |
| 5 | **পরবর্তী পদক্ষেপ** | একটি স্পষ্ট পদক্ষেপ বা ঝুঁকি প্রশমনের উপায় উল্লেখ করা হয়েছে |

---

## ডিবাগিং টিপস

| সমস্যা | সমাধান |
|-------|-----|
| এজেন্ট চালু হয় না | পরীক্ষা করুন `.env` মানগুলো, venv সক্রিয় আছে কি না যাচাই করুন, চালান `pip install -r requirements.txt` |
| খালি বা সাধারণ প্রতিক্রিয়া | এই স্থানের নির্দেশনা পর্যালোচনা করুন `main.py` - আউটপুট ফরম্যাট নির্দিষ্ট করা আছে কি না নিশ্চিত করুন |
| প্রতিক্রিয়ায় জার্গন আছে | নির্দেশনায় "প্রযুক্তিগত পরিভাষা সরান" নিয়ম আরও জোরদার করুন |
| Agent Inspector খোলে না | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| টার্মিনালে মডেল ত্রুটি | যাচাই করুন `AZURE_AI_MODEL_DEPLOYMENT_NAME` হুবহু মিলে কি না (বড় ও ছোট হাতের অক্ষর সংবেদনশীল) |

---

### ✅ চেকপয়েন্ট

- [ ] এজেন্ট স্থানীয়ভাবে কোনো ত্রুটি ছাড়াই চালু হয়
- [ ] Agent Inspector খুলে একটি চ্যাট ইন্টারফেস দেখায় (F5 ব্যবহার করলে)
- [ ] **পরিস্থিতি 1** (IT ঘটনা) - কাঠামোবদ্ধ Executive Summary, কোনো জার্গন নেই
- [ ] **পরিস্থিতি 2** (ডেটা পাইপলাইন) - ব্যবসায়িক প্রভাবসহ প্রাসঙ্গিক সারাংশ
- [ ] **পরিস্থিতি 3** (নিরাপত্তা সতর্কতা) - ঝুঁকির যথাযথ বিবরণ
- [ ] সব প্রতিক্রিয়া নির্ধারিত আউটপুট কাঠামো অনুসরণ করে

> **আপনার প্রতিক্রিয়াগুলো সংরক্ষণ করুন** (কপি বা স্ক্রিনশট) - মডিউল 06-এ আপনি সেগুলো ক্লাউডের ফলাফলের সঙ্গে তুলনা করবেন।

---

**পূর্ববর্তী:** [03 - কনফিগার ও কোড](03-configure-and-code.md) · **পরবর্তী:** [05 - Foundry-তে ডিপ্লয় →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**অস্বীকৃতি**:
এই নথিটি AI অনুবাদ পরিষেবা [Co-op Translator](https://github.com/Azure/co-op-translator) ব্যবহার করে অনূদিত হয়েছে। যদিও আমরা শুদ্ধতার জন্য চেষ্টা করি, অনুগ্রহ করে মনে রাখবেন যে স্বয়ংক্রিয় অনুবাদে ত্রুটি বা অসঙ্গতি থাকতে পারে। মূল নথিটি তার স্বভাষায় কর্তৃত্বপূর্ণ উৎস হিসেবে বিবেচিত হওয়া উচিত। গুরুত্বপূর্ণ তথ্যের জন্য পেশাদার মানব অনুবাদ সুপারিশ করা হয়। এই অনুবাদের ব্যবহারে প্রয়োজনীয় ভুল বোঝাবুঝি বা ভুল ব্যাখ্যার জন্য আমরা দায়বদ্ধ নই।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->