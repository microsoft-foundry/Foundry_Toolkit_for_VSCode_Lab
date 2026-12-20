# Modulo 5 - Test in locale

⏱️ ~15 min

In questo modulo eseguirai localmente il flusso di lavoro multi-agente, lo testerai con Agent Inspector e verificherai che tutti e quattro gli agenti e lo strumento MCP funzionino correttamente prima della distribuzione.

---

## Passaggio 1: avviare il server dell'agente

### Opzione A: usare l'attività di VS Code (consigliata)

1. Apri `workshop/lab02-multi-agent/PersonalCareerCopilot/` come cartella di VS Code.
2. Premi `Ctrl+Shift+P` → digita **Tasks: Run Task** → seleziona **Run Agent HTTP Server**.
3. L'attività avvia il server con debugpy collegato sulla porta `5679` e l'agente sulla porta `8088`.
4. Attendi che l'output mostri il messaggio di avvio, seguito dal messaggio di pronto del server (nel frattempo potrebbero comparire altre righe di log):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### Opzione B: usare F5 (modalità debug)

1. Premi `F5` → seleziona **Debug Local Agent HTTP Server**.
2. Il server si avvia con il supporto completo ai breakpoint: utile per esaminare le risposte MCP o gli output dell'agente.

---

## Passaggio 2: aprire Agent Inspector

1. Premi `Ctrl+Shift+P` → digita **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector si apre come pannello di VS Code collegato a `http://localhost:8088`.
3. Dovresti vedere l'interfaccia dell'agente pronta a ricevere messaggi.

