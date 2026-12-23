# Modul 7 – Verificér i Playground

⏱️ ~10 min.

I dette modul tester du dit udrullede multiagent-workflow i VS Code og Foundry Portal og bekræfter, at agenten opfører sig på samme måde som ved lokal test.

---

## Hvorfor teste igen efter udrulning?

Det hostede miljø adskiller sig fra det lokale på nogle vigtige måder:

| | Lokalt | Hostet |
|--|-------|--------|
| **Identitet** | Dit personlige login (`DefaultAzureCredential`) | Dedikeret Entra-identitet pr. agent (klargøres automatisk ved udrulning) |
| **Slutpunkt** | `http://localhost:8088/responses` | Administreret URL fra Foundry Agent Service |
| **Netværk** | Din maskine → Azure OpenAI + MCP | Azure-backbone (lavere latenstid) |

En forkert konfigureret miljøvariabel, et RBAC-problem eller et blokeret udgående MCP-kald vil først vise sig her.

---

## Mulighed A: Test i VS Code Playground (anbefales først)

### Trin 1: Find din hostede agent

1. Klik på ikonet **Foundry Toolkit** på aktivitetslinjen.
2. Under **My Resources**, klik på **Agents** under dit projekt, vælg fanen **Hosted Agent** og klik derefter på din agent.

