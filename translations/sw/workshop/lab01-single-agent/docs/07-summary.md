# Moduli ya 7 - Muhtasari na Hatua Zinazofuata

⏱️ ~dakika 5

**Hongera!** Umeunda, umejaribu, na (ikiwa uko kwenye Njia A) umetumia wakala wa AI mwenyeji kwa kutumia Microsoft Foundry na Foundry Toolkit ya VS Code.

---

## Ulichounda

Wakala wa **"Eleza kana kwamba ninamweleza mtendaji mkuu"** ambaye:
- Hupokea ripoti za matukio ya kiufundi au masasisho ya shughuli kupitia HTTP (`POST /responses`)
- Huzitafsiri kuwa muhtasari wa kiutendaji kwa lugha rahisi
- Hufuata muundo wa matokeo uliopangwa (Kilichotokea / Athari kwa biashara / Hatua inayofuata)
- Hukataa maombi yasiyohusiana na mada na majaribio ya kudunga maagizo kwenye kidokezo
- Hufanya kazi kama wakala mwenyeji aliye kwenye kontena katika Microsoft Foundry Agent Service

---

## Dhana kuu ulizojifunza

| Dhana | Ulichofanyia mazoezi |
|---------|-------------------|
| **Usanifu wa Agent Framework** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` mchakato |
| **Mzunguko wa maisha wa wakala mwenyeji** | Kuunda muundo msingi → Kusanidi → Kujaribu ndani ya kompyuta → Kuweka → Kuthibitisha kwenye wingu |
| **Uhandisi wa kidokezo cha mfumo** | Jukumu, hadhira, muundo wa matokeo, kanuni, vikwazo vya usalama na mifano |
| **Tofauti kati ya ndani na mwenyeji** | Utambulisho (kitambulisho cha kibinafsi dhidi ya utambulisho unaodhibitiwa), sehemu ya mwisho, njia ya mtandao |
| **Mipaka ya usalama** | Ulinzi dhidi ya kudunga maagizo kwenye kidokezo, kuzingatia jukumu, kushughulikia hali za pembezoni kwa ustadi |
| **Mtiririko wa kazi wa Foundry Toolkit** | Kuunda mradi, kuweka modeli, kuunda muundo msingi wa wakala, Agent Inspector, kupeleka kwa kubofya mara moja |

---

## Ulichokamilisha

### Njia A (Usajili wa Foundry)

- [x] Uliweka Foundry Toolkit na kuunda mradi wa Foundry wenye modeli iliyowekwa
- [x] Uliunda muundo msingi wa wakala mwenyeji wenye muundo wa mradi uliotengenezwa kiotomatiki
- [x] Uliandika maagizo yaliyopangwa ya wakala yenye kanuni za usalama
- [x] Uliujaribu ndani ya kompyuta kwa kutumia hali 3 za utendaji (Agent Inspector)
- [x] Ulipeleka kwenye Foundry Agent Service (uliowekwa kwenye kontena)
- [x] Uliuthibitisha kwenye mazingira ya majaribio ya wingu kwa kutumia majaribio 4 ya hali za pembezoni za/usalama

### Njia B (Foundry Local)

- [x] Uliweka Foundry Toolkit kwa kutumia sehemu ya mwisho ya modeli ya ndani
- [x] Uliunda muundo msingi wa mradi wa wakala mwenyeji
- [x] Uliandika maagizo yaliyopangwa ya wakala yenye kanuni za usalama
- [x] Uliujaribu ndani ya kompyuta kwa kutumia hali 3 za utendaji
- [x] Ulihakiki tabia ya wakala bila kuhitaji rasilimali za wingu

---

## Hatua zinazofuata

### Endelea kujifunza

| Nyenzo | Maelezo |
|----------|-------------|
| **[Maabara ya 02 - Uratibu wa Mawakala Wengi](../../lab02-multi-agent/docs/README.md)** | Unda mtiririko wa kazi wa mawakala 4 (Tathmini ya Ulinganifu wa Wasifu na Kazi) kwa kutumia mifumo ya uratibu |
| **[Ongeza zana kwa wakala wako](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Unganisha API, hifadhidata au vitendaji maalum kupitia Katalogi ya Zana |
| **[Ongeza maarifa (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Weka msingi wa wakala wako kwa kutumia hati, hifadhi za vekta au utafutaji wa Bing |
| **[Hati za Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | Marejeleo kamili ya jukwaa |
| **[Marejeleo ya SDK ya Agent Framework](https://learn.microsoft.com/agent-framework/)** | Hati za API za `agent-framework` kifurushi |
| **[Foundry Toolkit - Nini Kipya](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Maelezo ya matoleo ya kiendelezi na kumbukumbu ya mabadiliko |

### Mawazo ya kupanua uwezo wa wakala wako

- **Ongeza zana ya tarehe** - Mruhusu wakala ajumuishe muktadha wa "hadi leo" kwenye muhtasari
- **Unganisha kwenye hifadhidata ya matukio** - Pata maelezo halisi ya matukio kupitia kitendaji cha zana
- **Ongeza zana ya kuweka msingi kwa Bing** - Mruhusu wakala atafute habari za hivi majuzi ili kuongeza muktadha
- **Jaribu modeli tofauti** - Linganisha `gpt-4.1` dhidi ya `gpt-4.1-mini` ubora wa matokeo
- **Tathmini kwa Foundry** - Tumia kipengele cha Tathmini kupima ubora wa wakala kwa kiwango kikubwa

### Kwa watumiaji wa Njia B: Boresha hadi uwekaji kwenye wingu

Ukiwa tayari kupeleka kwenye wingu:
1. Pata usajili wa Azure ([azure.microsoft.com/bila malipo](https://azure.microsoft.com/free/))
2. Kamilisha [Moduli ya 01, Usanidi](01-setup.md#step-2-set-up-based-on-your-access) (unda mradi, weka modeli, gawa RBAC)
3. Sasisha faili yako ya `.env` kwa sehemu ya mwisho ya mradi wa Foundry na jina la uwekaji wa modeli
4. Endelea kutoka [Moduli ya 05 - Peleka kwenye Foundry](05-deploy-to-foundry.md)

---

## Safisha rasilimali (si lazima)

Ukitaka kuondoa rasilimali za Azure zilizoundwa wakati wa warsha hii:

### Chaguo la 1: Futa kikundi cha rasilimali (huondoa kila kitu)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Chaguo la 2: Futa wakala mwenyeji pekee

1. Fungua [ai.azure.com](https://ai.azure.com) → mradi wako → **Build** → **Agents**.
2. Bofya wakala wako → bofya **Delete**.

### Chaguo la 3: Futa uwekaji wa modeli

1. Katika upau wa pembeni wa Foundry, panua mradi wako → **Models**.
2. Bofya kulia uwekaji wa modeli → **Delete**.

> **Dokezo kuhusu gharama:** Mawakala wenyeji hugharimu tu wanapokuwa wanafanya kazi. Ukisimamisha au kufuta wakala, hakuna gharama zinazoendelea. Uwekaji wa modeli unaweza kutozwa kiasi kidogo kwa uwezo uliotengwa - ufute ikiwa umemaliza kuutumia.

---

**Iliyotangulia:** [06 - Thibitisha katika Playground](06-verify-in-playground.md) · **Inayofuata:** [08 - Utatuzi wa matatizo (Marejeleo) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->