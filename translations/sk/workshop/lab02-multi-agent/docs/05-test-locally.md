# Modul 5 - Testovanie lokálne

⏱️ ~15 min

V tomto module spustíte multi-agentný workflow lokálne, otestujete ho pomocou Agent Inspector a overíte, že všetky štyri agenty a nástroj MCP fungujú správne pred nasadením.

---

## Krok 1: Spustite server agenta

### Možnosť A: Použitie úlohy vo VS Code (odporúčané)

1. Otvorte `workshop/lab02-multi-agent/PersonalCareerCopilot/` ako váš priečinok vo VS Code.
2. Stlačte `Ctrl+Shift+P` → napíšte **Tasks: Run Task** → vyberte **Run Agent HTTP Server**.
3. Úloha spustí server s debugpy pripojeným na port `5679` a agenta na port `8088`.
4. Počkajte, kým sa vo výstupe zobrazí uvítacia správa nasledovaná správou o tom, že server je pripravený (medzitým sa zobrazia iné riadky protokolu):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### Možnosť B: Použitie F5 (režim ladenia)

1. Stlačte `F5` → vyberte **Debug Local Agent HTTP Server**.
2. Server sa spustí s plnou podporou breakpointov - užitočné na kontrolu odpovedí MCP alebo výstupov agenta.

---

## Krok 2: Otvorte Agent Inspector

1. Stlačte `Ctrl+Shift+P` → napíšte **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector sa otvorí ako panel vo VS Code pripojený k `http://localhost:8088`.
3. Mali by ste vidieť rozhranie agenta pripravené na prijímanie správ.

![Agent Inspector otvorený a pripravený - Playground zobrazuje uvítacie výzvu](../../../../../translated_images/sk/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Ak Agent Inspector neotvorí:** Uistite sa, že server je úplne spustený (vidíte `Running on http://0.0.0.0:8088` log). Ak je port 5679 obsadený, pozrite si [Modul 8 - Riešenie problémov](08-troubleshooting.md).

---

## Krok 2b: (Voliteľné) Otvorte vizualizér pracovného postupu

Foundry Toolkit obsahuje vizualizér pracovného postupu v reálnom čase (**Workflow Visualizer**), ktorý zobrazuje, ako agenti interagujú počas vykonávania grafu. To je obzvlášť užitočné pri ladění viacerých agentov.

1. Stlačte `Ctrl+Shift+P` → napíšte **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. Otvorí sa nová karta vo VS Code so živým vykonávacím grafom.
3. Pri odosielaní správ v Agent Inspector sa vizualizér automaticky aktualizuje - zelené uzly označujú dokončených agentov a animované hrany ukazujú tok dát medzi nimi.

> **Konflikt portov:** Ak je port vizualizéra už používaný, zmente ho vo VS Code Nastaveniach → **Rozšírenia** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## Krok 3: Spustite rýchle testy

Spustite tieto dva testy v poradí. Každý test postupne preveruje viac pracovného postupu.

### Test 1: Základný životopis + popis práce

Vložte nasledovné do Agent Inspector:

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

**Očakávaná štruktúra výstupu:**

Odpoveď by mala obsahovať výstupy všetkých štyroch agentov postupne:

1. **Výstup Resume Parser** - Dve označené časti: `[PARSED RESUME]` (profil kandidáta so zoskupenými zručnosťami) a `[JOB DESCRIPTION PASS-THROUGH]` (doslovný text JD, ktorý sa posiela agentovi JD)
2. **Výstup JD Agenta** - Štruktúrované požiadavky s rozdelením povinných a preferovaných zručností
3. **Výstup Matching Agenta** - Hodnotenie zhody (0-100) s rozpisom, zhoda zručností, chýbajúce zručnosti, medzery
4. **Výstup Gap Analyzéra** - Jednotlivé karty medzier pre každú chýbajúcu zručnosť, každá s odkazmi na Microsoft Learn

![Agent Inspector zobrazuje kompletnú odpoveď s hodnotením zhody, kartami medzier a odkazmi na Microsoft Learn](../../../../../translated_images/sk/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Panel odpovede Agent Inspector zobrazuje zdroje učenia s odkazmi na Microsoft Learn](../../../../../translated_images/sk/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### Čo overiť v teste 1

| Skontrolovať | Očakávané | Prešiel? |
|------------|-----------|---------|
| Odpoveď obsahuje hodnotenie zhody | Číslo medzi 0-100 s rozpisom | |
| Sú uvedené zhodné zručnosti | Python, CI/CD (čiastočne), atď. | |
| Sú uvedené chýbajúce zručnosti | Azure, Kubernetes, Terraform, atď. | |
| Existujú karty medzier pre každú chýbajúcu zručnosť | Jedna karta na zručnosť | |
| Sú prítomné URL na Microsoft Learn | Skutočné odkazy `learn.microsoft.com` | |
| Žiadne chybové hlásenia v odpovedi | Čistý štruktúrovaný výstup | |

### Test 2: Hraničný prípad - kandidát s vysokou zhodou

Vložte životopis, ktorý úzko zodpovedá JD, aby ste overili, že GapAnalyzer zvláda situácie s vysokou zhodou:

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

**Očakávané správanie:**
- Hodnotenie zhody by malo byť **80+** (väčšina zručností sedí)
- Karty medzier by sa mali sústrediť na doladenie/pripravenosť na pohovor namiesto základného učenia
- Inštrukcie GapAnlyzera hovoria: "Ak je zhoda >= 80, zamerať sa na doladenie/pripravenosť na pohovor"

---

## Krok 4: Otestujte svoje vlastné dáta (voliteľné)

Skúste vložiť svoj vlastný životopis a reálny popis práce. Pomáha to overiť:

- Agentom vyhovujú rôzne formáty životopisov (chronologický, funkčný, hybridný)
- Agent JD spracováva rôzne štýly JD (odrážky, odseky, štruktúrované)
- Nástroj MCP vracia relevantné zdroje pre reálne zručnosti
- Karty s medzerami sú personalizované podľa vášho konkrétneho pozadia

> **Súkromie - Cesta A (Foundry cloud):** Životopis a text JD sa posielajú do vašej Azure OpenAI nasadenia na inferenciu. Neuchovávajú sa ani nelogujú sa infraštruktúrou workshopu. Ak chcete, použite náhradné mená (napr. "Jane Doe").
>
> **Súkromie - Cesta B (Foundry Local):** Všetky štyri inferencie agenta bežia úplne na vašom zariadení. Váš životopis a text popisu práce **nikdy neopúšťajú váš počítač**. Jediný odchádzajúci dotaz je MCP nástroj, ktorý získava zdroje z `https://learn.microsoft.com/api/mcp`; tento dotaz obsahuje len názov zručnosti, nie vaše osobné údaje.

---

### Kontrolný bod

- [ ] Server bol úspešne spustený na porte `8088` (v logu sa zobrazuje `Running on http://0.0.0.0:8088`)
- [ ] Otvorený a pripojený Agent Inspector k agentovi
- [ ] Test 1: Kompletná odpoveď so skóre zhody, zladenými/chýbajúcimi zručnosťami, kartami s medzerami a URL-ami Microsoft Learn
- [ ] Test 2: Kandidát s vysokou zhody dostáva skóre 80+ s odporúčaniami zameranými na poľštinu
- [ ] Všetky karty s medzerami sú prítomné (jedna na každú chýbajúcu zručnosť, bez orezania)
- [ ] Žiadne chyby alebo stack trace v termináli servera

---

**Predchádzajúce:** [04 - Orchestration Patterns](04-orchestration-patterns.md) · **Ďalšie:** [06 - Deploy to Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->