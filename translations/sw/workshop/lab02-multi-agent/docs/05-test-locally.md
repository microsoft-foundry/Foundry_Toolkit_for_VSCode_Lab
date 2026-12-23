# Moduli ya 5 - Jaribu Kwenye Kompyuta Yako

⏱️ ~dakika 15

Katika moduli hii, utaendesha mtiririko wa kazi wa mawakala wengi kwenye kompyuta yako, kuujaribu kwa kutumia Agent Inspector, na kuthibitisha kuwa mawakala wote wanne na zana ya MCP zinafanya kazi ipasavyo kabla ya kusambaza.

---

## Hatua ya 1: Anzisha seva ya wakala

### Chaguo A: Kutumia kazi ya VS Code (inapendekezwa)

1. Fungua `workshop/lab02-multi-agent/PersonalCareerCopilot/` kama folda yako ya VS Code.
2. Bonyeza `Ctrl+Shift+P` → andika **Tasks: Run Task** → chagua **Run Agent HTTP Server**.
3. Kazi hii huanzisha seva ikiwa debugpy imeunganishwa kwenye mlango `5679` na wakala kwenye mlango `8088`.
4. Subiri matokeo yaonyeshe ujumbe wa uanzishaji, kisha ujumbe wa seva yenyewe kuwa iko tayari (mistari mingine ya log itaonekana katikati):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### Chaguo B: Kutumia F5 (hali ya utatuzi)

1. Bonyeza `F5` → chagua **Debug Local Agent HTTP Server**.
2. Seva huanza ikiwa na uwezo kamili wa kutumia vituo vya kuvunja utekelezaji - ni muhimu kwa kukagua majibu ya MCP au matokeo ya wakala.

---

## Hatua ya 2: Fungua Agent Inspector

1. Bonyeza `Ctrl+Shift+P` → andika **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector hufunguka kama paneli ya VS Code iliyounganishwa na `http://localhost:8088`.
3. Unapaswa kuona kiolesura cha wakala kikiwa tayari kupokea ujumbe.

