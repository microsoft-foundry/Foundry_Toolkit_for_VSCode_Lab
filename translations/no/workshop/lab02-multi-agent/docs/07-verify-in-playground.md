# Modul 7 – Verifiser i Playground

⏱️ ~10 min

I denne modulen tester du den distribuerte multiagentarbeidsflyten i VS Code og Foundry Portal, og bekrefter at agenten oppfører seg på samme måte som ved lokal testing.

---

## Hvorfor teste på nytt etter distribusjon?

Det vertsbaserte miljøet skiller seg fra det lokale på noen viktige måter:

| | Lokalt | Vertsbasert |
|--|-------|--------|
| **Identitet** | Din personlige pålogging (`DefaultAzureCredential`) | Dedikert Entra-identitet per agent (opprettes automatisk ved distribusjon) |
| **Endepunkt** | `http://localhost:8088/responses` | Administrert URL for Foundry Agent Service |
| **Nettverk** | Maskinen din → Azure OpenAI + MCP | Azure-stammenettet (lavere ventetid) |

En feilkonfigurert miljøvariabel, et RBAC-problem eller et blokkert utgående MCP-kall vil først bli synlig her.

---

## Alternativ A: Test i VS Code Playground (anbefales først)

### Trinn 1: Gå til den vertsbaserte agenten

1. Klikk på **Foundry Toolkit** -ikonet på aktivitetslinjen.
2. Under **Mine ressurser**, klikker du på **Agenter** under prosjektet ditt, og velger fanen **Vertsbasert agent** før du klikker på agenten din.

