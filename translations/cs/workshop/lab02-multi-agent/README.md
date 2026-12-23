# Lab 02 - Víceagentní workflow: Hodnotitel shody životopisu a pozice

## Přehled

V tomto praktickém labu vytvoříte **workflow-prvotní víceagentní aplikaci** pomocí Foundry Toolkit ve VS Code a nasadíte ji do Microsoft Foundry Agent Service.

**Co vytvoříte:** hodnotitel shody životopisu a pozice, který analyzuje životopis a popis práce, ohodnotí shodu a vytvoří personalizovanou vzdělávací cestu s využitím zdrojů Microsoft Learn.

---

## Architektura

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

**Jak to funguje:**
1. Uživatel vloží životopis a popis práce.
2. **ResumeParser** analyzuje životopis a zkopíruje popis práce beze změn do sekce `[JOB DESCRIPTION PASS-THROUGH]`.
3. **JD Agent** vytáhne strukturované požadavky z průchozí části, pak přepošle `[PARSED RESUME]` dále jako `[PARSED RESUME PASS-THROUGH]`.
4. **MatchingAgent** porovná `[PARSED RESUME PASS-THROUGH]` s `[JD REQUIREMENTS]` a vygeneruje skóre shody.
5. **GapAnalyzer** promění mezery ve vzdělávací plán a získá skutečné odkazy Microsoft Learn přes MCP.

---

## Předpoklady

Nejprve dokončete Lab 01:

- [Lab 01 - Single Agent](../lab01-single-agent/README.md)

---

## Část 1: Čtěte moduly v pořadí

Kompletní vzdělávací cestu najdete v:

- [Lab 2 Docs - Předpoklady](docs/00-prerequisites.md)
- [Lab 2 Docs - Kompletní vzdělávací cesta](docs/README.md)
- [Průvodce pro PersonalCareerCopilot](PersonalCareerCopilot/README.md)

---

## Část 2: Vytvořte a otestujte workflow

1. Použijte průvodce Foundry Toolkit pro vytvoření projektu založeného na workflow.
2. Zkopírujte prompt bloky a workflow diagram z `PersonalCareerCopilot/main.py` do svého pracovního prostoru.
3. Spusťte lokálně s Agent Inspector a ověřte všechny čtyři agenty i nástroj MCP.
4. Když lokální testy projdou, nasadíte hostovaného agenta do Foundry.

---

## Vzory orchestrací

Lab 02 používá **sekvenční pipeline**: výstup každého agenta přivádí dalšího a workflow vrací odpověď posledního agenta. Pomáhají tomu dva vzory:

- **Sekvenční řetězec** - `WorkflowBuilder` spojuje ResumeParser → JD Agent → MatchingAgent → GapAnalyzer jedním `add_edge()` voláním na každý krok
- **Přenášení obsahu** - protože každý agent vidí pouze výstup svého přímého předchůdce, ResumeParser a JD Agent překopírují data, která downstream agenti potřebují, do označených průchozích sekcí

Dokumentace také vysvětluje, proč lab nepoužívá fan-out/fan-in, a jak graf rozšířit o dalšího agenta.

Viz [docs/04-orchestration-patterns.md](docs/04-orchestration-patterns.md).

---

**Předchozí:** [Lab 01 - Single Agent](../lab01-single-agent/README.md) · **Zpět na:** [Workshop Home](../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->