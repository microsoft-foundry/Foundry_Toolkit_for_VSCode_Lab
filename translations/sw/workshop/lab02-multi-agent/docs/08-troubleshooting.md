# Moduli 8 - Utatuzi wa matatizo

Moduli hii inajumuisha makosa ya kawaida, ufumbuzi, na mbinu za utatuzi wa matatizo maalum kwa mtiririko wa kazi wa wakala wengi.

## Masuala ya matokeo ya wakala

### GapAnalyzer anasema "Bado sina ripoti inayolingana"

**Dalili:** Jibu la GapAnalyzer linakuomba ubandike ripoti inayolingana ikiwa na "Ujuzi Unaokosekana" na "Mapengo ya Cheti." Hii hutokea hata wakati umezituma pamoja CV na maelezo ya kazi.

**Sababu:** Maandishi ya JD hayakufikishwa kwa waya hadi kwa Wakala wa JD. Kwa `context_mode="last_agent"`, `resume_executor` ndiye mtendaji pekee anayeona ujumbe wa asili wa mtumiaji. Ikiwa `RESUME_PARSER_INSTRUCTIONS` haitajumuishi maandishi ya JD katika matokeo yake, Wakala wa JD hauna JD ya kuchambua, MatchingAgent hawezi kuhesabu alama ya kufaa, na GapAnalyzer hupokea ingizo lisilotumika.

**Uchunguzi:**

Katika kumbukumbu za seva, angalia kipindi cha MatchingAgent. Ikiwa kina:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
kupitia kunakosekana au kuvunjika.