![Playground for den vertsbaserte agenten åpen på fanen Details, med Deployment Details som viser at agentens status er Running](../../../../../translated_images/no/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Trinn 2: Kontroller statusen

1. Playground for den **vertsbaserte agenten** åpnes på fanen **Details** .
2. Kontroller at **Deployment Details** → **Status** er **aktiv** (VS Code kan vise «Running» eller «Started» – begge angir samme klargjorte tilstand).

### Trinn 3: Åpne Playground

1. Klikk på fanen **Playground** .
2. Et chattevindu åpnes i en VS Code-fane.

### Trinn 4: Kjør røyketestene

Kjør de tre røyketestene nedenfor – test 1 bruker ledeteksten fra [Modul 5](05-test-locally.md)på nytt. Skriv hver melding i inntastingsfeltet i Playground, og trykk på **Send** (eller **Enter**).

#### Test 1 – fullstendig CV + stillingsbeskrivelse (standardflyt)

Lim inn ledeteksten for fullstendig CV + stillingsbeskrivelse fra modul 5, test 1 (Jane Doe + Senior Cloud Engineer hos Contoso Ltd).

**Forventet:**
- Tilpasningspoengsum med utregning (100-poengsskala)
- Seksjonen Matchede ferdigheter
- Seksjonen Manglende ferdigheter
- **Ett kompetansegapkort per manglende ferdighet** med Microsoft Learn-URL-er
- Læringsplan med tidslinje

#### Test 2 – kort hurtigtest (minimalt med inndata)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Forventet:**
- Lavere tilpasningspoengsum (< 40)
- Ærlig vurdering med en trinnvis læringsplan
- Flere kompetansegapkort (AWS, Kubernetes, Terraform, CI/CD, erfaringsgap)

#### Test 3 – kandidat med høy tilpasning

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Forventet:**
- Høy tilpasningspoengsum (≥ 80)
- Fokus på intervjuforberedelser og finpussing
- Få eller ingen kompetansegapkort
- Kort tidslinje med fokus på forberedelser

### Trinn 5: Sammenlign med lokale resultater

Åpne notatene eller nettleserfanen fra modul 5 der du lagret de lokale svarene. For hver test:

- Har svaret den **samme strukturen** (tilpasningspoengsum, kompetansegapkort, læringsplan)?
- Følger det den **samme poengberegningsmetoden** (fordeling på 100 poeng)?
- Finnes **Microsoft Learn-URL-ene** fortsatt i kompetansegapkortene?
- Er det **ett kompetansegapkort per manglende ferdighet** (uten avkorting)?

> **Mindre forskjeller i ordlyden er normalt** – modellen er ikke-deterministisk. Fokuser på struktur, konsekvent poengberegning og bruk av MCP-verktøy.

---

## Alternativ B: Test i Foundry Portal

Den [Foundry Portal](https://ai.azure.com) tilbyr en nettbasert Playground som er nyttig for deling med kolleger eller interessenter.

### Trinn 1: Åpne Foundry Portal

1. Åpne nettleseren og gå til [https://ai.azure.com](https://ai.azure.com).
2. Logg på med den samme Azure-kontoen som du har brukt gjennom hele workshopen.

### Trinn 2: Gå til prosjektet ditt

1. Se etter **Nylige prosjekter** i venstre sidestolpe på startsiden.
2. Klikk på prosjektnavnet ditt (f.eks. `workshop-agents`).
3. Hvis du ikke ser det, klikker du på **Alle prosjekter** og søker etter det.

### Trinn 3: Finn den distribuerte agenten

1. Klikk på **Bygg** → **Agenter** (i venstre navigasjonsmeny i prosjektet, eller se etter **Agenter** -delen).
2. Du skal se en liste over agenter. Finn den distribuerte agenten din (f.eks. `PersonalCareerCopilot`).
3. Klikk på agentnavnet for å åpne detaljsiden.

### Trinn 4: Åpne Playground

1. Agentsiden åpnes på fanen **Playground** . Hvis en annen fane er valgt, klikker du på **Playground**.
2. Kontroller at **Versjon** -velgeren øverst til høyre viser versjonen du nettopp distribuerte.
3. Et chattegrensesnitt åpnes.

### Trinn 5: Kjør de samme røyketestene

Gjenta alle de tre testene fra delen om VS Code Playground ovenfor. Sammenlign hvert svar med både de lokale resultatene (Modul 5) og resultatene fra VS Code Playground (Alternativ A ovenfor).

---

## Verifisering spesielt for multiagentoppsett

I tillegg til grunnleggende korrekthet bør du kontrollere denne atferden som er spesifikk for multiagentoppsett:

### Kjøring av MCP-verktøy

| Kontroll | Slik verifiserer du | Bestått-kriterium |
|-------|---------------|----------------|
| MCP-kall lykkes | Kompetansegapkort inneholder `learn.microsoft.com` URL-er | Faktiske URL-er, ikke reservemeldinger |
| Flere MCP-kall | Hvert kompetansegap med høy/eller middels prioritet har ressurser | Ikke bare det første kompetansegapkortet |
| MCP-reserveløsning fungerer | Hvis URL-er mangler, se etter reservetekst | Agenten produserer fortsatt kompetansegapkort (med eller uten URL-er) |

### Agentkoordinering

| Kontroll | Slik verifiserer du | Bestått-kriterium |
|-------|---------------|----------------|
| Alle fire agentene ble kjørt | Resultatet inneholder BÅDE tilpasningspoengsum OG kompetansegapkort | Poengsummen kommer fra MatchingAgent, kortene fra GapAnalyzer |
| Sekvensiell kjøring | Svartiden er rimelig (< 2 min) | Hvis > 3 min, se etter feil i terminalloggen |
| Dataintegritet i dataflyten | Kompetansegapkortene viser til ferdigheter fra samsvarsrapporten | Ingen hallusinerte ferdigheter som ikke finnes i stillingsbeskrivelsen |

---

## Valideringsrubrikk

Bruk denne rubrikken til å evaluere den vertsbaserte atferden til multiagentarbeidsflyten din:

| # | Kriterier | Bestått-kriterium | Bestått? |
|---|----------|---------------|-------|
| 1 | **Funksjonell korrekthet** | Agenten svarer på CV + stillingsbeskrivelse med tilpasningspoengsum og gapanalyse | |
| 2 | **Konsekvent poengberegning** | Tilpasningspoengsummen bruker en 100-poengsskala med utregning | |
| 3 | **Fullstendige kompetansegapkort** | Ett kort per manglende ferdighet (ikke avkortet eller slått sammen) | |
| 4 | **Integrasjon av MCP-verktøy** | Kompetansegapkortene inneholder faktiske Microsoft Learn-URL-er | |
| 5 | **Konsekvent struktur** | Resultatstrukturen er den samme ved lokal og vertsbasert kjøring | |
| 6 | **Svartid** | Den vertsbaserte agenten svarer innen 2 minutter på en fullstendig vurdering | |
| 7 | **Ingen feil** | Ingen HTTP 500-feil, tidsavbrudd eller tomme svar | |

> «Bestått» betyr at alle de sju kriteriene er oppfylt for alle tre røyketestene i minst én Playground (VS Code eller Portal).

---

## Feilsøking av problemer med Playground

| Symptom | Sannsynlig årsak | Løsning |
|---------|-------------|-----|
| Playground lastes ikke inn | Beholderen er ikke i tilstanden `active` state | Gå tilbake til [Modul 6](06-deploy-to-foundry.md), og kontroller distribusjonsstatusen. Vent hvis `creating` |
| Agenten returnerer et tomt svar | Navnet på modelldistribusjonen stemmer ikke | Kontroller at `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` samsvarer med den distribuerte modellen |
| Agenten returnerer en feilmelding | [RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) mangler tillatelse | Tildel rollen **[Foundry User](https://aka.ms/foundry-ext-project-role)** (tidligere Azure AI User) på prosjektnivå |
| Ingen Microsoft Learn-URL-er i kompetansegapkortene | Utgående MCP-trafikk er blokkert, eller MCP-serveren er utilgjengelig | Kontroller om beholderen kan nå `learn.microsoft.com`. Se [Modul 8](08-troubleshooting.md) |
| Bare ett kompetansegapkort (avkortet) | Instruksjonene til GapAnalyzer mangler «CRITICAL»-blokken | Se gjennom [Modul 3, trinn 2.4](03-configure-agents.md) |
| Tilpasningspoengsummen er svært forskjellig fra den lokale | En annen modell eller andre instruksjoner ble distribuert | Sammenlign `agent.yaml` miljøvariablene med de lokale `.env`. Distribuer på nytt om nødvendig |
| «Agent not found» i Portal | Distribusjonen er fortsatt under klargjøring eller mislyktes | Vent i 2 minutter, og oppdater siden. Hvis agenten fortsatt mangler, distribuer på nytt fra [Modul 6](06-deploy-to-foundry.md) |

---

### Kontrollpunkt

- [ ] Testet agenten i VS Code Playground – alle tre røyketestene bestått
- [ ] Testet agenten i [Foundry Portal](https://ai.azure.com) Playground – alle tre røyketestene bestått
- [ ] Svarene har samme struktur som ved lokal testing (tilpasningspoengsum, kompetansegapkort, læringsplan)
- [ ] Microsoft Learn-URL-er finnes i kompetansegapkortene (MCP-verktøyet fungerer i det vertsbaserte miljøet)
- [ ] Ett kompetansegapkort per manglende ferdighet (ingen avkorting)
- [ ] Ingen feil eller tidsavbrudd under testingen
- [ ] Fullførte valideringsrubrikken (alle sju kriteriene bestått)

---

**Forrige:** [06 – Distribuer til Foundry](06-deploy-to-foundry.md) · **Neste:** [08 – Feilsøking →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Ansvarsfraskrivelse**:
Dette dokumentet er oversatt ved hjelp av AI-oversettelsestjenesten [Co-op Translator](https://github.com/Azure/co-op-translator). Selv om vi streber etter nøyaktighet, vær oppmerksom på at automatiske oversettelser kan inneholde feil eller unøyaktigheter. Det opprinnelige dokumentet på originalspråket skal betraktes som den autoritative kilden. For kritisk informasjon anbefales profesjonell menneskelig oversettelse. Vi er ikke ansvarlige for eventuelle misforståelser eller feiltolkninger som oppstår ved bruk av denne oversettelsen.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->