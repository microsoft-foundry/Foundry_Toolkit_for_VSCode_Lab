# Modul 7 – Verifiera i Playground

⏱️ ~10 min

I den här modulen testar du ditt distribuerade arbetsflöde med flera agenter i VS Code och Foundry Portal och bekräftar att agenten beter sig likadant som vid lokal testning.

---

## Varför testa igen efter distributionen?

Den hostade miljön skiljer sig från den lokala på några viktiga sätt:

| | Lokal | Hostad |
|--|-------|--------|
| **Identitet** | Din personliga inloggning (`DefaultAzureCredential`) | Dedikerad Entra-identitet per agent (skapas automatiskt vid distributionen) |
| **Slutpunkt** | `http://localhost:8088/responses` | Hanterad URL för Foundry Agent Service |
| **Nätverk** | Din dator → Azure OpenAI + MCP | Azure-stamnätet (lägre latens) |

En felkonfigurerad miljövariabel, ett RBAC-problem eller ett blockerat utgående MCP-anrop skulle visa sig här först.

---

## Alternativ A: Testa i VS Code Playground (rekommenderas först)

### Steg 1: Gå till din hostade agent

1. Klicka på ikonen **Foundry Toolkit** i aktivitetsfältet.
2. Under **Mina resurser**, klickar du på **Agenter** under projektet och väljer fliken **Hostad agent** och klickar sedan på agenten.

