# Modulo 7 - Verifica nel Playground

⏱️ ~10 min

In questo modulo, testi il flusso di lavoro multi-agente distribuito in VS Code e nel portale Foundry, verificando che l'agente si comporti come nei test locali.

---

## Perché testare di nuovo dopo la distribuzione?

L'ambiente ospitato differisce da quello locale per alcuni aspetti importanti:

| | Locale | Ospitato |
|--|-------|--------|
| **Identità** | Il tuo accesso personale (`DefaultAzureCredential`) | Identità Entra dedicata per agente (provisionata automaticamente al momento della distribuzione) |
| **Endpoint** | `http://localhost:8088/responses` | URL gestito da Foundry Agent Service |
| **Rete** | Il tuo computer → Azure OpenAI + MCP | Backbone di Azure (latenza inferiore) |

Una variabile di ambiente configurata male, un problema RBAC o una chiamata in uscita MCP bloccata si manifesterebbero qui per primi.

---

## Opzione A: test in VS Code Playground (consigliata come primo passo)

### Passaggio 1: individua l'agente ospitato

1. Fai clic sull'icona **Foundry Toolkit** nella barra delle attività.
2. In **My Resources**, fai clic su **Agents** nel tuo progetto, seleziona la scheda **Hosted Agent** e fai clic sul tuo agente.