![Agent Inspector aperto e pronto: Playground mostra il messaggio di benvenuto](../../../../../translated_images/it/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Se Agent Inspector non si apre:** Assicurati che il server sia completamente avviato (vedi il `Running on http://0.0.0.0:8088` log). Se la porta 5679 è occupata, consulta [Modulo 8 - Risoluzione dei problemi](08-troubleshooting.md).

---

## Passaggio 2b: (Facoltativo) aprire Workflow Visualizer

Foundry Toolkit include un **Workflow Visualizer** in tempo reale, che mostra come interagiscono gli agenti durante l'esecuzione del grafo. È particolarmente utile per il debug multi-agente.

1. Premi `Ctrl+Shift+P` → digita **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. Si apre una nuova scheda di VS Code che mostra il grafo di esecuzione in tempo reale.
3. Quando invii messaggi in Agent Inspector, il visualizzatore si aggiorna automaticamente: i nodi verdi indicano gli agenti completati, mentre i bordi animati mostrano il flusso dei dati.

> **Conflitto di porta:** Se la porta del visualizzatore è già in uso, modificala in VS Code Settings → **Extensions** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## Passaggio 3: eseguire i test smoke

Esegui questi due test nell'ordine indicato. Ciascuno verifica una porzione progressivamente più ampia del flusso di lavoro.

### Test 1: CV di base + descrizione del lavoro

Incolla quanto segue in Agent Inspector:

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Struttura dell'output prevista:**

La risposta dovrebbe contenere l'output di tutti e quattro gli agenti, in sequenza:

1. **Output di Resume Parser** - Due sezioni etichettate: `[PARSED RESUME]` (profilo del candidato con competenze raggruppate) e `[JOB DESCRIPTION PASS-THROUGH]` (testo letterale della descrizione del lavoro che viene passato a JD Agent)
2. **Output di JD Agent** - Requisiti strutturati con competenze obbligatorie e preferenziali separate
3. **Output di Matching Agent** - Punteggio di compatibilità (0-100) con dettaglio, competenze corrispondenti, competenze mancanti e lacune
4. **Output di Gap Analyzer** - Schede individuali delle lacune per ogni competenza mancante, ciascuna con URL di Microsoft Learn

![Agent Inspector mostra la risposta completa con punteggio di compatibilità, schede delle lacune e URL di Microsoft Learn](../../../../../translated_images/it/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Pannello della risposta di Agent Inspector con risorse di apprendimento e link a Microsoft Learn](../../../../../translated_images/it/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### Cosa verificare nel Test 1

| Verifica | Risultato atteso | Superato? |
|-------|----------|-------|
| La risposta contiene un punteggio di compatibilità | Numero compreso tra 0 e 100 con dettaglio | |
| Le competenze corrispondenti sono elencate | Python, CI/CD (parziale), ecc. | |
| Le competenze mancanti sono elencate | Azure, Kubernetes, Terraform, ecc. | |
| Esistono schede delle lacune per ogni competenza mancante | Una scheda per competenza | |
| Sono presenti gli URL di Microsoft Learn | Link `learn.microsoft.com` reali | |
| Nessun messaggio di errore nella risposta | Output strutturato e pulito | |

### Test 2: caso limite - candidato con alta compatibilità

Incolla un CV che corrisponda strettamente alla descrizione del lavoro per verificare che GapAnalyzer gestisca gli scenari di alta compatibilità:

```
Resume:
Alex Chen
Senior Cloud Engineer with 7 years of experience.
Skills: Python, Azure (AKS, Functions, DevOps), Kubernetes, Terraform, CI/CD (GitHub Actions, Azure Pipelines), Go, Prometheus, Grafana, cost optimization.
Certifications: Azure Solutions Architect Expert, Azure DevOps Engineer Expert.
Led infrastructure migration to Azure for 3 enterprise clients.
Education: M.S. Computer Science, Tech University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Comportamento previsto:**
- Il punteggio di compatibilità dovrebbe essere **80+** (la maggior parte delle competenze corrisponde)
- Le schede delle lacune dovrebbero concentrarsi sul perfezionamento/e sulla preparazione ai colloqui, anziché sull'apprendimento delle basi
- Le istruzioni di GapAnalyzer dicono: «Se la compatibilità >= 80, concentrati sul perfezionamento/e sulla preparazione ai colloqui»

---

## Passaggio 4: testare con i propri dati (facoltativo)

Prova a incollare il tuo CV e una descrizione reale del lavoro. In questo modo potrai verificare che:

- Gli agenti gestiscano diversi formati di CV (cronologico, funzionale, ibrido)
- JD Agent gestisca diversi stili di descrizione del lavoro (punti elenco, paragrafi, testo strutturato)
- Lo strumento MCP restituisca risorse pertinenti per competenze reali
- Le schede delle lacune siano personalizzate in base al tuo profilo specifico

> **Privacy - Percorso A (Foundry cloud):** Il testo del CV e della descrizione del lavoro viene inviato alla distribuzione Azure OpenAI per l'inferenza. Non viene registrato né archiviato dall'infrastruttura del workshop. Usa nomi segnaposto (ad es. «Jane Doe») se preferisci.
>
> **Privacy - Percorso B (Foundry Local):** Tutte e quattro le inferenze degli agenti vengono eseguite interamente sul tuo dispositivo. Il testo del CV e della descrizione del lavoro **non lascia mai il tuo computer**. L'unica chiamata in uscita è quella dello strumento MCP per recuperare risorse da `https://learn.microsoft.com/api/mcp`; la query contiene solo il nome della competenza, non i tuoi dati personali.

---

### Verifica

- [ ] Server avviato correttamente sulla porta `8088` (il log mostra `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector aperto e connesso all'agente
- [ ] Test 1: risposta completa con punteggio di compatibilità, competenze corrispondenti e/competenze mancanti, schede delle lacune e URL di Microsoft Learn
- [ ] Test 2: il candidato con alta compatibilità ottiene un punteggio pari o superiore a 80 e raccomandazioni incentrate sul perfezionamento
- [ ] Tutte le schede delle lacune sono presenti (una per ogni competenza mancante, senza troncamenti)
- [ ] Nessun errore o stack trace nel terminale del server

---

**Precedente:** [04 - Modelli di orchestrazione](04-orchestration-patterns.md) · **Successivo:** [06 - Distribuire in Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Questo documento è stato tradotto utilizzando il servizio di traduzione AI [Co-op Translator](https://github.com/Azure/co-op-translator). Sebbene ci impegniamo per garantire la precisione, si prega di notare che le traduzioni automatizzate possono contenere errori o imprecisioni. Il documento originale nella sua lingua nativa deve essere considerato la fonte autorevole. Per informazioni critiche, si raccomanda una traduzione professionale effettuata da un essere umano. Non siamo responsabili per eventuali malintesi o interpretazioni errate derivanti dall’uso di questa traduzione.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->