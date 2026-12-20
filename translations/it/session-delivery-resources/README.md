# Come tenere questa sessione

Grazie per aver tenuto questa sessione!

Prima di tenere il workshop, procedi come segue:

1. Leggi per intero questo documento e tutte le risorse incluse.
2. Guarda la registrazione della sessione e la procedura dettagliata del workshop dall'inizio alla fine.
3. Segui entrambi i laboratori pratici dall'inizio alla fine sul tuo computer **almeno una volta** prima dell'evento.
4. Verifica il tuo progetto Microsoft Foundry, le distribuzioni dei modelli e le quote.
5. Contatta il responsabile della manutenzione se qualcosa non è chiaro.

---

## Riepilogo dei file

| Risorsa                      | Collegamento                                                                             | Descrizione                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Slide del workshop           | [Slide del workshop](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | Slide di presentazione per questo workshop, con note per il relatore e video dimostrativi incorporati        |
| Registrazione della sessione    | _Da fornire da parte del responsabile della manutenzione_                                               | Registrazione dell'introduzione al workshop e presentazione delle slide                                              |
| Registrazione completa del workshop | _Da fornire da parte del responsabile della manutenzione_                                               | Registrazione completa di entrambi i laboratori dal punto di vista di un partecipante                              |
| Documentazione del workshop        | [Repository](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | Repository del codice sorgente, file README dei laboratori e moduli con istruzioni dettagliate                                       |
| Laboratorio 01 - agente singolo         | [Laboratorio 01](../workshop/lab01-single-agent/README.md)                               | Laboratorio pratico: crea, testa e distribuisci l'agente ospitato *Spiegalo come se fossi un dirigente* ospitato     |
| Laboratorio 02 - flusso di lavoro multi-agente | [Laboratorio 02](../workshop/lab02-multi-agent/README.md)                                | Laboratorio pratico: crea il flusso di lavoro a 4 agenti *Valutatore di corrispondenza tra curriculum e offerta di lavoro* flusso di lavoro                     |
| Demo 1: agente per dirigenti             | [agente Lab01](../../../workshop/lab01-single-agent/agent)                                              | Demo del Laboratorio 01: traduci il gergo tecnico in un riepilogo per dirigenti                          |
| Demo 2: valutatore di corrispondenza tra curriculum e offerta di lavoro | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | Demo del Laboratorio 02: flusso di lavoro a 4 agenti che valuta la corrispondenza tra curriculum e offerta e genera suggerimenti     |

> **Nota per i formatori:** I collegamenti alle slide e ai video verranno aggiunti una volta pubblicate le registrazioni. Nel frattempo, contatta il responsabile della manutenzione (consulta [Contatti](#contacts)) per ottenere i materiali più aggiornati.

---

## Per iniziare

Questo workshop insegna agli sviluppatori a creare, testare e distribuire agenti IA in **Microsoft Foundry Agent Service** come **agenti ospitati** interamente da VS Code, usando l'estensione **Microsoft Foundry Toolkit** .

Il workshop è suddiviso in più sezioni, tra cui slide, **2 demo dal vivo**, e **2 laboratori pratici**.

### Tempistiche

#### Sessione completa (circa 2 ore)

| Orario            | Descrizione                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | Introduzione: agenti ospitati, Foundry Agent Service e toolkit         |
| 10:00 - 20:00   | Demo: agente per dirigenti dall'inizio alla fine                                     |
| 20:00 - 60:00   | Laboratorio 01 - agente singolo (creazione, test in locale, distribuzione, playground)     |
| 60:00 - 110:00  | Laboratorio 02 - flusso di lavoro multi-agente (Valutatore di corrispondenza tra curriculum e offerta di lavoro)         |
| 110:00 - 120:00 | Conclusioni, domande e risposte e risorse per continuare ad apprendere                       |

#### Sessione breve (circa 75 minuti)

| Orario          | Descrizione                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | Introduzione e panoramica                                           |
| 10:00 - 20:00 | Demo: agente per dirigenti                                        |
| 20:00 - 70:00 | Solo Laboratorio 01 (indicare ai partecipanti il Laboratorio 02 come attività da svolgere autonomamente)        |
| 70:00 - 75:00 | Conclusioni e domande e risposte                                              |

### Preparazione

| Risorsa                       | Collegamento                                                                                          | Descrizione                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| Documentazione del workshop         | [Repository](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | Documentazione e codice sorgente del workshop                 |
| Istruzioni per il Laboratorio 01            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | Laboratorio pratico: agente ospitato singolo                 |
| Istruzioni per il Laboratorio 02            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | Laboratorio pratico: flusso di lavoro multi-agente                |
| Elenco di controllo dei prerequisiti        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | Strumenti, account e accesso ad Azure necessari        |
| Guida introduttiva agli agenti ospitati (azd) | [Scopri](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | Guida introduttiva ufficiale per distribuire un agente ospitato con `azd` |
| Disponibilità degli agenti ospitati per area geografica | [Scopri](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | Aree geografiche supportate per gli agenti ospitati (anteprima)     |

### Prerequisiti per i formatori

Prima della sessione, assicurati di avere:

- Una **sottoscrizione Azure** con autorizzazione a creare risorse (Ruolo di proprietario o collaboratore in un gruppo di risorse).
- Accesso a un **progetto Microsoft Foundry** in una [area geografica che supporta gli agenti ospitati](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Una quota per **gpt-4.1** (o **gpt-4.1-mini**) nel tuo progetto Foundry.
- Gli strumenti seguenti installati:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Estensione Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (Facoltativo)
  - Python 3.12 o versione successiva

Esegui la [guida introduttiva agli agenti ospitati con `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) almeno una volta prima della sessione, in modo da avere come riferimento un progetto Foundry, una distribuzione del modello e un Registro Azure Container funzionanti, nel caso in cui un partecipante abbia difficoltà.

---

## Presentazione delle slide

La presentazione segue lo stesso flusso dei laboratori. Ecco alcuni punti di discussione suggeriti per ogni sezione:

| Sezione                     | Messaggio chiave                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| Titolo e agenda            | Presenta il workshop come un percorso da *VS Code a Foundry* senza dover passare da un portale all'altro.                                |
| Perché gli agenti ospitati?          | Ambiente di esecuzione gestito, distribuzione basata su ACR, API compatibile con OpenAI, `/responses` con ambito limitato ai progetti Foundry.        |
| Diagramma dell'architettura        | Esamina [l'architettura nel README](../README.md#architecture): scaffold, Inspector, ACR, Agent Service.   |
| Anatomia di un agente ospitato   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` : a cosa serve ogni file.                              |
| Demo dal vivo: agente per dirigenti  | Passa a VS Code ed esegui la [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) demo dall'inizio alla fine (consulta [Demo 1](#demo-1-executive-agent)). |
| Demo dal vivo: valutatore di corrispondenza tra curriculum e offerta di lavoro | Passa a VS Code ed esegui la [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) demo a 4 agenti (consulta [Demo 2](#demo-2-resume-to-job-fit-evaluator)). |
| Introduzione al Laboratorio 01                | Lascia il controllo ai partecipanti. Indica loro [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| i modelli multi-agente        | sequenziale, concorrente e con passaggio di controllo - anticipali prima dell'inizio del Laboratorio 02.                                           |
| Introduzione al Laboratorio 02                | Lascia il controllo ai partecipanti. Indica loro [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| Conclusioni e risorse       | I collegamenti per continuare ad apprendere sono nella sezione [Risorse aggiuntive](#additional-resources) .                      |

---

## Demo

La sessione comprende due demo dal vivo. Dedica 10 minuti a ciascuna.

| Demo | Laboratorio | File | Contenuto da mostrare |
|------|-----|-------|--------------|
| Agente per dirigenti | Laboratorio 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | Agente ospitato singolo; traduce il gergo tecnico in un riepilogo per dirigenti |
| Valutatore di corrispondenza tra curriculum e offerta di lavoro | Laboratorio 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | Orchestrazione a 4 agenti; valuta la corrispondenza tra curriculum e offerta e genera una raccomandazione |

### Demo 1: agente per dirigenti

Un agente autonomo in [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). Usalo come demo di 10 minuti prima del Laboratorio 01.

1. Apri [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) e illustra la definizione dell'agente (prompt di sistema, modello, framework).
2. Premi `F5` per avviare **Agent Inspector** in locale.
3. Incolla il prompt di esempio dal [README](../README.md#see-it-in-action) e mostra la risposta con il riepilogo per dirigenti.
4. Mostra [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) e [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) per spiegare gli artefatti di distribuzione.
5. Illustra il flusso di distribuzione (creazione dell'immagine Docker, push in ACR, creazione dell'agente ospitato) senza attendere il completamento.

### Demo 2: valutatore di corrispondenza tra curriculum e offerta di lavoro

Un flusso di lavoro a 4 agenti in [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). Usalo come demo di 10 minuti prima del Laboratorio 02.

1. Apri [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) e mostra come i quattro agenti sono collegati in un'orchestrazione sequenziale.
2. Premi `F5` per avviare **Agent Inspector** per il flusso di lavoro multi-agente.
3. Incolla una breve descrizione del lavoro e un curriculum di esempio nella chat di Inspector.
4. Esamina la pipeline a quattro agenti: analizzatore del curriculum, estrattore dei requisiti del lavoro, valutatore della corrispondenza e generatore di raccomandazioni.
5. Fai notare come l'output di ciascun sottoagente diventi il contesto per l'agente successivo, evidenziando il modello di passaggio di controllo.
6. Mostra [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) per confrontarlo con l'equivalente ad agente singolo della Demo 1.

---

## Suggerimenti per la sessione

- **Definisci le aspettative fin da subito.** Gli agenti ospitati sono in anteprima: segnala subito i limiti delle aree geografiche e le quote, così i partecipanti non avranno sorprese durante il laboratorio.
- **Esegui prima l'attività dei prerequisiti.** Entrambi i laboratori includono un'attività di `Validate prerequisites` VS Code: chiedi ai partecipanti di eseguirla prima di scrivere codice.
- **Tieni Agent Inspector visibile.** La maggior parte dei momenti di rivelazione avviene quando i partecipanti vedono il `/responses` ciclo completo attivarsi in locale.
- **Prepara un progetto di riserva.** Se la quota del progetto Foundry di un partecipante è insufficiente, condividi un progetto già predisposto per la fase di distribuzione, invece di bloccare l'intero gruppo.
- **Forma delle coppie.** Il (multi-agente) del Laboratorio 02 risulta decisamente più facile quando i partecipanti possono discutere l'orchestrazione con un partner.
- **Usa i moduli della documentazione come punti di controllo.** La cartella `docs/` di ciascun laboratorio è suddivisa in moduli numerati: usali come naturali punti di pausa.
- **Scarica in anticipo l'immagine Docker di base** sui computer condivisi del laboratorio per evitare i limiti di frequenza del registro.

---

## Risoluzione dei problemi durante la sessione

| Sintomo                                      | Prima verifica da eseguire                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Impossibile connettersi ad Agent Inspector               | Verifica che la porta `8088` sia libera e che l'attività `Run Agent HTTP Server` sia in esecuzione.               |
| Il debugger non riesce ad associarsi                     | Verifica che la porta `5679` sia libera; riavvia VS Code se `debugpy` è già in uso.                           |
| `azd up` genera un errore di autenticazione               | Esegui `az login` e `azd auth login`, assicurandoti che sia selezionato il tenant corretto.                              |
| La distribuzione si blocca durante il push in ACR                 | Verifica che Docker Desktop sia in esecuzione e che l'utente disponga dell'autorizzazione `AcrPush` nel registro.                              |
| Il modello restituisce 404 / deployment-not-found     | Il nome della distribuzione del modello in `agent.yaml` deve corrispondere alla distribuzione nel progetto Foundry.              |
| Agente ospitato bloccato in `Provisioning`         | Verifica che l'area geografica del progetto [supporti gli agenti ospitati](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) e che sia disponibile una quota. |
| Il playground restituisce 401                       | Esegui di nuovo l'autenticazione dell'estensione Foundry dalla barra delle attività di VS Code.                                     |

Per istruzioni più approfondite, ogni laboratorio include un proprio `08-troubleshooting.md` documento: indirizza lì i partecipanti:

- Laboratorio 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- Laboratorio 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## Personalizzazione di questa sessione

Puoi adattare il workshop al tuo pubblico. Ecco alcune varianti comuni:

- **Pubblico con competenze backend:** dedica più tempo a `agent.yaml`, Docker e ACR; abbrevia la demo del playground.
- **Pubblico di sviluppatori non professionisti:** rimani nell'interfaccia utente dell'estensione Foundry per creare lo scaffold; riduci i passaggi CLI.
- **Sessione singola da 60 minuti:** tieni solo l'introduzione, la demo e il Laboratorio 01.
- **Solo per il workshop (senza slide) formato:** apri entrambi i README dei laboratori e usali come copione principale.

Se ampli i laboratori, contribuisci alle modifiche inviando una PR, così anche gli altri formatori ne trarranno beneficio.

---

## Risorse aggiuntive

- [Documentazione di Microsoft Foundry](https://learn.microsoft.com/azure/ai-foundry/)
- [Panoramica degli agenti ospitati](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Guida rapida: distribuisci il tuo primo agente ospitato (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Distribuire un agente ospitato (procedura)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit per VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## Contatti

Per domande su come tenere questa sessione, apri una issue nel [repository del workshop](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) e tagga il responsabile.

| Ruolo                | Nome           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Responsabile / contatto| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Questo documento è stato tradotto utilizzando il servizio di traduzione AI [Co-op Translator](https://github.com/Azure/co-op-translator). Sebbene ci impegniamo per garantire la precisione, si prega di notare che le traduzioni automatizzate possono contenere errori o imprecisioni. Il documento originale nella sua lingua nativa deve essere considerato la fonte autorevole. Per informazioni critiche, si raccomanda una traduzione professionale effettuata da un essere umano. Non siamo responsabili per eventuali malintesi o interpretazioni errate derivanti dall’uso di questa traduzione.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->