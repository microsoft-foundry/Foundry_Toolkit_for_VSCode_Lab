# Moduli ya 6 - Sambaza kwenye Foundry Agent Service

⏱️ ~Dakika 10

Katika moduli hii, unasambaza mtiririko wako wa kazi wa mawakala wengi uliojaribiwa ndani ya kompyuta yako kwenye [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) kama **Hosted Agent**. Mchakato wa usambazaji huunda picha ya kontena ya Docker, huisukuma kwenye [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro), na kuunda toleo la wakala mwenyeji katika [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Tofauti kuu na Lab 01:** Mchakato wa usambazaji ni uleule. Foundry huchukulia mtiririko wako wa kazi wa mawakala wengi kama wakala mmoja mwenyeji - utata upo ndani ya kontena, lakini sehemu ya usambazaji ni ileile `/responses` ya mwisho.

### Mtiririko wa usambazaji

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Ukaguzi wa mahitaji ya awali

Kabla ya kusambaza, hakikisha kila kipengee hapa chini:

1. **Wakala hufaulu majaribio ya awali ya ndani:**
   - Umekamilisha majaribio yote mawili ya awali katika [Moduli ya 5](05-test-locally.md) na mtiririko wa kazi umetoa matokeo kamili yenye kadi za mapengo na URL za Microsoft Learn.

2. **Una jukumu la [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) ili kusambaza, unahitaji angalau jukumu la** (ili kusambaza, unahitaji angalau **Foundry Project Manager** katika upeo wa mradi):

   > **Kumbuka:** Majukumu ya Foundry RBAC yalipewa majina mapya hivi karibuni - **Foundry User**, **Foundry Owner**, na **Foundry Project Manager** hapo awali yaliitwa Azure AI User, Azure AI Owner, na Azure AI Project Manager. Vitambulisho vya majukumu na ruhusa havijabadilika.

   - Thibitisha katika [Azure Portal](https://portal.azure.com) → rasilimali ya **mradi** wako wa Foundry → **Udhibiti wa ufikiaji (IAM)** → **Mabadiliko ya majukumu** → thibitisha kuwa **Foundry User** (au jukumu la juu zaidi) limeorodheshwa kwa akaunti yako.

3. **Umeingia kwenye Azure katika VS Code:**
   - Angalia ikoni ya Akaunti katika kona ya chini kushoto ya VS Code. Jina la akaunti yako linapaswa kuonekana.

4. **`agent.yaml` ina thamani sahihi:**
   - Fungua `PersonalCareerCopilot/agent.yaml` na uthibitishe:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` ni **haijaorodheshwa** hapa - Foundry huiweka wakati wa utekelezaji. Ni `AZURE_AI_MODEL_DEPLOYMENT_NAME` pekee inayohitaji kutangazwa.

5. **`requirements.txt` ina matoleo sahihi:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Hatua ya 1: Anza usambazaji

### Chaguo A: Sambaza kutoka kwa Agent Inspector (inapendekezwa)

Ikiwa wakala anaendeshwa kwa kutumia F5 huku Agent Inspector ikiwa wazi:

1. Angalia **kona ya juu kulia** ya paneli ya Agent Inspector.
2. Bofya kitufe cha **Deploy** Bofya kitufe (ikoni ya wingu yenye mshale unaoelekea juu ↑).
3. Mchawi wa usambazaji utafunguka.

![Kona ya juu kulia ya Agent Inspector ikionyesha kitufe cha Deploy (ikoni ya wingu)](../../../../../translated_images/sw/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Chaguo B: Sambaza kutoka kwa Command Palette

1. Bonyeza `Ctrl+Shift+P` ili kufungua **Command Palette**.
2. Andika: **Foundry Toolkit: Deploy Hosted Agent** na ukichague.
3. Mchawi wa usambazaji utafunguka.

---

## Hatua ya 2: Sanidi usambazaji

### 2.1 Chagua mradi lengwa

1. Menyu kunjuzi inaonyesha miradi yako ya Foundry.
2. Chagua mradi uliotumia katika warsha nzima (kwa mfano, `workshop-agents`).

### 2.2 Chagua faili ya wakala wa kontena

1. Utaombwa kuchagua sehemu ya kuingilia ya wakala.
2. Nenda kwenye `workshop/lab02-multi-agent/PersonalCareerCopilot/` na uchague **`main.py`**.

### 2.3 Sanidi rasilimali

| Mpangilio | Thamani inayopendekezwa | Maelezo |
|---------|------------------|-------|
| **Mbinu ya usambazaji** | **Kontena** (inapendekezwa) au **Msimbo** | Kontena huunda picha ya Docker; Msimbo hupakia chanzo kama ZIP (hakikisho) |
| **Usajili wa kontena** | **ACR chaguomsingi** | Foundry hukuundia na kukusimamia moja |
| **CPU** | `0.5` | Chaguomsingi. Mitiririko ya kazi ya mawakala wengi haihitaji CPU zaidi kwa sababu miito ya modeli hutegemea I/O |
| **Kumbukumbu** | `1.0Gi` | Chaguomsingi. Ongeza ikiwa utaongeza zana kubwa za kuchakata data |

---

## Hatua ya 3: Thibitisha na usambaze

1. Mchawi unaonyesha muhtasari wa usambazaji.
2. Kagua na ubofye **Confirm and Deploy**.
3. Fuatilia maendeleo katika VS Code.

### Kinachotokea wakati wa usambazaji

Tazama paneli ya **Output** ya VS Code (chagua menyu kunjuzi ya "Microsoft Foundry"):

1. **Ujenzi wa Docker** - Huunda kontena kutoka kwa `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Kusukuma Docker** - Husukuma picha hadi ACR (dakika 1-3 kwa usambazaji wa kwanza).

3. **Usajili wa wakala** - Foundry huunda wakala mwenyeji kwa kutumia `agent.yaml` metadata. Jina la wakala ni `PersonalCareerCopilot`.

4. **Kuanzisha kontena** - Kontena huanza katika miundombinu inayosimamiwa na Foundry kwa kutumia utambulisho unaosimamiwa na mfumo.

> **Usambazaji wa kwanza huchukua muda zaidi** (Docker husukuma tabaka zote). Usambazaji unaofuata hutumia tena tabaka zilizohifadhiwa kwenye akiba na huwa haraka zaidi.

### Maelezo mahususi kwa mawakala wengi

- **Mawakala wote wanne wako ndani ya kontena moja.** Foundry huona wakala mmoja mwenyeji. Grafu ya WorkflowBuilder huendeshwa ndani.
- **Miito ya MCP hutoka nje.** Kontena linahitaji ufikiaji wa intaneti ili kufikia `https://learn.microsoft.com/api/mcp`. Miundombinu inayosimamiwa na Foundry hutoa ufikiaji huu kwa chaguomsingi.
- **[Managed Identity](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry huunda kiotomatiki **utambulisho maalum wa Entra kwa kila wakala** kwa kila wakala mwenyeji wakati wa usambazaji. Katika mazingira ya mwenyeji, `DefaultAzureCredential` hutatuliwa kiotomatiki kuwa utambulisho huu wa wakala - hakuna haja ya kusanidi utambulisho unaosimamiwa mwenyewe.

---

## Hatua ya 4: Thibitisha hali ya usambazaji

1. Fungua **Foundry Toolkit** upau wa pembeni (bofya ikoni ya Foundry Toolkit kwenye Upau wa Shughuli).
2. Chini ya mradi wako katika **My Resources**, bofya **Agents**, kisha uchague kichupo cha **Hosted Agent** .
3. Bofya **PersonalCareerCopilot** (au jina la wakala wako).
4. Eneo la majaribio la wakala mwenyeji **hufunguka kwenye kichupo cha** Maelezo **. Kagua** Maelezo ya usambazaji **Hali** → **Hali**:

![Eneo la majaribio la wakala mwenyeji likiwa wazi kwenye kichupo cha Details, huku Deployment Details ikionyesha hali ya wakala kuwa Running](../../../../../translated_images/sw/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Hali | Maana |
|--------|---------|
| **inatumika** | Wakala anaendesha na yuko tayari kupokea maombi |
| **inaundwa** | Kontena linaanza (subiri sekunde 30–60) |
| **imeshindwa** | Kontena limeshindwa kuanza (kagua kumbukumbu - tazama hapa chini) |

> **Kumbuka:** Kichupo cha **Details** kinaweza kuonyesha lebo kama "Running" au "Started" ilhali hali ya API ya msingi hutumia `active`/`creating`. Hali zote mbili zinamaanisha kitu kilekile.

> **Kuanzisha mawakala wengi huchukua muda zaidi** kuliko wakala mmoja kwa sababu kontena huunda matukio 4 ya wakala wakati wa kuwasha. `creating` ni kawaida kusubiri hadi dakika 2.

---

## Hitilafu za kawaida za usambazaji na utatuzi wake

### Hitilafu ya 1: Ruhusa imekataliwa - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Suluhisho:** Weka jukumu la **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** kwa (awali **Azure AI User**) katika kiwango cha **mradi** . Tazama [Moduli ya 8 - Utatuzi wa Matatizo](08-troubleshooting.md) kwa maelekezo ya hatua kwa hatua.

### Hitilafu ya 2: Docker haifanyi kazi

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Suluhisho:**
1. Anzisha Docker Desktop.
2. Subiri hadi ujumbe wa "Docker Desktop is running" uonekane.
3. Thibitisha: `docker info`
4. **Windows:** Hakikisha kuwa mfumo wa nyuma wa WSL 2 umewashwa katika mipangilio ya Docker Desktop.
5. Jaribu tena.

### Hitilafu ya 3: pip install inashindwa wakati wa ujenzi wa Docker

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Suluhisho:** Thibitisha kuwa `requirements.txt` inalingana:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Ikiwa ujenzi bado unashindwa, mtandao wako wa Docker huenda unazuia PyPI. Kagua `docker info` mipangilio ya seva mbadala.

### Hitilafu ya 4: Zana ya MCP inashindwa katika wakala mwenyeji

Ikiwa Gap Analyzer itaacha kutoa URL za Microsoft Learn baada ya usambazaji:

**Chanzo kikuu:** Sera ya mtandao inaweza kuzuia HTTPS inayotoka kwenye kontena.

**Suluhisho:**
1. Kwa kawaida hili si tatizo katika usanidi chaguomsingi wa Foundry.
2. Likitokea, angalia ikiwa mtandao pepe wa mradi wa Foundry una NSG inayozuia HTTPS inayotoka.
3. Zana ya MCP ina URL mbadala zilizojengewa ndani, kwa hiyo wakala bado utatoa matokeo (bila URL za moja kwa moja).

---

### Ukaguzi wa hatua

- [ ] Amri ya usambazaji imekamilika bila hitilafu katika VS Code
- [ ] Wakala anaonekana kwenye kichupo cha **Hosted Agent** unapobofya **Agents** chini ya mradi wako katika upau wa pembeni wa Foundry Toolkit
- [ ] Jina la wakala ni `PersonalCareerCopilot` (au jina ulilochagua)
- [ ] Hali ya kontena inaonyesha **Started** au **Running**
- [ ] (Ikiwa kuna hitilafu) Umetambua hitilafu, umetumia suluhisho, na umefanikiwa kusambaza tena

---

**Iliyotangulia:** [05 - Jaribu Ndani](05-test-locally.md) · **Inayofuata:** [07 - Thibitisha katika Playground →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->