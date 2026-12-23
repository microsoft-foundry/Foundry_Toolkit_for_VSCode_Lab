# Maabara 02 - Mtiririko wa Kazi wa Wakala Wengi: Tathmini ya Muafaka wa Kazi kwa Wasifu

## Muhtasari

Katika maabara hii ya utekelezaji, utajenga **programu ya mawakala wengi inayozingatia mtiririko wa kazi** ukitumia Foundry Toolkit katika VS Code na kuizindua katika Huduma ya Wakala wa Microsoft Foundry.

**Kile utakachojenga:** Mtathmini Muafaka wa Kazi wa Wasifu unaochambua wasifu na maelezo ya kazi, ukipima ulinganifu, na kutengeneza ramani ya kujifunza inayobinafsishwa kwa kutumia rasilimali za Microsoft Learn.

---

## Miundo

```mermaid
flowchart TD
    A["User Input"] --> B["Resume Parser"]
    B -->|"[PARSED RESUME] + [JOB DESCRIPTION PASS-THROUGH]"| C["Job Description Agent"]
    C -->|"[JD REQUIREMENTS] + [PARSED RESUME PASS-THROUGH]"| D["Matching Agent"]
    D -->|fit report + gaps| E["Gap Analyzer + Microsoft Learn MCP"]
    E -->|fit score + roadmap| F["Output"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
    style F fill:#4A90D9,color:#fff
```

**Inafanyaje kazi:**
1. Mtumiaji anaweka nakala ya wasifu na maelezo ya kazi.
2. **ResumeParser** inachambua wasifu na kunakili maelezo ya kazi maneno kwa maneno sehemu ya `[JOB DESCRIPTION PASS-THROUGH]`.
3. **JD Agent** hutangaza mahitaji yaliyo na muundo kutoka sehemu hiyo, kisha hupeleka `[PARSED RESUME]` mbele kama `[PARSED RESUME PASS-THROUGH]`.
4. **MatchingAgent** analinganisha `[PARSED RESUME PASS-THROUGH]` na `[JD REQUIREMENTS]` na kutoa alama ya muafaka.
5. **GapAnalyzer** hungezea mapengo kuwa ramani ya vitendo na kupata viungo halisi vya Microsoft Learn kupitia MCP.

---

## Masharti ya awali

Kamilisha Maabara 01 kwanza:

- [Maabara 01 - Wakili Mmoja](../lab01-single-agent/README.md)

---

## Sehemu ya 1: Soma moduli kwa mpangilio

Angalia njia kamili ya kujifunza kwenye:

- [Nyaraka za Maabara 2 - Masharti ya awali](docs/00-prerequisites.md)
- [Nyaraka za Maabara 2 - Njia Kamili ya Kujifunza](docs/README.md)
- [Mwongozo wa kurusha PersonalCareerCopilot](PersonalCareerCopilot/README.md)

---

## Sehemu ya 2: Jenga na jaribu mtiririko wa kazi

1. Tumia mchawi wa Foundry Toolkit kuunda mradi unaotegemea mtiririko wa kazi.
2. Nakili sehemu za maelekezo na mchoro wa mtiririko wa kazi kutoka `PersonalCareerCopilot/main.py` kwenye eneo lako la kazi.
3. Endesha kwa ndani kwa kutumia Mpelelezi wa Wakala na hakiki mawakala wanne wote pamoja na zana ya MCP.
4. Sambaza wakala aliyepewa mwenyeji kwenye Foundry wakati majaribio ya ndani yanapopita.

---

## Mifumo ya upangaji

Maabara 02 inatumia **mnyororo wa mfuatano**: matokeo ya kila wakala hupokelewa na wakala anayefuata, na mtiririko wa kazi hurejesha jibu la mwisho la wakala. Mifumo miwili hufanya hili:

- **Mnyororo wa mfuatano** - `WorkflowBuilder` unaunganisha ResumeParser → JD Agent → MatchingAgent → GapAnalyzer kwa wito mmoja wa `add_edge()` kwa kila hatua
- **Upito wa maudhui** - kwa kuwa kila wakala anaona tu matokeo ya mtangulizi wake wa moja kwa moja, ResumeParser na JD Agent wanakili data ambayo mawakala walioko chini wanahitaji ndani ya sehemu zilizotambulishwa

Nyaraka pia zinaeleza kwa nini maabara haisitumii fan-out/fan-in, na jinsi ya kuongeza wakala mwingine kwenye mchoro.

Tazama [docs/04-orchestration-patterns.md](docs/04-orchestration-patterns.md).

---

**Awali:** [Maabara 01 - Wakili Mmoja](../lab01-single-agent/README.md) · **Rudi kwa:** [Nyumbani kwa Warsha](../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->