# Usanidi: Kiendelezi, Mradi na Modeli

⏱️ ~Dakika 15

Katika moduli hii, utasakinisha na kuthibitisha kiendelezi cha Foundry Toolkit, utaunda (au kuunganisha kwenye) mradi wa Foundry, na kusambaza modeli ambayo wakala wako atatumia.

## Hatua ya 1: Sakinisha Foundry Toolkit

**Foundry Toolkit ya VS Code** ndicho kiendelezi kikuu cha warsha hii. Hutoa uundaji wa miradi, usambazaji wa modeli, usanidi wa wakala, majaribio ya ndani (Agent Inspector), na usambazaji wa wingu — yote kutoka VS Code.

1. Fungua VS Code kisha ubonyeze `Ctrl+Shift+X` ili kufungua **kidirisha cha** .
2. Tafuta **Foundry Toolkit**.
3. Sakinisha **Foundry Toolkit ya VS Code** (Mchapishaji: Microsoft, Kitambulisho: `ms-windows-ai-studio.windows-ai-studio`).
4. Baada ya kusakinisha, ikoni ya **Foundry Toolkit** itaonekana kwenye Upau wa Shughuli (upau wa kando wa kushoto).

> *Kumbuka: Upau wa Shughuli unaweza kuonyesha "AI TOOLKIT" katika matoleo ya zamani ya kiendelezi. Utendaji ni uleule.*

