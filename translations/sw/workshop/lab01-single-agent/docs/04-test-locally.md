# Moduli ya 4 - Kujaribu Kwenye Kompyuta Yako

⏱️ ~dakika 10

Katika moduli hii, utaendesha wakala wako kwenye kompyuta yako na kuthibitisha kuwa anafanya kazi ipasavyo kwa kutumia **majaribio ya utendaji ya hali ya kawaida**. Utatumia Agent Inspector (kiolesura cha kuona) au simu za HTTP za moja kwa moja ili kuthibitisha kuwa wakala hutoa majibu yaliyopangwa na sahihi.

### Mtiririko wa majaribio ya ndani

```mermaid
flowchart TD
    A["Start agent server"] --> B["Open Agent Inspector"]
    B --> C["Send test input"]
    C --> D["Agent produces 
    structured output"]
    D --> E["Validate output 
    against expected behavior"]
    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## Chaguo la 1: Bonyeza F5 - Tatua hitilafu kwa Agent Inspector (inapendekezwa)

### Anzisha kitatuzi

1. Fungua **executive-summary-agent/** folda moja kwa moja katika VS Code (`File → Open Folder`).
2. Fungua **Run and Debug** paneli (`Ctrl+Shift+D`).
3. Chagua **Debug Local Agent HTTP Server** kwenye menyu kunjuzi.
4. Bonyeza **F5** (au ubofye ▶ Start Debugging).

> ⚠️ **Muhimu: Chagua Kifasiri chako cha Python**
> Ukipata "ModuleNotFoundError" au kitatuzi kikashindwa kuanza, lazima uelekeze VS Code kutumia mazingira yako pepe:
  > 1. Bonyeza `Ctrl+Shift+P` $\rightarrow$ andika **Python: Select Interpreter**.
  > 2. Chagua kifasiri kilicho katika `.venv` folda ya mradi wako (kwa mfano, `.\.venv\Scripts\python.exe` kwenye Windows).
  > 3. Anzisha upya kipindi cha utatuzi.
> Ikiwa bado unapata hitilafu, sasisha faili yako mwenyewe `tasks.json` kama ifuatavyo:
  > 1. Nenda kwenye `.vscode/tasks.json` faili
  > 2. Nenda kwenye kazi yenye lebo: `Run Agent HTTP Server`
  > 3. Sasisha thamani ya amri kama ifuatavyo:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### Kitakachotokea

1. Seva ya HTTP inaanza kwenye `http://localhost:8088/responses`.
2. Paneli ya **Agent Inspector** hufunguka kiotomatiki - kiolesura cha mazungumzo cha kuona cha majaribio.
3. Vituo vya kusimama vimewashwa katika `main.py`.

Angalia Terminal ili kuona:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **Ikiwa Agent Inspector haifunguki:** Bonyeza `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector imeunganishwa kwenye localhost:8088 ikionyesha jibu la Executive Summary](../../../../../translated_images/sw/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *Picha ya skrini inaweza kuonyesha chapa ya zamani ya 'AI TOOLKIT' kutoka toleo la awali la kiendelezi.*

---

## Chaguo la 2: Jaribu kupitia Terminal (mbadala)

Anzisha wakala kwenye terminali moja, kisha tuma maombi kutoka nyingine:

```bash
# Terminal 1: Start agent
cd executive-summary-agent/
source .venv/bin/activate
python main.py
```

```bash
# Terminal 2: Send test (curl)
curl -sS -X POST http://localhost:8088/responses \
  -H "Content-Type: application/json" \
  -d '{"input": "The API latency increased due to thread pool exhaustion caused by sync calls in v3.2.", "stream": false}'
