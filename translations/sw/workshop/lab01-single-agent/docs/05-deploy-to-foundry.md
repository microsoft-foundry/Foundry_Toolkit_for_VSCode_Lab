# Moduli 5 - Tuma kwa Huduma ya Wakala wa Foundry

⏱️ ~10 dakika

> ⚠️ **Watumiaji wa Njia B:** Moduli hii inahitaji usajili wa Foundry. Ikiwa unatumia Foundry Local, ruka kwenye [Moduli 07 - Muhtasari](07-summary.md). Umefanikiwa kukamilisha mtiririko wa kazi wa maendeleo ya ndani!

Katika moduli hii, unatumia wakala wako aliyejaribiwa kwa ndani kwa Microsoft Foundry kama **Wakala Aliyehifadhiwa**. Utumiaji huu huunda picha ya kontena, huipakia kwenye Azure Container Registry, na huanzisha wakala katika miundombinu inayosimamiwa na Foundry.

### Mhimili wa utoaji

```mermaid
flowchart LR
    A["Dockerfile
    main.py"] -->|docker build| B["Container
    Image"]
    B -->|docker push| C["Azure Container
    Registry (ACR)"]
    C -->|register agent| D["Foundry Agent
    Service"]
    D -->|start container| E["/responses
    endpoint ready"]

    style A fill:#9B59B6,color:#fff
    style B fill:#9B59B6,color:#fff
    style C fill:#E67E22,color:#fff
    style D fill:#3498DB,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## Ukaguzi wa mahitaji kabla

Kabla ya kutuma, hakikisha:

- [ ] Wakala anapita kwenye hali zote 3 za ndani kutoka [Moduli 04](04-test-locally.md)
- [ ] Una nafasi ya **Mtumiaji wa Azure AI** katika ngazi ya mradi ([Moduli 01, Weka RBAC](01-setup.md#deploy-a-model--assign-rbac))
- [ ] Umeingia kwenye Azure katika VS Code (ikoni ya Akaunti inaonyesha jina lako)

---

## Hatua 1: Anzisha utoaji

### Chaguo A: Tumia kutoka kwa Mchunguzi wa Wakala (inapendekezwa)

Ikiwa Mchunguzi wa Wakala umefunguliwa (kutoka kwa majaribio):
1. Bonyeza kitufe cha **Tuma** upande wa juu kulia (ikoni ya wingu ↑).

### Chaguo B: Tumia kutoka kwenye Mkusanyiko wa Amri

1. Bonyeza `Ctrl+Shift+P` → **Foundry Toolkit: Tuma Wakala Aliyehifadhiwa**.

---

## Hatua 2: Sanidi utoaji

Mwongozo utakuliza:

![Usanidi wa Mradi](../../../../../translated_images/sw/05-foundry-project-setup.ca6ad16a6484e054.webp)

| Mahitaji | Uteuzi |
|--------|-----------|
| **Usajili** | Usajili wako wa Azure |
| **Mradi lengwa** | Mradi wako wa Foundry (mfano, `workshop-agents`) |

Bonyeza **next** kusanidi wakala wako.

![Usanidi wa Msingi](../../../../../translated_images/sw/05-configure-basics.4d5f3d6b0d96f033.webp)

| Mahitaji | Uteuzi |
|--------|-----------|
| **Njia ya utoaji** | Kontena |
| **Kumbukumbu ya kontena** | **ACR chaguomsingi** (Microsoft Foundry huunda na kusimamia moja kwa ajili yako) |
| **Tuma kwa** | Wakala Mpya (jina, `executive-summary-agent`) |

Bonyeza **next** kukagua na kutuma wakala wako.

![Kagua na tuma](../../../../../translated_images/sw/05-review-deploy.12b449d426bff886.webp)

| Mahitaji | Uteuzi |
|--------|-----------|
| **CPU na kumbukumbu** | **Msingi 0.5 CPU cores, 1.0 Gi kumbukumbu** (chaguomsingi - ya kutosha kwa warsha) |

---

## Hatua 3: Tuma na fuatilia

1. Bonyeza **Tuma**.
2. Angalia paneli ya **Matokeo** (chagua **Microsoft Foundry** kutoka kwenye orodha ya kushuka).
3. Utoaji huenda kupitia hatua hizi:
   - **Ujenzi wa Docker** - huunda kontena kutoka kwa Dockerfile yako
   - **Kupakia Docker** - hupeleka picha kwenye ACR (dakika 1–3 kwa utoaji wa kwanza)
   - **Usajili wa wakala** - huunda wakala aliyehifadhiwa katika Foundry
   - **Kuanza kontena** - huanza kwa utambulisho unaosimamiwa mfumo

4. Ukimaliza, taarifa inaonekana:
   > **executive-summary-agent imetumwa kwa mafanikio.** `View logs` `Run agent`

5. Bonyeza **Endesha wakala** kufungua Uwanja wa Wakala.

![Ufanisi wa utoaji unaoonyesha Uwanja wa Wakala na hali ya Kuendesha](../../../../../translated_images/sw/05-deployed-asset.b59e6a5eef31c0b1.webp)

### Thamani za hali ya utoaji

| Hali | Maana |
|--------|---------|
| **Inaendesha** | Kontena iko tayari, wakala anajibu |
| **Inasubiri** | Kontena inaanza - subiri sekunde 30–60 |
| **Imeshindwa** | Angalia magogo (wona utatuzi hapa chini) |

---

## Makosa ya kawaida ya utoaji

| Kosa | Sababu kuu | Suluhisho |
|-------|-----------|-----|
| `agents/write` ruhusa imkatalie | Nafasi ya **Mtumiaji wa Azure AI** haipo kwa ngazi ya mradi | [Sehemu ya 01, Tenga RBAC](01-setup.md#deploy-a-model--assign-rbac) |
| Docker haijanawishwa | Docker Desktop haijaanza | Anzisha Docker Desktop → thibitisha `docker info` |
| Uidhinishaji wa ACR | Kitambulisho kimesimamiwa hakiwezi kuvuta picha | Angalia [Sehemu ya 08 - Utatuzi wa matatizo](08-troubleshooting.md) |

---

### ✅ Kituo cha Ukaguzi

- [ ] Usambazaji umekamilika bila makosa
- [ ] Wakala anaonekana kwenye kichupo cha **Wakala Aliyehifadhiwa** wakati unabonyeza **Wakala** chini ya mradi wako katika upande wa Foundry Toolkit
- [ ] Hali ya kontena inaonyesha **Inakimbia**
- [ ] Kichupo cha Eneo la Wakala kimefunguliwa kinaonyesha maelezo ya wakala na anwani ya mwisho wa huduma

---

**Iliyopita:** [04 - Jaribu Kwenye Kompyuta](04-test-locally.md) · **Ijayo:** [06 - Thibitisha katika Eneo la Mchezo →](06-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->