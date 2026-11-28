# Hoe deze sessie te geven

Bedankt voor het geven van deze sessie!

Lees voorafgaand aan het geven van de workshop:

1. Dit document en alle bijbehorende bronnen volledig door.
2. Bekijk de opname van de sessie en de walkthrough van de workshop van begin tot eind.
3. Doorloop beide hands-on labs minstens één keer volledig op je eigen machine vóór het evenement.
4. Valideer je Microsoft Foundry-project, modelimplementaties en quota.
5. Neem contact op met de beheerder als iets onduidelijk is.

---

## Bestandsoverzicht

| Bron                          | Link                                                                              | Beschrijving                                                                              |
|------------------------------|-----------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| Workshop dia deck             | [Workshop Deck](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                         | Presentatiedia's voor deze workshop met aantekeningen van de presentator en ingebedde demovideo's |
| Opname sessie geven           | _Wordt verstrekt door de beheerder_                                             | Opname van de introductie en walkthrough van de dia's                                    |
| Workshop opname van begin tot eind | _Wordt verstrekt door de beheerder_                                         | Opname van beide labs vanuit het perspectief van een deelnemer                            |
| Workshop documentatie         | [Repository](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)                                            | Bronrepository, lab README-bestanden, stap-voor-stap modules                             |
| Lab 01 - enkele agent         | [Lab 01](../workshop/lab01-single-agent/README.md)                                                | Hands-on lab: bouw, test en implementeer de *Explain Like I'm an Executive* hosted agent  |
| Lab 02 - multi-agent workflow | [Lab 02](../workshop/lab02-multi-agent/README.md)                                                | Hands-on lab: bouw de 4-agent *Resume to Job Fit Evaluator* workflow                      |
| Demo 1: Executive Agent       | [Lab01 agent](../../../workshop/lab01-single-agent/agent)                                           | Lab 01 demo: vertaal technische jargon naar een executive summary                        |
| Demo 2: Resume to Job Fit Evaluator | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                              | Lab 02 demo: 4-agent workflow die cv- en vacaturecriteria scoort en aanbevelingen genereert |

> **Opmerking voor trainers:** Dia decks en video links worden toegevoegd zodra de opnames zijn gepubliceerd. Neem tot die tijd contact op met de beheerder (zie [Contacten](#contacts)) voor de nieuwste materialen.

---

## Aan de slag

Deze workshop leert ontwikkelaars hoe ze AI-agents kunnen bouwen, testen en implementeren op **Microsoft Foundry Agent Service** als **Hosted Agents**, volledig vanuit VS Code met de **Microsoft Foundry Toolkit** extensie.

De workshop is verdeeld in meerdere secties, inclusief dia's, **2 live demo's**, en **2 hands-on labs**.

### Tijdsplanning

#### Volledige sessie (ongeveer 2 uur)

| Tijd              | Beschrijving                                                   |
|-------------------|---------------------------------------------------------------|
| 0:00 - 10:00      | Introductie: hosted agents, Foundry Agent Service, en toolkit  |
| 10:00 - 20:00     | Demo: Executive Agent van begin tot eind                       |
| 20:00 - 60:00     | Lab 01 - enkele agent (bouw, lokaal testen, implementatie, playground) |
| 60:00 - 110:00    | Lab 02 - multi-agent workflow (Resume to Job Fit Evaluator)    |
| 110:00 - 120:00   | Afsluiting, Q&A, en bronnen voor verdere studie                 |

#### Korte sessie (ongeveer 75 minuten)

| Tijd            | Beschrijving                                                |
|-----------------|------------------------------------------------------------|
| 0:00 - 10:00    | Introductie en overzicht                                   |
| 10:00 - 20:00   | Demo: Executive Agent                                      |
| 20:00 - 70:00   | Alleen Lab 01 (verwijs deelnemers naar Lab 02 als zelfstudie) |
| 70:00 - 75:00   | Afsluiting en Q&A                                         |

### Voorbereiding

| Bron                          | Link                                                                                     | Beschrijving                                   |
|-------------------------------|------------------------------------------------------------------------------------------|-----------------------------------------------|
| Workshop documentatie          | [Repository](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)                                                    | Workshop documentatie en bron                   |
| Lab 01 instructies            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                            | Hands-on lab: enkele hosted agent               |
| Lab 02 instructies            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                            | Hands-on lab: multi-agent workflow              |
| Checklist vereisten           | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                                         | Vereiste tools, accounts en Azure toegang      |
| Hosted agents quickstart (azd)| [Learn](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)                                                       | Officiële quickstart voor het implementeren van een hosted agent met `azd` |
| Beschikbaarheid regio hosted agents | [Learn](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability)                                                  | Ondersteunde regio's voor hosted agents (preview) |

### Vereisten voor trainers

Zorg ervoor dat je voorafgaand aan het geven van de sessie:

- Een **Azure-abonnement** met rechten om resources aan te maken (Eigenaar of Medewerker op een resourcegroep).
- Toegang tot een **Microsoft Foundry-project** in een [regio die hosted agents ondersteunt](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Quota voor **gpt-4.1** (of **gpt-4.1-mini**) in je Foundry-project.
- De volgende tools zijn geïnstalleerd:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Microsoft Foundry Toolkit extensie](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (optioneel)
  - Python 3.12 of nieuwer

Voer de [Hosted agents quickstart met `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) minstens één keer uit vóór de sessie zodat je een bekende goede Foundry-project, modelimplementatie en Azure Container Registry hebt om naar te verwijzen als een deelnemer vastloopt.

---

## Dia walkthrough

De presentatie volgt dezelfde opbouw als de labs. Voorgestelde gesprekspunten per sectie:

| Sectie                       | Belangrijkste boodschap                                                                                       |
|-----------------------------|---------------------------------------------------------------------------------------------------------------|
| Titel en agenda              | Kader de workshop als *VS Code naar Foundry* zonder dat je van portal hoeft te wisselen.                       |
| Waarom hosted agents?        | Beheerde runtime, implementatie op ACR, OpenAI-compatibele `/responses` API, beperkt tot Foundry-projecten. |
| Architectuurschema           | Loop door de [README architectuur](../README.md#architecture): scaffold, Inspector, ACR, Agent Service.          |
| Anatomie van een hosted agent| `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` - wat elk bestand doet.                 |
| Live demo: Executive Agent  | Schakel over naar VS Code en voer de [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) demo volledig uit (zie [Demo 1](#demo-1-executive-agent)). |
| Live demo: Resume to Job Fit Evaluator | Schakel over naar VS Code en voer de [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) 4-agent demo uit (zie [Demo 2](#demo-2-resume-to-job-fit-evaluator)). |
| Lab 01 korte uitleg          | Geef door aan de deelnemers. Verwijs naar [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md).                         |
| Multi-agent patronen         | Opeenvolgend vs gelijktijdig vs overdracht - preview voor aanvang van Lab 02.                                |
| Lab 02 korte uitleg          | Geef door aan de deelnemers. Verwijs naar [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md).                         |
| Afsluiting en bronnen        | Vervolg leerlinks uit de [Aanvullende bronnen](#additional-resources) sectie.                               |

---

## Demo's

Twee live demo's zijn opgenomen in de sessie. Reserveer hier 10 minuten per demo voor.

| Demo                          | Lab   | Bestanden                         | Wat te tonen                                                 |
|-------------------------------|-------|---------------------------------|-------------------------------------------------------------|
| Executive Agent                | Lab 01| [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | Enkele hosted agent; vertaal technisch jargon naar een executive summary |
| Resume to Job Fit Evaluator    | Lab 02| [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | 4-agent orkestratie; score curriculum-vacature fit en genereer aanbevelingen |

### Demo 1: Executive Agent

Een zelfstandige agent in [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). Gebruik dit als een demo van 10 minuten vóór Lab 01.

1. Open [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) en loop door de agentdefinitie (systeem prompt, model, framework).
2. Druk op `F5` om de **Agent Inspector** lokaal te starten.
3. Plak de voorbeeldprompt uit de [README](../README.md#see-it-in-action) en toon de executive-summary reactie.
4. Toon [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) en [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) om de implementatie artefacten uit te leggen.
5. Demonstreer de implementatie flow (Docker build, ACR push, hosted agent create) zonder te wachten op voltooiing.

### Demo 2: Resume to Job Fit Evaluator

Een 4-agent workflow in [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). Gebruik dit als een demo van 10 minuten vóór Lab 02.

1. Open [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) en toon hoe de vier agents sequentieel met elkaar verbonden zijn in een orkestratie.
2. Druk op `F5` om de **Agent Inspector** voor de multi-agent workflow te starten.
3. Plak een korte functiebeschrijving en een voorbeeld cv in de Inspector chat.
4. Loop de vier-agent pipeline door: cv-parser, functie-eis extractor, fit scorer, en aanbevelingsschrijver.
5. Benadruk hoe de output van elke sub-agent de context voor de volgende agent wordt, met nadruk op het overdrachtpatroon.
6. Toon [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) ter vergelijking met de enkele agent equivalent uit Demo 1.

---

## Tips voor het geven van de sessie

- **Stel verwachtingen vroeg.** Hosted agents zijn in preview - geef regio beperkingen en quota aan zodat deelnemers niet halverwege het lab verrast worden.
- **Voer eerst de vereisten taak uit.** Beide labs bevatten een `Validate prerequisites` VS Code taak - laat deelnemers deze uitvoeren voor ze code schrijven.
- **Houd de Agent Inspector zichtbaar.** De meeste "aha"-momenten ontstaan wanneer deelnemers zien hoe lokale `/responses` over en weer wordt aangestuurd.
- **Heb een backup project klaar.** Als het Foundry-project van een deelnemer tegen een quotum muur loopt, deel dan een vooraf geconfigureerd project voor de implementatiestap om blokkade te voorkomen.
- **Koppel deelnemers in duo's.** Lab 02 (multi-agent) is aanzienlijk eenvoudiger als deelnemers de orkestratie met een partner kunnen bespreken.
- **Gebruik de documentenmodules als controlepunten.** Elke lab folder `docs/` is in genummerde modules verdeeld - gebruik deze als natuurlijke pauze momenten.
- **Trek het basis Docker image vooraf binnen** op gedeelde lab machines om rate limits van de registry te vermijden.

---

## Problemen oplossen tijdens de sessie

| Symptoom                                | Eerste stap om te proberen                                                                     |
|----------------------------------------|-----------------------------------------------------------------------------------------------|
| Agent Inspector kan geen verbinding maken | Controleer of poort `8088` vrij is en de `Run Agent HTTP Server` taak draait.           |
| Debugger koppelt niet                  | Controleer dat poort `5679` vrij is; herstart VS Code als `debugpy` al bezet is. |
| `azd up` faalt met authenticatiefout | Voer `az login` en `azd auth login` uit, zorg dat de juiste tenant is geselecteerd.    |
| Implementatie blijft hangen bij ACR push | Controleer of Docker Desktop draait en of de gebruiker `AcrPush` heeft op de registry.  |
| Model geeft 404 / deployment niet gevonden | De naam van de modelimplementatie in `agent.yaml` moet overeenkomen met de implementatie in het Foundry-project. |
| Hosted agent zit vast in `Provisioning`         | Controleer of de projectregio [hosted agents ondersteunt](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) en of er quota beschikbaar is. |
| Playground geeft 401                    | Authenticeer opnieuw de Foundry extensie vanuit de VS Code activiteitbalk.                    |

Voor verdere begeleiding bevat elk lab een eigen `08-troubleshooting.md` document - verwijs deelnemers hiernaar:

- Lab 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- Lab 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## Sessie aanpassen

Je bent vrij om de workshop aan te passen aan je publiek. Veelvoorkomende variaties:

- **Backend publiek:** besteed meer tijd aan `agent.yaml`, Docker en ACR; beperk de playground demo.
- **Citizen-developer publiek:** blijf in de Foundry extensie UI voor scaffolding; verminder de command line stappen.
- **Enkele track van 60 minuten:** geef alleen de introductie, demo, en Lab 01.
- **Alleen workshop-formaat (geen dia's):** open beide lab-README's en gebruik ze als het primaire script.

Als je de labs uitbreidt, draag je wijzigingen dan alstublieft terug via een PR zodat andere trainers er baat bij hebben.

---

## Aanvullende bronnen

- [Microsoft Foundry-documentatie](https://learn.microsoft.com/azure/ai-foundry/)
- [Overzicht hosted agents](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Quickstart: implementeer je eerste hosted agent (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Implementeer een hosted agent (how-to)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit voor VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## Contacten

Als je vragen hebt over het geven van deze sessie, open dan een issue in de [workshop repository](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) en tag de maintainer.

| Rol                 | Naam           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Maintainer / contact| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dit document is vertaald met behulp van de AI vertaaldienst [Co-op Translator](https://github.com/Azure/co-op-translator). Hoewel we streven naar nauwkeurigheid, dient u er rekening mee te houden dat geautomatiseerde vertalingen fouten of onnauwkeurigheden kunnen bevatten. Het originele document in de oorspronkelijke taal moet worden beschouwd als de gezaghebbende bron. Voor kritieke informatie wordt professionele menselijke vertaling aanbevolen. Wij zijn niet aansprakelijk voor eventuele misverstanden of verkeerde interpretaties die voortvloeien uit het gebruik van deze vertaling.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->