**Suluhisho:** Thibitisha kwamba `RESUME_PARSER_INSTRUCTIONS` katika `main.py` ina sehemu ya `[JOB DESCRIPTION PASS-THROUGH]` na kanuni:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
Pia thibitisha kwamba `JOB_DESCRIPTION_INSTRUCTIONS` ina kanuni ya kupeleka ya `[PARSED RESUME PASS-THROUGH]`:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
Ikiwa mojawapo ya sehemu za maelekezo ni mfano tu kutoka kwa mchawi wa muundo, badilisha na toleo kamili kutoka [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent huandika "Haiwezi kuhesabu alama ya kufaa - hakuna JD iliyotolewa"

Hii ni sababu ya mizizi sawa kama hapo juu. MatchingAgent alipokea matokeo ya Wakala wa JD lakini sehemu ya `[PARSED RESUME PASS-THROUGH]` ilikuwa haipo au tupu, hivyo hakuweza kulinganisha wasifu wote wawili. Thibitisha:
1. `JOB_DESCRIPTION_INSTRUCTIONS` inajumuisha kanuni ya kupeleka: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` inamuambia wakala kutafuta sehemu za `[JD REQUIREMENTS]` na `[PARSED RESUME PASS-THROUGH]`.

Badilisha sehemu zote za maelekezo na matoleo kamili kutoka [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### Jibu linaonekana mara mbili

**Dalili:** Matokeo ya GapAnalyzer (au matokeo yote ya mfululizo) yanaonekana mara mbili katika jibu la Muangalizi wa Wakala.

**Sababu:** `WorkflowBuilder` hutumia semantiki ya OR kwa pembe za kuingia - mtekelezaji wa chini hutumika mara moja tu **aina yoyote** ya mtangulizi anapomaliza. Ikiwa `matching_executor` ina pembe mbili za kuingia (moja kutoka `resume_executor` na moja kutoka `jd_executor`), hufanya kazi mara mbili: mara moja wakati ResumeParser inamaliza na tena wakati Wakala wa JD anamaliza. GapAnalyzer pia hufanya kazi mara mbili.

**Suluhisho:** Hakikisha grafu ya `WorkflowBuilder` ni njia ya mfululizo kabisa bila fan-in:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

Ikiwa una mstari wa `.add_edge(resume_executor, matching_executor)` wa nje, uogeuze. Relay ya `[PARSED RESUME PASS-THROUGH]` katika matokeo ya Wakala wa JD tayari huwapa MatchingAgent ufikiaji wa resume.

---

## Masuala ya mazingira na usanidi

### Thamani za `.env` zilizo potea au zisizo sahihi

Faili la `.env` lazima likuwe ndani ya saraka ya `PersonalCareerCopilot/` (ngazi sawa na `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

Yaliyotegemewa ya `.env`:

**Njia A - Foundry cloud:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**Njia B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> Njia zote mbili hutumia `FOUNDRY_PROJECT_ENDPOINT`. Thamani inatofautiana: wingu hutumia sehemu ya mwisho ya Foundry ya `https://`; ndani hutumia `http://localhost:5273/v1`. Endesha `foundry model list` kuthibitisha jina halisi la mfano kwa Njia B.

> **Kupata `FOUNDRY_PROJECT_ENDPOINT` yako:** 
- Fungua upau wa zana wa **Foundry Toolkit** katika VS Code → bonyeza-kulia mradi wako → **Nakili Sehemu ya Mradi**. 
- Au nenda kwa [Azure Portal](https://portal.azure.com) → mradi wako wa Foundry → **Muhtasari** → **Sehemu ya mradi**.

> **Kupata `AZURE_AI_MODEL_DEPLOYMENT_NAME` yako:** Katika upau wa zana wa Foundry Toolkit, panua mradi wako → **Mitindo** → pata jina la mfano ulioanzisha (mfano, `gpt-4.1-mini`).

### Upendeleo wa vigezo vya mazingira

`main.py` hutumia `load_dotenv(override=True)`, ambayo ina maana:

| Kipaumbele | Chanzo | Hushinda wakati vyote vimewekwa? |
|----------|--------|---------------------------|
| 1 (kikubwa) | Faili la `.env` | Ndiyo |
| 2 | Shell / mazingira ya kontena | Yatumiwa wakati ufunguo huo haupo katika `.env` |

Katika maendeleo ya ndani, hii inafanya `.env` kuwa chanzo cha ukweli (kuhariri `.env` mara moja huathiri utekelezaji). Katika upachikaji wa mwenyeji, Foundry huingiza vigezo vya mazingira katika ngazi ya kontena; tangu `.env` si sehemu ya picha iliyowekwa kwa ajili ya usanidi huu wa maabara, thamani zilizoingizwa za kontena zitatumiwa.

---

## Ulinganifu wa matoleo

### Msururu wa matoleo ya kifurushi

Mtiririko wa kazi wa wakala wengi unahitaji matoleo maalum ya kifurushi. Matoleo yasiyolingana husababisha makosa wakati wa utekelezaji.

| Kifurushi | Toa Toleo | Amri ya Kuthibitisha |
|---------|-------------|--------------------|
| `agent-framework-foundry` | ya hivi punde | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | ya hivi punde | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | ya hivi punde | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### Makosa ya kawaida ya toleo

**`ImportError: cannot import name 'WorkflowBuilder' from 'agent_framework'`**

```powershell
# Fix: reinstall agent-framework-foundry
pip install agent-framework-foundry agent-framework-foundry-hosting
```

**`AttributeError: module 'mcp.client' has no attribute 'streamable_http'`**

```powershell
# Fix: upgrade mcp package
pip install mcp --upgrade
```

### Thibitisha matoleo yote mara moja

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

Matokeo yanayotegemewa:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## Masuala ya upachikaji

### Kontena haianzi baada ya upachikaji

1. **Angalia kumbukumbu za kontena:**
   - Fungua upau wa zana wa **Foundry Toolkit** → chini ya mradi wako, bonyeza **Miwakala** → kichupo cha **Mwakala Mwenyeji** → bonyeza wakala wako. Angalia **Hali** kwenye kichupo cha **Maelezo**, kisha fungua kichupo cha **Uwanja wa Mchezo** na tumia kichupo cha **Kumbukumbu** kwenye bodi ya **Maelezo ya Kikao** kuona matokeo ya kontena.
   - Tazama alama za kufuatilia Python au makosa ya moduli zilizopotea.

2. **Makosa ya kawaida ya kuanzisha kontena:**

   | Hitilafu katika kumbukumbu | Sababu | Suluhisho |
   |--------------------------|--------|----------|
   | `ModuleNotFoundError` | `requirements.txt` kifurushi hakipo | Ongeza kifurushi, upachike tena |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` au `.env` vigezo vya mazingira havijawekwa | Sasisha `agent.yaml` → sehemu ya `environment_variables` (mwenyeji) au `.env` (ndani) |
   | `azure.identity.CredentialUnavailableError` | Utambulisho wa Kusimamiwa haujapangwa | Foundry huweka hili moja kwa moja - hakikisha unapachika kupitia ugani |
   | `OSError: port 8088 already in use` | Dockerfile inaonyesha bandari isiyo sahihi au mzozo wa bandari | Thibitisha `EXPOSE 8088` katika Dockerfile na `CMD ["python", "main.py"]` |
   | Kontena hutoka na msimbo 1 | Ubaya usiulizwi katika `main()` | Jaribu ndani kwanza ([Moduli 5](05-test-locally.md)) kupata makosa kabla ya upachikaji |

3. **Pachika tena baada ya kurekebisha:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Pachika Mwakala Mwenyeji** → chagua wakala yule yule → pachika toleo jipya.

### Upachikaji unaochukua muda mrefu

Makontena ya wakala wengi huchukua muda mrefu kuanza kwa sababu huunda matoleo 4 ya wakala wakati wa kuanzisha. Muda wa kawaida wa kuanza:

| Hatua | Muda unaotarajiwa |
|-------|-------------------|
| Ujenzi wa picha ya kontena | Dakika 1-3 |
| Kutoa picha kwa ACR | Sekunde 30-60 |
| Kuanzisha kontena (wakala mmoja) | Sekunde 15-30 |
| Kuanzisha kontena (wakala wengi) | Sekunde 30-120 |
| Wakala anapatikana katika Uwanja wa Mchezo | Dakika 1-2 baada ya "Imeanzishwa" |

> Ikiwa hali ya "Inasubiri" inaendelea zaidi ya dakika 5, angalia kumbukumbu za kontena kwa makosa.

---

## Masuala ya RBAC na ruhusa

### `403 Forbidden` au `AuthorizationFailed`

Unahitaji nafasi ya **[Mtumiaji wa Foundry](https://aka.ms/foundry-ext-project-role)** kwenye mradi wako wa Foundry (awali uliitwa **Mtumiaji wa Azure AI** - kitambulisho cha nafasi hakijabadilika):

1. Nenda kwa [Azure Portal](https://portal.azure.com) → rasilimali yako ya **mradi** wa Foundry.
2. Bonyeza **Udhibiti wa ufikiaji (IAM)** → **Ugawaji wa nafasi**.
3. Tafuta jina lako → thibitisha **Mtumiaji wa Foundry** (au lebo ya zamani **Mtumiaji wa Azure AI**) ipo.
4. Ikiwa haipo: **Ongeza** → **Ongeza ugawaji wa nafasi** → tafuta **Mtumiaji wa Foundry** → wape akaunti yako.

Angalia nyaraka za [RBAC kwa Microsoft Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) kwa maelezo zaidi.

### Upachikaji wa mfano haupatikani

Ikiwa wakala anarudisha makosa yanayohusiana na mfano:

1. Thibitisha mfano umewekwa: upau wa Foundry → panua mradi → **Mitindo** → angalia kwa `gpt-4.1-mini` (au mfano wako) na hali ya **Imefaulu**.
2. Thibitisha jina la upachikaji linalolingana: linganisha `AZURE_AI_MODEL_DEPLOYMENT_NAME` katika `.env` (au `agent.yaml`) na jina halisi la upachikaji kwenye upau.
3. Ikiwa upachikaji umekwisha muda wake (ngazi ya bure): pachika tena kutoka [Katalogi ya Mfano](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: Fungua Katalogi ya Mfano**).

---

## Masuala ya Foundry Local (Njia B)

### Huduma ya Foundry Local haifanyi kazi

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| Dalili | Sababu | Suluhisho |
|--------|--------|----------|
| Ukaguzi wa afya unarudisha `503` | Huduma haijaanza | `foundry local start` au bonyeza **Anza** kwenye upau wa Foundry Toolkit |
| Ukaguzi wa afya unakatika muda | Mfano bado unapakia | Subiri sekunde 30–60 baada ya kuanzisha; mifano mikubwa huchukua muda zaidi |
| `StatusCode: 404` kwenye `/v1/health` | Bandari si sahihi | Chaguo msingi ni `5273`. Angalia `foundry local status` kwa bandari halisi |
| Rasilimali hazitoshi | Foundry Local inahitaji takriban GB 4 za RAM huru | Funga programu zingine |
| Kushusha mfano kuna shida | Nafasi ya diski ni ndogo | Mifano ni GB 2–8. Futa nafasi, kisha `foundry model pull <name>` |

### Jina la mfano halilingani

```powershell
# List downloaded models and their exact aliases
foundry model list
```

Weka `AZURE_AI_MODEL_DEPLOYMENT_NAME` katika `.env` kwa jina halisi lililoonyeshwa (mfano, `phi-4-mini`, si `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` katika utekelezaji wa ndani (Njia B)

Lab ya `main.py` inatumia `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`. Foundry Local inahitaji kigezo hiki kuashiria huduma ya ndani - **si** `AZURE_AI_PROJECT_ENDPOINT`. Hakikisha `.env` lako lina:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### Zana ya MCP bado hufanya simu ya kutoka (Njia B)

Hili ni la kawaida. Zana ya `search_microsoft_learn_for_plan` hupakua rasilimali za kujifunza kutoka `https://learn.microsoft.com/api/mcp`. **Maombi ya jina la ujuzi peke yake** hutumwa mtandaoni - wasifu na maandishi ya JD huchakatwa kabisa kwenye kifaa chako na hayatumiwi. Ikiwa unahitaji utendakazi kamili wa nje ya mtandao, ongeza cha kuhifadhi cha `try/except` katika zana kinachorudisha kiungo cha `learn.microsoft.com` cha kudumu wakati sehemu ya mwisho haipatikani.

---

## Kupata msaada

Ikiwa umekwama baada ya kujaribu suluhisho hapo juu:

1. **Angalia kumbukumbu za seva** - Makosa mengi huleta alama za kufuatilia za Python kwenye terminali. Soma taarifa yote ya mfuatiliaji.
2. **Tafuta ujumbe wa kosa** - Nakili maandishi ya kosa na utafute katika [Microsoft Q&A kwa Huduma ya Wakala wa Foundry](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **Fungua tatizo** - Wasilisha tatizo kwenye [hifadhidata ya warsha](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) pamoja na:
   - Ujumbe wa kosa au picha ya skrini
   - Matoleo ya kifurushi chako (`pip list | Select-String "agent-framework"`)
   - Toa la Python lako (`python --version`)
   - Ikiwa tatizo ni la ndani au baada ya upachikaji

---

### Alama ya ukaguzi

- [ ] Unajua jinsi ya kuangalia na kurekebisha matatizo ya usanidi wa `.env`
- [ ] Unaweza kuthibitisha kuwa matoleo ya kifurushi yanaendana na msururu unaohitajika
- [ ] Unajua jinsi ya kuangalia kumbukumbu za kontena kwa kushindwa kwa upachikaji
- [ ] Unaweza kuthibitisha nafasi za RBAC katika Azure Portal

---

**Kabla:** [07 - Thibitisha katika Uwanja wa Mchezo](07-verify-in-playground.md) · **Ijayo:** [09 - Muhtasari →](09-summary.md) · **Nyumbani:** [README ya Maabara 02](../README.md) · [Nyumbani wa Warsha](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->