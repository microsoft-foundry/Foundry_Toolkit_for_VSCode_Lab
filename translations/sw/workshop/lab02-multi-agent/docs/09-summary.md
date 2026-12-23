# Moduli 9 - Muhtasari & Hatua Zifuatazo

⏱️ ~5 dakika

**Hongera!** Umejenga, kujaribu, na (ikiwa kwenye Njia A) kupeleka mtiririko wa kazi wa mawakala wengi ukitumia Microsoft Foundry na Foundry Toolkit kwa VS Code.

---

## Umejenga nini

**Mchakato wa Resume → Ulinganifu wa Kazi** - mtiririko wa kazi wa mawakala wengi uliowekwa mwenyeji ambao:
- Unapokea resume + maelezo ya kazi kupitia HTTP (`POST /responses`)
- Unaendesha mawakala wanne maalum katika mfululizo wa hatua - kila wakala hunakili data ambayo mtangulizi wake anahitaji
- Unarudisha alama ya ulinganifu (0–100 na mgawanyiko), orodha ya upungufu wa ujuzi na vyeti, na ramani ya kujifunza iliyobinafsishwa yenye viungo halisi vya Microsoft Learn kwa kila upungufu
- Unaita seva ya MCP ya Microsoft Learn (`https://learn.microsoft.com/api/mcp`) ili kupata rasilimali rasmi za kujifunza kwa kila upungufu ulioainishwa
- Unaendesha kama wakala mmoja aliyopakiwa kwenye kontena katika Microsoft Foundry Agent Service

---

## Dhana kuu zilizojifunza

| Dhana | Ulizofanyia mazoezi |
|---------|-------------------|
| **Mpangilio wa mawakala wengi** | `WorkflowBuilder` mfululizo wa hatua na `add_edge()` |
| **Utaalam wa wakala** | Wakala wanne maalum wanafaa zaidi kuliko wakala mmoja wa matumizi ya jumla |
| **Mfano wa Kuhamisha Maudhui** | ResumeParser hufanya kazi pia kama njia ya kupeleka - huhifadhi maandishi ya JD katika sehemu ya `[JOB DESCRIPTION PASS-THROUGH]` ili mawakala wa chini ya mtiririko wapate kufikia (inahitajika kwa sababu `context_mode="last_agent"` inamaanisha kama si `start_executor` tu ndiye anaona ujumbe wa mtumiaji wa asili) |
| **Mfano wa Uhamisho wa Maudhui** | Wakala wa JD hupeleka `[PARSED RESUME PASS-THROUGH]` mbele ili MatchingAgent apate wasifu wote; huzuia kuwasha mara mbili kwa mantiki ya OR ambayo michoro ya fan-in husababisha |
| **Muunganiko wa zana ya MCP** | `@tool` + `streamable_http_client` kuitisha seva ya MCP ya nje |
| **Mzunguko wa huduma ya Wakala aliyetawazwa** | Anza → Sanidi → Jaribu ndani ya ndani → Peleka → Thibitisha katika mtandao |
| **`context_mode="last_agent"`** | Kila mtekelezaji anaona matokeo tu ya mtangulizi wake wa moja kwa moja |
| **Mtiririko wa kazi wa Foundry Toolkit** | Msaidizi wa kujenga, Mpelelezi wa Wakala, Muenzi wa Mtiririko wa Kazi, peleka kwa bonyeza moja |

---

## Ulimaliza nini

<details open>
<summary><strong>🅰️ Njia A - Usajili wa Foundry</strong></summary>

- [x] Thibitisha usanidi wa Kiwanda 01: mradi, mfano, na RBAC bado vinaendelea
- [x] Umeunda mradi wa mawakala wengi kwa kutumia kiolezo cha Mitiririko ya Kazi
- [x] Umeandika maagizo ya wakala wanne (ResumeParser, Wakala wa JD, MatchingAgent, GapAnalyzer)
- [x] Umeunganisha zana ya MCP ya Microsoft Learn na `streamable_http_client`
- [x] Umeunganishwa mchoro wa mtiririko wa kazi na `WorkflowBuilder` (mfululizo wa hatua na uhamisho wa maudhui)
- [x] Umejaribu ndani ya ndani na majaribio mawili ya moshi (Mpelelezi wa Wakala) - alama ya kufaa, kadi za mapungufu, na viungo vya MCP
- [x] Umepeleka kwenye Foundry Agent Service (imekwazwa kwenye kontena, kujitambua kusimamiwa)
- [x] Umetathmini katika uwanja wa majaribio mtandaoni - muundo unavyoendana na matokeo ya ndani ya ndani

