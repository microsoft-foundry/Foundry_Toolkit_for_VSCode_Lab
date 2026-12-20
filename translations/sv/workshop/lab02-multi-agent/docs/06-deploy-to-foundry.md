# Modul 6 – Distribuera till Foundry Agent Service

⏱️ ~10 min

I den här modulen distribuerar du ditt lokalt testade arbetsflöde med flera agenter till [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) som en **Hosted Agent**. Distributionsprocessen bygger en Docker-containeravbildning, skickar den till [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)och skapar en version av en värdbaserad agent i [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Viktig skillnad jämfört med Lab 01:** Distributionsprocessen är identisk. Foundry behandlar arbetsflödet med flera agenter som en enda värdbaserad agent – komplexiteten finns i containern, men distributionsgränssnittet är detsamma `/responses` slutpunkt.

### Distributionspipeline

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Kontroll av förutsättningar

Kontrollera följande innan du distribuerar:

1. **Agenten klarar lokala röktester:**
   - Du har genomfört båda röktesterna i [Modul 5](05-test-locally.md) och arbetsflödet genererade ett fullständigt resultat med gapkort och Microsoft Learn-URL:er.

2. **Du har rollen [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) För att distribuera behöver du minst rollen** (Foundry Project Manager **på projektnivå** Obs):

   > **Foundry RBAC-rollerna har nyligen bytt namn –:** Foundry User **Foundry Owner**, **och**, Foundry Project Manager **hette tidigare Azure AI User, Azure AI Owner respektive Azure AI Project Manager. Rollernas ID:n och behörigheter är oförändrade.** Kontrollera i

   - Azure Portal [→ din Foundry-](https://portal.azure.com) projekt **resurs →** Åtkomstkontroll **IAM (Rolltilldelningar)** → **→ bekräfta att** Foundry User **eller en högre roll** (är tilldelad ditt konto.) Du är inloggad på Azure i VS Code

3. **Kontrollera ikonen Konton längst ned till vänster i VS Code. Ditt kontonamn ska visas.:**
   - har korrekta värden

4. **`agent.yaml` Öppna:**
   - och verifiera: `PersonalCareerCopilot/agent.yaml` är
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` inte **listad här – Foundry tillför den vid körning. Endast** behöver deklareras. `AZURE_AI_MODEL_DEPLOYMENT_NAME` har korrekta versioner

5. **`requirements.txt` Steg 1: Starta distributionen:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Alternativ A: Distribuera från Agent Inspector

### rekommenderas (Om agenten körs via F5 med Agent Inspector öppen:)

Titta i

1. övre högra hörnet **av Agent Inspector-panelen.** Klicka på knappen
2. Distribuera **molnikonen med en uppåtpil ↑** Distributionsguiden öppnas. (Agent Inspector övre högra hörn med knappen Deploy).
3. molnikon

![Alternativ B: Distribuera från kommandopaletten (Tryck på)](../../../../../translated_images/sv/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### för att öppna

1. kommandopaletten `Ctrl+Shift+P` Skriv: **Foundry Toolkit: Deploy Hosted Agent**.
2. och välj det. **Distributionsguiden öppnas.** Steg 2: Konfigurera distributionen
3. 2.1 Välj målprojekt

---

## En listruta visar dina Foundry-projekt.

### Välj projektet som du använde under hela workshopen

1. t.ex.,”
2. 2.2 Välj containeragentfil (Du ombeds välja agentens startpunkt. `workshop-agents`).

### Gå till

1. och välj
2. 2.3 Konfigurera resurser `workshop/lab02-multi-agent/PersonalCareerCopilot/` Inställning **`main.py`**.

### Rekommenderat värde

| Anteckningar | Distributionsmetod | Container |
|---------|------------------|-------|
| **rekommenderas** | **eller** (Kod) Container bygger en Docker-avbildning; Kod laddar upp källkoden som en ZIP-fil **förhandsversion** | Container Registry (Standard-ACR) |
| **Foundry skapar och hanterar en åt dig** | **CPU** | Standardvärde. Arbetsflöden med flera agenter behöver inte mer CPU eftersom modellernas anrop är I |
| **O-bundna** | `0.5` | Minne/Standardvärde. Öka värdet om du lägger till verktyg för omfattande databehandling |
| **Steg 3: Bekräfta och distribuera** | `1.0Gi` | Guiden visar en distributionssammanfattning. |

---

## Granska och klicka på

1. Bekräfta och distribuera
2. Följ förloppet i VS Code. **Vad händer under distributionen**.
3. Titta i VS Code-panelen

### Utdata

och välj listrutan ”Microsoft Foundry” **Docker-bygge** – Bygger containern från din (Docker-push):

1. **– Skickar avbildningen till ACR** 1–3 minuter vid den första distributionen `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Agentregistrering** – Foundry skapar en värdbaserad agent med hjälp av (metadata. Agentnamnet är).

3. **Containerstart** – Containern startar i Foundrys hanterade infrastruktur med en systemhanterad identitet. `agent.yaml` Den första distributionen tar längre tid `PersonalCareerCopilot`.

4. **Docker skickar alla lager** . Efterföljande distributioner återanvänder cachade lager och går snabbare.

> **Anteckningar om agenter med flera agenter** (Alla fyra agenter finns i en container)Foundry ser en enda värdbaserad agent. WorkflowBuilder-grafen körs internt.

### MCP-anrop går utgående

- **Containern behöver internetåtkomst för att nå.** . Foundrys hanterade infrastruktur tillhandahåller detta som standard.
- **Hanterad identitet.** Foundry skapar automatiskt en `https://learn.microsoft.com/api/mcp`dedikerad Entra-identitet för varje agent
- **[för varje värdbaserad agent vid distributionen. I den värdbaserade miljön](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** kopplas automatiskt till den här agentidentiteten – ingen manuell konfiguration av hanterad identitet behövs. **Steg 4: Verifiera distributionsstatusen** Öppna `DefaultAzureCredential` Foundry Toolkit-

---

## sidofältet

1. klicka på Foundry Toolkit-ikonen i aktivitetsfältet **Under ditt projekt i** Mina resurser (klicka på).
2. Agenter **och välj sedan fliken**, Värdbaserad agent **.**, Klicka på **PersonalCareerCopilot** eller agentnamnet du valt
3. Den värdbaserade agentens **lekplats** (öppnas på fliken).
4. Information **. Kontrollera** Distributionsinformation **Status** Värdbaserad agents lekplats öppen på fliken Information, med Distributionsinformation som visar agentens status som Körs **Status** → **Betydelse**:

![aktiv](../../../../../translated_images/sv/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Agenten körs och är redo att ta emot förfrågningar | skapas |
|--------|---------|
| **Containern startar** | vänta 30–60 sekunder |
| **misslyckades** | Containern kunde inte starta (kontrollera loggarna – se nedan) |
| **Obs** | Fliken (Information) |

> **kan visa etiketter som ”Running” eller ”Started” medan den underliggande API-statusen använder:** . Båda visningarna anger samma tillstånd. **Uppstart av agenter med flera agenter tar längre tid** än uppstart av en enskild agent, eftersom containern skapar fyra agentinstanser vid start. `active`/`creating`i upp till 2 minuter är normalt.

> **Vanliga distributionsfel och lösningar** Fel 1: Åtkomst nekad – `creating` Lösning

---

## Tilldela rollen

### Foundry User `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**rollen:** tidigare **[Azure AI User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** på (projekt- **nivå. Se**) Modul 8 – Felsökning **för stegvisa instruktioner.** Fel 2: Docker körs inte [Lösning](08-troubleshooting.md) Starta Docker Desktop.

### Vänta tills meddelandet ”Docker Desktop is running” visas.

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Verifiera::**
1. Windows
2. Kontrollera att WSL 2-backend är aktiverad i Docker Desktop-inställningarna.
3. Försök igen. `docker info`
4. **Fel 3: pip install misslyckas under Docker-bygget:** Lösning
5. Kontrollera att

### stämmer överens:

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Om bygget fortfarande misslyckas kan Docker-nätverket blockera PyPI. Kontrollera:** proxyinställningarna. `requirements.txt` Fel 4: MCP-verktyget misslyckas i den värdbaserade agenten
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Om Gap Analyzer slutar generera Microsoft Learn-URL:er efter distributionen: `docker info` Grundorsak

### Nätverkspolicyn kan blockera utgående HTTPS-trafik från containern.

Lösning

**Detta är vanligtvis inte ett problem med Foundrys standardkonfiguration.:** Om det inträffar kontrollerar du om Foundry-projektets virtuella nätverk har en NSG som blockerar utgående HTTPS-trafik.

**MCP-verktyget har inbyggda reserv-URL:er, så agenten genererar fortfarande utdata:**
1. utan fungerande URL:er
2. Kontrollpunkt
3. Distributionskommandot slutfördes utan fel i VS Code (Agenten visas på fliken).

---

### Värdbaserad agent

- [ ] när du klickar på
- [ ] Agenter **under ditt projekt i Foundry Toolkit-sidofältet** Agentnamnet är **eller namnet du valt** Containerstatusen visar
- [ ] Startad `PersonalCareerCopilot` (eller)
- [ ] Körs **Om det uppstår fel** identifierade du felet, tillämpade lösningen och distribuerade på nytt utan problem **Föregående**
- [ ] (05 – Testa lokalt) Nästa

---

**07 – Verifiera i lekplatsen →:** [Previous](05-test-locally.md) · **Next:** [07 - Verify in Playground →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Ansvarsfriskrivning**:
Detta dokument har översatts med hjälp av AI-översättningstjänsten [Co-op Translator](https://github.com/Azure/co-op-translator). Även om vi strävar efter noggrannhet, var vänlig notera att automatiska översättningar kan innehålla fel eller brister. Det ursprungliga dokumentet på dess modersmål bör betraktas som den auktoritativa källan. För kritisk information rekommenderas professionell mänsklig översättning. Vi ansvarar inte för några missförstånd eller feltolkningar som uppstår till följd av användningen av denna översättning.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->