![Ikoni ya Foundry Toolkit imechaguliwa kwenye Upau wa Shughuli wa VS Code, huku upau wa kando ukionyesha My Resources (mradi wenye Models, Agents, Tools, Knowledge na Evaluations) na Developer Tools](../../../../../translated_images/sw/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Hatua ya 2: Sanidi kulingana na ufikiaji wako

> **Chagua njia yako:** Panua sehemu iliyo hapa chini inayolingana na usanidi wako. Unahitaji kukamilisha **njia moja** .

<details>
<summary><strong>🅰️ Njia A - Wingu la Azure (inahitaji usajili wa Azure)</strong></summary>

### Azure CLI

1. Sakinisha kutoka [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Thibitisha: `az --version` (tarajia 2.80.0+).
3. Ingia: `az login`

### Chaguo za uthibitishaji

Mfumo wa [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) hutumia [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) ambayo hujaribu mbinu nyingi za uthibitishaji kwa mfuatano. Chagua inayofaa mazingira yako:

#### Chaguo la 1: Akaunti za VS Code (inapendekezwa kwa warsha)
1. Bofya ikoni ya **Akaunti** ya (mchoro wa mtu) kwenye kona ya chini kushoto ya VS Code.
2. Chagua **Ingia ili utumie Microsoft Foundry** (au **Ingia ukitumia Azure**).
3. Kivinjari kitafunguka — ingia ukitumia akaunti ya Azure yenye ufikiaji wa usajili wako.
4. Rudi kwenye VS Code. Unapaswa kuona jina la akaunti yako kwenye kona ya chini kushoto.

#### Chaguo la 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Chaguo la 3: Mkuu wa Huduma (Biashara/CI)
Kwa mazingira yenye vizuizi vikali au CI/CD, weka vigezo hivi vya mazingira kwenye faili yako ya `.env` :
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Jinsi `DefaultAzureCredential` inavyofanya kazi:** Hujaribu vigezo vya mazingira kwanza, kisha utambulisho unaosimamiwa, kisha kuingia kwa VS Code, halafu Azure CLI — na hutumia inayofaulu kwanza. Tazama [hati za mnyororo wa vitambulisho](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Sakinisha: `winget install microsoft.azd` (Windows) au tazama [hati za usakinishaji](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Thibitisha: `azd version`
3. Ingia: `azd auth login`

### Docker Desktop (si lazima)

Docker inahitajika tu ikiwa unataka kuunda kontena ndani ya mashine yako. Kiendelezi cha Foundry hushughulikia miundo kiotomatiki wakati wa usambazaji.

1. Sakinisha kutoka [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Thibitisha: `docker info`

### Usajili wa Azure na RBAC

1. Ingia kwenye [portal.azure.com](https://portal.azure.com).
2. Nenda kwenye **Usajili** na uthibitishe kuwa angalau mmoja **Unatumika**.
3. Andika **Kitambulisho cha Usajili** — utakihitaji katika Moduli 01.

![Sehemu ya Usajili kwenye Azure Portal inayoonyesha usajili unaotumika pamoja na Kitambulisho cha Usajili](../../../../../translated_images/sw/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### Jedwali la Matukio ya RBAC

[Wakala Mwenyeji](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) usambazaji unahitaji **ruhusa za vitendo vya data** ambazo majukumu ya kawaida ya Azure `Owner` na `Contributor` hayana **ndani yake. Tumia jedwali hapa chini kubaini majukumu unayohitaji:** yanayohitajika

| Tukio | Majukumu yanayohitajika | Mahali pa kuyateua |
|----------|---------------|----------------------|
| Unda mradi mpya wa Foundry | **Azure AI Owner** kwenye rasilimali ya Foundry | Rasilimali ya Foundry katika Azure Portal |
| Sambaza kwenye mradi uliopo (rasilimali mpya) | **Azure AI Owner** + **Contributor** kwenye usajili | Usajili + rasilimali ya Foundry |
| Sambaza kwenye mradi uliosanidiwa kikamilifu | **Reader** kwenye akaunti + **Azure AI User** kwenye mradi | Akaunti + Mradi katika Azure Portal |
| Majaribio ya ndani pekee (hakuna usambazaji) | **Azure AI User** kwenye mradi | Mradi katika Azure Portal |

> **Jambo kuu:** Azure `Owner` na `Contributor` majukumu hushughulikia tu ruhusa za *usimamizi* wa (shughuli za ARM). Unahitaji [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (au jukumu la juu zaidi) kwa *vitendo vya data* kama vile `agents/write` ambavyo vinahitajika kuunda na kusambaza mawakala.

## Unganisha au unda mradi wa Foundry

![Amri za Foundry Toolkit katika Ubao wa Amri wa VS Code](../../../../../translated_images/sw/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Bonyeza `Ctrl+Shift+P` → andika **Foundry Toolkit: Create Project** → ichague.
2. Chagua **usajili wako wa Azure** kwenye menyu kunjuzi.
3. Chagua au unda **kikundi cha rasilimali** (kwa mfano, `rg-hosted-agents-workshop`).
4. Chagua **eneo** linaloauni mawakala wenyeji: `East US`, `West US 2`, au `Sweden Central`. Tazama [upatikanaji wa maeneo](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Weka jina la mradi (kwa mfano, `workshop-agents`).
6. Subiri dakika 2–5 ili utoaji wa rasilimali ukamilike. Arifa ya maendeleo itaonekana katika VS Code.
7. Ukikamilika, mradi wako utaonekana kwenye upau wa kando wa **Foundry Toolkit** chini ya **My Resources**.

![Upau wa kando wa Foundry Toolkit unaoonyesha mradi chini ya My Resources pamoja na nodi zake za Models na Agents](../../../../../translated_images/sw/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Sambaza modeli na teua RBAC

Wakala wako mwenyeji anahitaji modeli ya AI ili kuzalisha majibu.

#### Jedwali la Ulinganisho wa Modeli
Kulingana na mahitaji yako, unaweza kuchagua kutoka viwango tofauti vya modeli:

| Modeli | Inafaa zaidi kwa | Gharama | Maelezo |
|-------|----------|------|-------|
| `gpt-4.1` | Majibu yenye ubora wa juu na nuances | Juu zaidi | Matokeo bora zaidi, inapendekezwa kwa majaribio ya mwisho |
| `gpt-4.1-mini/gpt-5-mini` | Majaribio ya haraka, gharama ya chini | Chini zaidi | Inafaa kwa uundaji wa warsha na majaribio ya haraka |
| `gpt-4.1-nano` | Kazi nyepesi | Ya chini zaidi | Yenye gharama nafuu zaidi, lakini majibu yake ni rahisi zaidi |

1. Bonyeza `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (au bofya **Model Catalog** kwenye upau wa kando chini ya **Developer Tools** → **Discover**).
2. Tafuta **gpt-4.1** kwenye katalogi.
3. Tafuta **OpenAI GPT-4.1-mini** (au `gpt-5-mini` kwa ubora bora zaidi) na ubofye **Sambaza**.

![Katalogi ya Modeli inayoonyesha modeli za gpt-4.1 zinazopatikana kwa usambazaji kwenye Microsoft Foundry](../../../../../translated_images/sw/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. Katika usanidi wa usambazaji:
   - **Jina la usambazaji:** Acha chaguo-msingi au weka jina maalum. **Kumbuka jina hili.**
   - **Lengo:** Chagua **Sambaza kwenye Foundry Toolkit** → chagua mradi wako.
5. Bofya **Sambaza** na usubiri dakika 1–3.

> **Pendekezo:** Tumia `gpt-4.1-mini/gpt-5-mini` kwa warsha — ni ya haraka, nafuu, na hutoa matokeo mazuri.

### Andika thamani zako

Baada ya kusambaza, andika thamani hizi mbili (utazihitaji katika Moduli 03):

| Thamani | Mahali pa kuipata |
|-------|-----------------|
| **Kiungo cha mwisho cha mradi** | Bofya mradi wako kwenye upau wa kando → mwonekano wa maelezo unaonyesha URL (kwa mfano, `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Jina la usambazaji wa modeli** | Panua mradi → **Models** → jina lililo karibu na modeli uliyosambaza (kwa mfano, `gpt-4.1-mini/gpt-5-mini`) |

### Teua jukumu la RBAC

> ⚠️ **Hii ndiyo hatua inayosahaulika mara nyingi zaidi.** Bila jukumu sahihi, usambazaji katika Moduli 05 hautafaulu.

#### Ninahitaji jukumu gani?
Kulingana na tukio lako, unahitaji mchanganyiko ufuatao wa majukumu:

| Tukio | Majukumu yanayohitajika | Mahali pa kuyateua |
|----------|---------------|----------------------|
| Unda mradi mpya wa Foundry | **Azure AI Owner** kwenye rasilimali ya Foundry | Rasilimali ya Foundry katika Azure Portal |
| Sambaza kwenye mradi uliopo (rasilimali mpya) | **Azure AI Owner** + **Contributor** kwenye usajili | Usajili + rasilimali ya Foundry |
| Sambaza kwenye mradi uliosanidiwa kikamilifu | **Reader** kwenye akaunti + **Azure AI User** kwenye mradi | Akaunti + Mradi katika Azure Portal |

**Jambo kuu:** Azure `Owner` na `Contributor` majukumu hushughulikia tu ruhusa za *usimamizi* . Unahitaji ruhusa **Azure AI User** (au jukumu la juu zaidi) kwa *vitendo vya data* kama vile `agents/write` vinavyohitajika kuunda na kusambaza mawakala.

1. Fungua [portal.azure.com](https://portal.azure.com).
2. Tafuta jina la **mradi wako wa Foundry** → bofya matokeo yenye aina ya **"mradi wa Foundry Toolkit"** (SI akaunti kuu).
3. Bofya **Udhibiti wa ufikiaji (IAM)** kwenye menyu ya kushoto.
4. Bofya **+ Ongeza** → **Ongeza jukumu la ufikiaji**.
5. **Kichupo cha jukumu:** Tafuta **Azure AI User**, ulichague, kisha ubofye **Inayofuata**.
6. **Kichupo cha wanachama:** Chagua **Mtumiaji, kikundi, au mkuu wa huduma** → bofya **+ Chagua wanachama** → tafuta na ujichague → bofya **Chagua**.
7. Bofya **Kagua + teua** → **Kagua + teua** tena.
8. **Subiri dakika 1–2** ili mabadiliko yaanze kutumika.

> **Kwa nini jukumu hili?** Azure `Owner`/`Contributor` hutoa ruhusa za usimamizi pekee. Jukumu la **Azure AI User** hutoa ruhusa ya `agents/write` kitendo cha data kinachohitajika kuunda na kusambaza mawakala. Tazama [hati za Foundry RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Ukurasa wa Udhibiti wa Ufikiaji wa Azure Portal unaoonyesha ugawaji wa jukumu la Azure AI User](../../../../../translated_images/sw/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Njia B - Ndani ya mashine / kiwango cha bure (hakuna usajili wa Azure unaohitajika)</strong></summary>

### Foundry Local

Foundry Local hukuwezesha kuendesha modeli za AI kwenye mashine yako mwenyewe — hakuna akaunti ya wingu inayohitajika. Unaweza kufikia modeli za Foundry Local ukitumia Foundry Toolkit kupitia katalogi ya modeli kama ifuatavyo:

1. Nenda kwenye kiendelezi cha Foundry Toolkit.
2. Katika urambazaji wa Foundry Toolkit nenda kwenye **Developer Tools** > na uchague **Model Catalog**
3. Katika dirisha jipya, chagua **local** kwenye upau wa urambazaji. 
4. Sogeza chini hadi **Phi 4 Mini,** na ubofye kitufe cha **kuongeza** dirisha ibukizi litaonekana likionyesha kuwa modeli inapakuliwa.
5. Baada ya modeli kupakuliwa, unaweza kuendelea na hatua inayofuata.

</details>

### ✅ Kituo cha ukaguzi


- [ ] `Ctrl+Shift+P` → "Foundry Toolkit" inaonyesha amri zinazopatikana
- [ ] Kiendelezi cha Foundry Toolkit kimesakinishwa na upau wa kando unapakiwa bila hitilafu
- [ ] VS Code inafunguka na kufanya kazi ipasavyo
- [ ] `python --version` inaonyesha 3.12+
- [ ] Ikoni ya Foundry Toolkit inaonekana kwenye Upau wa Shughuli wa VS Code
- [ ] **Njia A:** `az login` imefanikiwa, usajili unatumika
- [ ] **Njia B:** Foundry Local inafanya kazi (`foundry local status`)
- [ ] **Njia A:** Mradi wa Foundry unaonekana kwenye upau wa kando, modeli imesambazwa, jukumu la Azure AI User limeteuliwa
- [ ] **Njia B:** Foundry Local inafanya kazi ikiwa na modeli
- [ ] Umeandika **kiungo cha mwisho** na **jina la usambazaji wa modeli**



**Iliyotangulia:** [00 - Mahitaji ya Awali](00-prerequisites.md) · **Inayofuata:** [02 - Unda Wakala Mwenyeji →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->