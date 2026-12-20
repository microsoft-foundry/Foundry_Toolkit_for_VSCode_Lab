# Configurazione: estensione, progetto e modello

⏱️ ~15 min

In questo modulo installerai e verificherai l'estensione Foundry Toolkit, creerai (o ti connetterai a) un progetto Foundry e distribuirai un modello che userà il tuo agente.

## Passaggio 1: installare Foundry Toolkit

**Foundry Toolkit per VS Code** è l'estensione principale per questo workshop. Offre la creazione di progetti, la distribuzione di modelli, la struttura di base per gli agenti, i test locali (Agent Inspector)e la distribuzione nel cloud, tutto da VS Code.

1. Apri VS Code e premi `Ctrl+Shift+X` per aprire il pannello **Estensioni** .
2. Cerca **Foundry Toolkit**.
3. Installa **Foundry Toolkit per VS Code** (Autore: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Dopo l'installazione, l'icona di **Foundry Toolkit** appare nella barra delle attività (barra laterale sinistra).

> *Nota: nelle versioni precedenti dell'estensione, la barra delle attività potrebbe visualizzare «AI TOOLKIT». Le funzionalità sono identiche.*

![Icona Foundry Toolkit selezionata nella barra delle attività di VS Code, con la barra laterale che mostra My Resources (progetto con Models, Agents, Tools, Knowledge ed Evaluations) e Developer Tools](../../../../../translated_images/it/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Passaggio 2: configura in base al tuo accesso

> **Scegli il tuo percorso:** Espandi la sezione seguente corrispondente alla tua configurazione. Devi completare solo **un** percorso.

<details>
<summary><strong>🅰️ Percorso A - Azure cloud (richiede una sottoscrizione Azure)</strong></summary>

### Azure CLI

1. Installa da [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Verifica: `az --version` (previsto 2.80.0+).
3. Accedi: `az login`

### Opzioni di autenticazione

Il [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) usa [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) che prova più metodi di autenticazione in sequenza. Scegli quello più adatto al tuo ambiente:

#### Opzione 1: account di VS Code (consigliata per i workshop)
1. Fai clic sull'icona **Account** icona (sagoma di una persona) nell'angolo inferiore sinistro di VS Code.
2. Seleziona **Accedi per usare Microsoft Foundry** (oppure **Accedi con Azure**).
3. Si apre un browser: accedi con l'account Azure che ha accesso alla sottoscrizione.
4. Torna a VS Code. Nell'angolo inferiore sinistro dovrebbe apparire il nome del tuo account.

#### Opzione 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Opzione 3: entità servizio (aziendale/CI)
Per ambienti con restrizioni o CI/CD, imposta queste variabili d'ambiente nel tuo `.env` file:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Come `DefaultAzureCredential` funziona:** Prova prima le variabili d'ambiente, poi l'identità gestita, quindi l'accesso di VS Code e infine Azure CLI; usa il primo metodo che riesce. Vedi [documentazione della catena di credenziali](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Installa: `winget install microsoft.azd` (Windows) oppure consulta [la documentazione di installazione](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Verifica: `azd version`
3. Accedi: `azd auth login`

### Docker Desktop (facoltativo)

Docker è necessario solo se vuoi creare container localmente. L'estensione Foundry gestisce automaticamente le compilazioni durante la distribuzione.

1. Installa da [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Verifica: `docker info`

### Sottoscrizione Azure e RBAC

1. Accedi a [portal.azure.com](https://portal.azure.com).
2. Vai a **Sottoscrizioni** e verifica che almeno una sia **Attiva**.
3. Prendi nota del tuo **ID sottoscrizione** : ti servirà nel Modulo 01.

![Riquadro Sottoscrizioni del portale Azure con una sottoscrizione attiva e il relativo ID sottoscrizione](../../../../../translated_images/it/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### Tabella degli scenari RBAC

[Agente ospitato](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) la distribuzione richiede autorizzazioni **per le azioni sui dati** che i ruoli standard di Azure `Owner` e `Contributor` non **includono. Usa la tabella seguente per determinare i ruoli necessari:** Ruoli necessari

| Scenario | Ruoli necessari | Dove assegnarli |
|----------|---------------|----------------------|
| Creare un nuovo progetto Foundry | **Azure AI Owner** nella risorsa Foundry | Risorsa Foundry nel portale Azure |
| Distribuire in un progetto esistente (nuove risorse) | **Azure AI Owner** + **Contributor** nella sottoscrizione | Sottoscrizione + risorsa Foundry |
| Distribuire in un progetto completamente configurato | **Reader** nell'account + **Azure AI User** nel progetto | Account + progetto nel portale Azure |
| Solo test locali (nessuna distribuzione) | **Azure AI User** nel progetto | Progetto nel portale Azure |

> **Punto chiave:** I ruoli `Owner` e `Contributor` Azure coprono solo le autorizzazioni di *gestione* autorizzazioni (operazioni ARM). È necessario [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (o un ruolo superiore) per *azioni sui dati* come `agents/write` , necessarie per creare e distribuire agenti.

## Connettersi a un progetto Foundry o crearne uno

![Comandi Foundry Toolkit nella tavolozza dei comandi di VS Code](../../../../../translated_images/it/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Premi `Ctrl+Shift+P` → digita **Foundry Toolkit: Create Project** → selezionalo.
2. Seleziona la tua **sottoscrizione Azure** dal menu a discesa.
3. Seleziona o crea un **gruppo di risorse** (ad es., `rg-hosted-agents-workshop`).
4. Seleziona un **area geografica** che supporti gli agenti ospitati: `East US`, `West US 2`, oppure `Sweden Central`. Vedi [disponibilità delle aree geografiche](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Inserisci un nome per il progetto (ad es., `workshop-agents`).
6. Attendi 2–5 minuti per il provisioning. In VS Code verrà visualizzata una notifica di avanzamento.
7. Al termine, il progetto apparirà nella barra laterale di **Foundry Toolkit** sotto **My Resources**.

![Barra laterale Foundry Toolkit con il progetto in My Resources e i relativi nodi Models e Agents](../../../../../translated_images/it/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Distribuire un modello e assegnare RBAC

L'agente ospitato ha bisogno di un modello di IA per generare risposte.

#### Matrice di selezione dei modelli
In base alle tue esigenze, puoi scegliere tra diversi livelli di modelli:

| Modello | Ideale per | Costo | Note |
|-------|----------|------|-------|
| `gpt-4.1` | Risposte di alta qualità e sfumate | Più elevato | Risultati migliori, consigliato per i test finali |
| `gpt-4.1-mini/gpt-5-mini` | Iterazione rapida, costo inferiore | Inferiore | Ideale per lo sviluppo durante il workshop e i test rapidi |
| `gpt-4.1-nano` | Attività leggere | Minimo | Più conveniente, ma con risposte più semplici |

1. Premi `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (oppure fai clic su **Model Catalog** nella barra laterale sotto **Developer Tools** → **Discover**).
2. Cerca **gpt-4.1** nel catalogo.
3. Trova **OpenAI GPT-4.1-mini** (oppure `gpt-5-mini` per una qualità superiore) e fai clic su **Deploy**.

![Catalogo dei modelli con i modelli gpt-4.1 disponibili per la distribuzione in Microsoft Foundry](../../../../../translated_images/it/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. Nella configurazione della distribuzione:
   - **Nome della distribuzione:** Lascia il valore predefinito o inserisci un nome personalizzato. **Ricorda questo nome.**
   - **Destinazione:** Seleziona **Deploy to Foundry Toolkit** → scegli il tuo progetto.
5. Fai clic su **Deploy** e attendi 1–3 minuti.

> **Consiglio:** Usa `gpt-4.1-mini/gpt-5-mini` per il workshop: è veloce, conveniente e offre buoni risultati.

### Prendi nota dei tuoi valori

Dopo la distribuzione, annota questi due valori (ti serviranno nel Modulo 03):

| Valore | Dove trovarlo |
|-------|-----------------|
| **Endpoint del progetto** | Fai clic sul progetto nella barra laterale → la vista dei dettagli mostra l'URL (ad es., `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Nome della distribuzione del modello** | Espandi il progetto → **Models** → il nome accanto al modello distribuito (ad es., `gpt-4.1-mini/gpt-5-mini`) |

### Assegnare il ruolo RBAC

> ⚠️ **Questo è il passaggio che viene dimenticato più spesso.** Senza il ruolo corretto, la distribuzione nel Modulo 05 avrà esito negativo.

#### Quale ruolo mi serve?
In base allo scenario, sono necessarie le seguenti combinazioni di ruoli:

| Scenario | Ruoli necessari | Dove assegnarli |
|----------|---------------|----------------------|
| Creare un nuovo progetto Foundry | **Azure AI Owner** nella risorsa Foundry | Risorsa Foundry nel portale Azure |
| Distribuire in un progetto esistente (nuove risorse) | **Azure AI Owner** + **Contributor** nella sottoscrizione | Sottoscrizione + risorsa Foundry |
| Distribuire in un progetto completamente configurato | **Reader** nell'account + **Azure AI User** nel progetto | Account + progetto nel portale Azure |

**Punto chiave:** I ruoli `Owner` e `Contributor` Azure coprono solo le autorizzazioni di *gestione* autorizzazioni. È necessario **Azure AI User** (o un ruolo superiore) per *azioni sui dati* come `agents/write` , necessarie per creare e distribuire agenti.

1. Apri [portal.azure.com](https://portal.azure.com).
2. Cerca il tuo **progetto Foundry** nome → fai clic sul risultato di tipo **"progetto Foundry Toolkit"** (NON l'account padre).
3. Fai clic su **Controllo di accesso (IAM)** nel menu di navigazione a sinistra.
4. Fai clic su **+ Aggiungi** → **Aggiungi assegnazione di ruolo**.
5. **Scheda Ruolo:** Cerca **Azure AI User**, selezionalo, quindi fai clic su **Avanti**.
6. **Scheda Membri:** Seleziona **Utente, gruppo o entità servizio** → fai clic su **+ Seleziona membri** → trova e seleziona te stesso → fai clic su **Seleziona**.
7. Fai clic su **Rivedi e assegna** → **Rivedi e assegna** di nuovo.
8. **Attendi 1–2 minuti** per la propagazione.

> **Perché questo ruolo?** I ruoli `Owner`/`Contributor` Azure concedono solo autorizzazioni di gestione. Il ruolo **Azure AI User** concede le autorizzazioni per le `agents/write` azioni sui dati necessarie per creare e distribuire agenti. Vedi [documentazione RBAC di Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Pagina Controllo di accesso IAM del portale Azure con l'assegnazione del ruolo Azure AI User](../../../../../translated_images/it/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Percorso B - Locale / livello gratuito (non serve una sottoscrizione Azure)</strong></summary>

### Foundry Local

Foundry Local consente di eseguire modelli di IA sul proprio computer, senza bisogno di un account cloud. Puoi accedere ai modelli Foundry Local tramite Foundry Toolkit, usando il catalogo dei modelli, come segue:

1. Vai all'estensione Foundry Toolkit.
2. Nella navigazione di Foundry Toolkit, vai a **Developer Tools** > e seleziona **Model Catalog**
3. Nella nuova finestra, seleziona **local** dalla barra di navigazione. 
4. Scorri fino a **Phi 4 Mini,** e fai clic sul **pulsante di aggiunta** apparirà un popup che indica che il modello è in fase di download.
5. Una volta scaricato il modello, puoi passare al passaggio successivo.

</details>

### ✅ Verifica


- [ ] `Ctrl+Shift+P` → «Foundry Toolkit» mostra i comandi disponibili
- [ ] Estensione Foundry Toolkit installata e barra laterale caricata senza errori
- [ ] VS Code si apre e funziona correttamente
- [ ] `python --version` mostra 3.12+
- [ ] Icona Foundry Toolkit visibile nella barra delle attività di VS Code
- [ ] **Percorso A:** `az login` riesce, la sottoscrizione è Attiva
- [ ] **Percorso B:** Foundry Local è in esecuzione (`foundry local status`)
- [ ] **Percorso A:** Progetto Foundry visibile nella barra laterale, modello distribuito, ruolo Azure AI User assegnato
- [ ] **Percorso B:** Foundry Local in esecuzione con un modello
- [ ] Hai annotato il tuo **endpoint** e il **nome della distribuzione del modello**



**Precedente:** [00 - Prerequisiti](00-prerequisites.md) · **Successivo:** [02 - Creare un agente ospitato →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Questo documento è stato tradotto utilizzando il servizio di traduzione AI [Co-op Translator](https://github.com/Azure/co-op-translator). Sebbene ci impegniamo per garantire la precisione, si prega di notare che le traduzioni automatizzate possono contenere errori o imprecisioni. Il documento originale nella sua lingua nativa deve essere considerato la fonte autorevole. Per informazioni critiche, si raccomanda una traduzione professionale effettuata da un essere umano. Non siamo responsabili per eventuali malintesi o interpretazioni errate derivanti dall’uso di questa traduzione.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->