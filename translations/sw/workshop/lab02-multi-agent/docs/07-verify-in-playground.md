# Moduli ya 7 - Thibitisha kwenye Playground

⏱️ ~dakika 10

Katika moduli hii, utajaribu mtiririko wako wa kazi wa mawakala wengi uliosambazwa kwenye VS Code na Foundry Portal, na kuthibitisha kuwa wakala anafanya kazi kama alivyofanya katika majaribio ya ndani.

---

## Kwa nini ujaribu tena baada ya kusambaza?

Mazingira yaliyopangishwa yanatofautiana na mazingira ya ndani kwa njia chache muhimu:

| | Ya ndani | Yaliyopangishwa |
|--|-------|--------|
| **Utambulisho** | Kuingia kwako binafsi (`DefaultAzureCredential`) | Utambulisho maalum wa Entra kwa kila wakala (unaotolewa kiotomatiki wakati wa kusambaza) |
| **Mwisho wa huduma** | `http://localhost:8088/responses` | URL inayodhibitiwa na Foundry Agent Service |
| **Mtandao** | Mashine yako → Azure OpenAI + MCP | Mtandao mkuu wa Azure (muda mfupi zaidi wa kusubiri) |

Kigezo cha mazingira kilichosanidiwa vibaya, tatizo la RBAC, au simu ya nje ya MCP iliyozuiwa vitaonekana hapa kwanza.

---

## Chaguo A: Jaribu kwenye VS Code Playground (inapendekezwa kwanza)

### Hatua ya 1: Nenda kwenye wakala wako aliyepangishwa

1. Bofya ikoni ya **Foundry Toolkit** kwenye Upau wa Shughuli.
2. Chini ya **My Resources**, bofya **Agents** chini ya mradi wako, chagua kichupo cha **Hosted Agent** kisha ubofye wakala wako.

