# Moduli 0 - Utangulizi

⏱️ ~10 dakika

> [!WARNING]
> **Mwonekano & Vizingiti:** [Wakala Walioandaliwa](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) kwa sasa wako katika **muonekano wa umma** - haipendekezwi kwa kazi za uzalishaji. Fahamu yafuatayo:
> - **Mikoa inayoungwa mkono ni michache** - angalia [upatikanaji wa mkoa](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) kabla ya kuunda rasilimali. Ikiwa uta-chagua mkoa usioungwa mkono, usambazaji utashindwa.
> - Kifurushi cha `agent-framework-foundry-hosting` bado kiko katika awamu ya kabla ya kutolewa - API zinaweza kubadilika kati ya matoleo.
> - Vizingiti vya Upana: mawakala waliowekwa mkononi wanaunga mkono nakala 0-5 (pamoja na upanuzi hadi sifuri).
> - Baadhi ya vipengele vinavyoonyeshwa katika warsha hii vinaweza kubadilika wakati huduma inapokwenda kuelekea GA.

## Kile utakachojenga

Katika warsha hii, utajenga wakala wa **"Eleza Kama Mimi Ni Mtendaji Mkuu"** - wakala wa AI aliyehifadhiwa mkononi anayechukua masasisho ngumu ya kiufundi na kuyaandika upya kama muhtasari wa kiutendaji kwa lugha nyepesi ya Kiingereza.

```mermaid
flowchart LR
    A["🧑‍💻 You send a\ntechnical update"] --> B["🤖 Executive Summary\nAgent"]
    B --> C["📝 Plain-English\nexecutive summary"]
```

**Wakala hutumia:**
- **Mfumo wa Wakala wa Microsoft** - kwa mantiki na muundo wa wakala
- **Chombo cha Foundry cha VS Code** - kwa kuunda muundo, kujaribu kwa karibu, na kusambaza
- **Mfano wa AI** (mfano, `gpt-4.1-mini/gpt-5-mini`) - kutoa muhtasari

Mwisho wa mazoezi haya, utakuwa na wakala anayeweza kufanya kazi ambaye unaweza kujaribu mara moja kwa kutumia Kichunguzi cha Wakala, na kwa hiari usambaze katika wingu.

---

## Wakala waliowekwa mkononi ni nini?

**Wakala aliyewekwa mkononi** ni wakala wa AI anayefanya kazi kama huduma iliyosimamiwa ndani ya Microsoft Foundry. Badala ya kusimamia miundombinu yako, unapakia nambari yako ya wakala ndani ya koni na Foundry inashughulikia upanuzi, uendeshaji, na kuufungulia kupitia kiunganio cha kawaida cha HTTP.

| Dhana | Maana yake |
|---------|--------------|
| **Wakala** | Nambari yako ya Python inayopokea ujumbe wa mtumiaji, kuita mfano wa AI, na kurejesha jibu lililo na muundo |
| **Waliowekwa** | Foundry inaendesha kontena yako kwa niaba yako - hakuna VMs, hakuna Kubernetes, hakuna miundombinu ya kusimamia |
| **Itifaki za majibu** | API ya kawaida ya HTTP (`POST /responses`) ambayo mteja yeyote anaweza kuitumia kuwasiliana na wakala wako |
| **Kichunguzi cha Wakala** | UI ya majaribio ya lokali (iliyojengwa kwenye Chombo cha Foundry) inayokuwezesha kuzungumza na wakala wako kabla ya kusambaza |

Katika warsha hii, utaanzia sifuri hadi kuwa wakala aliyeandaliwa kikamilifu - au itaishie tu kwa majaribio ya ndani ikiwa unapendelea.

---

## Chagua njia yako

> ⚠️ **Chagua njia moja kabla ya kuendelea.** Uamuzi wako unaamua zana gani utaweka na moduli gani zitahusika. Unaweza kubadilisha kutoka Njia B → Njia A baadaye ukipata usajili.

