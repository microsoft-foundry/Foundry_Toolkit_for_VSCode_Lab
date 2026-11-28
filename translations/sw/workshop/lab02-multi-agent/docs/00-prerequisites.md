# Moduli 0 - Utangulizi

⏱️ ~10 min

> [!WARNING]
> **Muhtasari & Vizingiti:** [Wakala Waliopangwa](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) kwa sasa wako katika **muhtasari wa umma** - hawapendekezwi kwa mzigo wa uzalishaji. Baadhi ya vipengele vilivyoonyeshwa katika warsha hii vinaweza kubadilika wakati huduma inapokaribia GA.

## Kile utakachojenga

Katika maabara hii, unaongeza ujuzi wa wakala mmoja kutoka Lab 01 ili kujenga **mchoro wa kazi wa wakala wengi** - Mwandiko wa Resume → Mtathmini wa Ufai wa Kazi.

Unaweka **wasifu** na **maelezo ya kazi**. Wakala wanne maalum huchakata ingizo hili kwa mlolongo, kisha hurudisha:
- Alama ya ufaulu (0–100 pamoja na mgawanyo wa alama)
- Orodha ya tofauti za ujuzi na vyeti
- Ramani ya kujifunza inayobinafsishwa yenye viungo halisi vya Microsoft Learn kwa kila pengo

**Mchoro wa kazi hutumia:**
- **Mfumo wa Wakala wa Microsoft** - `WorkflowBuilder` kwa kupanga mlolongo wa mtiririko kazi
- **Foundry Toolkit kwa VS Code** - kuanzisha, kujaribu kwa eneo, kuweka mstari
- **Mfano wa AI** (mfano, `gpt-4.1-mini`) - hutumiwa na wakala wote wanne
- **Seva ya Microsoft Learn MCP** - hutoa viungo halisi vya rasilimali za kujifunza kwa kila pengo la ujuzi

---

## Chagua njia yako

> ⚠️ **Endelea na njia ile ile uliyotumia katika Lab 01.**

<details open>
<summary><strong>🅰️ Njia A - Cloud ya Azure (inahitaji usajili wa Azure)</strong></summary>

| | Maelezo |
|---|---|
| **Hii ni kwa nani?** | Umehitimisha Lab 01 ukitumia usajili wa Azure |
| **Mfano** | Azure OpenAI kupitia Foundry (mfano, `gpt-4.1-mini`) |
| **Moduli zilizoshughulikiwa** | Moduli zote (00–09) |
| **Kuweka mstari kwenye cloud?** | ✅ Ndiyo - kuweka mstari kamili kutoka mwanzo hadi mwisho |

</details>

<details open>
<summary><strong>🅱️ Njia B - Foundry Local (hakuna usajili wa Azure unaohitajika)</strong></summary>

| | Maelezo |
|---|---|
| **Hii ni kwa nani?** | Umehitimisha Lab 01 ukitumia Foundry Local |
| **Mfano** | Foundry Local (bure, inaendeshwa kwenye mashine yako) |
| **Moduli zilizoshughulikiwa** | Moduli 00–05 (ruka 06–07 - kuweka mstari & kuthibitisha cloud) |
| **Kuweka mstari kwenye cloud?** | ❌ Hapana - majaribio ya eneo tu kupitia Agent Inspector |

</details>

---

## Ukaguzi wa Lab 01

Lab 02 inaendelea moja kwa moja kwa Lab 01. Maliza Lab 01 kabla ya kuanza hapa.

Bado hujafanya Lab 01? Anza hapa: [Lab 01 - Utangulizi](../../lab01-single-agent/docs/00-prerequisites.md)

<details open>
<summary><strong>🅰️ Njia A - Cloud ya Azure</strong></summary>

```powershell
az account show --query "{name:name, id:id}" --output table
```

Ikiwa hii itashindwa, endesha `az login`. Kisha thibitisha katika VS Code:

1. `Ctrl+Shift+P` → andika **Foundry Toolkit** → thibitisha amri zinaonekana.
2. Bonyeza ikoni ya **Foundry Toolkit** → mradi wako na mfano uliowekwa mstari vinaonyesha **Imefanikiwa**.

![Upau wa Foundry Toolkit unaoonyesha mradi chini ya Rasilimali Zangu, na kichaguo cha Kubadili mradi / Unda mradi kikiwa wazi](../../../../../translated_images/sw/00-foundry-sidebar-project-model.51036e8b9386e1f4.webp)

> **RBAC:** Umepewa **Mtumiaji Foundry** katika Lab 01. Ikiwa unahitaji kumnyakua tena, ona [Lab 01, Moduli 1](../../lab01-single-agent/docs/01-setup.md#deploy-a-model--assign-rbac). Jukumu hili lilikuwa linajulikana kama **Mtumiaji Azure AI** - ruhusa zile zile.

</details>

<details open>
<summary><strong>🅱️ Njia B - Foundry Local</strong></summary>

```powershell
Invoke-WebRequest -Uri "http://localhost:5273/v1/health" -UseBasicParsing | Select-Object StatusCode
```

Kinachotarajiwa: `StatusCode: 200`. Ikiwa haipo, anzisha tena Foundry Local kutoka upau wa Foundry Toolkit.

> Uendeshaji wote unafanyika kwenye mashine yako. Simu moja tu ya kutoka ni zana ya MCP kwenda `https://learn.microsoft.com/api/mcp`.

</details>

---

## Kilichopo kipya katika Lab 02

| | Lab 01 | Lab 02 |
|--|--------|--------|
| Wakala | 1 | 4 (mlolongo kwa kutumia WorkflowBuilder) |
| Kiolezo cha kuanzisha | Msingi - Mfumo wa Wakala | Mchoro wa Kazi - Mfumo wa Wakala |
| Kifurushi kipya | - | `mcp` |
| Uratibu | Wakala mmoja wa mazungumzo | Mlolongo wa mtiririko wa kazi (WorkflowBuilder) |
| Zana mpya | - | `search_microsoft_learn_for_plan` (MCP) |

---

**Ifuatayo:** [01 - Elewa Muundo →](01-understand-multi-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->