</details>

<details open>
<summary><strong>🅱️ Njia B - Foundry Local</strong></summary>

- [x] Thibitisha usanidi wa Kiwanda 01: Foundry Local inaendesha na mfano wa ndani
- [x] Umeunda mradi wa mawakala wengi kwa kutumia kiolezo cha Mitiririko ya Kazi
- [x] Umeandika maagizo ya wakala wanne na kuunganisha mchoro wa mtiririko wa kazi
- [x] Umeunganisha zana ya MCP ya Microsoft Learn
- [x] Umejaribu ndani ya ndani na majaribio mawili ya moshi
- [x] Umehakiki tabia ya mawakala wengi bila kuhitaji rasilimali za mtandao

</details>

---

## Hatua zifuatazo

### Endelea kujifunza

| Rasilimali | Maelezo |
|----------|-------------|
| **[Marejeleo ya Agent Framework SDK](https://learn.microsoft.com/agent-framework/)** | Hati za API za `agent-framework-foundry`, `WorkflowBuilder`, `AgentExecutor` |
| **[Katalogi ya zana ya MCP](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)** | Unganisha mawakala na seva wengine wa MCP (Bing, GitHub, maalum) |
| **[Ongeza maarifa (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Waweke wakala kwenye nyaraka, hifadhidata za vekta, au utafutaji wa Bing |
| **[Tathmini za Foundry](https://learn.microsoft.com/azure/foundry/concepts/evaluation-overview)** | Pima ubora wa wakala kwa kiwango kikubwa kwa tathmini za kiotomatiki |
| **[Nyaraka za Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | Marejeleo kamili ya jukwaa |
| **[Foundry Toolkit - Mabadiliko](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Kumbukumbu za toleo na mabadiliko |

### Mawazo ya kuongeza mtiririko huu wa kazi

- **Ongeza wakala wa 5** - Kocha wa mahojiano anayeleta maswali yanayoweza kuulizwa kulingana na ripoti ya mapungufu
- **Ongeza zana ya kuhimiza Bing** - Mruhusu Wakala wa JD kutafuta matangazo ya kazi yanayofanana ili kuimarisha mahitaji
- **Unganisha na hifadhidata ya maombi** - Vuta wasifu wa wagombea kutoka hifadhidata kwa kutumia `@tool` maalum
- **Jaribu mifano tofauti** - Linganisha ubora na uchelewa wa matokeo ya `gpt-4.1` dhidi ya `gpt-4.1-mini`
- **Tathmini kwa Foundry** - Tumia kipengele cha Tathmini kupima ripoti za kufaa dhidi ya seti ya dhahabu

### Kwa watumiaji wa Njia B: Boreshaji kwa utawishaji wa wingu

Unapokuwa tayari kupeleka kwenye wingu:
1. Pata usajili wa Azure ([azure.microsoft.com/free](https://azure.microsoft.com/free/))
2. Maliza [Kiwanda 01, Moduli 01](../../lab01-single-agent/docs/01-setup.md) (tengeneza mradi, peleka mfano, kagua RBAC)
3. Sasisha `.env` yako kwa anwani ya mradi wa Foundry na jina la utawishaji wa mfano
4. Endelea kutoka [Moduli 06 - Peleka kwenye Foundry](06-deploy-to-foundry.md)

---

## Safisha rasilimali (hiari)

Ikiwa unataka kuondoa rasilimali za Azure zilizoundwa wakati wa warsha hii:

### Chaguo 1: Futa kundi la rasilimali (huondoa kila kitu)

```powershell
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Chaguo 2: Futa tu wakala aliyepakiwa mwenyeji

1. Fungua [ai.azure.com](https://ai.azure.com) → mradi wako → **Jenga** → **Mawakala**.
2. Tafuta **PersonalCareerCopilot** → bonyeza **Futa**.

### Chaguo 3: Futa utawishaji wa mfano

1. Katika bar ya Foundry upande, panua mradi wako → **Mifano**.
2. Bonyeza kulia utawishaji wa mfano → **Futa**.

> **Kumbuka gharama:** Mawakala waliohifadhiwa huwa na gharama tu wanapokuwa wakifanya kazi. Ukizuia au kufuta wakala, hakuna malipo yanayoendelea. Utawishaji wa mfano unaweza kuwa na gharama ndogo kwa uwezo uliotengwa - uufute kama umemaliza.

---

**Iliyotangulia:** [08 - Kutatua matatizo](08-troubleshooting.md) · **Nyumbani:** [Lab 02 README](../README.md) · [Nyumbani Warsha](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->