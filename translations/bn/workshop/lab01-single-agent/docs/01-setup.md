# সেটআপ: এক্সটেনশন, প্রজেক্ট ও মডেল

⏱️ ~১৫ মিনিট

এই মডিউলে আপনি Foundry Toolkit এক্সটেনশন ইনস্টল ও যাচাই করবেন, তৈরি করবেন (অথবা সংযোগ করবেন) একটি Foundry প্রজেক্টের সঙ্গে, এবং আপনার এজেন্ট যে মডেলটি ব্যবহার করবে তা স্থাপন করবেন।

## ধাপ ১: Foundry Toolkit ইনস্টল করুন

**VS Code-এর জন্য Foundry Toolkit** এই কর্মশালার প্রধান এক্সটেনশন। এটি প্রজেক্ট তৈরি, মডেল স্থাপন, এজেন্টের কাঠামো তৈরি, স্থানীয় পরীক্ষা (Agent Inspector), এবং ক্লাউডে স্থাপনের সুবিধা দেয়—সবই VS Code থেকে।

1. VS Code খুলুন, তারপর চাপুন `Ctrl+Shift+X` খোলার জন্য **Extensions** প্যানেল।
2. অনুসন্ধান করুন **Foundry Toolkit**.
3. ইনস্টল করুন **VS Code-এর জন্য Foundry Toolkit** (প্রকাশক: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. ইনস্টল করার পর, **Foundry Toolkit** আইকনটি Activity Bar-এ দেখা যাবে (বাম পাশের সাইডবারে).

> *দ্রষ্টব্য: এক্সটেনশনের পুরোনো সংস্করণে Activity Bar-এ "AI TOOLKIT" দেখা যেতে পারে। কার্যকারিতা একই.*

![VS Code-এর Activity Bar-এ নির্বাচিত Foundry Toolkit আইকন, যেখানে সাইডবারে My Resources দেখা যাচ্ছে (প্রজেক্ট, যেখানে Models, Agents, Tools, Knowledge এবং Evaluations রয়েছে) এবং Developer Tools](../../../../../translated_images/bn/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## ধাপ ২: আপনার অ্যাক্সেস অনুযায়ী সেটআপ করুন

> **আপনার পথ বেছে নিন:** নিচে আপনার সেটআপের সঙ্গে মেলে এমন বিভাগটি প্রসারিত করুন। আপনাকে কেবল সম্পন্ন করতে হবে **একটি** পথ।

<details>
<summary><strong>🅰️ পথ A — Azure ক্লাউড (Azure সাবস্ক্রিপশন প্রয়োজন)</strong></summary>

### Azure CLI

1. ইনস্টল করুন [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. যাচাই করুন: `az --version` (2.80.0+ প্রত্যাশিত).
3. সাইন ইন করুন: `az login`

### প্রমাণীকরণের বিকল্প

এটি [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) ব্যবহার করে [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) যা ক্রমানুসারে একাধিক প্রমাণীকরণ পদ্ধতি চেষ্টা করে। আপনার পরিবেশের সঙ্গে মানানসইটি বেছে নিন:

#### বিকল্প ১: VS Code অ্যাকাউন্ট (কর্মশালার জন্য সুপারিশকৃত)
1. ক্লিক করুন **Accounts** আইকনে (ব্যক্তির অবয়ব) VS Code-এর নিচের-বাম কোণে।
2. নির্বাচন করুন **Microsoft Foundry ব্যবহার করতে সাইন ইন করুন** (অথবা **Azure দিয়ে সাইন ইন করুন**).
3. একটি ব্রাউজার খুলবে—আপনার সাবস্ক্রিপশনে অ্যাক্সেস আছে এমন Azure অ্যাকাউন্ট দিয়ে সাইন ইন করুন।
4. VS Code-এ ফিরে আসুন। নিচের-বাম কোণে আপনার অ্যাকাউন্টের নাম দেখা উচিত।

#### বিকল্প ২: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### বিকল্প ৩: সার্ভিস প্রিন্সিপাল (এন্টারপ্রাইজ/CI)
সীমাবদ্ধ পরিবেশ বা CI/CD পাইপলাইনের জন্য, আপনার `.env` ফাইলে এই পরিবেশ ভেরিয়েবলগুলো সেট করুন:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **কীভাবে `DefaultAzureCredential` কাজ করে:** এটি প্রথমে পরিবেশ ভেরিয়েবল, তারপর ম্যানেজড আইডেন্টিটি, এরপর VS Code সাইন-ইন, তারপর Azure CLI চেষ্টা করে—এবং যেটি প্রথমে সফল হয় সেটিই ব্যবহার করে। দেখুন [ক্রেডেনশিয়াল চেইন ডকুমেন্টেশন](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. ইনস্টল করুন: `winget install microsoft.azd` (Windows) অথবা দেখুন [ইনস্টলেশন নির্দেশিকা](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. যাচাই করুন: `azd version`
3. সাইন ইন করুন: `azd auth login`

### Docker Desktop (ঐচ্ছিক)

Docker শুধু তখনই প্রয়োজন, যদি আপনি স্থানীয়ভাবে কনটেইনার তৈরি করতে চান। স্থাপনের সময় Foundry এক্সটেনশন স্বয়ংক্রিয়ভাবে বিল্ড পরিচালনা করে।

1. ইনস্টল করুন [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. যাচাই করুন: `docker info`

### Azure সাবস্ক্রিপশন ও RBAC

1. এখানে সাইন ইন করুন [portal.azure.com](https://portal.azure.com).
2. এখানে যান **Subscriptions** এবং নিশ্চিত করুন অন্তত একটি **Active**.
3. আপনার **Subscription ID** লিখে রাখুন—মডিউল 01-এ এটি লাগবে।

![Azure Portal-এর Subscriptions প্যানেলে Subscription ID-সহ একটি সক্রিয় সাবস্ক্রিপশন দেখা যাচ্ছে](../../../../../translated_images/bn/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC পরিস্থিতির সারণি

[হোস্টেড এজেন্ট](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) স্থাপনের জন্য প্রয়োজন **ডেটা অ্যাকশন** সাধারণ Azure `Owner` এবং `Contributor` রোলগুলোতে থাকা **নেই** অনুমতি। কোন রোলগুলো প্রয়োজন তা নির্ধারণ করতে নিচের সারণি ব্যবহার করুন:

| পরিস্থিতি | প্রয়োজনীয় রোল | কোথায় বরাদ্দ করবেন |
|----------|---------------|----------------------|
| নতুন Foundry প্রজেক্ট তৈরি | **Azure AI Owner** Foundry রিসোর্সে | Azure Portal-এর Foundry রিসোর্স |
| বিদ্যমান প্রজেক্টে স্থাপন (নতুন রিসোর্স) | **Azure AI Owner** + **Contributor** সাবস্ক্রিপশনে | সাবস্ক্রিপশন + Foundry রিসোর্স |
| সম্পূর্ণ কনফিগার করা প্রজেক্টে স্থাপন | **Reader** অ্যাকাউন্টে + **Azure AI User** প্রজেক্টে | Azure Portal-এ অ্যাকাউন্ট + প্রজেক্ট |
| শুধু স্থানীয় পরীক্ষা (স্থাপন নয়) | **Azure AI User** প্রজেক্টে | Azure Portal-এ প্রজেক্ট |

> **মূল কথা:** Azure `Owner` এবং `Contributor` রোলগুলো শুধু *ম্যানেজমেন্ট* অনুমতি দেয় (ARM অপারেশন)এর জন্য। আপনার প্রয়োজন [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (অথবা তার উচ্চতর রোল) এর *ডেটা অ্যাকশনের জন্য* যেমন `agents/write` যা এজেন্ট তৈরি ও স্থাপনের জন্য প্রয়োজন।

## Foundry প্রজেক্টে সংযোগ করুন বা তৈরি করুন

![VS Code Command Palette-এ Foundry Toolkit কমান্ডগুলো](../../../../../translated_images/bn/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. চাপুন `Ctrl+Shift+P` → টাইপ করুন **Foundry Toolkit: Create Project** → এটি নির্বাচন করুন।
2. আপনার **Azure সাবস্ক্রিপশন** ড্রপডাউন থেকে নির্বাচন করুন।
3. একটি নির্বাচন করুন বা তৈরি করুন **রিসোর্স গ্রুপ** (যেমন, `rg-hosted-agents-workshop`).
4. একটি নির্বাচন করুন **অঞ্চল** যেখানে হোস্টেড এজেন্ট সমর্থিত: `East US`, `West US 2`, অথবা `Sweden Central`. দেখুন [অঞ্চলভিত্তিক প্রাপ্যতা](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. একটি প্রজেক্টের নাম লিখুন (যেমন, `workshop-agents`).
6. প্রভিশনিংয়ের জন্য ২–৫ মিনিট অপেক্ষা করুন। VS Code-এ অগ্রগতির বিজ্ঞপ্তি দেখা যাবে।
7. সম্পন্ন হলে, আপনার প্রজেক্টটি দেখা যাবে **Foundry Toolkit** সাইডবারের **My Resources-এর অধীনে**.

![Foundry Toolkit সাইডবারে My Resources-এর অধীনে প্রজেক্ট এবং তার Models ও Agents নোড দেখা যাচ্ছে](../../../../../translated_images/bn/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## একটি মডেল স্থাপন করুন ও RBAC বরাদ্দ করুন

আপনার হোস্টেড এজেন্টের উত্তর তৈরি করতে একটি AI মডেল প্রয়োজন।

#### মডেল নির্বাচনের সারণি
আপনার প্রয়োজন অনুযায়ী আপনি বিভিন্ন স্তরের মডেল বেছে নিতে পারেন:

| মডেল | সবচেয়ে উপযোগী | খরচ | মন্তব্য |
|-------|----------|------|-------|
| `gpt-4.1` | উচ্চমানের, সূক্ষ্মভাবে বিবেচিত উত্তর | বেশি | সেরা ফলাফল, চূড়ান্ত পরীক্ষার জন্য সুপারিশকৃত |
| `gpt-4.1-mini/gpt-5-mini` | দ্রুত পুনরাবৃত্তি, কম খরচ | কম | কর্মশালার উন্নয়ন ও দ্রুত পরীক্ষার জন্য ভালো |
| `gpt-4.1-nano` | হালকা কাজ | সর্বনিম্ন | সবচেয়ে সাশ্রয়ী, তবে উত্তর তুলনামূলক সরল |

1. চাপুন `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (অথবা সাইডবারে ক্লিক করুন **Model Catalog** এর অধীনে **Developer Tools** → **আবিষ্কার করুন**).
2. অনুসন্ধান করুন **gpt-4.1** ক্যাটালগে।
3. খুঁজুন **OpenAI GPT-4.1-mini** (অথবা `gpt-5-mini` উন্নত মানের জন্য) এবং ক্লিক করুন **Deploy**.

![Model Catalog-এ Microsoft Foundry-তে স্থাপনের জন্য gpt-4.1 মডেলগুলো উপলভ্য দেখা যাচ্ছে](../../../../../translated_images/bn/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. স্থাপনের কনফিগারেশনে:
   - **স্থাপনার নাম:** ডিফল্ট নামটি রাখুন অথবা নিজের পছন্দের নাম লিখুন। **এই নামটি মনে রাখুন.**
   - **টার্গেট:** নির্বাচন করুন **Foundry Toolkit-এ স্থাপন করুন** → আপনার প্রজেক্ট বেছে নিন।
5. ক্লিক করুন **Deploy** এবং ১–৩ মিনিট অপেক্ষা করুন।

> **সুপারিশ:** ব্যবহার করুন `gpt-4.1-mini/gpt-5-mini` কর্মশালার জন্য—দ্রুত, সাশ্রয়ী, এবং ভালো ফল দেয়।

### আপনার মানগুলো লিখে রাখুন

স্থাপনের পরে এই দুটি মান লিখে রাখুন (মডিউল 03-এ এগুলো লাগবে):

| মান | কোথায় পাবেন |
|-------|-----------------|
| **প্রজেক্ট এন্ডপয়েন্ট** | সাইডবারে আপনার প্রজেক্টে ক্লিক করুন → বিস্তারিত দৃশ্যে URL দেখা যাবে (যেমন, `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **মডেল স্থাপনার নাম** | প্রজেক্ট প্রসারিত করুন → **Models** → স্থাপিত মডেলের পাশের নামটি (যেমন, `gpt-4.1-mini/gpt-5-mini`) |

### RBAC রোল বরাদ্দ করুন

> ⚠️ **এই ধাপটিই সবচেয়ে বেশি বাদ পড়ে.** সঠিক রোল না থাকলে, মডিউল 05-এ স্থাপন ব্যর্থ হবে।

#### আমার কোন রোলটি প্রয়োজন?
আপনার পরিস্থিতির ওপর নির্ভর করে, নিম্নলিখিত রোলগুলোর সমন্বয় প্রয়োজন:

| পরিস্থিতি | প্রয়োজনীয় রোল | কোথায় বরাদ্দ করবেন |
|----------|---------------|----------------------|
| নতুন Foundry প্রজেক্ট তৈরি | **Azure AI Owner** Foundry রিসোর্সে | Azure Portal-এর Foundry রিসোর্স |
| বিদ্যমান প্রজেক্টে স্থাপন (নতুন রিসোর্স) | **Azure AI Owner** + **Contributor** সাবস্ক্রিপশনে | সাবস্ক্রিপশন + Foundry রিসোর্স |
| সম্পূর্ণ কনফিগার করা প্রজেক্টে স্থাপন | **Reader** অ্যাকাউন্টে + **Azure AI User** প্রজেক্টে | Azure Portal-এ অ্যাকাউন্ট + প্রজেক্ট |

**মূল কথা:** Azure `Owner` এবং `Contributor` রোলগুলো শুধু *ম্যানেজমেন্ট* অনুমতি দেয়। আপনার প্রয়োজন **Azure AI User** (অথবা তার উচ্চতর রোল) এর *ডেটা অ্যাকশনের জন্য* যেমন `agents/write` এজেন্ট তৈরি ও স্থাপনের জন্য প্রয়োজনীয়।

1. খুলুন [portal.azure.com](https://portal.azure.com).
2. আপনার **Foundry প্রজেক্টের** নাম অনুসন্ধান করুন → ফলাফলে এই ধরনের আইটেমে ক্লিক করুন **"Foundry Toolkit project"** (মূল অ্যাকাউন্টটি নয়).
3. ক্লিক করুন **Access control (IAM)** বাম পাশের নেভিগেশনে।
4. ক্লিক করুন **+ Add** → **Add role assignment**.
5. **Role ট্যাব:** অনুসন্ধান করুন **Azure AI User**, এটি নির্বাচন করুন, ক্লিক করুন **Next**.
6. **Members ট্যাব:** নির্বাচন করুন **User, group, or service principal** → ক্লিক করুন **+ Select members** → নিজেকে খুঁজে নির্বাচন করুন → ক্লিক করুন **Select**.
7. ক্লিক করুন **Review + assign** → **Review + assign** আবার।
8. **১–২ মিনিট অপেক্ষা করুন** পরিবর্তন কার্যকর হওয়ার জন্য।

> **এই রোলটি কেন?** Azure `Owner`/`Contributor` শুধু ম্যানেজমেন্ট অনুমতি দেয়। **Azure AI User** রোলটি দেয় `agents/write` এজেন্ট তৈরি ও স্থাপনের জন্য প্রয়োজনীয় ডেটা অ্যাকশন। দেখুন [Foundry RBAC ডকুমেন্টেশন](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure Portal-এর Access Control IAM পৃষ্ঠায় Azure AI User রোল বরাদ্দ দেখা যাচ্ছে](../../../../../translated_images/bn/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ পথ B — স্থানীয় / বিনামূল্যের স্তর (Azure সাবস্ক্রিপশন লাগবে না)</strong></summary>

### Foundry Local

Foundry Local-এ আপনি নিজের মেশিনে AI মডেল চালাতে পারেন—ক্লাউড অ্যাকাউন্টের প্রয়োজন নেই। নিচের ধাপগুলো অনুসরণ করে Model Catalog-এর মাধ্যমে Foundry Toolkit-এ Foundry Local-এর মডেল ব্যবহার করতে পারবেন:

1. Foundry Toolkit এক্সটেনশনে যান।
2. Foundry Toolkit নেভিগেশনে যান **Developer Tools** > এবং নির্বাচন করুন **Model Catalog**
3. নতুন উইন্ডোতে নির্বাচন করুন **local** নেভিগেশন বার থেকে। 
4. নিচে স্ক্রল করে যান **Phi 4 Mini,** এবং ক্লিক করুন **add button** একটি পপ-আপে জানানো হবে যে মডেলটি ডাউনলোড হচ্ছে।
5. মডেলটি ডাউনলোড হয়ে গেলে, আপনি পরবর্তী ধাপে যেতে পারবেন।

</details>

### ✅ যাচাই


- [ ] `Ctrl+Shift+P` → "Foundry Toolkit"-এ উপলভ্য কমান্ডগুলো দেখা যাচ্ছে
- [ ] Foundry Toolkit এক্সটেনশন ইনস্টল করা হয়েছে এবং সাইডবার ত্রুটি ছাড়াই লোড হচ্ছে
- [ ] VS Code খুলছে এবং সঠিকভাবে চলছে
- [ ] `python --version` 3.12+ দেখাচ্ছে
- [ ] VS Code Activity Bar-এ Foundry Toolkit আইকন দেখা যাচ্ছে
- [ ] **পথ A:** `az login` সফল হয়েছে, সাবস্ক্রিপশন Active
- [ ] **পথ B:** Foundry Local চলছে (`foundry local status`)
- [ ] **পথ A:** সাইডবারে Foundry প্রজেক্ট দেখা যাচ্ছে, মডেল স্থাপন করা হয়েছে, Azure AI User রোল বরাদ্দ হয়েছে
- [ ] **পথ B:** একটি মডেলসহ Foundry Local চলছে
- [ ] আপনি লিখে রেখেছেন **এন্ডপয়েন্ট** এবং **মডেল স্থাপনার নাম**



**পূর্ববর্তী:** [00 - পূর্বশর্ত](00-prerequisites.md) · **পরবর্তী:** [02 - হোস্টেড এজেন্ট তৈরি করুন →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**অস্বীকৃতি**:
এই নথিটি AI অনুবাদ পরিষেবা [Co-op Translator](https://github.com/Azure/co-op-translator) ব্যবহার করে অনূদিত হয়েছে। যদিও আমরা শুদ্ধতার জন্য চেষ্টা করি, অনুগ্রহ করে মনে রাখবেন যে স্বয়ংক্রিয় অনুবাদে ত্রুটি বা অসঙ্গতি থাকতে পারে। মূল নথিটি তার স্বভাষায় কর্তৃত্বপূর্ণ উৎস হিসেবে বিবেচিত হওয়া উচিত। গুরুত্বপূর্ণ তথ্যের জন্য পেশাদার মানব অনুবাদ সুপারিশ করা হয়। এই অনুবাদের ব্যবহারে প্রয়োজনীয় ভুল বোঝাবুঝি বা ভুল ব্যাখ্যার জন্য আমরা দায়বদ্ধ নই।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->