<details open>
<summary><strong>🅰️ Njia A - Azure wingu (inahitaji usajili wa Azure)</strong></summary>

| | Maelezo |
|---|---|
| **Kwa nani hii ni?** | Una usajili hai wa Azure na unaweza kuunda rasilimali za Foundry |
| **Mfano** | Azure OpenAI kupitia Foundry (mfano, `gpt-4.1-mini/gpt-5-mini`) |
| **Moduli zinazoshughulikiwa** | Moduli zote (00–07) |
| **Usambazaji hadi wingu?** | ✅ Ndiyo - usambazaji kamili wa mwanzo hadi mwisho |

</details>

<details open>
<summary><strong>🅱️ Njia B - Ndani / kiwango cha bure (hakuna usajili wa Azure unahitajika)</strong></summary>

| | Maelezo |
|---|---|
| **Kwa nani hii ni?** | MVPs, wanafunzi, au mtu yeyote asiye na upatikanaji wa Azure |
| **Mfano** | **Foundry Local** (bure, inaendeshwa kwenye mashine yako) |
| **Moduli zinazoshughulikiwa** | Moduli 00–04 (ruka usambazaji & uthibitisho wa wingu) |
| **Usambazaji hadi wingu?** | ❌ Hapana - majaribio ya ndani pekee kupitia Kichunguzi cha Wakala |

</details>

---

## Njia zote: Zana zinazohitajika

Sakinisha kila zana hapa chini. Baada ya kusakinisha, hakikisha zinatenda kwa kuendesha amri ya ukaguzi.

| # | Zana | Toleo | Sakinisha | Hakiki (Matokeo Yanayotarajiwa) |
|---|------|---------|---------|---------------------------|
| 1 | **Visual Studio Code** | Zaidi ya zote | [code.visualstudio.com](https://code.visualstudio.com/) | Hufunguka bila makosa |
| 2 | **Python** | 3.12 au zaidi| [python.org/downloads](https://www.python.org/downloads/) | `python --version` $\rightarrow$ `Python 3.12.x` |
| 3 | **Chombo cha Foundry kwa VS Code** | Zaidi ya zote | ID ya Extension: `ms-windows-ai-studio.windows-ai-studio` | Ikoni ya Foundry kwenye Bar ya Shughuli |
| 4 | **Upanuzi wa Python kwa VS Code** | Zaidi ya zote | ID ya Extension: `ms-python.python` | Imewekwa kwenye panela ya Extensions |

> [!TIP]
> **Vidokezo vya kitaaluma vya usakinishaji:**
> - **Njia ya Python (Windows):** Kila mara hakikisha umechagua **"Ongeza Python kwenye PATH"** kwenye skrini ya kwanza ya msakinishaji wa Python. Bila hili, `python` haitatambuliwa katika terminal yako.
> - **Matoleo mengi ya Python:** Ikiwa una Python 3.10 na 3.12 zimewekwa, tumia `python3.12 -m venv .venv` kuhakikisha toleo sahihi linatumika kwa mazingira yako ya virtual.
> - **Docker WSL 2 (Windows):** Wakati wa usakinishaji wa Docker Desktop, hakikisha **backend ya WSL 2** imeteuliwa. Docker na Hyper-V ni polepole na inaweza kusababisha matatizo na ujenzi wa kontena za Foundry.
> - **Docker haianzei?** Subiri sekunde 30-60 baada ya kuzindua Docker Desktop. Endesha `docker info` - kama unaona "Haikuwezekani kuunganishwa na daemon ya Docker," Docker bado inajizoea.
> - **Upanuzi wa VS Code havipaki?** Baada ya kusakinisha upanuzi, anzisha upya dirisha: `Ctrl+Shift+P` → `Developer: Reload Window`.

> **Watumiaji wa Windows:** Angalia **"Ongeza Python kwenye PATH"** wakati wa kusakinisha Python.



**Ifuatayo:** [01 - Usanidi →](01-setup.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->