![Playground ya wakala aliyepangishwa ikiwa wazi kwenye kichupo cha Details, huku Deployment Details ikionyesha hali ya wakala kuwa Running](../../../../../translated_images/sw/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Hatua ya 2: Angalia hali

1. Playground ya **Hosted agent** hufunguka kwenye kichupo cha **Details** .
2. Thibitisha kuwa **Deployment Details** → **Status** iko **tayari** (VS Code inaweza kuonyesha "Running" au "Started" - yote mawili yanaonyesha hali ileile ya kuwa tayari).

### Hatua ya 3: Fungua Playground

1. Bofya kichupo cha **Playground** .
2. Dirisha la gumzo hufunguka kwenye kichupo cha VS Code.

### Hatua ya 4: Tekeleza majaribio yako ya awali

Tekeleza majaribio matatu ya awali hapa chini - Jaribio la 1 linatumia tena kidokezo kutoka [Moduli ya 5](05-test-locally.md). Andika kila ujumbe kwenye kisanduku cha maandishi cha Playground na ubonyeze **Send** (au **Enter**).

#### Jaribio la 1 - Wasifu kamili + JD (mtiririko wa kawaida)

Bandika kidokezo kamili cha wasifu + JD kutoka Moduli ya 5, Jaribio la 1 (Jane Doe + Mhandisi Mwandamizi wa Wingu katika Contoso Ltd).

**Vinavyotarajiwa:**
- Alama ya ulinganifu pamoja na hesabu ya uchanganuzi (kipimo cha pointi 100)
- Sehemu ya Ujuzi Unaolingana
- Sehemu ya Ujuzi Unaokosekana
- **Kadi moja ya pengo kwa kila ujuzi unaokosekana** zenye URL za Microsoft Learn
- Ramani ya kujifunza yenye ratiba

#### Jaribio la 2 - Jaribio fupi la haraka (ingizo la chini kabisa)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Vinavyotarajiwa:**
- Alama ya chini ya ulinganifu (< 40)
- Tathmini ya kweli yenye njia ya kujifunza kwa hatua
- Kadi nyingi za mapengo (AWS, Kubernetes, Terraform, CI/CD, pengo la uzoefu)

#### Jaribio la 3 - Mgombea anayelingana sana

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Vinavyotarajiwa:**
- Alama ya juu ya ulinganifu (≥ 80)
- Lenga utayari wa mahojiano na kung'arisha zaidi
- Kadi chache za mapengo au hakuna
- Ratiba fupi inayolenga maandalizi

### Hatua ya 5: Linganisha na matokeo ya ndani

Fungua dokezo au kichupo cha kivinjari kutoka Moduli ya 5 ambapo ulihifadhi majibu ya ndani. Kwa kila jaribio:

- Je, jibu lina **muundo uleule** (alama ya ulinganifu, kadi za mapengo, ramani ya kujifunza)?
- Je, linafuata **kanuni ileile ya utoaji alama** (uchanganuzi wa pointi 100)?
- Je, **URL za Microsoft Learn** bado zipo kwenye kadi za mapengo?
- Je, kuna **kadi moja ya pengo kwa kila ujuzi unaokosekana** (bila kukatwa?)?

> **Tofauti ndogo za maneno ni za kawaida** - modeli haitoi matokeo yale yale kila mara. Lenga muundo, uthabiti wa utoaji alama na matumizi ya zana za MCP.

---

## Chaguo B: Jaribu kwenye Foundry Portal

The [Foundry Portal](https://ai.azure.com) hutoa Playground inayotegemea wavuti ambayo ni muhimu kwa kushiriki na wenzako au wadau.

### Hatua ya 1: Fungua Foundry Portal

1. Fungua kivinjari chako na uende kwenye [https://ai.azure.com](https://ai.azure.com).
2. Ingia kwa kutumia akaunti ileile ya Azure uliyokuwa ukitumia katika warsha yote.

### Hatua ya 2: Nenda kwenye mradi wako

1. Kwenye ukurasa wa mwanzo, tafuta **Recent projects** kwenye upau wa upande wa kushoto.
2. Bofya jina la mradi wako (kwa mfano, `workshop-agents`).
3. Ikiwa huuuoni, bofya **All projects** na utafute mradi huo.

### Hatua ya 3: Tafuta wakala wako aliyesambazwa

1. Kwenye menyu ya urambazaji ya kushoto ya mradi, bofya **Build** → **Agents** (au tafuta sehemu ya **Agents** sehemu).
2. Unapaswa kuona orodha ya mawakala. Tafuta wakala wako aliyesambazwa (kwa mfano, `PersonalCareerCopilot`).
3. Bofya jina la wakala ili kufungua ukurasa wake wa maelezo.

### Hatua ya 4: Fungua Playground

1. Ukurasa wa wakala hufunguka kwenye kichupo cha **Playground** Ikiwa kichupo kingine kimechaguliwa, bofya **Playground**.
2. Hakikisha kuwa kiteuzi cha **Version** kilicho juu kulia kinaonyesha toleo ulilosambaza hivi punde.
3. Kiolesura cha gumzo hufunguka.

### Hatua ya 5: Tekeleza majaribio yale yale ya awali

Rudia majaribio yote 3 kutoka sehemu ya VS Code Playground hapo juu. Linganisha kila jibu na matokeo ya ndani (Moduli ya 5) na matokeo ya VS Code Playground (hapo juu katika Chaguo A).

---

## Uthibitishaji mahususi wa mawakala wengi

Mbali na usahihi wa msingi, thibitisha tabia hizi mahususi za mawakala wengi:

### Utekelezaji wa zana za MCP

| Kagua | Jinsi ya kuthibitisha | Sharti la kufaulu |
|-------|---------------|----------------|
| Simu za MCP zinafanikiwa | Kadi za mapengo zina `learn.microsoft.com` URL | URL halisi, si ujumbe wa akiba |
| Simu nyingi za MCP | Kila pengo la kipaumbele cha Juu/na cha Kati lina nyenzo | Si kadi ya kwanza ya pengo pekee |
| Akiba ya MCP inafanya kazi | Ikiwa URL hazipo, tafuta maandishi ya akiba | Wakala bado huzalisha kadi za mapengo (zikiwa na URL au bila URL) |

### Uratibu wa mawakala

| Kagua | Jinsi ya kuthibitisha | Sharti la kufaulu |
|-------|---------------|----------------|
| Mawakala wote 4 waliendeshwa | Matokeo yana alama ya ulinganifu NA kadi za mapengo | Alama hutoka kwa MatchingAgent, kadi hutoka kwa GapAnalyzer |
| Utekelezaji wa mfuatano | Muda wa kujibu ni wa kuridhisha (< dakika 2) | Ikiwa > dakika 3, kagua makosa kwenye kumbukumbu ya terminal |
| Uadilifu wa mtiririko wa data | Kadi za mapengo zinarejelea ujuzi kutoka kwenye ripoti ya ulinganifu | Hakuna ujuzi uliobuniwa ambao haupo kwenye JD |

---

## Kigezo cha uthibitishaji

Tumia kigezo hiki kutathmini tabia ya mtiririko wako wa kazi wa mawakala wengi katika mazingira yaliyopangishwa:

| # | Vigezo | Sharti la kufaulu | Je, imefaulu? |
|---|----------|---------------|-------|
| 1 | **Usahihi wa utendaji** | Wakala hujibu wasifu + JD kwa alama ya ulinganifu na uchanganuzi wa mapengo | |
| 2 | **Uthabiti wa utoaji alama** | Alama ya ulinganifu hutumia kipimo cha pointi 100 pamoja na hesabu ya uchanganuzi | |
| 3 | **Ukamilifu wa kadi za mapengo** | Kadi moja kwa kila ujuzi unaokosekana (haijakatwa wala kuunganishwa) | |
| 4 | **Ujumuishaji wa zana za MCP** | Kadi za mapengo zina URL halisi za Microsoft Learn | |
| 5 | **Uthabiti wa muundo** | Muundo wa matokeo unalingana kati ya majaribio ya ndani na yaliyopangishwa | |
| 6 | **Muda wa kujibu** | Wakala aliyepangishwa hujibu ndani ya dakika 2 kwa tathmini kamili | |
| 7 | **Hakuna makosa** | Hakuna makosa ya HTTP 500, kuisha kwa muda, au majibu matupu | |

> "Kufaulu" kunamaanisha kuwa vigezo vyote 7 vinatimizwa kwa majaribio yote 3 ya awali katika angalau Playground moja (ya VS Code au Portal).

---

## Utatuzi wa matatizo ya Playground

| Dalili | Sababu inayowezekana | Suluhisho |
|---------|-------------|-----|
| Playground haifunguki | Kontena haliko katika hali ya `active` hali | Rudi kwenye [Moduli ya 6](06-deploy-to-foundry.md), thibitisha hali ya usambazaji. Subiri ikiwa `creating` |
| Wakala anarudisha jibu tupu | Jina la usambazaji wa modeli halilingani | Angalia kuwa `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` linalingana na modeli uliyosambaza |
| Wakala anarudisha ujumbe wa hitilafu | [RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) ruhusa haipo | Weka **[Foundry User](https://aka.ms/foundry-ext-project-role)** (awali iliitwa Azure AI User) katika upeo wa mradi |
| Hakuna URL za Microsoft Learn kwenye kadi za mapengo | Mawasiliano ya nje ya MCP yamezuiwa au seva ya MCP haipatikani | Angalia kama kontena linaweza kufikia `learn.microsoft.com`. Tazama [Moduli ya 8](08-troubleshooting.md) |
| Kadi 1 pekee ya pengo (imekatwa) | Maelekezo ya GapAnalyzer hayana sehemu ya "CRITICAL" | Kagua [Moduli ya 3, Hatua ya 2.4](03-configure-agents.md) |
| Alama ya ulinganifu ni tofauti sana na ya ndani | Modeli au maelekezo tofauti yalisambazwa | Linganisha `agent.yaml` vigezo vya mazingira na vya ndani `.env`. Sambaza tena ikihitajika |
| "Wakala hajapatikana" kwenye Portal | Usambazaji bado unaendelea au umeshindwa | Subiri dakika 2, kisha onyesha upya. Ikiwa bado haupo, sambaza tena kutoka [Moduli ya 6](06-deploy-to-foundry.md) |

---

### Kituo cha ukaguzi

- [ ] Umejaribu wakala kwenye VS Code Playground - majaribio yote 3 ya awali yamefaulu
- [ ] Umejaribu wakala kwenye [Foundry Portal](https://ai.azure.com) Playground - majaribio yote 3 ya awali yamefaulu
- [ ] Majibu yana muundo unaolingana na majaribio ya ndani (alama ya ulinganifu, kadi za mapengo, ramani ya kujifunza)
- [ ] URL za Microsoft Learn zipo kwenye kadi za mapengo (Zana ya MCP inafanya kazi katika mazingira yaliyopangishwa)
- [ ] Kadi moja ya pengo kwa kila ujuzi unaokosekana (hakuna kukatwa)
- [ ] Hakuna makosa au kuisha kwa muda wakati wa majaribio
- [ ] Umekamilisha kigezo cha uthibitishaji (vigezo vyote 7 vimefaulu)

---

**Iliyotangulia:** [06 - Sambaza kwenye Foundry](06-deploy-to-foundry.md) · **Inayofuata:** [08 - Utatuzi wa matatizo →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->