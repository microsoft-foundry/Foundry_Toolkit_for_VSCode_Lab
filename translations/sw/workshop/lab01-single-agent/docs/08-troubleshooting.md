# Moduli 8 - Utatuzi wa Matatizo

Moduli hii ni mwongozo wa marejeleo kwa matatizo ya kawaida. Iweke alama na urudi wakati kitu kinakosekana.

---

## 1. Makosa ya ruhusa

### 1.1 `agents/write` ruhusa imetengwa

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Chanzo kikuu:** Ukosefu wa jukumu la `Azure AI User` kwenye ngazi ya **mradi**. Hili ndilo kosa #1 la warsha.

**Suluhisho:**
1. Fungua [portal.azure.com](https://portal.azure.com).
2. Tafuta jina la mradi wako wa Foundry → bonyeza matokeo ya aina **"Microsoft Foundry project"** (SIO akaunti mama).
3. **Udhibiti wa upatikanaji (IAM)** → **+ Ongeza** → **Ongeza uteuzi wa jukumu**.
4. Jukumu: **Mtumiaji wa Azure AI** → Ifuatayo.
5. Wanachama: Jichague wewe mwenyewe → Kagua + uteue → Kagua + uteue.
6. **Subiri dakika 1–2** → jaribu tena.

> **Kwa nini Mmiliki/Mchangiaji haitoshi:** Majukumu haya yanatoa vitendo vya *usimamizi* pekee. Operesheni za wakala zinahitaji `agents/write` *kitendo cha data*, ambacho kiko tu kwenye `Azure AI User`, `Azure AI Developer`, au `Azure AI Owner`. Angalia [nyaraka za RBAC za Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry).

### 1.2 `AuthorizationFailed` wakati wa utayarishaji

**Suluhisho:** Muombe msimamizi wako aweze kuteua **Mchangiaji** kwenye kikundi cha rasilimali, au aweze kuunda mradi kwa niaba yako na kukupa **Mtumiaji wa Azure AI** kwenye mradi huo.

### 1.3 `SubscriptionNotRegistered`

```bash
az provider register --namespace Microsoft.CognitiveServices
az provider show --namespace Microsoft.CognitiveServices --query "registrationState"
# Wait until: "Registered"
```

---

## 2. Makosa ya Docker

> Docker ni **hiari**. Haya yanahusu tu ikiwa Docker Desktop imewekwa na ugani unajaribu kujenga kwa ndani.

### 2.1 Daemon ya Docker haifanyi kazi

**Suluhisho:** Anzisha Docker Desktop → subiri hali ya "inayoendesha" → hakiki kwa kutumia `docker info` → jaribu tena.

### 2.2 Ujenzi unashindwa kwa makosa ya utegemezi

**Suluhisho:** Hakiki spelling ya `requirements.txt`, jaribu kwanza kwa ndani: `pip install -r requirements.txt`.

### 2.3 Kutolingana kwa jukwaa (Apple Silicon)

```bash
docker build --platform linux/amd64 -t myagent:v1 .
```

---

## 3. Makosa ya uthibitishaji

### 3.1 `DefaultAzureCredential` inashindwa

**Suluhisho (jaribu kwa mpangilio):**
1. `az login` (thibitisha tena)
2. `az account set --subscription "<id>"` (mwandiko sahihi wa usajili)
3. VS Code → Akaunti → Toka → Ingia tena
4. Hakiki: `az account get-access-token --resource https://cognitiveservices.azure.com`

### 3.2 Token inafanya kazi ndani lakini si mwenyeji

**Inatarajiwa:** Wakala wenyeji hutumia utambulisho uliosimamiwa na mfumo, si cheti chako. Ikiwa wakala mwenyeji anapata makosa ya uthibitishaji:
- Hakiki `AZURE_AI_MODEL_DEPLOYMENT_NAME` katika `agent.yaml` inaelekezwa kwa jina la utumiaji wa mfano wako (`FOUNDRY_PROJECT_ENDPOINT` huingizwa na Foundry wakati wa utekelezaji - usilitaje katika `agent.yaml`)
- Angalia kwamba utambulisho uliofadhiliwa wa mradi una ufikiaji wa mfano

---

## 4. Makosa ya mfano

### 4.1 Utumiaji wa mfano haupatikani

**Suluhisho:** Jina ni **linalotegemea herufi kubwa na ndogo**. Linganisha `.env` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` na jina halisi kwenye upau wa Foundry → Modeli.

### 4.2 Matokeo ya mfano yasiyotarajiwa

**Suluhisho:** Kagua `AGENT_INSTRUCTIONS` katika `main.py` (si kukatwa?). Jaribu mfano tofauti (`gpt-4.1` dhidi ya `gpt-4.1-mini`).

---

## 5. Makosa ya utekelezaji

### 5.1 Kukosa ruhusa ya kuvuta ACR

**Suluhisho:** Azure Portal → Rejista ya Kontena → Udhibiti wa upatikanaji (IAM) → Ongeza jukumu la **AcrPull** kwa utambulisho uliofadhiliwa wa mradi wa Foundry.

### 5.2 Wakala anashindwa kuanza (hubaki "Inasubiri" au "Imeshindwa")

Angalia kumbukumbu za kontena kwenye upau wa pembeni. Sababu za kawaida:

| Ujumbe wa Log | Suluhisho |
|-------------|-----|
| `ModuleNotFoundError` | Ongeza kifurushi kilichokosekana kwa `requirements.txt`, fanyazoezi upya |
| `ValueError: Missing required environment variables` | Thibitisha `AZURE_AI_MODEL_DEPLOYMENT_NAME` imetajwa ndani ya `agent.yaml` chini ya `environment_variables` na ina thamani, kisha fanyazoezi upya. `FOUNDRY_PROJECT_ENDPOINT` huingizwa na Foundry wakati wa utekelezaji |
| `Address already in use` | Hakikisha mchakato mmoja tu unafunga bandari 8088 |

### 5.3 Wakati wa utekelezaji umeishia

**Suluhisho:** Angalia muunganisho wa internet. Kwanza kabisa utekelezaji hutuma >100MB. Uko nyuma ya wakala (proxy)? Fafanua mipangilio ya wakala wa Docker Desktop.

---

## 6. Njia B - Foundry Lokal

### 6.1 Foundry Lokal haianzi

| Tatizo | Suluhisho |
|-------|-----|
| `foundry: command not found` | Sakinisha upya: `winget install Microsoft.FoundryLocal` |
| Rasilimali kidogo | Foundry Lokal inahitaji takriban 4GB za RAM huru. Funga programu nyingine. |
| Kupakua mfano kunashindwa | Angalia nafasi ya diski (moduli ni 2–8 GB). Jaribu tena: `foundry local models pull <name>` |

### 6.2 Makosa ya mfano wa Foundry Lokal

| Tatizo | Suluhisho |
|-------|-----|
| Majibu polepole | Inatarajiwa - modeli za ndani zinaendesha kwenye CPU isipokuwa unayo GPU. Kuwa mvumilivu. |
| Matokeo ya ubora duni | Jaribu mfano mkubwa ikiwa vifaa vyako vina uwezo. `phi-4-mini` ni usawa mzuri. |
| Muunganisho umekataliwa | Hakiki Foundry Lokal inaendesha: `foundry local status`. Anzisha upya ikiwa inahitajika. |

---

## 7. Marejeleo ya haraka: Majukumu ya RBAC

| Jukumu | Wigo | Hutoa |
|------|-------|--------|
| **Mtumiaji wa Azure AI** | Mradi | Vitendo vya data: `agents/write`, `agents/read` |
| **Mhandisi wa Azure AI** | Mradi/Akaunti | Vitendo vya data + uundaji wa mradi |
| **Mmiliki wa Azure AI** | Akaunti | Upatikanaji kamili + usimamizi wa majukumu |
| **Mchangiaji** | Usajili/Kikundi cha Rasilimali | Vitendo vya usimamizi tu (**hapana** vitendo vya data) |
| **Mmiliki** | Usajili/Kikundi cha Rasilimali | Usimamizi + uteuzi wa majukumu (**hapana** vitendo vya data) |

---

## 8. Orodha ya kukamilisha warsha

| # | Kipengee | Moduli |
|---|------|--------|
| 1 | Mahitaji yaliyo wekwa na kuthibitishwa | [00](00-prerequisites.md) |
| 2 | Ugani wa Foundry Toolkit umewekwa, mradi umeunganishwa (au Njia B imepangiliwa) | [01](01-setup.md) |
| 3 | Wakala mwenyeji amejengwa | [02](02-create-hosted-agent.md) |
| 4 | `.env` umefanikiwa, maagizo yameandikwa, utegemezi umewekwa | [03](03-configure-and-code.md) |
| 5 | Wakala amejaribiwa ndani - hali 3 za utendaji zimepitwa | [04](04-test-locally.md) |
| 6 | Utekelezaji umefanyika kwenye Foundry (Njia A pekee) | [05](05-deploy-to-foundry.md) |
| 7 | Vipimo vya kesi za pembeni/usalama vinafaa kwenye wingu (Njia A pekee) | [06](06-verify-in-playground.md) |
| 8 | Muhtasari umekaguliwa, hatua zinazofuata zimebainishwa | [07](07-summary.md) |

---

**Iliyotangulia:** [07 - Muhtasari](07-summary.md) · **Nyumbani:** [Workshop README](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->