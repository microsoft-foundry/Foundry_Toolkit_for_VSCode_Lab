# Module 8 - Problemen oplossen

Deze module behandelt veelvoorkomende fouten, oplossingen en debugstrategieën specifiek voor de multi-agent workflow.

## Problemen met agentuitvoer

### GapAnalyzer zegt “Ik heb het bijpassende rapport nog steeds niet”

**Symptoom:** De reactie van GapAnalyzer vraagt je om een bijpassend rapport te plakken met “Ontbrekende vaardigheden” en “Certificeringshiaten.” Dit gebeurt zelfs als je zowel een cv als een functiebeschrijving hebt gestuurd.

**Oorzaak:** De JD-tekst is niet doorgegeven aan JD Agent. Met `context_mode="last_agent"` ziet alleen `resume_executor` de originele boodschap van de gebruiker. Als `RESUME_PARSER_INSTRUCTIONS` de JD-tekst niet in zijn output opneemt, heeft JD Agent geen JD om te parseren, kan MatchingAgent geen fit-score berekenen, en ontvangt GapAnalyzer een betekenisloze invoer.

**Diagnose:**

Zoek in de serverlogs naar de MatchingAgent-span. Als het bevat:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
de doorgifte ontbreekt of is kapot.

**Oplossing:** Bevestig dat `RESUME_PARSER_INSTRUCTIONS` in `main.py` een `[JOB DESCRIPTION PASS-THROUGH]`-sectie bevat en de regel:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
Bevestig ook dat `JOB_DESCRIPTION_INSTRUCTIONS` een `[PARSED RESUME PASS-THROUGH]` doorgifterege bevat:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
Als een van beide instructieblokken een sjabloon is van de scaffold wizard, vervang het dan door de complete versie van [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent geeft "Kan fit-score niet berekenen - geen JD geleverd" weer

Dit heeft dezelfde hoofdoorzaak als hierboven. MatchingAgent ontving de output van JD Agent maar de `[PARSED RESUME PASS-THROUGH]`-sectie ontbrak of was leeg, dus kon het de twee profielen niet vergelijken. Bevestig:
1. `JOB_DESCRIPTION_INSTRUCTIONS` bevat de doorgifterege: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` vertelt de agent te zoeken naar `[JD REQUIREMENTS]` en `[PARSED RESUME PASS-THROUGH]` secties.

Vervang beide instructieblokken door de volledige versies van [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### De reactie verschijnt twee keer

**Symptoom:** De uitvoer van GapAnalyzer (of de gehele pijplijnuitvoer) verschijnt twee keer in de Agent Inspector-respons.

**Oorzaak:** `WorkflowBuilder` gebruikt OF-semantiek voor inkomende kanten - een downstream executor wordt geactiveerd zodra **een van de** voorgangers klaar is. Als `matching_executor` twee inkomende kanten heeft (één van `resume_executor` en één van `jd_executor`), wordt hij twee keer geactiveerd: eenmaal als ResumeParser klaar is en een tweede keer als JD Agent klaar is. GapAnalyzer draait dan ook twee keer.

**Oplossing:** Zorg ervoor dat de `WorkflowBuilder`-grafiek een strikt sequentiële pijplijn zonder fan-in is:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

Als je een losse `.add_edge(resume_executor, matching_executor)`-regel hebt, verwijder deze dan. De `[PARSED RESUME PASS-THROUGH]`-doorgifte in de output van JD Agent geeft MatchingAgent al toegang tot het cv.

---

## Omgevings- en configuratieproblemen

### Ontbrekende of verkeerde `.env` waarden

Het `.env`-bestand moet in de `PersonalCareerCopilot/`-directory staan (op hetzelfde niveau als `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

Verwachte `.env` inhoud:

**Pad A - Foundry cloud:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**Pad B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> Beide paden gebruiken `FOUNDRY_PROJECT_ENDPOINT`. De waarde verschilt: cloud gebruikt een `https://` Foundry-endpoint; lokaal gebruikt `http://localhost:5273/v1`. Voer `foundry model list` uit om de exacte modelalias voor Pad B te bevestigen.

> **Je `FOUNDRY_PROJECT_ENDPOINT` vinden:** 
- Open de **Foundry Toolkit** zijbalk in VS Code → klik met de rechter muisknop op je project → **Copy Project Endpoint**.
- Of ga naar [Azure Portal](https://portal.azure.com) → je Foundry-project → **Overzicht** → **Project endpoint**.

> **Je `AZURE_AI_MODEL_DEPLOYMENT_NAME` vinden:** In de Foundry Toolkit zijbalk, vouw je project uit → **Modellen** → vind je geïmplementeerde modelnaam (bijv. `gpt-4.1-mini`).

### Prioriteit van omgevingsvariabelen

`main.py` gebruikt `load_dotenv(override=True)`, wat betekent:

| Prioriteit | Bron | Wint als beide zijn ingesteld? |
|----------|--------|---------------------------|
| 1 (hoogste) | `.env` bestand | Ja |
| 2 | Shell / container omgevingsvariabele | Gebruikt als dezelfde sleutel niet aanwezig is in `.env` |

In lokale ontwikkeling maakt dit van `.env` de bron van waarheid (wijzigingen in `.env` beïnvloeden runs onmiddellijk). Bij gehoste implementatie injecteert Foundry omgevingsvariabelen op container-niveau; omdat `.env` geen deel uitmaakt van de gedeployde image voor deze labopzet, worden de geïnjecteerde containerwaarden gebruikt.

---

## Versiecompatibiliteit

### Matrix van pakketversies

De multi-agent workflow vereist specifieke pakketversies. Niet-overeenkomende versies veroorzaken runtime-fouten.

| Pakket | Vereiste versie | Controleopdracht |
|---------|-----------------|----------------|
| `agent-framework-foundry` | laatste | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | laatste | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | laatste | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### Veelvoorkomende versieproblemen

**`ImportError: cannot import name 'WorkflowBuilder' from 'agent_framework'`**

```powershell
# Fix: reinstall agent-framework-foundry
pip install agent-framework-foundry agent-framework-foundry-hosting
```

**`AttributeError: module 'mcp.client' has no attribute 'streamable_http'`**

```powershell
# Fix: upgrade mcp package
pip install mcp --upgrade
```

### Controleer alle versies in één keer

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

Verwachte output:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## Implementatieproblemen

### Container start niet na deployment

1. **Controleer containerlogs:**
   - Open de **Foundry Toolkit** zijbalk → onder je project klik op **Agents** → **Hosted Agent** tabblad → klik je agent. Controleer **Status** op het **Details** tabblad, open dan het **Playground** tabblad en gebruik het **Logs** tabblad in het **Session Details** paneel om de uitvoer van de container te zien.
   - Zoek naar Python stacktraces of ontbrekende modulefouten.

2. **Veelvoorkomende containerstartfouten:**

   | Fout in logs | Oorzaak | Oplossing |
   |--------------|---------|----------|
   | `ModuleNotFoundError` | `requirements.txt` mist een pakket | Voeg het pakket toe, implementeer opnieuw |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` of `.env` omgevingsvariabelen niet ingesteld | Werk `agent.yaml` bij → `environment_variables` sectie (gehost) of `.env` (lokaal) |
   | `azure.identity.CredentialUnavailableError` | Beheerde identiteit niet geconfigureerd | Foundry stelt dit automatisch in - zorg dat je via de extensie implementeert |
   | `OSError: port 8088 already in use` | Dockerfile exposeert verkeerde poort of poortconflict | Controleer `EXPOSE 8088` in Dockerfile en `CMD ["python", "main.py"]` |
   | Container stopt met code 1 | Ongeloofde uitzondering in `main()` | Test lokaal eerst ([Module 5](05-test-locally.md)) om fouten te vangen vóór implementatie |

3. **Implementeer opnieuw na oplossen:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent** → selecteer dezelfde agent → implementeer een nieuwe versie.

### Implementatie duurt te lang

Multi-agent containers doen er langer over om te starten omdat ze bij opstarten 4 agentinstanties creëren. Normale opstarttijden:

| Fase | Verwachte duur |
|-------|----------------|
| Container image build | 1-3 minuten |
| Image push naar ACR | 30-60 seconden |
| Container start (enkele agent) | 15-30 seconden |
| Container start (multi-agent) | 30-120 seconden |
| Agent beschikbaar in Playground | 1-2 minuten na "Started" |

> Als status "Pending" langer dan 5 minuten blijft, controleer containerlogs op fouten.

---

## RBAC- en machtigingsproblemen

### `403 Forbidden` of `AuthorizationFailed`

Je hebt de **[Foundry User](https://aka.ms/foundry-ext-project-role)** rol nodig op je Foundry-project (voorheen **Azure AI User** genoemd - rol-ID ongewijzigd):

1. Ga naar [Azure Portal](https://portal.azure.com) → je Foundry **project** resource.
2. Klik op **Access control (IAM)** → **Role assignments**.
3. Zoek je naam → bevestig dat **Foundry User** (of het legacy label **Azure AI User**) wordt weergegeven.
4. Als het ontbreekt: **Toevoegen** → **Add role assignment** → zoek **Foundry User** → wijs toe aan je account.

Zie de documentatie [RBAC voor Microsoft Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) voor details.

### Modelimplementatie niet toegankelijk

Als de agent model-gerelateerde fouten geeft:

1. Controleer of het model is gedeployed: Foundry zijbalk → vouw project uit → **Modellen** → controleer op `gpt-4.1-mini` (of jouw model) met status **Succeeded**.
2. Controleer of de implementatienaam overeenkomt: vergelijk `AZURE_AI_MODEL_DEPLOYMENT_NAME` in `.env` (of `agent.yaml`) met de feitelijke implementatienaam in de zijbalk.
3. Als de implementatie verlopen is (gratis tier): implementeer opnieuw via [Model Catalog](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog**).

---

## Foundry Local problemen (Pad B)

### Foundry Local-service draait niet

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| Symptoom | Oorzaak | Oplossing |
|---------|---------|----------|
| Health check geeft `503` | Service niet gestart | `foundry local start` of klik op **Start** in Foundry Toolkit zijbalk |
| Health check time-out | Model is nog aan het laden | Wacht 30–60 s na starten; grotere modellen kosten meer tijd |
| `StatusCode: 404` op `/v1/health` | Verkeerde poort | Standaard is `5273`. Controleer `foundry local status` voor de feitelijke poort |
| Onvoldoende resources | Foundry Local heeft ongeveer 4 GB RAM vrij nodig | Sluit andere toepassingen |
| Modeldownload mislukt | Weinig schijfruimte | Modellen zijn 2–8 GB. Maak ruimte vrij, en voer dan `foundry model pull <name>` uit |

### Modelnaam komt niet overeen

```powershell
# List downloaded models and their exact aliases
foundry model list
```

Stel `AZURE_AI_MODEL_DEPLOYMENT_NAME` in `.env` in op de exacte alias die wordt weergegeven (bijvoorbeeld `phi-4-mini`, niet `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` bij lokale run (Pad B)

De lab-`main.py` gebruikt `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`. Foundry Local vereist dat deze variabele verwijst naar de lokale service - **niet** `AZURE_AI_PROJECT_ENDPOINT`. Zorg dat je `.env` bevat:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP-tool maakt nog steeds een uitgaande oproep (Pad B)

Dit is verwacht. De `search_microsoft_learn_for_plan` tool haalt leermaterialen op van `https://learn.microsoft.com/api/mcp`. **Alleen de skill-naamquery** gaat via het netwerk - cv en JD-tekst worden volledig op je apparaat verwerkt en nooit verzonden. Als volledig offline werken nodig is, voeg dan een `try/except` fallback toe in de tool die een statische `learn.microsoft.com` URL retourneert wanneer het endpoint onbereikbaar is.

---

## Hulp krijgen

Als je vastloopt na het proberen van bovenstaande oplossingen:

1. **Controleer de serverlogs** - De meeste fouten geven een Python stacktrace in de terminal. Lees de volledige traceback.
2. **Zoek de foutmelding op** - Kopieer de fouttekst en zoek in de [Microsoft Q&A voor Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **Open een issue** - Maak een issue aan in de [workshop repository](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) met:
   - De foutmelding of schermafbeelding
   - Jouw pakketversies (`pip list | Select-String "agent-framework"`)
   - Je Python-versie (`python --version`)
   - Of het probleem lokaal is of na deployment

---

### Checkpoint

- [ ] Je weet hoe je `.env` configuratieproblemen kunt controleren en oplossen
- [ ] Je kunt controleren of pakketversies overeenkomen met de vereiste matrix
- [ ] Je weet hoe je containerlogs kunt controleren bij implementatiefouten
- [ ] Je kunt RBAC-rollen controleren in het Azure Portal

---

**Vorige:** [07 - Verificatie in Playground](07-verify-in-playground.md) · **Volgende:** [09 - Samenvatting →](09-summary.md) · **Start:** [Lab 02 README](../README.md) · [Workshop Startpagina](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dit document is vertaald met behulp van de AI vertaaldienst [Co-op Translator](https://github.com/Azure/co-op-translator). Hoewel we streven naar nauwkeurigheid, dient u er rekening mee te houden dat geautomatiseerde vertalingen fouten of onnauwkeurigheden kunnen bevatten. Het originele document in de oorspronkelijke taal moet worden beschouwd als de gezaghebbende bron. Voor kritieke informatie wordt professionele menselijke vertaling aanbevolen. Wij zijn niet aansprakelijk voor eventuele misverstanden of verkeerde interpretaties die voortvloeien uit het gebruik van deze vertaling.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->