![Hostet agent-Playground åben på fanen Details med Deployment Details, der viser, at agentens status er Running](../../../../../translated_images/da/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Trin 2: Kontrollér status

1. Den **hostede agent-Playground** åbnes på fanen **Details** .
2. Kontrollér, at **Deployment Details** → **Status** er **aktiv** (VS Code viser muligvis "Running" eller "Started" – begge angiver, at agenten er klar).

### Trin 3: Åbn Playground

1. Klik på fanen **Playground** .
2. Et chatvindue åbnes på en VS Code-fane.

### Trin 4: Kør dine smoke tests

Kør de tre smoke tests nedenfor – Test 1 genbruger prompten fra [Modul 5](05-test-locally.md). Skriv hver besked i inputfeltet i Playground, og tryk på **Send** (eller **Enter**).

#### Test 1 – Fuldt CV + jobbeskrivelse (standardforløb)

Indsæt prompten med det fulde CV + jobbeskrivelsen fra Test 1 i Modul 5 (Jane Doe + Senior Cloud Engineer hos Contoso Ltd).

**Forventet:**
- Fit-score med beregningerne vist (100-pointsskala)
- afsnittet Matched Skills
- afsnittet Missing Skills
- **Ét gap-kort pr. manglende færdighed** med Microsoft Learn-URL'er
- Læringsplan med tidslinje

#### Test 2 – Hurtig kort test (minimalt input)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Forventet:**
- Lavere fit-score (< 40)
- Ærlig vurdering med en trinvist opbygget læringsplan
- Flere gap-kort (AWS, Kubernetes, Terraform, CI/CD, erfaringsgab)

#### Test 3 – Kandidat med høj matchgrad

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Forventet:**
- Høj fit-score (≥ 80)
- Fokus på at blive klar til samtalen og finpudse færdighederne
- Få eller ingen gap-kort
- Kort tidslinje med fokus på forberedelse

### Trin 5: Sammenlign med lokale resultater

Åbn dine noter eller browserfanen fra Modul 5, hvor du gemte de lokale svar. For hver test:

- Har svaret den **samme struktur** (fit-score, gap-kort, læringsplan)?
- Følger det den **samme bedømmelsesrubrik** (fordeling på 100 point)?
- Er **Microsoft Learn-URL'er** stadig med i gap-kortene?
- Er der **ét gap-kort pr. manglende færdighed** (uden afkortning?)?

> **Mindre forskelle i formuleringen er normale** – modellen er ikke-deterministisk. Fokusér på struktur, ensartet bedømmelse og brug af MCP-værktøjer.

---

## Mulighed B: Test i Foundry Portal

Den [Foundry Portal](https://ai.azure.com) tilbyder en webbaseret Playground, som er nyttig, når du vil dele med kolleger eller interessenter.

### Trin 1: Åbn Foundry Portal

1. Åbn din browser, og gå til [https://ai.azure.com](https://ai.azure.com).
2. Log ind med den samme Azure-konto, som du har brugt under hele workshoppen.

### Trin 2: Gå til dit projekt

1. På startsiden skal du finde **Recent projects** i venstre sidepanel.
2. Klik på dit projektnavn (f.eks. `workshop-agents`).
3. Hvis du ikke kan se det, skal du klikke på **All projects** og søge efter det.

### Trin 3: Find din udrullede agent

1. Klik på **Build** → **Agents** (i projektets venstre navigation, eller find afsnittet **Agents** .).
2. Du bør se en liste over agenter. Find din udrullede agent (f.eks. `PersonalCareerCopilot`).
3. Klik på agentens navn for at åbne dens detaljeside.

### Trin 4: Åbn Playground

1. Agentsiden åbnes på fanen **Playground** . Hvis en anden fane er valgt, skal du klikke på **Playground**.
2. Kontrollér, at vælgeren **Version** øverst til højre viser den version, du lige har udrullet.
3. Et chatvindue åbnes.

### Trin 5: Kør de samme smoke tests

Gentag alle 3 tests fra afsnittet om VS Code Playground ovenfor. Sammenlign hvert svar med både de lokale resultater (Modul 5) og resultaterne fra VS Code Playground (ovenstående mulighed A).

---

## Verifikation specifikt for multiagent-systemer

Ud over grundlæggende korrekthed skal du kontrollere disse egenskaber, der er specifikke for multiagent-systemer:

### Udførelse af MCP-værktøjer

| Kontrol | Sådan verificerer du | Bestået, hvis |
|-------|---------------|----------------|
| MCP-kald lykkes | Gap-kort indeholder `learn.microsoft.com` URL'er | rigtige URL'er, ikke reservemeddelelser |
| Flere MCP-kald | Hvert gap med høj eller/middel prioritet har ressourcer | Ikke kun det første gap-kort |
| MCP-reservefunktion virker | Hvis URL'er mangler, skal du se efter reservetekst | Agenten opretter stadig gap-kort (med eller uden URL'er) |

### Koordinering mellem agenter

| Kontrol | Sådan verificerer du | Bestået, hvis |
|-------|---------------|----------------|
| Alle 4 agenter blev kørt | Outputtet indeholder både fit-score OG gap-kort | Scoren kommer fra MatchingAgent, kortene fra GapAnalyzer |
| Sekventiel udførelse | Svartiden er rimelig (< 2 min.) | Hvis det tager > 3 min., skal du kontrollere terminalens log for fejl |
| Dataintegritet | Gap-kortene henviser til færdigheder fra matchningsrapporten | Ingen opdigtede færdigheder, som ikke findes i jobbeskrivelsen |

---

## Valideringsrubrik

Brug denne rubrik til at evaluere dit multiagent-workflows adfærd i det hostede miljø:

| # | Kriterier | Bestået, hvis | Bestået? |
|---|----------|---------------|-------|
| 1 | **Funktionel korrekthed** | Agenten svarer på CV + jobbeskrivelse med fit-score og gap-analyse | |
| 2 | **Ensartet bedømmelse** | Fit-score bruger en 100-pointsskala med beregningerne vist | |
| 3 | **Fuldstændige gap-kort** | Ét kort pr. manglende færdighed (ikke afkortet eller slået sammen) | |
| 4 | **Integration af MCP-værktøjer** | Gap-kortene indeholder rigtige Microsoft Learn-URL'er | |
| 5 | **Ensartet struktur** | Outputstrukturen er ens ved lokale og hostede kørsler | |
| 6 | **Svartid** | Den hostede agent svarer inden for 2 minutter ved en fuld vurdering | |
| 7 | **Ingen fejl** | Ingen HTTP 500-fejl, timeouts eller tomme svar | |

> "Bestået" betyder, at alle 7 kriterier er opfyldt for alle 3 smoke tests i mindst én Playground (VS Code eller Portal).

---

## Fejlfinding af problemer med Playground

| Symptom | Sandsynlig årsag | Løsning |
|---------|-------------|-----|
| Playground indlæses ikke | Containeren er ikke i tilstanden `active` state | Gå tilbage til [Modul 6](06-deploy-to-foundry.md), og kontrollér udrulningsstatus. Vent, hvis `creating` |
| Agenten returnerer et tomt svar | Uoverensstemmelse mellem modeludrulningens navn | Kontrollér, at `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` stemmer overens med din udrullede model |
| Agenten returnerer en fejlmeddelelse | [RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) manglende tilladelse | Tildel rollen **[Foundry User](https://aka.ms/foundry-ext-project-role)** (tidligere Azure AI User) på projektniveau |
| Ingen Microsoft Learn-URL'er i gap-kortene | Udgående MCP-trafik er blokeret, eller MCP-serveren er utilgængelig | Kontrollér, om containeren kan få forbindelse til `learn.microsoft.com`. Se [Modul 8](08-troubleshooting.md) |
| Kun 1 gap-kort (afkortet) | GapAnalyzer-instruktionerne mangler blokken "CRITICAL" | Se [Modul 3, trin 2.4](03-configure-agents.md) |
| Fit-score afviger markant fra den lokale | En anden model eller andre instruktioner er udrullet | Sammenlign `agent.yaml` miljøvariablerne med de lokale `.env`. Udrul igen om nødvendigt |
| "Agent not found" i Portal | Udrulningen er stadig ved at blive udbredt eller mislykkedes | Vent 2 minutter, og opdatér. Hvis den stadig mangler, skal du udrulle igen fra [Modul 6](06-deploy-to-foundry.md) |

---

### Kontrolpunkt

- [ ] Testet agenten i VS Code Playground – alle 3 smoke tests bestået
- [ ] Testet agenten i [Foundry Portal](https://ai.azure.com) Playground – alle 3 smoke tests bestået
- [ ] Svarene har en struktur, der stemmer overens med lokal test (fit-score, gap-kort, læringsplan)
- [ ] Microsoft Learn-URL'er er med i gap-kortene (MCP-værktøjet fungerer i det hostede miljø)
- [ ] Ét gap-kort pr. manglende færdighed (ingen afkortning)
- [ ] Ingen fejl eller timeouts under testen
- [ ] Valideringsrubrikken er udfyldt (alle 7 kriterier er bestået)

---

**Forrige:** [06 – Udrul til Foundry](06-deploy-to-foundry.md) · **Næste:** [08 – Fejlfinding →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Ansvarsfraskrivelse**:
Dette dokument er blevet oversat ved hjælp af AI-oversættelsestjenesten [Co-op Translator](https://github.com/Azure/co-op-translator). Selvom vi bestræber os på nøjagtighed, skal du være opmærksom på, at automatiserede oversættelser kan indeholde fejl eller unøjagtigheder. Det originale dokument på dets oprindelige sprog bør betragtes som den autoritative kilde. For kritisk information anbefales professionel menneskelig oversættelse. Vi påtager os intet ansvar for misforståelser eller fejltolkninger, der opstår som følge af brugen af denne oversættelse.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->