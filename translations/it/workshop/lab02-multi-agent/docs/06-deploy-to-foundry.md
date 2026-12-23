# Modulo 6 - Distribuzione in Foundry Agent Service

⏱️ ~10 min

In questo modulo distribuisci il flusso di lavoro multi-agente testato localmente in [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) come **Hosted Agent**. Il processo di distribuzione crea un'immagine del container Docker, la invia a [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro), e crea una versione dell'agente ospitato in [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Differenza principale rispetto al Lab 01:** Il processo di distribuzione è identico. Foundry tratta il flusso di lavoro multi-agente come un unico agente ospitato: la complessità è all'interno del container, ma la modalità di distribuzione è la stessa `/responses` endpoint.

### Pipeline di distribuzione

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Verifica dei prerequisiti

Prima di distribuire, verifica tutti gli elementi seguenti:

1. **L'agente supera i test locali di verifica rapida:**
   - Hai completato entrambi i test di verifica rapida nel [Modulo 5](05-test-locally.md) e il flusso di lavoro ha prodotto un output completo con schede delle lacune e URL di Microsoft Learn.

2. **Hai il ruolo [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) assegnato** (per distribuire, è necessario almeno il ruolo **Foundry Project Manager** a livello di progetto):

   > **Nota:** I ruoli RBAC di Foundry sono stati rinominati di recente: **Foundry User**, **Foundry Owner**, e **Foundry Project Manager** in precedenza si chiamavano Azure AI User, Azure AI Owner e Azure AI Project Manager. Gli ID dei ruoli e le autorizzazioni non sono cambiati.

   - Verifica in [Azure Portal](https://portal.azure.com) → la risorsa del tuo progetto **Foundry** → **Controllo degli accessi (IAM)** → **Assegnazioni di ruolo** → verifica che **Foundry User** (o un ruolo superiore) sia assegnato al tuo account.

3. **Hai effettuato l'accesso ad Azure in VS Code:**
   - Controlla l'icona Account nell'angolo in basso a sinistra di VS Code. Dovresti vedere il nome del tuo account.

4. **`agent.yaml` ha i valori corretti:**
   - Apri `PersonalCareerCopilot/agent.yaml` e verifica:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` è **non** è elencato qui: Foundry lo inserisce in fase di esecuzione. Solo `AZURE_AI_MODEL_DEPLOYMENT_NAME` deve essere dichiarato.

5. **`requirements.txt` ha le versioni corrette:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Passaggio 1: avvia la distribuzione

### Opzione A: distribuisci da Agent Inspector (consigliata)

Se l'agente è in esecuzione tramite F5 e Agent Inspector è aperto:

1. Guarda nell' **angolo in alto a destra** del pannello Agent Inspector.
2. Fai clic sul pulsante **Distribuisci** icona (a forma di nuvola con una freccia verso l'alto ↑).
3. Si apre la procedura guidata di distribuzione.

![Angolo in alto a destra di Agent Inspector con il pulsante Deploy (icona a forma di nuvola)](../../../../../translated_images/it/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Opzione B: distribuisci dalla tavolozza dei comandi

1. Premi `Ctrl+Shift+P` per aprire la **tavolozza dei comandi**.
2. Digita: **Foundry Toolkit: Deploy Hosted Agent** e selezionalo.
3. Si apre la procedura guidata di distribuzione.

---

## Passaggio 2: configura la distribuzione

### 2.1 Seleziona il progetto di destinazione

1. Un menu a discesa mostra i tuoi progetti Foundry.
2. Seleziona il progetto che hai usato durante il workshop (ad es., `workshop-agents`).

### 2.2 Seleziona il file dell'agente container

1. Ti verrà chiesto di selezionare il punto di ingresso dell'agente.
2. Vai a `workshop/lab02-multi-agent/PersonalCareerCopilot/` e seleziona **`main.py`**.

### 2.3 Configura le risorse

| Impostazione | Valore consigliato | Note |
|---------|------------------|-------|
| **Metodo di distribuzione** | **Container** (consigliato) oppure **Code** | Container crea un'immagine Docker; Code carica il codice sorgente come file ZIP (anteprima) |
| **Registro container** | **ACR predefinito** | Foundry ne crea e gestisce uno per te |
| **CPU** | `0.5` | Predefinito. I flussi di lavoro multi-agente non hanno bisogno di più CPU perché le chiamate ai modelli sono limitate dall'I/O |
| **Memoria** | `1.0Gi` | Predefinita. Aumentala se aggiungi strumenti per l'elaborazione di grandi quantità di dati |

---

## Passaggio 3: conferma e distribuisci

1. La procedura guidata mostra un riepilogo della distribuzione.
2. Controlla e fai clic su **Conferma e distribuisci**.
3. Segui l'avanzamento in VS Code.

### Cosa accade durante la distribuzione

Osserva il pannello **Output** di VS Code (seleziona il menu a discesa "Microsoft Foundry"):

1. **Build Docker** - Crea il container dal tuo `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Push Docker** - Invia l'immagine ad ACR (1-3 minuti al primo deploy).

3. **Registrazione dell'agente** - Foundry crea un agente ospitato usando i `agent.yaml` metadati. Il nome dell'agente è `PersonalCareerCopilot`.

4. **Avvio del container** - Il container si avvia nell'infrastruttura gestita di Foundry con un'identità gestita dal sistema.

> **Il primo deploy è più lento** (Il push Docker invia tutti i livelli). I deploy successivi riutilizzano i livelli memorizzati nella cache e sono più rapidi.

### Note specifiche per gli agenti multi-agente

- **Tutti e quattro gli agenti sono all'interno di un unico container.** Foundry vede un singolo agente ospitato. Il grafo WorkflowBuilder viene eseguito internamente.
- **Le chiamate MCP sono in uscita.** Il container deve avere accesso a Internet per raggiungere `https://learn.microsoft.com/api/mcp`. L'infrastruttura gestita di Foundry lo consente per impostazione predefinita.
- **[Identità gestita](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry crea automaticamente un'identità Entra **dedicata per ogni agente** per ciascun agente ospitato al momento della distribuzione. Nell'ambiente ospitato, `DefaultAzureCredential` viene risolto automaticamente nell'identità di questo agente: non è necessaria alcuna configurazione manuale dell'identità gestita.

---

## Passaggio 4: verifica lo stato della distribuzione

1. Apri la barra laterale **Foundry Toolkit** Fai clic sull'icona Foundry Toolkit nella barra delle attività (Fai clic su).
2. Nella sezione **Le mie risorse**, fai clic su **Agenti**, quindi seleziona la scheda **Hosted Agent** .
3. Fai clic su **PersonalCareerCopilot** (o sul nome del tuo agente).
4. Si apre il playground dell'agente ospitato **playground dell'agente ospitato** nella scheda **Dettagli** . Controlla **Dettagli della distribuzione** → **Stato**:

![Playground dell'agente ospitato aperto nella scheda Details, con Deployment Details che mostra lo stato dell'agente come Running](../../../../../translated_images/it/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Stato | Significato |
|--------|---------|
| **active** | L'agente è in esecuzione ed è pronto a ricevere richieste |
| **creating** | Il container è in fase di avvio (attendi 30–60 secondi) |
| **failed** | Il container non è riuscito ad avviarsi (controlla i log, vedi sotto) |

> **Nota:** La scheda **Dettagli** potrebbe mostrare etichette come "Running" o "Started", mentre lo stato dell'API sottostante usa `active`/`creating`. Entrambe le visualizzazioni indicano lo stesso stato.

> **L'avvio di un agente multi-agente richiede più tempo** rispetto a quello di un singolo agente, perché il container crea 4 istanze di agenti all'avvio. `creating` È normale che richieda fino a 2 minuti.

---

## Errori comuni di distribuzione e soluzioni

### Errore 1: autorizzazione negata - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Soluzione:** Assegna il ruolo **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** al (precedentemente **Azure AI User**) a livello di **progetto. Vedi** il [Modulo 8 - Risoluzione dei problemi](08-troubleshooting.md) per istruzioni dettagliate.

### Errore 2: Docker non è in esecuzione

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Soluzione:**
1. Avvia Docker Desktop.
2. Attendi il messaggio "Docker Desktop è in esecuzione".
3. Verifica: `docker info`
4. **Windows:** Assicurati che il backend WSL 2 sia abilitato nelle impostazioni di Docker Desktop.
5. Riprova.

### Errore 3: pip install non riesce durante la build Docker

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Soluzione:** Verifica che `requirements.txt` corrisponda:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Se la build continua a non riuscire, la rete Docker potrebbe bloccare PyPI. Controlla `docker info` le impostazioni del proxy.

### Errore 4: lo strumento MCP non funziona nell'agente ospitato

Se Gap Analyzer smette di produrre URL di Microsoft Learn dopo la distribuzione:

**Causa principale:** I criteri di rete potrebbero bloccare il traffico HTTPS in uscita dal container.

**Soluzione:**
1. Di solito non è un problema con la configurazione predefinita di Foundry.
2. Se si verifica, controlla se la rete virtuale del progetto Foundry ha un NSG che blocca il traffico HTTPS in uscita.
3. Lo strumento MCP dispone di URL di fallback integrati, quindi l'agente produrrà comunque un output (senza URL attivi).

---

### Verifica

- [ ] Il comando di distribuzione è stato completato senza errori in VS Code
- [ ] L'agente è visibile nella scheda **Hosted Agent** quando fai clic su **Agenti** sotto il tuo progetto nella barra laterale Foundry Toolkit
- [ ] Il nome dell'agente è `PersonalCareerCopilot` (oppure il nome che hai scelto)
- [ ] Lo stato del container è **Started** oppure **Running**
- [ ] (In caso di errori) Hai individuato l'errore, applicato la soluzione e ridistribuito correttamente

---

**Precedente:** [05 - Test in locale](05-test-locally.md) · **Successivo:** [07 - Verifica nel playground →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Questo documento è stato tradotto utilizzando il servizio di traduzione AI [Co-op Translator](https://github.com/Azure/co-op-translator). Sebbene ci impegniamo per garantire la precisione, si prega di notare che le traduzioni automatizzate possono contenere errori o imprecisioni. Il documento originale nella sua lingua nativa deve essere considerato la fonte autorevole. Per informazioni critiche, si raccomanda una traduzione professionale effettuata da un essere umano. Non siamo responsabili per eventuali malintesi o interpretazioni errate derivanti dall’uso di questa traduzione.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->