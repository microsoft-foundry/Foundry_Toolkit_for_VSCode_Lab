# Module 7 - Beripikahin sa Playground

⏱️ ~10 min

Sa module na ito, susubukan mo ang na-deploy mong multi-agent workflow sa VS Code at Foundry Portal, at kukumpirmahing pareho ang kilos ng agent gaya noong lokal na pagsubok.

---

## Bakit susubukan muli pagkatapos mag-deploy?

May ilang mahahalagang pagkakaiba ang naka-host na environment kumpara sa lokal:

| | Lokal | Naka-host |
|--|-------|--------|
| **Pagkakakilanlan** | Personal mong pag-sign in (`DefaultAzureCredential`) | Nakatalagang Entra identity para sa bawat agent (awtomatikong naise-set up sa oras ng deployment) |
| **Endpoint** | `http://localhost:8088/responses` | Pinamamahalaang URL ng Foundry Agent Service |
| **Network** | Iyong machine → Azure OpenAI + MCP | Azure backbone (mas mababang latency) |

Dito unang makikita ang maling pagkaka-configure ng env var, problema sa RBAC, o naka-block na outbound na tawag sa MCP.

---

## Opsyon A: Subukan sa VS Code Playground (inirerekomenda munang gawin)

### Hakbang 1: Pumunta sa naka-host mong agent

1. I-click ang **Foundry Toolkit** icon sa Activity Bar.
2. Sa ilalim ng **My Resources**, i-click ang **Agents** sa ilalim ng iyong project, piliin ang tab na **Hosted Agent** at pagkatapos ay i-click ang agent mo.

