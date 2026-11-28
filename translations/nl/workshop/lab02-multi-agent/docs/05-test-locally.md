# Module 5 - Lokaal testen

⏱️ ~15 min

In deze module voer je de multi-agent workflow lokaal uit, test je deze met Agent Inspector, en verifieer je dat alle vier de agents en de MCP-tool correct werken voordat je gaat uitrollen.

---

## Stap 1: Start de agentserver

### Optie A: Gebruik de VS Code taak (aanbevolen)

1. Open `workshop/lab02-multi-agent/PersonalCareerCopilot/` als je VS Code map.
2. Druk op `Ctrl+Shift+P` → typ **Tasks: Run Task** → selecteer **Run Agent HTTP Server**.
3. De taak start de server met debugpy gekoppeld aan poort `5679` en de agent op poort `8088`.
4. Wacht tot de output het opstartbericht toont, gevolgd door het 'ready' bericht van de server zelf (andere logregels verschijnen ertussen):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### Optie B: Gebruik F5 (debugmodus)

1. Druk op `F5` → selecteer **Debug Local Agent HTTP Server**.
2. De server start met volledige breakpoint-ondersteuning - handig voor het inspecteren van MCP-responses of agent-uitvoer.

---

## Stap 2: Open Agent Inspector

1. Druk op `Ctrl+Shift+P` → typ **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector opent als een VS Code-paneel verbonden met `http://localhost:8088`.
3. Je zou de agentinterface moeten zien die klaar is om berichten te ontvangen.

![Agent Inspector open en klaar - Playground toont de welkomstprompt](../../../../../translated_images/nl/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Als Agent Inspector niet opent:** zorg dat de server volledig gestart is (je ziet de `Running on http://0.0.0.0:8088` log). Als poort 5679 bezet is, zie [Module 8 - Troubleshooting](08-troubleshooting.md).

---

## Stap 2b: (Optioneel) Open de Workflow Visualizer

De Foundry Toolkit bevat een realtime **Workflow Visualizer** die toont hoe agents samenwerken terwijl de grafiek wordt uitgevoerd. Dit is vooral handig voor multi-agent debugging.

1. Druk op `Ctrl+Shift+P` → typ **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. Er opent een nieuw VS Code-tabblad met de live uitvoeringsgrafiek.
3. Terwijl je berichten verstuurt in Agent Inspector, update de visualizer automatisch - groene knooppunten geven voltooide agents aan, en geanimeerde randen tonen data die tussen hen stroomt.

> **Poortconflict:** Als de poort van de visualizer al in gebruik is, wijzig deze in VS Code-instellingen → **Extensies** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## Stap 3: Voer de smokes tests uit

Voer deze twee tests achter elkaar uit. Elke test controleert stap voor stap meer van de workflow.

### Test 1: Basis cv + functiebeschrijving

Plak het volgende in Agent Inspector:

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

**Verwachte output structuur:**

De respons moet output bevatten van alle vier de agents in volgorde:

1. **Resume Parser output** - Twee gelabelde secties: `[PARSED RESUME]` (kandidaatprofiel met gegroepeerde skills) en `[JOB DESCRIPTION PASS-THROUGH]` (echte JD-tekst die de JD Agent voedt)
2. **JD Agent output** - Gestructureerde vereisten met verplichte vs. gewenste vaardigheden gescheiden
3. **Matching Agent output** - Fit score (0-100) met uitsplitsing, overeenkomende skills, ontbrekende skills, tekorten
4. **Gap Analyzer output** - Individuele gap-kaarten voor elke ontbrekende vaardigheid, elk met Microsoft Learn URL’s

![Agent Inspector toont volledige respons met fit score, gap-kaarten en Microsoft Learn URL’s](../../../../../translated_images/nl/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Agent Inspector responspaneel toont leerbronnen met Microsoft Learn links](../../../../../translated_images/nl/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### Wat te verifiëren in Test 1

| Controleren | Verwacht | Geslaagd? |
|------------|----------|------------|
| Respons bevat een fit score | Getal tussen 0-100 met uitsplitsing | |
| Overeenkomende skills staan vermeld | Python, CI/CD (gedeeltelijk), etc. | |
| Ontbrekende skills staan vermeld | Azure, Kubernetes, Terraform, etc. | |
| Gap-kaarten bestaan voor elke ontbrekende skill | Eén kaart per vaardigheid | |
| Microsoft Learn URL’s zijn aanwezig | Echte `learn.microsoft.com` links | |
| Geen foutmeldingen in respons | Schone gestructureerde output | |

### Test 2: Edge case - kandidaat met hoge fit

Plak een cv die nauw aansluit bij de JD om te verifiëren dat de GapAnalyzer omgaat met hoge-fit scenario's:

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

**Verwachte gedrag:**
- Fit score moet **80+** zijn (meeste skills kloppen)
- Gap-kaarten focussen op polijsten/sollicitatievoorbereiding in plaats van basiskennis
- De instructies van de GapAnalyzer zeggen: "Als fit >= 80, focus op polijsten/sollicitatievoorbereiding"

---

## Stap 4: Test met je eigen data (optioneel)

Probeer je eigen cv en een echte functiebeschrijving te plakken. Dit helpt verifiëren:

- De agents omgaan met verschillende cv-formaten (chronologisch, functioneel, hybride)
- De JD Agent met verschillende JD-stijlen omgaat (opsomming, paragrafen, gestructureerd)
- De MCP-tool relevante bronnen teruggeeft voor echte vaardigheden
- De gap-kaarten gepersonaliseerd zijn voor jouw specifieke achtergrond

> **Privacy - Pad A (Foundry cloud):** Cv- en JD-teksten worden gestuurd naar je Azure OpenAI-implementatie voor inferentie. Ze worden niet gelogd of opgeslagen door de workshopinfrastructuur. Gebruik eventueel pseudoniemen (bijv. "Jane Doe").
>
> **Privacy - Pad B (Foundry Local):** Alle vier agent-inferenties draaien volledig op je apparaat. Je cv- en functiebeschrijvingsteksten **verlaten je machine nooit**. De enige uitgaande oproep is de MCP-tool die bronnen ophaalt van `https://learn.microsoft.com/api/mcp`; die aanvraag bevat alleen de skillnaam, niet je persoonlijke data.

---

### Checkpoint

- [ ] Server succesvol gestart op poort `8088` (log toont `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector geopend en verbonden met de agent
- [ ] Test 1: Complete respons met fit score, overeenkomende/ontbrekende skills, gap-kaarten en Microsoft Learn URL’s
- [ ] Test 2: Kandidaten met hoge fit krijgen score 80+ met verfijningsaanbevelingen
- [ ] Alle gap-kaarten aanwezig (één per ontbrekende skill, geen truncatie)
- [ ] Geen fouten of stack traces in de serverterminal

---

**Vorig:** [04 - Orchestration Patterns](04-orchestration-patterns.md) · **Volgend:** [06 - Deploy to Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dit document is vertaald met behulp van de AI vertaaldienst [Co-op Translator](https://github.com/Azure/co-op-translator). Hoewel we streven naar nauwkeurigheid, dient u er rekening mee te houden dat geautomatiseerde vertalingen fouten of onnauwkeurigheden kunnen bevatten. Het originele document in de oorspronkelijke taal moet worden beschouwd als de gezaghebbende bron. Voor kritieke informatie wordt professionele menselijke vertaling aanbevolen. Wij zijn niet aansprakelijk voor eventuele misverstanden of verkeerde interpretaties die voortvloeien uit het gebruik van deze vertaling.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->