# Laboratórium 02 - Viacagentový pracovný postup: Hodnotiteľ zhody životopisu a pracovnej pozície

## Prehľad

V tomto praktickom laboratóriu si vybudujete **viacagentovú aplikáciu založenú na pracovnom postupe** pomocou Foundry Toolkit vo VS Code a nasadíte ju do Microsoft Foundry Agent Service.

**Čo vytvoríte:** hodnotiteľ zhody životopisu a pracovnej pozície, ktorý rozoberie životopis a popis práce, ohodnotí zhodu a vytvorí personalizovanú vzdelávaciu cestu pomocou zdrojov Microsoft Learn.

---

## Architektúra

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

**Ako to funguje:**
1. Používateľ vloží životopis a popis práce.
2. **ResumeParser** rozoberie životopis a presne skopíruje popis práce do sekcie `[JOB DESCRIPTION PASS-THROUGH]`.
3. **JD Agent** extrahuje štruktúrované požiadavky z prechodu, potom posiela `[PARSED RESUME]` ďalej ako `[PARSED RESUME PASS-THROUGH]`.
4. **MatchingAgent** porovnáva `[PARSED RESUME PASS-THROUGH]` s `[JD REQUIREMENTS]` a vytvára skóre zhody.
5. **GapAnalyzer** premení medzery na praktickú cestovnú mapu a vyhľadáva reálne odkazy Microsoft Learn cez MCP.

---

## Predpoklady

Najprv dokončite Laboratórium 01:

- [Laboratórium 01 - Jeden agent](../lab01-single-agent/README.md)

---

## Časť 1: Prečítajte si moduly v poradí

Kompletnú vzdelávaciu cestu nájdete na:

- [Dokumentácia k Lab 2 - Predpoklady](docs/00-prerequisites.md)
- [Dokumentácia k Lab 2 - Kompletná vzdelávacia cesta](docs/README.md)
- [Sprievodca spustením PersonalCareerCopilot](PersonalCareerCopilot/README.md)

---

## Časť 2: Vytvorte a otestujte pracovný postup

1. Použite sprievodcu Foundry Toolkit na vytvorenie štruktúry projektu založeného na pracovnom postupe.
2. Skopírujte bloky výziev a graf pracovného postupu z `PersonalCareerCopilot/main.py` do svojho pracovného priestoru.
3. Spustite lokálne s Agent Inspector a overte všetkých štyroch agentov a nástroj MCP.
4. Nasadte hostovaného agenta do Foundry po úspešnom lokálnom testovaní.

---

## Vzory orchestrácie

Laboratórium 02 používa **sekvenčný procesný riadok**: výstup každého agenta slúži ako vstup pre ďalšieho a pracovný postup vracia odpoveď posledného agenta. Tento proces umožňujú dva vzory:

- **Sekvenčný reťazec** - `WorkflowBuilder` prepája ResumeParser → JD Agent → MatchingAgent → GapAnalyzer s jedným volaním `add_edge()` pre každý krok
- **Odovzdávanie obsahu** - pretože každý agent vidí iba výstup svojho priameho predchodcu, ResumeParser a JD Agent kopírujú dáta potrebné pre ďalších agentov do označených sekcií na prechod

Dokumentácia tiež vysvetľuje, prečo laboratórium nepoužíva fan-out/fan-in a ako rozšíriť graf o ďalšieho agenta.

Pozrite si [docs/04-orchestration-patterns.md](docs/04-orchestration-patterns.md).

---

**Predchádzajúce:** [Laboratórium 01 - Jeden agent](../lab01-single-agent/README.md) · **Späť na:** [Domovská stránka workshopu](../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->