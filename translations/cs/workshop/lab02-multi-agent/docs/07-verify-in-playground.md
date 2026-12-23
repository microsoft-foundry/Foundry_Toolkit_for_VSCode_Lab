# Modul 7 – Ověření v Playgroundu

⏱️ ~10 min

V tomto modulu otestujete nasazený pracovní postup s více agenty ve VS Code a na portálu Foundry a ověříte, že se agent chová stejně jako při místním testování.

---

## Proč testovat znovu po nasazení?

Hostované prostředí se od místního v několika důležitých ohledech liší:

| | Místní | Hostované |
|--|-------|--------|
| **Identita** | Vaše osobní přihlášení (`DefaultAzureCredential`) | Vyhrazená identita Entra pro každého agenta (automaticky zřízená při nasazení) |
| **Koncový bod** | `http://localhost:8088/responses` | Spravovaná adresa URL služby Foundry Agent Service |
| **Síť** | Váš počítač → Azure OpenAI + MCP | Páteřní síť Azure (nižší latence) |

Špatně nakonfigurovaná proměnná prostředí, problém s RBAC nebo blokované odchozí volání MCP se projeví nejprve zde.

---

## Možnost A: Testování ve VS Code Playgroundu (nejprve doporučeno)

### Krok 1: Přejděte na svého hostovaného agenta

1. Klikněte na ikonu **Foundry Toolkit** na panelu aktivit.
2. V části **Moje prostředky**, klikněte na **Agenti** v rámci svého projektu vyberte kartu **Hostovaný agent** a pak klikněte na svého agenta.