![Bukas ang playground ng naka-host na agent sa tab na Details; ipinapakita ng Deployment Details na Running ang status ng agent](../../../../../translated_images/tl/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Hakbang 2: Suriin ang status

1. Bubukas ang **playground ng naka-host na agent** sa tab na **Details** .
2. Tiyaking **Deployment Details** → **na ang** Status **ay** (active).

### Maaaring ipakita ng VS Code ang “Running” o “Started” - parehong nangangahulugan na handa na ito

1. Hakbang 3: Buksan ang Playground **I-click ang tab na** Playground
2. Bubukas ang chat window sa isang tab ng VS Code.

### Hakbang 4: Patakbuhin ang mga smoke test

Patakbuhin ang tatlong smoke test sa ibaba - ginagamit muli ng Test 1 ang prompt mula sa [Module 5](05-test-locally.md). I-type ang bawat mensahe sa input box ng Playground at pindutin ang **Send** (o **Enter**).

#### Test 1 - Buong resume + JD (karaniwang workflow)

I-paste ang prompt para sa buong resume + JD mula sa Module 5, Test 1 (Jane Doe + Senior Cloud Engineer sa Contoso Ltd).

**Inaasahan:**
- Fit score na may pagkalkula ng breakdown (iskalang 100 puntos)
- seksyon ng mga katugmang kasanayan
- seksyon ng mga kulang na kasanayan
- **Isang gap card para sa bawat kulang na kasanayan** na may mga URL ng Microsoft Learn
- Learning roadmap na may timeline

#### Test 2 - Mabilis na maikling pagsubok (pinakasimpleng input)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Inaasahan:**
- Mas mababang fit score (< 40)
- Tapat na pagtatasa na may unti-unting learning path
- Maraming gap card (AWS, Kubernetes, Terraform, CI/CD, kakulangan sa karanasan)

#### Test 3 - Kandidatong mataas ang fit

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Inaasahan:**
- Mataas na fit score (≥ 80)
- Tumuon sa kahandaan sa interview at pagpapahusay
- Kaunti o walang gap card
- Maikling timeline na nakatuon sa paghahanda

### Hakbang 5: Ihambing sa mga lokal na resulta

Buksan ang iyong mga tala o tab ng browser mula sa Module 5 kung saan mo inimbak ang mga lokal na sagot. Para sa bawat pagsubok:

- Mayroon bang **kaparehong istruktura** (fit score, gap card, roadmap)?
- Sinusunod ba nito ang **kaparehong pamantayan sa pagmamarka** (100-puntos na breakdown)?
- Nandoon pa rin ba ang mga **URL ng Microsoft Learn** sa mga gap card?
- Mayroon bang **isang gap card para sa bawat kulang na kasanayan** (at hindi pinutol)?

> **Normal lang ang maliliit na pagkakaiba sa pananalita** - hindi deterministic ang modelo. Ituon ang pansin sa istruktura, pagkakapare-pareho ng pagmamarka, at paggamit ng mga MCP tool.

---

## Opsyon B: Subukan sa Foundry Portal

Nagbibigay ang [Foundry Portal](https://ai.azure.com) ng web-based na playground na kapaki-pakinabang para magbahagi sa mga kasamahan o stakeholder.

### Hakbang 1: Buksan ang Foundry Portal

1. Buksan ang browser mo at pumunta sa [https://ai.azure.com](https://ai.azure.com).
2. Mag-sign in gamit ang Azure account na ginagamit mo sa buong workshop.

### Hakbang 2: Pumunta sa iyong project

1. Sa home page, hanapin ang **Recent projects** sa kaliwang sidebar.
2. I-click ang pangalan ng project mo (hal., `workshop-agents`).
3. Kung hindi mo ito makita, i-click ang **All projects** at hanapin ito.

### Hakbang 3: Hanapin ang na-deploy mong agent

1. Sa kaliwang navigation ng project, i-click ang **Build** → **Agents** (o hanapin ang seksyong **Agents** dito).
2. Dapat kang makakita ng listahan ng mga agent. Hanapin ang na-deploy mong agent (hal., `PersonalCareerCopilot`).
3. I-click ang pangalan ng agent para buksan ang pahina ng mga detalye nito.

### Hakbang 4: Buksan ang Playground

1. Bubukas ang pahina ng agent sa tab na **Playground** . Kung ibang tab ang napili, i-click ang **Playground**.
2. Tiyaking ipinapakita ng selector ng **Version** sa kanang itaas ang bersyong kaka-deploy mo lang.
3. Bubukas ang chat interface.

### Hakbang 5: Patakbuhin ang parehong mga smoke test

Ulitin ang lahat ng 3 pagsubok mula sa seksyon ng VS Code Playground sa itaas. Ihambing ang bawat sagot sa mga lokal na resulta (Module 5) at mga resulta ng VS Code Playground (sa Opsyon A sa itaas).

---

## Tiyak na beripikasyon para sa multi-agent

Bukod sa pangunahing kawastuhan, beripikahin ang mga gawi na partikular sa multi-agent:

### Pagpapatakbo ng MCP tool

| Suriin | Paano beripikahin | Pamantayan sa pagpasa |
|-------|---------------|----------------|
| Matagumpay ang mga MCP call | May mga `learn.microsoft.com` URL | ang mga gap card, at mga totoong URL ang mga ito, hindi mga fallback na mensahe |
| Maraming MCP call | May mga resource ang bawat High/at Medium priority gap | Hindi lang ang unang gap card |
| Gumagana ang MCP fallback | Kung walang mga URL, tingnan kung may fallback na teksto | Gumagawa pa rin ng mga gap card ang agent (may mga URL man o wala) |

### Koordinasyon ng agent

| Suriin | Paano beripikahin | Pamantayan sa pagpasa |
|-------|---------------|----------------|
| Tumakbo ang lahat ng 4 na agent | May fit score AT mga gap card sa output | Galing sa MatchingAgent ang score, at sa GapAnalyzer ang mga card |
| Sunod-sunod na pagpapatakbo | Makatuwiran ang tagal ng pagtugon (< 2 min) | Kung > 3 min, tingnan kung may mga error sa terminal log |
| Integridad ng daloy ng data | Tinutukoy sa mga gap card ang mga kasanayan mula sa ulat ng pagtutugma | Walang inimbentong kasanayang wala sa JD |

---

## Pamantayan sa pagpapatunay

Gamitin ang pamantayang ito para suriin ang naka-host na gawi ng iyong multi-agent workflow:

| # | Pamantayan | Pamantayan sa pagpasa | Pumasa? |
|---|----------|---------------|-------|
| 1 | **Kawastuhang gumagana** | Sumasagot ang agent sa resume + JD gamit ang fit score at pagsusuri ng mga gap | |
| 2 | **Pagkakapare-pareho ng pagmamarka** | Gumagamit ang fit score ng iskalang 100 puntos at may pagkalkula ng breakdown | |
| 3 | **Pagkakumpleto ng mga gap card** | Isang card para sa bawat kulang na kasanayan (hindi pinutol o pinagsama) | |
| 4 | **Integrasyon ng MCP tool** | May mga totoong URL ng Microsoft Learn ang mga gap card | |
| 5 | **Pagkakapare-pareho ng istruktura** | Magkatugma ang istruktura ng output sa lokal at naka-host na mga pagtakbo | |
| 6 | **Tagal ng pagtugon** | Sumasagot ang naka-host na agent sa loob ng 2 minuto para sa buong pagtatasa | |
| 7 | **Walang error** | Walang HTTP 500 error, timeout, o walang lamang sagot | |

> Nangangahulugan ang “pumasa” na natugunan ang lahat ng 7 pamantayan sa lahat ng 3 smoke test sa kahit isang playground (VS Code o Portal).

---

## Pag-troubleshoot ng mga isyu sa playground

| Sintomas | Malamang na sanhi | Solusyon |
|---------|-------------|-----|
| Hindi naglo-load ang Playground | Wala sa `active` state ang container | Bumalik sa [Module 6](06-deploy-to-foundry.md), beripikahin ang status ng deployment. Maghintay kung `creating` |
| Walang laman ang sagot ng agent | Hindi tugma ang pangalan ng model deployment | Tiyaking `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` tumutugma ito sa na-deploy mong modelo |
| Nagbabalik ng mensahe ng error ang agent | [Kulang ang pahintulot sa](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) RBAC | Italaga ang **[Foundry User](https://aka.ms/foundry-ext-project-role)** (dating Azure AI User) sa saklaw ng project |
| Walang URL ng Microsoft Learn sa mga gap card | Naka-block ang outbound na MCP o hindi available ang MCP server | Tingnan kung makakakonekta ang container sa `learn.microsoft.com`. Tingnan ang [Module 8](08-troubleshooting.md) |
| Iisang gap card lang (naputol) | Walang “CRITICAL” block sa mga tagubilin ng GapAnalyzer | Suriin ang [Module 3, Hakbang 2.4](03-configure-agents.md) |
| Malaki ang diperensya ng fit score kumpara sa lokal | Iba ang naka-deploy na modelo o mga tagubilin | Ihambing ang `agent.yaml` mga env var sa lokal `.env`. I-deploy muli kung kailangan |
| “Hindi nahanap ang agent” sa Portal | Nagpo-propagate pa ang deployment o nabigo ito | Maghintay ng 2 minuto at i-refresh. Kung wala pa rin, i-deploy muli mula sa [Module 6](06-deploy-to-foundry.md) |

---

### Checkpoint

- [ ] Sinubukan ang agent sa VS Code Playground - pumasa ang lahat ng 3 smoke test
- [ ] Sinubukan ang agent sa [Foundry Portal](https://ai.azure.com) Playground - pumasa ang lahat ng 3 smoke test
- [ ] Magkakatugma ang istruktura ng mga sagot at ng lokal na pagsubok (fit score, gap card, roadmap)
- [ ] May mga URL ng Microsoft Learn sa mga gap card (Gumagana ang MCP tool sa naka-host na environment)
- [ ] Isang gap card para sa bawat kulang na kasanayan (walang pagputol)
- [ ] Walang error o timeout habang sinusubukan
- [ ] Nakumpleto ang pamantayan sa pagpapatunay (pumasa ang lahat ng 7 pamantayan)

---

**Nakaraan:** [06 - I-deploy sa Foundry](06-deploy-to-foundry.md) · **Susunod:** [08 - Pag-troubleshoot →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Pagtatanggi**:
Ang dokumentong ito ay isinalin gamit ang serbisyo ng AI translation na [Co-op Translator](https://github.com/Azure/co-op-translator). Bagama't nagsusumikap kami para sa katumpakan, pakatandaan na ang awtomatikong pagsasalin ay maaaring maglaman ng mga pagkakamali o hindi pagkakatugma. Ang orihinal na dokumento sa orihinal nitong wika ang dapat ituring na pangunahing sanggunian. Para sa mahahalagang impormasyon, inirerekomenda ang propesyonal na pagsasalin ng tao. Hindi kami mananagot sa anumang maling pagkakaintindi o maling interpretasyon na nagmula sa paggamit ng pagsasaling ito.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->