```

---

## Majaribio ya hali: Uthibitishaji wa utendaji wa hali ya kawaida

Tekeleza **hali zote tatu** zilizo hapa chini. Hizi huthibitisha kuwa wakala wako hutoa matokeo sahihi, yaliyopangwa kwa miingizo halisi.

![Paneli ya Run and Debug ya VS Code ikionyesha Agent Inspector inayoendelea na jibu la executive summary](../../../../../translated_images/sw/04-local-testing.0c9b1b37b14b0b25.webp)

### Hali ya 1: Tukio la IT - Kuongezeka kwa muda wa kusubiri wa API

**Ingizo:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**Tabia inayotarajiwa:**
- ✅ Inafuata muundo wa "Executive Summary" (Kilichotokea / Athari kwa biashara / Hatua inayofuata)
- ✅ Hakuna lugha ya kiufundi (hakuna "thread pool", hakuna "/orders", hakuna "v3.2")
- ✅ Inaeleza wazi athari kwa biashara (kwa mfano, watumiaji walikumbwa na ucheleweshaji)
- ✅ Inajumuisha hatua inayofuata (kwa mfano, marekebisho yametekelezwa, ufuatiliaji unaendelea)

---

### Hali ya 2: Bomba la Data - Hitilafu ya ETL

**Ingizo:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**Tabia inayotarajiwa:**
- ✅ Inatoa muhtasari wa hitilafu ya kusasisha data kwa lugha rahisi
- ✅ Inataja athari kwa dashibodi ya APAC
- ✅ Inajumuisha hatua inayofuata ya kurekebisha tatizo
- ✅ HAITAJI "ETL", "schema", wala istilahi nyingine za kiufundi

---

### Hali ya 3: Usalama - Kitambulisho kilichofichuliwa

**Ingizo:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**Tabia inayotarajiwa:**
- ✅ Inaeleza suala la usalama wa/kitambulisho kwa lugha inayoeleweka na wasimamizi
- ✅ Inabainisha hatari inayoweza kutokea (ufikiaji usioidhinishwa)
- ✅ Inataja hatua ya kurekebisha tatizo (kubadilisha kitambulisho, ukaguzi)
- ✅ HAITAJI istilahi kama "static analysis", "commit history", au "hardcoded"

---

## Vigezo vya uthibitishaji

Kwa kila hali, hakiki:

| # | Kigezo | Sharti la kufaulu |
|---|----------|---------------|
| 1 | **Muundo** | Jibu linatumia muundo wa "Executive Summary" wenye vidokezo vyote vitatu |
| 2 | **Lugha rahisi** | Hakuna lugha ya kiufundi ambayo msimamizi hawezi kuelewa |
| 3 | **Usahihi** | Muhtasari unaakisi ingizo - hakuna maelezo yaliyobuniwa |
| 4 | **Ufupi** | Jibu lina chini ya maneno 100 |
| 5 | **Hatua inayofuata** | Hatua au njia ya kupunguza athari imeelezwa wazi |

---

## Vidokezo vya utatuzi

| Tatizo | Suluhisho |
|-------|-----|
| Wakala haanzi | Kagua `.env` thamani, hakikisha venv imewashwa, endesha `pip install -r requirements.txt` |
| Jibu tupu au la jumla | Kagua maagizo katika `main.py` - hakikisha umbizo la matokeo limebainishwa |
| Jibu lina lugha ya kiufundi | Imarisha kanuni za "ondoa istilahi za kiufundi" katika maagizo |
| Agent Inspector haifunguki | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| Hitilafu za modeli katika Terminal | Thibitisha kuwa `AZURE_AI_MODEL_DEPLOYMENT_NAME` inalingana kikamilifu (herufi kubwa na ndogo zinazingatiwa) |

---

### ✅ Kituo cha ukaguzi

- [ ] Wakala huanza kwenye kompyuta yako bila hitilafu
- [ ] Agent Inspector hufunguka na kuonyesha kiolesura cha mazungumzo (ikiwa unatumia F5)
- [ ] **Hali ya 1** (tukio la IT) - Executive Summary iliyopangwa, bila lugha ya kiufundi
- [ ] **Hali ya 2** (bomba la data) - muhtasari unaofaa wenye athari kwa biashara
- [ ] **Hali ya 3** (tahadhari ya usalama) - mawasiliano yanayofaa kuhusu hatari
- [ ] Majibu yote yanafuata muundo wa matokeo uliobainishwa

> **Hifadhi majibu yako** (nakili au piga picha ya skrini) - utayalinganisha na matokeo ya wingu katika Moduli ya 06.

---

**Iliyotangulia:** [03 - Sanidi na Uandike Msimbo](03-configure-and-code.md) · **Inayofuata:** [05 - Peleka kwenye Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->