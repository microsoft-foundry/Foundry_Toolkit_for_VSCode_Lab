# Labor 02 - Többügynökös munkafolyamat: Önéletrajz → Állásalkalmasság értékelő

## Áttekintés

Ebben a gyakorlati laborban egy **munkafolyamat-központú többügynökös alkalmazást** építesz a Foundry Toolkit segítségével VS Code-ban, majd telepíted a Microsoft Foundry Agent Service-re.

**Amit építesz:** egy Önéletrajz → Állásalkalmasság értékelőt, amely elemzi az önéletrajzot és az állásleírást, pontozza az illeszkedést, és személyre szabott tanulási ütemtervet állít elő Microsoft Learn erőforrások felhasználásával.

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

**Hogyan működik:**
1. A felhasználó beilleszt egy önéletrajzot és egy állásleírást.
2. A **ResumeParser** elemzi az önéletrajzot és szó szerint bemásolja az állásleírást egy `[JOB DESCRIPTION PASS-THROUGH]` szekcióba.
3. A **JD Agent** kinyeri a strukturált követelményeket a továbbított anyagból, majd továbbítja a `[PARSED RESUME]`-et `[PARSED RESUME PASS-THROUGH]`-ként.
4. A **MatchingAgent** összehasonlítja a `[PARSED RESUME PASS-THROUGH]` és `[JD REQUIREMENTS]` között, és pontszámot ad az illeszkedésre.
5. A **GapAnalyzer** a hiányosságokat gyakorlati ütemtervvé alakítja, és valós Microsoft Learn linkeket kér le az MCP-n keresztül.

---

## Előfeltételek

Először fejezd be az 1. laboratóriumot:

- [Labor 01 - Együgynökös](../lab01-single-agent/README.md)

---

## 1. rész: Az egyes modulok sorrendben történő elolvasása

Lásd a teljes tanulási utat itt:

- [Labor 2 dokumentációk - Előfeltételek](docs/00-prerequisites.md)
- [Labor 2 dokumentációk - Teljes tanulási út](docs/README.md)
- [PersonalCareerCopilot futtatási útmutató](PersonalCareerCopilot/README.md)

---

## 2. rész: A munkafolyamat felépítése és tesztelése

1. Használd a Foundry Toolkit varázslót a munkafolyamat-alapú projekt felépítéséhez.
2. Másold át a prompt blokkokat és a munkafolyamat gráfot `PersonalCareerCopilot/main.py`-ből a munkaterületedre.
3. Fuss helyben az Agent Inspectorral, és ellenőrizd az összes négy ügynököt, valamint az MCP eszközt.
4. Ha a helyi teszt sikeres, telepítsd az ügynököt Foundry-ra.

---

## Orkesztrációs minták

A Labor 02 egy **sorrendben futó csővezetéket** használ: minden ügynök kimenete a következő ügynök bemenete lesz, és a munkafolyamat a végső ügynök válaszát adja vissza. Két minta biztosítja ezt a működést:

- **Sorrendben futó lánc** - `WorkflowBuilder` összefűzi a ResumeParser → JD Agent → MatchingAgent → GapAnalyzer részeket egyetlen `add_edge()` hívással lépésenként
- **Tartalom továbbítás** - mivel minden ügynök csak közvetlen elődje kimenetét látja, a ResumeParser és a JD Agent a downstream ügynökök szükséges adatait címkézett továbbítási szekciókba másolja

A dokumentációk azt is elmagyarázzák, hogy a labor miért nem használ fan-out/fan-in mintát, és hogyan bővíthető a gráf további ügynökkel.

Lásd: [docs/04-orchestration-patterns.md](docs/04-orchestration-patterns.md).

---

**Előző:** [Labor 01 - Együgynökös](../lab01-single-agent/README.md) · **Vissza a:** [Műhely kezdőlapja](../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->