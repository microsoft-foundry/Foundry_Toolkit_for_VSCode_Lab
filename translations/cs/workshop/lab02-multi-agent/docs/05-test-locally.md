# Modul 5 - Testování lokálně

⏱️ ~15 minut

V tomto modulu spustíte workflow s více agenty lokálně, otestujete ho pomocí Agent Inspector a ověříte, že všechny čtyři agenti a nástroj MCP správně fungují před nasazením.

---

## Krok 1: Spuštění agent serveru

### Možnost A: Použití úlohy ve VS Code (doporučeno)

1. Otevřete `workshop/lab02-multi-agent/PersonalCareerCopilot/` jako složku VS Code.
2. Stiskněte `Ctrl+Shift+P` → napište **Tasks: Run Task** → vyberte **Run Agent HTTP Server**.
3. Úloha spustí server s připojeným debugpy na portu `5679` a agenta na portu `8088`.
4. Počkejte, až se v výstupu objeví zpráva o spuštění, následovaná zprávou o připravenosti serveru (mezi tím se objeví i další řádky protokolu):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### Možnost B: Použití F5 (režim ladění)

1. Stiskněte `F5` → vyberte **Debug Local Agent HTTP Server**.
2. Server se spustí s plnou podporou breakpointů – užitečné pro inspekci odpovědí MCP nebo výstupů agenta.

---

## Krok 2: Otevřete Agent Inspector

1. Stiskněte `Ctrl+Shift+P` → napište **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector se otevře jako panel VS Code připojený k `http://localhost:8088`.
3. Měli byste vidět uživatelské rozhraní agenta připravené přijímat zprávy.

![Agent Inspector je otevřený a připravený – Playground ukazuje uvítací výzvu](../../../../../translated_images/cs/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Pokud se Agent Inspector neotevře:** Ujistěte se, že server je plně spuštěn (vidíte `Running on http://0.0.0.0:8088` záznam v logu). Pokud je port 5679 obsazený, viz [Modul 8 - Řešení problémů](08-troubleshooting.md).

---

## Krok 2b: (Volitelné) Otevřete Workflow Visualizer

Foundry Toolkit obsahuje reálný časový **Workflow Visualizer**, který ukazuje, jak agenti vzájemně komunikují při vykonávání grafu. Je to zvláště užitečné pro ladění více agentů.

1. Stiskněte `Ctrl+Shift+P` → napište **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. Otevře se nová záložka ve VS Code s živým vykreslením grafu.
3. Když v Agent Inspector odesíláte zprávy, visualizer se automaticky aktualizuje - zelené uzly označují dokončené agenty a animované hrany ukazují tok dat mezi nimi.

> **Konflikt portu:** Pokud je visualizer port již použit, změňte jej v Nastavení VS Code → **Extensions** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## Krok 3: Spusťte základní testy

Spusťte tyto dva testy postupně. Každý test postupně ověřuje více částí workflow.

### Test 1: Základní zpracování životopisu + popis práce

Vložte následující do Agent Inspector:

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

**Očekávaná struktura výstupu:**

Odezva by měla obsahovat výstupy ze všech čtyř agentů v pořadí:

1. **Výstup Resume Parseru** - Dva označené bloky: `[PARSED RESUME]` (profil kandidáta se seskupenými dovednostmi) a `[JOB DESCRIPTION PASS-THROUGH]` (text popisu práce, který se předává JD Agentovi)
2. **Výstup JD Agenta** - Strukturované požadavky s oddělenými povinnými a preferovanými dovednostmi
3. **Výstup Matching Agenta** - Hodnocení vhodnosti (0-100) s rozpisem, přiřazenými dovednostmi, chybějícími dovednostmi, mezerami
4. **Výstup Gap Analyzeru** - Individuální karty mezer pro každou chybějící dovednost, každá s odkazy Microsoft Learn

![Agent Inspector zobrazující kompletní odpověď s hodnocením vhodnosti, kartami mezer a odkazy Microsoft Learn](../../../../../translated_images/cs/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Panel odpovědi Agent Inspector zobrazující výukové zdroje s odkazy Microsoft Learn](../../../../../translated_images/cs/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### Co ověřit v Testu 1

| Kontrola | Očekává se | Prošly? |
|---------|------------|---------|
| Odezva obsahuje hodnocení vhodnosti | Číslo mezi 0-100 s rozpisem | |
| Jsou vypsány přiřazené dovednosti | Python, CI/CD (částečně), atd. | |
| Jsou vypsány chybějící dovednosti | Azure, Kubernetes, Terraform, atd. | |
| Karty mezer existují pro každou chybějící dovednost | Jedna karta na dovednost | |
| Jsou přítomny odkazy Microsoft Learn | Skutečné `learn.microsoft.com` odkazy | |
| Žádné chybové zprávy v odpovědi | Čistý strukturovaný výstup | |

### Test 2: Okrajový případ - kandidát s vysokou vhodností

Vložte životopis, který se blízce shoduje s popisem práce, pro ověření, že GapAnalyzer zvládá scénáře s vysokou vhodností:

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

**Očekávané chování:**
- Hodnocení vhodnosti by mělo být **80+** (většina dovedností sedí)
- Karty mezer by se měly zaměřit na vylepšení a přípravu na pohovor spíše než na základní učení
- Instrukce GapAnalyzeru říkají: "Pokud je vhodnost >= 80, zaměřte se na vylepšení/přípravu na pohovor"

---

## Krok 4: Testujte s vlastními daty (volitelné)

Zkuste vložit vlastní životopis a reálný popis práce. Pomůže to ověřit:

- Agent zvládnou různé formáty životopisů (chronologický, funkční, hybridní)
- JD Agent zvládá různé styly popisu práce (odrážky, odstavce, strukturovaný text)
- Nástroj MCP vrací relevantní zdroje pro reálné dovednosti
- Karty mezer jsou personalizované dle vašeho konkrétního pozadí

> **Ochrana soukromí - Cesta A (Foundry cloud):** Text životopisu a popisu práce je odesílán do vašeho Azure OpenAI nasazení pro inferenci. Není zaznamenáván ani ukládán infrastrukturou workshopu. Použijte náhradní jména (např. "Jane Doe"), pokud chcete.
>
> **Ochrana soukromí - Cesta B (Foundry Local):** Všechny čtyři inference agentů běží kompletně na vašem zařízení. Text životopisu a popisu práce **nikdy neopouští váš počítač**. Jediný odchozí požadavek je nástroj MCP, který načítá zdroje z `https://learn.microsoft.com/api/mcp`; tento dotaz obsahuje jen název dovednosti, nikoliv vaše osobní údaje.

---

### Kontrolní seznam

- [ ] Server byl úspěšně spuštěn na portu `8088` (log ukazuje `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector je otevřený a připojen k agentovi
- [ ] Test 1: Kompletní odpověď s hodnocením vhodnosti, přiřazenými/chybějícími dovednostmi, kartami mezer a odkazy Microsoft Learn
- [ ] Test 2: Kandidát s vysokou vhodností získá skóre 80+ s doporučeními zaměřenými na vylepšení
- [ ] Všechny karty mezer jsou přítomny (jedna na každou chybějící dovednost, bez ořezání)
- [ ] Žádné chyby ani stack trace v terminálu serveru

---

**Předchozí:** [04 - Orchestrace vzory](04-orchestration-patterns.md) · **Další:** [06 - Deploy do Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->