![Agent Inspector imefunguliwa na iko tayari - Playground inaonyesha ujumbe wa kukaribisha](../../../../../translated_images/sw/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Ikiwa Agent Inspector haitafunguka:** Hakikisha seva imeanza kikamilifu (unaona `Running on http://0.0.0.0:8088` log). Ikiwa mlango 5679 unatumika, tazama [Moduli ya 8 - Utatuzi wa Matatizo](08-troubleshooting.md).

---

## Hatua ya 2b: (Hiari) Fungua Workflow Visualizer

Foundry Toolkit inajumuisha **Workflow Visualizer** ya wakati halisi inayoonyesha jinsi mawakala wanavyoingiliana grafu inapotekelezwa. Hii ni muhimu hasa kwa utatuzi wa hitilafu wa mawakala wengi.

1. Bonyeza `Ctrl+Shift+P` → andika **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. Kichupo kipya cha VS Code hufunguka kikionyesha grafu ya utekelezaji ya moja kwa moja.
3. Unapotuma ujumbe katika Agent Inspector, visualizer husasishwa kiotomatiki - nodi za kijani zinaonyesha mawakala waliokamilika, na kingo zinazoonekana zikihuisha zinaonyesha data ikitiririka kati yao.

> **Mgongano wa mlango:** Ikiwa mlango wa visualizer tayari unatumika, ubadilishe katika Mipangilio ya VS Code → **Viendelezi** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## Hatua ya 3: Tekeleza majaribio ya awali

Tekeleza majaribio haya mawili kwa mpangilio. Kila jaribio hukagua sehemu nyingi zaidi za mtiririko wa kazi.

### Jaribio la 1: Wasifu wa kazi + maelezo ya kazi ya msingi

Bandika yafuatayo katika Agent Inspector:

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Muundo wa matokeo yanayotarajiwa:**

Jibu linapaswa kuwa na matokeo kutoka kwa mawakala wote wanne kwa mfuatano:

1. **Matokeo ya Resume Parser** - Sehemu mbili zenye lebo: `[PARSED RESUME]` (wasifu wa mgombea wenye ujuzi uliopangwa katika vikundi) na `[JOB DESCRIPTION PASS-THROUGH]` (maandishi halisi ya JD yanayotumwa kwa JD Agent)
2. **Matokeo ya JD Agent** - Mahitaji yaliyopangwa, huku ujuzi unaohitajika ukitenganishwa na ule unaopendelewa
3. **Matokeo ya Matching Agent** - Alama ya ulinganifu (0-100) pamoja na uchanganuzi, ujuzi unaolingana, ujuzi unaokosekana na mapengo
4. **Matokeo ya Gap Analyzer** - Kadi mahususi za mapengo kwa kila ujuzi unaokosekana, kila moja ikiwa na URL za Microsoft Learn

![Agent Inspector ikionyesha jibu kamili lenye alama ya ulinganifu, kadi za mapengo na URL za Microsoft Learn](../../../../../translated_images/sw/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Paneli ya majibu ya Agent Inspector ikionyesha nyenzo za kujifunzia zenye viungo vya Microsoft Learn](../../../../../translated_images/sw/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### Mambo ya kuthibitisha katika Jaribio la 1

| Kagua | Kinachotarajiwa | Limefaulu? |
|-------|----------|-------|
| Jibu lina alama ya ulinganifu | Nambari kati ya 0-100 yenye uchanganuzi | |
| Ujuzi unaolingana umeorodheshwa | Python, CI/CD (sehemu), n.k. | |
| Ujuzi unaokosekana umeorodheshwa | Azure, Kubernetes, Terraform, n.k. | |
| Kadi za mapengo zipo kwa kila ujuzi unaokosekana | Kadi moja kwa kila ujuzi | |
| URL za Microsoft Learn zipo | Viungo `learn.microsoft.com` halisi | |
| Hakuna ujumbe wa hitilafu kwenye jibu | Matokeo yaliyopangwa vizuri | |

### Jaribio la 2: Hali ya ukingoni - mgombea anayelingana kwa kiwango cha juu

Bandika wasifu wa kazi unaolingana kwa karibu na JD ili kuthibitisha kuwa GapAnalyzer hushughulikia hali za ulinganifu wa juu:

```
Resume:
Alex Chen
Senior Cloud Engineer with 7 years of experience.
Skills: Python, Azure (AKS, Functions, DevOps), Kubernetes, Terraform, CI/CD (GitHub Actions, Azure Pipelines), Go, Prometheus, Grafana, cost optimization.
Certifications: Azure Solutions Architect Expert, Azure DevOps Engineer Expert.
Led infrastructure migration to Azure for 3 enterprise clients.
Education: M.S. Computer Science, Tech University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Tabia inayotarajiwa:**
- Alama ya ulinganifu inapaswa kuwa **80+** (ujuzi mwingi unalingana)
- Kadi za mapengo zinapaswa kulenga kuboresha zaidi/utayari wa mahojiano badala ya kujifunza misingi
- Maelekezo ya GapAnalyzer yanasema: "Ikiwa ulinganifu >= 80, lenga kuboresha zaidi/utayari wa mahojiano"

---

## Hatua ya 4: Jaribu kwa kutumia data yako mwenyewe (hiari)

Jaribu kubandika wasifu wako wa kazi na maelezo halisi ya kazi. Hii husaidia kuthibitisha:

- Mawakala hushughulikia miundo tofauti ya wasifu wa kazi (wa mpangilio wa muda, wa ujuzi, mseto)
- JD Agent hushughulikia mitindo tofauti ya JD (vidokezo vya orodha, aya, muundo maalum)
- Zana ya MCP hurejesha nyenzo zinazofaa kwa ujuzi halisi
- Kadi za mapengo hubinafsishwa kulingana na historia yako mahususi

> **Faragha - Njia A (Foundry cloud):** Maandishi ya wasifu wako wa kazi na JD hutumwa kwenye utumaji wako wa Azure OpenAI kwa ajili ya uchakataji wa hitimisho. Hayarekodiwi wala kuhifadhiwa na miundombinu ya warsha. Tumia majina ya mfano (kwa mfano, "Jane Doe") ukipendelea.
>
> **Faragha - Njia B (Foundry Local):** Hitimisho la mawakala wote wanne hufanyika kikamilifu kwenye kifaa chako. Maandishi ya wasifu wako wa kazi na maelezo ya kazi **hayaondoki kamwe kwenye kompyuta yako**. Simu pekee ya nje ni ile ya zana ya MCP inayopata nyenzo kutoka `https://learn.microsoft.com/api/mcp`; hoja hiyo ina jina la ujuzi pekee, si data yako binafsi.

---

### Kituo cha ukaguzi

- [ ] Seva imeanza kwa mafanikio kwenye mlango `8088` (log inaonyesha `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector imefunguliwa na kuunganishwa na wakala
- [ ] Jaribio la 1: Jibu kamili lenye alama ya ulinganifu, ujuzi unaolingana/ujuzi unaokosekana, kadi za mapengo na URL za Microsoft Learn
- [ ] Jaribio la 2: Mgombea anayelingana kwa kiwango cha juu anapata alama ya 80+ na mapendekezo yanayolenga kuboresha zaidi
- [ ] Kadi zote za mapengo zipo (moja kwa kila ujuzi unaokosekana, hakuna kilichokatwa)
- [ ] Hakuna hitilafu au ufuatiliaji wa mrundikano kwenye terminal ya seva

---

**Iliyotangulia:** [04 - Miundo ya Uratibu](04-orchestration-patterns.md) · **Inayofuata:** [06 - Sambaza kwenye Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->