![Playground för hostad agent öppet på fliken Details, med Deployment Details som visar att agentens status är Running](../../../../../translated_images/sv/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Steg 2: Kontrollera statusen

1. Playground för den **hostade agenten** öppnas på fliken **Details** .
2. Kontrollera att **Deployment Details** → **Status** är **aktiv** (VS Code kan visa ”Running” eller ”Started” – båda anger samma tillstånd: klar).

### Steg 3: Öppna Playground

1. Klicka på fliken **Playground** .
2. Ett chattfönster öppnas på en VS Code-flik.

### Steg 4: Kör dina röktester

Kör de tre röktesterna nedan – test 1 återanvänder prompten från [Modul 5](05-test-locally.md). Skriv varje meddelande i inmatningsrutan i Playground och tryck på **Skicka** (eller **Retur**).

#### Test 1 – Fullständigt CV + platsannons (standardflöde)

Klistra in prompten för fullständigt CV + platsannons från modul 5, test 1 (Jane Doe + Senior Cloud Engineer på Contoso Ltd).

**Förväntat:**
- Matchningspoäng med beräkning uppdelad (100-poängsskala)
- avsnittet Matchade färdigheter
- avsnittet Saknade färdigheter
- **Ett kompetensluckekort per saknad färdighet** med Microsoft Learn-URL:er
- Inlärningsplan med tidslinje

#### Test 2 – Snabbt, kort test (minimal indata)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Förväntat:**
- Lägre matchningspoäng (< 40)
- Ärlig bedömning med en stegvis inlärningsplan
- Flera kompetensluckekort (AWS, Kubernetes, Terraform, CI/CD, erfarenhetslucka)

#### Test 3 – Kandidat med hög matchning

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Förväntat:**
- Hög matchningspoäng (≥ 80)
- Fokus på intervjuförberedelser och finslipning
- Få eller inga kompetensluckekort
- Kort tidslinje med fokus på förberedelser

### Steg 5: Jämför med de lokala resultaten

Öppna anteckningarna eller webbläsarfliken från modul 5 där du sparade de lokala svaren. För varje test:

- Har svaret **samma struktur** (matchningspoäng, kompetensluckekort, inlärningsplan)?
- Följer det **samma poängsättningsprinciper** (uppdelning på en 100-poängsskala)?
- Finns **Microsoft Learn-URL:er** fortfarande med i kompetensluckekorten?
- Finns det **ett kompetensluckekort per saknad färdighet** (utan avkortning)?

> **Små skillnader i formuleringar är normala** – modellen är icke-deterministisk. Fokusera på struktur, konsekvent poängsättning och användning av MCP-verktyg.

---

## Alternativ B: Testa i Foundry Portal

Den [Foundry Portal](https://ai.azure.com) erbjuder en webbaserad playground som är användbar för att dela med teammedlemmar eller intressenter.

### Steg 1: Öppna Foundry Portal

1. Öppna webbläsaren och gå till [https://ai.azure.com](https://ai.azure.com).
2. Logga in med samma Azure-konto som du har använt under hela workshopen.

### Steg 2: Gå till projektet

1. Leta efter **Senaste projekten** i det vänstra sidofältet på startsidan.
2. Klicka på projektnamnet (t.ex. `workshop-agents`).
3. Om du inte ser det klickar du på **Alla projekt** och söker efter det.

### Steg 3: Hitta den distribuerade agenten

1. Klicka på **Skapa** → **Agenter** (i projektets vänstra navigeringsfält **Agenter** avsnittet).
2. Du bör se en lista över agenter. Leta reda på den distribuerade agenten (t.ex. `PersonalCareerCopilot`).
3. Klicka på agentens namn för att öppna dess detaljsida.

### Steg 4: Öppna Playground

1. Agentsidan öppnas på fliken **Playground** . Om en annan flik är vald klickar du på **Playground**.
2. Kontrollera att väljaren **Version** längst upp till höger visar den version som du just distribuerade.
3. Ett chattgränssnitt öppnas.

### Steg 5: Kör samma röktester

Upprepa alla tre tester från avsnittet om VS Code Playground ovan. Jämför varje svar med både de lokala resultaten från (modul 5) och resultaten från VS Code Playground (ovan i alternativ A).

---

## Verifiering specifik för flera agenter

Utöver grundläggande korrekthet bör du verifiera följande beteenden som är specifika för flera agenter:

### MCP-verktygskörning

| Kontrollera | Så här verifierar du | Godkäntvillkor |
|-------|---------------|----------------|
| MCP-anrop lyckas | Kompetensluckekorten innehåller `learn.microsoft.com` URL:er | Verkliga URL:er, inte reservmeddelanden |
| Flera MCP-anrop | Varje kompetenslucka med hög eller/medelhög prioritet har resurser | Inte bara det första kompetensluckekortet |
| MCP-reservlösning fungerar | Om URL:er saknas, kontrollera om reservtext visas | Agenten skapar fortfarande kompetensluckekort (med eller utan URL:er) |

### Agentsamordning

| Kontrollera | Så här verifierar du | Godkäntvillkor |
|-------|---------------|----------------|
| Alla fyra agenter kördes | Utdata innehåller matchningspoäng OCH kompetensluckekort | Poängen kommer från MatchingAgent, korten från GapAnalyzer |
| Sekventiell körning | Svarstiden är rimlig (< 2 min) | Om det tar > 3 min kontrollerar du om det finns fel i terminalens logg |
| Dataintegritet i flödet | Kompetensluckekorten hänvisar till färdigheter från matchningsrapporten | Inga påhittade färdigheter som inte finns i platsannonsen |

---

## Valideringskriterier

Använd dessa kriterier för att utvärdera det hostade beteendet hos arbetsflödet med flera agenter:

| # | Kriterier | Godkäntvillkor | Godkänt? |
|---|----------|---------------|-------|
| 1 | **Funktionell korrekthet** | Agenten svarar på CV + platsannons med matchningspoäng och kompetensluckeanalys | |
| 2 | **Konsekvent poängsättning** | Matchningspoängen använder en 100-poängsskala med uppdelad beräkning | |
| 3 | **Kompetensluckekorten är fullständiga** | Ett kort per saknad färdighet (inte avkortade eller sammanslagna) | |
| 4 | **MCP-verktygsintegration** | Kompetensluckekorten innehåller verkliga Microsoft Learn-URL:er | |
| 5 | **Konsekvent struktur** | Utdata har samma struktur vid lokala och hostade körningar | |
| 6 | **Svarstid** | Den hostade agenten svarar inom 2 minuter för en fullständig bedömning | |
| 7 | **Inga fel** | Inga HTTP 500-fel, tidsgränsöverskridanden eller tomma svar | |

> ”Godkänt” innebär att alla 7 kriterier uppfylls för alla 3 röktester i minst en playground (VS Code eller Portal).

---

## Felsökning av problem med Playground

| Symptom | Trolig orsak | Åtgärd |
|---------|-------------|-----|
| Playground läses inte in | Containern är inte i tillståndet `active` running | Gå tillbaka till [modul 6](06-deploy-to-foundry.md), verifiera distributionsstatusen. Vänta om `creating` |
| Agenten returnerar ett tomt svar | Namnet på modelldistributionen stämmer inte | Kontrollera att `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` överensstämmer med den distribuerade modellen |
| Agenten returnerar ett felmeddelande | [RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) behörighet saknas | Tilldela rollen **[Foundry User](https://aka.ms/foundry-ext-project-role)** (tidigare Azure AI User) på projektnivå |
| Inga Microsoft Learn-URL:er i kompetensluckekorten | Utgående MCP-trafik är blockerad eller MCP-servern är inte tillgänglig | Kontrollera om containern kan nå `learn.microsoft.com`. Se [modul 8](08-troubleshooting.md) |
| Endast 1 kompetensluckekort (avkortat) | Instruktionerna för GapAnalyzer saknar blocket ”CRITICAL” | Granska [modul 3, steg 2.4](03-configure-agents.md) |
| Matchningspoängen skiljer sig kraftigt från den lokala | Annan modell eller andra distribuerade instruktioner | Jämför `agent.yaml` miljövariablerna med de lokala `.env`. Distribuera igen vid behov |
| ”Agent not found” i Portal | Distributionen håller fortfarande på att spridas eller har misslyckats | Vänta 2 minuter och uppdatera. Om den fortfarande saknas distribuerar du igen från [modul 6](06-deploy-to-foundry.md) |

---

### Kontrollpunkt

- [ ] Testat agenten i VS Code Playground – alla 3 röktester godkända
- [ ] Testat agenten i [Foundry Portal](https://ai.azure.com) Playground – alla 3 röktester godkända
- [ ] Svaren har en struktur som överensstämmer med den lokala testningen (matchningspoäng, kompetensluckekort, inlärningsplan)
- [ ] Microsoft Learn-URL:er finns med i kompetensluckekorten (MCP-verktyget fungerar i den hostade miljön)
- [ ] Ett kompetensluckekort per saknad färdighet (ingen avkortning)
- [ ] Inga fel eller tidsgränsöverskridanden under testningen
- [ ] Slutfört valideringskriterierna (alla 7 kriterier godkända)

---

**Föregående:** [06 – Distribuera till Foundry](06-deploy-to-foundry.md) · **Nästa:** [08 – Felsökning →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Ansvarsfriskrivning**:
Detta dokument har översatts med hjälp av AI-översättningstjänsten [Co-op Translator](https://github.com/Azure/co-op-translator). Även om vi strävar efter noggrannhet, var vänlig notera att automatiska översättningar kan innehålla fel eller brister. Det ursprungliga dokumentet på dess modersmål bör betraktas som den auktoritativa källan. För kritisk information rekommenderas professionell mänsklig översättning. Vi ansvarar inte för några missförstånd eller feltolkningar som uppstår till följd av användningen av denna översättning.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->