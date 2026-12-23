# ម៉ូឌុល 5 - សាកល្បងក្នុងមូលដ្ឋាន

⏱️ ~15 នាទី

ក្នុងម៉ូឌុលនេះ អ្នកនឹងដំណើរការលំហូរការងារពហុភ្នាក់ងារក្នុងមូលដ្ឋាន សាកល្បងវាជាមួយ Agent Inspector ហើយផ្ទៀងផ្ទាត់ថាភ្នាក់ងារទាំងបួន និងឧបករណ៍ MCP ដំណើរការបានត្រឹមត្រូវ មុនពេលដាក់ឱ្យប្រើប្រាស់។

---

## ជំហានទី 1៖ ចាប់ផ្តើមម៉ាស៊ីនមេភ្នាក់ងារ

### ជម្រើស A៖ ប្រើកិច្ចការ VS Code (ណែនាំ)

1. បើក `workshop/lab02-multi-agent/PersonalCareerCopilot/` ជាថត VS Code របស់អ្នក។
2. ចុច `Ctrl+Shift+P` → វាយ **Tasks: Run Task** → ជ្រើសរើស **Run Agent HTTP Server**.
3. កិច្ចការនេះចាប់ផ្តើមម៉ាស៊ីនមេដោយភ្ជាប់ debugpy នៅច្រក `5679` និងភ្នាក់ងារនៅច្រក `8088`.
4. រង់ចាំរហូតដល់លទ្ធផលបង្ហាញសារចាប់ផ្តើម បន្ទាប់មកមានសាររួចរាល់របស់ម៉ាស៊ីនមេផ្ទាល់ (មានបន្ទាត់កំណត់ហេតុផ្សេងទៀតបង្ហាញនៅចន្លោះនោះ):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### ជម្រើស B៖ ប្រើ F5 (របៀបបំបាត់កំហុស)

1. ចុច `F5` → ជ្រើសរើស **Debug Local Agent HTTP Server**.
2. ម៉ាស៊ីនមេចាប់ផ្តើមដោយមានការគាំទ្រពេញលេញសម្រាប់ breakpoint ដែលមានប្រយោជន៍សម្រាប់ពិនិត្យការឆ្លើយតប MCP ឬលទ្ធផលភ្នាក់ងារ។

---

## ជំហានទី 2៖ បើក Agent Inspector

1. ចុច `Ctrl+Shift+P` → វាយ **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector បើកជាបន្ទះ VS Code ដែលបានភ្ជាប់ទៅ `http://localhost:8088`.
3. អ្នកគួរតែឃើញចំណុចប្រទាក់ភ្នាក់ងារដែលរួចរាល់សម្រាប់ទទួលសារ។

