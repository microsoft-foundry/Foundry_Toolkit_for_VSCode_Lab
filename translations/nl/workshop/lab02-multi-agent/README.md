# Lab 02 - Multi-Agent Workflow: CV → Job Fit Evaluator

## Overzicht

In deze praktische lab bouw je een **workflow-eerst multi-agent app** met Foundry Toolkit in VS Code en zet je deze uit op Microsoft Foundry Agent Service.

**Wat je bouwt:** een CV → Job Fit Evaluator die een cv en functiebeschrijving analyseert, de match scoret en een gepersonaliseerd leertraject produceert met Microsoft Learn-hulpmiddelen.

---

## Architectuur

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

**Hoe het werkt:**
1. De gebruiker plakt een cv en functiebeschrijving.
2. **ResumeParser** analyseert het cv en kopieert de functiebeschrijving woordelijk naar een `[JOB DESCRIPTION PASS-THROUGH]` sectie.
3. **JD Agent** haalt gestructureerde vereisten uit het doorgeefgedeelte en geeft `[PARSED RESUME]` door als `[PARSED RESUME PASS-THROUGH]`.
4. **MatchingAgent** vergelijkt `[PARSED RESUME PASS-THROUGH]` met `[JD REQUIREMENTS]` en maakt een fit-score.
5. **GapAnalyzer** zet de hiaten om in een praktisch leertraject en haalt echte Microsoft Learn-links via MCP op.

---

## Vereisten

Voltooi eerst Lab 01:

- [Lab 01 - Single Agent](../lab01-single-agent/README.md)

---

## Deel 1: Lees de modules op volgorde

Zie het volledige leertraject in:

- [Lab 2 Docs - Vereisten](docs/00-prerequisites.md)
- [Lab 2 Docs - Volledig Leertraject](docs/README.md)
- [PersonalCareerCopilot handleiding](PersonalCareerCopilot/README.md)

---

## Deel 2: Bouw en test de workflow

1. Gebruik de Foundry Toolkit wizard om het workflow-gebaseerde project op te zetten.
2. Kopieer de promptblokken en workflowgrafiek van `PersonalCareerCopilot/main.py` naar je werkruimte.
3. Voer lokaal uit met de Agent Inspector en verifieer alle vier agents plus MCP-hulpmiddel.
4. Zet de gehoste agent uit op Foundry zodra de lokale test geslaagd is.

---

## Orkestratiepatronen

Lab 02 gebruikt een **sequentiële pijplijn**: de output van elke agent voedt de volgende en de workflow geeft de response van de laatste agent terug. Twee patronen maken dit mogelijk:

- **Sequentiële keten** - `WorkflowBuilder` verbindt ResumeParser → JD Agent → MatchingAgent → GapAnalyzer met één `add_edge()` oproep per stap
- **Inhoud doorgeven** - omdat elke agent alleen de output van zijn directe voorganger ziet, kopiëren ResumeParser en JD Agent de data die downstream agents nodig hebben naar gelabelde doorgeefsecties

De docs leggen ook uit waarom de lab geen fan-out/fan-in gebruikt en hoe je de grafiek met een extra agent uitbreidt.

Zie [docs/04-orchestration-patterns.md](docs/04-orchestration-patterns.md).

---

**Vorige:** [Lab 01 - Single Agent](../lab01-single-agent/README.md) · **Terug naar:** [Workshop Home](../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dit document is vertaald met behulp van de AI vertaaldienst [Co-op Translator](https://github.com/Azure/co-op-translator). Hoewel we streven naar nauwkeurigheid, dient u er rekening mee te houden dat geautomatiseerde vertalingen fouten of onnauwkeurigheden kunnen bevatten. Het originele document in de oorspronkelijke taal moet worden beschouwd als de gezaghebbende bron. Voor kritieke informatie wordt professionele menselijke vertaling aanbevolen. Wij zijn niet aansprakelijk voor eventuele misverstanden of verkeerde interpretaties die voortvloeien uit het gebruik van deze vertaling.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->