![Playground dell'agente ospitato aperto nella scheda Details, con Deployment Details che mostra lo stato dell'agente come Running](../../../../../translated_images/it/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Passaggio 2: controlla lo stato

1. Il **playground dell'agente ospitato** si apre nella scheda **Details** .
2. Verifica che **Deployment Details** → **Status** sia **attivo** (VS Code potrebbe mostrare "Running" o "Started": entrambi indicano che l'agente è pronto).

### Passaggio 3: apri il Playground

1. Fai clic sulla scheda **Playground** .
2. Si apre una finestra di chat in una scheda di VS Code.

### Passaggio 4: esegui i test rapidi

Esegui i tre test rapidi qui sotto: il Test 1 riutilizza il prompt del [Modulo 5](05-test-locally.md). Digita ogni messaggio nella casella di input del Playground e premi **Invia** (oppure **Invio**).

#### Test 1 - CV completo + annuncio di lavoro (flusso standard)

Incolla il prompt completo per CV + annuncio di lavoro del Modulo 5, Test 1 (Jane Doe + Senior Cloud Engineer presso Contoso Ltd).

**Risultati attesi:**
- Punteggio di idoneità con calcolo dettagliato (scala a 100 punti)
- Sezione Competenze corrispondenti
- Sezione Competenze mancanti
- **Una scheda di lacuna per ogni competenza mancante** con URL di Microsoft Learn
- Percorso di apprendimento con tempistiche

#### Test 2 - Test breve e rapido (input minimo)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Risultati attesi:**
- Punteggio di idoneità inferiore (< 40)
- Valutazione onesta con percorso di apprendimento graduale
- Più schede di lacuna (AWS, Kubernetes, Terraform, CI/CD, lacuna di esperienza)

#### Test 3 - Candidato altamente idoneo

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Risultati attesi:**
- Punteggio di idoneità elevato (≥ 80)
- Concentrati sulla preparazione ai colloqui e sul perfezionamento
- Poche o nessuna scheda di lacuna
- Tempistiche brevi, incentrate sulla preparazione

### Passaggio 5: confronta con i risultati locali

Apri gli appunti o la scheda del browser del Modulo 5 in cui hai salvato le risposte locali. Per ogni test:

- La risposta presenta la **stessa struttura** (punteggio di idoneità, schede di lacuna, percorso)?
- Segue la **stessa griglia di valutazione** (suddivisione in 100 punti)?
- Gli **URL di Microsoft Learn** sono ancora presenti nelle schede di lacuna?
- C'è **una scheda di lacuna per ogni competenza mancante** (senza troncamenti?)?

> **Piccole differenze nella formulazione sono normali** - il modello è non deterministico. Concentrati sulla struttura, sulla coerenza della valutazione e sull'uso degli strumenti MCP.

---

## Opzione B: test nel portale Foundry

Il [portale Foundry](https://ai.azure.com) offre un playground basato sul Web, utile per condividere i risultati con colleghi o stakeholder.

### Passaggio 1: apri il portale Foundry

1. Apri il browser e vai a [https://ai.azure.com](https://ai.azure.com).
2. Accedi con lo stesso account Azure che hai usato finora nel workshop.

### Passaggio 2: vai al tuo progetto

1. Nella home page, cerca **Recent projects** nella barra laterale sinistra.
2. Fai clic sul nome del progetto (ad es., `workshop-agents`).
3. Se non lo vedi, fai clic su **All projects** e cercalo.

### Passaggio 3: individua l'agente distribuito

1. Nel riquadro di navigazione a sinistra del progetto, fai clic su **Build** → **Agents** (oppure cerca la sezione **Agents** .).
2. Dovresti visualizzare un elenco di agenti. Individua l'agente distribuito (ad es., `PersonalCareerCopilot`).
3. Fai clic sul nome dell'agente per aprire la relativa pagina dei dettagli.

### Passaggio 4: apri il Playground

1. La pagina dell'agente si apre nella scheda **Playground** . Se è selezionata un'altra scheda, fai clic su **Playground**.
2. Verifica che il selettore **Version** in alto a destra mostri la versione appena distribuita.
3. Si apre un'interfaccia di chat.

### Passaggio 5: esegui gli stessi test rapidi

Ripeti tutti e 3 i test della sezione VS Code Playground qui sopra. Confronta ogni risposta con i risultati locali del (Modulo 5) e con i risultati di VS Code Playground (nell'Opzione A qui sopra).

---

## Verifica specifica per multi-agente

Oltre alla correttezza di base, verifica questi comportamenti specifici del sistema multi-agente:

### Esecuzione degli strumenti MCP

| Controllo | Come verificare | Criterio di superamento |
|-------|---------------|----------------|
| Le chiamate MCP riescono | Le schede di lacuna contengono `learn.microsoft.com` URL | URL reali, non messaggi di ripiego |
| Più chiamate MCP | Ogni lacuna con priorità High/o Medium dispone di risorse | Non solo la prima scheda di lacuna |
| Il ripiego MCP funziona | Se mancano gli URL, verifica la presenza del testo di ripiego | L'agente produce comunque le schede di lacuna (con o senza URL) |

### Coordinamento degli agenti

| Controllo | Come verificare | Criterio di superamento |
|-------|---------------|----------------|
| Tutti e 4 gli agenti sono stati eseguiti | L'output contiene il punteggio di idoneità E le schede di lacuna | Il punteggio proviene da MatchingAgent, le schede da GapAnalyzer |
| Esecuzione sequenziale | Il tempo di risposta è ragionevole (< 2 min) | Se > 3 min, controlla gli errori nel log del terminale |
| Integrità del flusso dei dati | Le schede di lacuna fanno riferimento alle competenze del report di corrispondenza | Nessuna competenza inventata che non sia nell'annuncio di lavoro |

---

## Griglia di convalida

Usa questa griglia per valutare il comportamento dell'agente multi-agente nell'ambiente ospitato:

| # | Criteri | Criterio di superamento | Superato? |
|---|----------|---------------|-------|
| 1 | **Correttezza funzionale** | L'agente risponde a CV + annuncio di lavoro con un punteggio di idoneità e un'analisi delle lacune | |
| 2 | **Coerenza della valutazione** | Il punteggio di idoneità usa una scala a 100 punti con calcolo dettagliato | |
| 3 | **Completezza delle schede di lacuna** | Una scheda per ogni competenza mancante (non troncata né accorpata) | |
| 4 | **Integrazione degli strumenti MCP** | Le schede di lacuna includono URL reali di Microsoft Learn | |
| 5 | **Coerenza strutturale** | La struttura dell'output è coerente tra le esecuzioni locali e quelle ospitate | |
| 6 | **Tempo di risposta** | L'agente ospitato risponde entro 2 minuti per una valutazione completa | |
| 7 | **Nessun errore** | Nessun errore HTTP 500, timeout o risposta vuota | |

> Per superare la verifica, tutti e 7 i criteri devono essere soddisfatti per tutti e 3 i test rapidi in almeno un playground (VS Code o Portale).

---

## Risoluzione dei problemi del Playground

| Sintomo | Causa probabile | Soluzione |
|---------|-------------|-----|
| Il Playground non si carica | Il contenitore non è nello stato `active` stato | Torna al [Modulo 6](06-deploy-to-foundry.md), verifica lo stato della distribuzione. Attendi se `creating` |
| L'agente restituisce una risposta vuota | Il nome della distribuzione del modello non corrisponde | Verifica che `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` corrisponda al modello distribuito |
| L'agente restituisce un messaggio di errore | [Autorizzazione](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) RBAC mancante | Assegna **[Foundry User](https://aka.ms/foundry-ext-project-role)** (precedentemente Azure AI User) nell'ambito del progetto |
| Nessun URL di Microsoft Learn nelle schede di lacuna | Traffico in uscita MCP bloccato o server MCP non disponibile | Verifica se il contenitore riesce a raggiungere `learn.microsoft.com`. Vedi [Modulo 8](08-troubleshooting.md) |
| È presente una sola scheda di lacuna (troncata) | Manca il blocco "CRITICAL" nelle istruzioni di GapAnalyzer | Consulta [Modulo 3, passaggio 2.4](03-configure-agents.md) |
| Il punteggio di idoneità è molto diverso da quello locale | È stato distribuito un modello o un insieme di istruzioni diverso | Confronta `agent.yaml` le variabili di ambiente con quelle locali `.env`. Ridistribuisci se necessario |
| Nel Portale appare "Agent not found" | La distribuzione è ancora in propagazione o non è riuscita | Attendi 2 minuti e aggiorna. Se l'agente non compare ancora, ridistribuiscilo dal [Modulo 6](06-deploy-to-foundry.md) |

---

### Verifica finale

- [ ] Agente testato in VS Code Playground: tutti e 3 i test rapidi superati
- [ ] Agente testato nel [portale Foundry](https://ai.azure.com) Playground: tutti e 3 i test rapidi superati
- [ ] Le risposte sono strutturalmente coerenti con i test locali (punteggio di idoneità, schede di lacuna, percorso)
- [ ] Gli URL di Microsoft Learn sono presenti nelle schede di lacuna (Lo strumento MCP funziona nell'ambiente ospitato)
- [ ] Una scheda di lacuna per ogni competenza mancante (nessun troncamento)
- [ ] Nessun errore o timeout durante i test
- [ ] Griglia di convalida completata (tutti e 7 i criteri superati)

---

**Precedente:** [06 - Distribuisci in Foundry](06-deploy-to-foundry.md) · **Successivo:** [08 - Risoluzione dei problemi →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Questo documento è stato tradotto utilizzando il servizio di traduzione AI [Co-op Translator](https://github.com/Azure/co-op-translator). Sebbene ci impegniamo per garantire la precisione, si prega di notare che le traduzioni automatizzate possono contenere errori o imprecisioni. Il documento originale nella sua lingua nativa deve essere considerato la fonte autorevole. Per informazioni critiche, si raccomanda una traduzione professionale effettuata da un essere umano. Non siamo responsabili per eventuali malintesi o interpretazioni errate derivanti dall’uso di questa traduzione.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->