![Agent Inspector បើកហើយ និងរួចរាល់ - Playground បង្ហាញសារស្វាគមន៍](../../../../../translated_images/km/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **ប្រសិនបើ Agent Inspector មិនបើក:** ត្រូវប្រាកដថាម៉ាស៊ីនមេបានចាប់ផ្តើមរួចរាល់ទាំងស្រុង (អ្នកឃើញ `Running on http://0.0.0.0:8088` កំណត់ហេតុ). ប្រសិនបើច្រក 5679 កំពុងប្រើប្រាស់ សូមមើល [ម៉ូឌុល 8 - ការដោះស្រាយបញ្ហា](08-troubleshooting.md).

---

## ជំហានទី 2b៖ (ស្រេចចិត្ត) បើក Workflow Visualizer

Foundry Toolkit មាន **Workflow Visualizer** ដែលបង្ហាញពីរបៀបដែលភ្នាក់ងារធ្វើអន្តរកម្មគ្នា នៅពេលក្រាហ្វដំណើរការ។ វាមានប្រយោជន៍ជាពិសេសសម្រាប់បំបាត់កំហុសលំហូរការងារពហុភ្នាក់ងារ។

1. ចុច `Ctrl+Shift+P` → វាយ **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. ផ្ទាំង VS Code ថ្មីនឹងបើក ដោយបង្ហាញក្រាហ្វប្រតិបត្តិការផ្ទាល់។
3. នៅពេលអ្នកផ្ញើសារក្នុង Agent Inspector ឧបករណ៍បង្ហាញរូបភាពនឹងធ្វើបច្ចុប្បន្នភាពដោយស្វ័យប្រវត្តិ - ថ្នាំងពណ៌បៃតងបង្ហាញពីភ្នាក់ងារដែលបានបញ្ចប់ ហើយគែមដែលមានចលនាបង្ហាញពីទិន្នន័យដែលកំពុងហូរឆ្លងកាត់។

> **ជម្លោះច្រក:** ប្រសិនបើច្រករបស់ឧបករណ៍បង្ហាញរូបភាពកំពុងត្រូវបានប្រើ សូមប្តូរវានៅក្នុងការកំណត់ VS Code → **ផ្នែកបន្ថែម** → **ការកំណត់រចនាសម្ព័ន្ធ Microsoft Foundry** → **Hosted Agents: Visualizer Port**.

---

## ជំហានទី 3៖ ដំណើរការការធ្វើតេស្ត smoke

ដំណើរការការធ្វើតេស្តទាំងពីរនេះតាមលំដាប់។ ការធ្វើតេស្តនីមួយៗសាកល្បងផ្នែកកាន់តែច្រើននៃលំហូរការងារ។

### ការធ្វើតេស្តទី 1៖ ប្រវត្តិរូបសង្ខេបមូលដ្ឋាន + សេចក្តីពិពណ៌នាការងារ

បិទភ្ជាប់អត្ថបទខាងក្រោមទៅក្នុង Agent Inspector៖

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

**រចនាសម្ព័ន្ធលទ្ធផលដែលរំពឹងទុក:**

ការឆ្លើយតបគួរតែមានលទ្ធផលពីភ្នាក់ងារទាំងបួន តាមលំដាប់៖

1. **លទ្ធផលរបស់ Resume Parser** - ផ្នែកដែលមានស្លាកពីរ៖ `[PARSED RESUME]` (ប្រវត្តិរូបបេក្ខជនដែលមានជំនាញចាត់ជាក្រុម) និង `[JOB DESCRIPTION PASS-THROUGH]` (អត្ថបទ JD ដូចដើម ដែលបញ្ជូនទៅ JD Agent)
2. **លទ្ធផលរបស់ JD Agent** - តម្រូវការដែលមានរចនាសម្ព័ន្ធ ដោយបែងចែកជំនាញដែលត្រូវការ និងជំនាញដែលចូលចិត្តឱ្យដាច់ពីគ្នា
3. **លទ្ធផលរបស់ Matching Agent** - ពិន្ទុភាពសមស្រប (0-100) រួមទាំងការបែងចែកពិន្ទុ ជំនាញដែលត្រូវគ្នា ជំនាញដែលខ្វះ និងចន្លោះជំនាញ
4. **លទ្ធផលរបស់ Gap Analyzer** - កាតចន្លោះជំនាញនីមួយៗសម្រាប់ជំនាញដែលខ្វះនីមួយៗ ដោយមាន URL របស់ Microsoft Learn

![Agent Inspector បង្ហាញការឆ្លើយតបពេញលេញ ជាមួយពិន្ទុភាពសមស្រប កាតចន្លោះជំនាញ និង URL របស់ Microsoft Learn](../../../../../translated_images/km/05-inspector-test1-complete-response.8c63a52995899333.webp)

![ផ្ទាំងឆ្លើយតប Agent Inspector បង្ហាញធនធានសិក្សាជាមួយតំណ Microsoft Learn](../../../../../translated_images/km/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### អ្វីដែលត្រូវផ្ទៀងផ្ទាត់ក្នុងការធ្វើតេស្តទី 1

| ពិនិត្យ | លទ្ធផលដែលរំពឹងទុក | ជោគជ័យ? |
|-------|----------|-------|
| ការឆ្លើយតបមានពិន្ទុភាពសមស្រប | លេខចន្លោះពី 0-100 ជាមួយការបែងចែកពិន្ទុ | |
| មានរាយបញ្ជីជំនាញដែលត្រូវគ្នា | Python, CI/CD (ផ្នែកខ្លះ), ជាដើម។ | |
| មានរាយបញ្ជីជំនាញដែលខ្វះ | Azure, Kubernetes, Terraform ជាដើម។ | |
| មានកាតចន្លោះជំនាញសម្រាប់ជំនាញដែលខ្វះនីមួយៗ | មួយកាតសម្រាប់មួយជំនាញ | |
| មាន URL របស់ Microsoft Learn | ពិតប្រាកដ `learn.microsoft.com` តំណ | |
| គ្មានសារកំហុសក្នុងការឆ្លើយតប | លទ្ធផលមានរចនាសម្ព័ន្ធស្អាត | |

### ការធ្វើតេស្តទី 2៖ ករណីជ្រុង - បេក្ខជនដែលមានភាពសមស្របខ្ពស់

បិទភ្ជាប់ប្រវត្តិរូបសង្ខេបដែលត្រូវនឹង JD យ៉ាងជិតស្និទ្ធ ដើម្បីផ្ទៀងផ្ទាត់ថា GapAnalyzer ដោះស្រាយស្ថានភាពដែលមានភាពសមស្របខ្ពស់បាន៖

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

**ឥរិយាបថដែលរំពឹងទុក:**
- ពិន្ទុភាពសមស្របគួរតែ **80+** (ជំនាញភាគច្រើនត្រូវគ្នា)
- កាតចន្លោះជំនាញគួរផ្តោតលើការកែលម្អបន្តិចបន្តួច/ការត្រៀមខ្លួនសម្រាប់សម្ភាសន៍ ជាជាងការរៀនមូលដ្ឋានគ្រឹះ
- សេចក្តីណែនាំរបស់ GapAnalyzer សរសេរថា៖ "ប្រសិនបើភាពសមស្រប >= 80 សូមផ្តោតលើការកែលម្អបន្តិចបន្តួច/ការត្រៀមខ្លួនសម្រាប់សម្ភាសន៍"

---

## ជំហានទី 4៖ សាកល្បងជាមួយទិន្នន័យផ្ទាល់ខ្លួនរបស់អ្នក (ស្រេចចិត្ត)

សាកល្បងបិទភ្ជាប់ប្រវត្តិរូបសង្ខេបផ្ទាល់ខ្លួន និងសេចក្តីពិពណ៌នាការងារពិតប្រាកដ។ វាជួយផ្ទៀងផ្ទាត់ថា៖

- ភ្នាក់ងារអាចដោះស្រាយទម្រង់ប្រវត្តិរូបសង្ខេបផ្សេងៗបាន (តាមលំដាប់ពេលវេលា មុខងារ និងចម្រុះ)
- JD Agent អាចដោះស្រាយរចនាប័ទ្ម JD ផ្សេងៗបាន (ចំណុចជាបញ្ជី កថាខណ្ឌ និងមានរចនាសម្ព័ន្ធ)
- ឧបករណ៍ MCP ត្រឡប់ធនធានដែលពាក់ព័ន្ធសម្រាប់ជំនាញជាក់ស្តែង
- កាតចន្លោះជំនាញត្រូវបានកែសម្រួលតាមប្រវត្តិ និងបទពិសោធន៍ជាក់លាក់របស់អ្នក

> **ភាពឯកជន - ផ្លូវ A (Foundry លើពពក):** អត្ថបទប្រវត្តិរូបសង្ខេប និង JD ត្រូវបានផ្ញើទៅការដាក់ឱ្យប្រើប្រាស់ Azure OpenAI របស់អ្នក ដើម្បីធ្វើការសន្និដ្ឋាន។ ហេដ្ឋារចនាសម្ព័ន្ធសិក្ខាសាលាមិនកត់ត្រា ឬរក្សាទុកវាទេ។ ប្រើឈ្មោះជំនួស (ឧ. "Jane Doe") ប្រសិនបើអ្នកចង់។
>
> **ភាពឯកជន - ផ្លូវ B (Foundry Local):** ការសន្និដ្ឋានរបស់ភ្នាក់ងារទាំងបួនដំណើរការទាំងស្រុងលើឧបករណ៍របស់អ្នក។ អត្ថបទប្រវត្តិរូបសង្ខេប និងសេចក្តីពិពណ៌នាការងាររបស់អ្នក **មិនចាកចេញពីម៉ាស៊ីនរបស់អ្នកឡើយ**. ការហៅចេញតែមួយគត់ គឺឧបករណ៍ MCP ទាញយកធនធានពី `https://learn.microsoft.com/api/mcp`; សំណួរនោះមានតែឈ្មោះជំនាញប៉ុណ្ណោះ មិនមានទិន្នន័យផ្ទាល់ខ្លួនរបស់អ្នកទេ។

---

### ចំណុចត្រួតពិនិត្យ

- [ ] ម៉ាស៊ីនមេបានចាប់ផ្តើមដោយជោគជ័យនៅច្រក `8088` (កំណត់ហេតុបង្ហាញ `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector បានបើក និងភ្ជាប់ទៅភ្នាក់ងារ
- [ ] ការធ្វើតេស្តទី 1៖ ការឆ្លើយតបពេញលេញដែលមានពិន្ទុភាពសមស្រប ជំនាញដែលត្រូវគ្នា និងជំនាញដែលខ្វះ/កាតចន្លោះជំនាញ និង URL របស់ Microsoft Learn
- [ ] ការធ្វើតេស្តទី 2៖ បេក្ខជនដែលមានភាពសមស្របខ្ពស់ទទួលបានពិន្ទុ 80+ និងអនុសាសន៍ដែលផ្តោតលើការកែលម្អបន្តិចបន្តួច
- [ ] មានកាតចន្លោះជំនាញទាំងអស់ (មួយសម្រាប់ជំនាញដែលខ្វះនីមួយៗ ដោយគ្មានការកាត់បន្ថយអត្ថបទ)
- [ ] គ្មានកំហុស ឬ stack trace នៅក្នុងស្ថានីយម៉ាស៊ីនមេ

---

**មុន:** [04 - លំនាំនៃការសម្របសម្រួល](04-orchestration-patterns.md) · **បន្ទាប់:** [06 - ដាក់ឱ្យប្រើប្រាស់ទៅ Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ការបដិសេធ**:
ឯកសារនេះត្រូវបានបម្លែងភាសា ដោយប្រើសេវាបម្លែងភាសា AI [Co-op Translator](https://github.com/Azure/co-op-translator)។ ទោះយើងខ្ញុំមានក្តីប្រាថ្នាឱ្យបានច្បាស់លាស់ តែសូមយល់ដឹងថាការបម្លែងដោយស្វ័យប្រវត្តិក៏អាចមានកំហុសឬភាពមិនត្រឹមត្រូវ។ ឯកសារដើមជាភាសាទីតាំងគួរត្រូវបានគេប្រើជាប្រភពច្បាស់លាស់។ សម្រាប់ព័ត៌មានសំខាន់ៗ សូមណែនាំឱ្យប្រើប្រាស់ការប្រែដោយមនុស្សជំនាញ។ យើងខ្ញុំមិនទទួលខុសត្រូវចំពោះការយល់ច្រឡំ ឬការបកស្រាយខុសបន្ទាប់ពីការប្រើប្រាស់ការបម្លែងនេះនោះទេ។
<!-- CO-OP TRANSLATOR DISCLAIMER END -->