![Otevřený Playground hostovaného agenta na kartě Details; v části Deployment Details je stav agenta uveden jako Running](../../../../../translated_images/cs/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Krok 2: Zkontrolujte stav

1. Otevře se **Playground hostovaného agenta** na kartě **Details** .
2. Ověřte, že **Deployment Details** → **uvádí stav** jako **aktivní** (VS Code může zobrazit „Running“ nebo „Started“ – obojí označuje stejný připravený stav).

### Krok 3: Otevřete Playground

1. Klikněte na kartu **Playground** .
2. V kartě VS Code se otevře okno chatu.

### Krok 4: Spusťte testy základní funkčnosti

Spusťte níže uvedené tři testy základní funkčnosti – test 1 znovu používá výzvu z [Modulu 5](05-test-locally.md). Napište každou zprávu do vstupního pole Playgroundu a stiskněte **Odeslat** (nebo **Enter**).

#### Test 1 – Úplný životopis + pracovní nabídka (standardní postup)

Vložte výzvu s úplným životopisem a pracovní nabídkou z modulu 5, test 1 (Jane Doe + Senior Cloud Engineer ve společnosti Contoso Ltd).

**Očekávaný výsledek:**
- Skóre shody s rozpisem výpočtu (stobodová stupnice)
- část Dovednosti, které se shodují
- část Chybějící dovednosti
- **Jedna karta mezery pro každou chybějící dovednost** s adresami URL Microsoft Learn
- Plán studia s časovým harmonogramem

#### Test 2 – Rychlý krátký test (minimální vstup)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Očekávaný výsledek:**
- Nižší skóre shody (< 40)
- Upřímné hodnocení s postupným plánem studia
- Více karet mezer (AWS, Kubernetes, Terraform, CI/CD, nedostatek zkušeností)

#### Test 3 – Kandidát s vysokou shodou

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Očekávaný výsledek:**
- Vysoké skóre shody (≥ 80)
- Zaměření na připravenost k pohovoru a zdokonalení
- Málo karet mezer nebo žádné
- Krátký časový plán zaměřený na přípravu

### Krok 5: Porovnejte s místními výsledky

Otevřete své poznámky nebo kartu prohlížeče z modulu 5, kam jste si uložili místní odpovědi. U každého testu ověřte:

- Má odpověď **stejnou strukturu** (skóre shody, karty mezer, plán studia)?
- Dodržuje **stejná pravidla hodnocení** (rozpis na 100 bodů)?
- Jsou **adresy URL Microsoft Learn** stále uvedené v kartách mezer?
- Je k dispozici **jedna karta mezery pro každou chybějící dovednost** (bez zkrácení?)?

> **Drobné rozdíly ve formulaci jsou normální** – model není deterministický. Zaměřte se na strukturu, konzistenci hodnocení a používání nástrojů MCP.

---

## Možnost B: Testování na portálu Foundry

Webové rozhraní [Foundry Portal](https://ai.azure.com) nabízí Playground, který se hodí ke sdílení se spolupracovníky nebo zainteresovanými stranami.

### Krok 1: Otevřete portál Foundry

1. Otevřete prohlížeč a přejděte na [https://ai.azure.com](https://ai.azure.com).
2. Přihlaste se pomocí stejného účtu Azure, který jste používali po celý workshop.

### Krok 2: Přejděte do projektu

1. Na domovské stránce vyhledejte v levém postranním panelu část **Nedávné projekty** .
2. Klikněte na název projektu (např. `workshop-agents`).
3. Pokud ho nevidíte, klikněte na **Všechny projekty** a vyhledejte ho.

### Krok 3: Najděte nasazeného agenta

1. V levé navigaci projektu klikněte na **Sestavit** → **Agenti** (nebo vyhledejte část **Agenti** .).
2. Měl by se zobrazit seznam agentů. Najděte svého nasazeného agenta (např. `PersonalCareerCopilot`).
3. Kliknutím na název agenta otevřete jeho stránku s podrobnostmi.

### Krok 4: Otevřete Playground

1. Stránka agenta se otevře na kartě **Playground** . Pokud je vybrána jiná karta, klikněte na **Playground**.
2. Zkontrolujte, zda výběr **Verze** vpravo nahoře zobrazuje právě nasazenou verzi.
3. Otevře se chatovací rozhraní.

### Krok 5: Spusťte stejné testy základní funkčnosti

Zopakujte všechny 3 testy z výše uvedené části Playground ve VS Code. Porovnejte každou odpověď s místními výsledky (modulu 5) i s výsledky z Playgroundu ve VS Code (z možnosti A).

---

## Ověření specifické pro více agentů

Kromě základní správnosti ověřte i následující chování specifické pro více agentů:

### Spouštění nástrojů MCP

| Kontrola | Jak ověřit | Podmínka úspěchu |
|-------|---------------|----------------|
| Volání MCP proběhnou úspěšně | Karty mezer obsahují `learn.microsoft.com` adresy URL | Skutečné adresy URL, nikoli záložní zprávy |
| Více volání MCP | Každá mezera s vysokou/nebo střední prioritou má zdroje | Nejen první karta mezery |
| Záložní řešení MCP funguje | Pokud adresy URL chybí, ověřte, zda se zobrazuje záložní text | Agent přesto vytváří karty mezer (s adresami URL i bez nich) |

### Koordinace agentů

| Kontrola | Jak ověřit | Podmínka úspěchu |
|-------|---------------|----------------|
| Spustili se všichni 4 agenti | Výstup obsahuje skóre shody A karty mezer | Skóre pochází z MatchingAgent, karty z GapAnalyzer |
| Postupné spouštění | Doba odezvy je přiměřená (< 2 min) | Pokud > 3 min, zkontrolujte chyby v protokolu terminálu |
| Integrita toku dat | Karty mezer odkazují na dovednosti z reportu shody | Nejsou uvedeny vymyšlené dovednosti, které v pracovní nabídce nejsou |

---

## Hodnoticí kritéria

Pomocí těchto kritérií vyhodnoťte chování pracovního postupu s více agenty v hostovaném prostředí:

| # | Kritérium | Podmínka úspěchu | Splněno? |
|---|----------|---------------|-------|
| 1 | **Funkční správnost** | Agent reaguje na životopis a pracovní nabídku skóre shody a analýzou mezer | |
| 2 | **Konzistence hodnocení** | Skóre shody používá stobodovou stupnici s rozepsaným výpočtem | |
| 3 | **Úplnost karet mezer** | Jedna karta pro každou chybějící dovednost (bez zkrácení ani sloučení) | |
| 4 | **Integrace nástrojů MCP** | Karty mezer obsahují skutečné adresy URL Microsoft Learn | |
| 5 | **Konzistence struktury** | Struktura výstupu je stejná při místním i hostovaném spuštění | |
| 6 | **Doba odezvy** | Hostovaný agent odpoví do 2 minut při úplném hodnocení | |
| 7 | **Bez chyb** | Žádné chyby HTTP 500, vypršení časového limitu ani prázdné odpovědi | |

> „Úspěch“ znamená, že jsou splněna všechna 7 kritéria pro všechny 3 testy základní funkčnosti alespoň v jednom prostředí Playground (VS Code nebo portál).

---

## Řešení potíží s Playgroundem

| Příznak | Pravděpodobná příčina | Řešení |
|---------|-------------|-----|
| Playground se nenačte | Kontejner není ve stavu `active` state | Vraťte se do [modulu 6](06-deploy-to-foundry.md), ověřte stav nasazení. Pokud `creating` |
| Agent vrací prázdnou odpověď | Neshoda názvu nasazení modelu | Zkontrolujte, zda `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` odpovídá nasazenému modelu |
| Agent vrací chybovou zprávu | [Chybí oprávnění](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) RBAC | Přiřaďte roli **[Foundry User](https://aka.ms/foundry-ext-project-role)** (dříve Azure AI User) v oboru projektu |
| V kartách mezer nejsou adresy URL Microsoft Learn | Odchozí komunikace MCP je blokovaná nebo server MCP není dostupný | Zkontrolujte, zda kontejner dosáhne na `learn.microsoft.com`. Viz [modul 8](08-troubleshooting.md) |
| Pouze 1 karta mezery (zkrácená) | V pokynech GapAnalyzer chybí blok „CRITICAL“ | Projděte si [modul 3, krok 2.4](03-configure-agents.md) |
| Skóre shody se výrazně liší od místního výsledku | Byl nasazen jiný model nebo jiné pokyny | Porovnejte `agent.yaml` proměnné prostředí s místními `.env`. V případě potřeby znovu nasaďte |
| Na portálu se zobrazuje „Agent not found“ | Nasazení se stále šíří nebo se nezdařilo | Počkejte 2 minuty a obnovte stránku. Pokud agent stále chybí, znovu ho nasaďte z [modulu 6](06-deploy-to-foundry.md) |

---

### Kontrolní seznam

- [ ] Otestovali jste agenta ve VS Code Playgroundu – všechny 3 testy základní funkčnosti prošly
- [ ] Otestovali jste agenta v [Foundry Portal](https://ai.azure.com) Playgroundu – všechny 3 testy základní funkčnosti prošly
- [ ] Odpovědi mají stejnou strukturu jako při místním testování (skóre shody, karty mezer, plán studia)
- [ ] V kartách mezer jsou uvedeny adresy URL Microsoft Learn (Nástroj MCP funguje v hostovaném prostředí)
- [ ] Jedna karta mezery pro každou chybějící dovednost (bez zkrácení)
- [ ] Během testování nedošlo k chybám ani vypršení časového limitu
- [ ] Dokončili jste hodnocení podle kritérií (všech 7 kritérií splněno)

---

**Předchozí:** [06 – Nasazení do Foundry](06-deploy-to-foundry.md) · **Další:** [08 – Řešení potíží →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->