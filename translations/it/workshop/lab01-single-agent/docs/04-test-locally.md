# Modulo 4 - Test in locale

⏱️ ~10 min

In questo modulo eseguirai il tuo agente in locale e verificherai che funzioni correttamente usando **test funzionali del percorso ideale**. Userai Agent Inspector (interfaccia visiva) oppure chiamate HTTP dirette per confermare che l'agente produca risposte strutturate e accurate.

### Flusso di test in locale

```mermaid
flowchart TD
    A["Start agent server"] --> B["Open Agent Inspector"]
    B --> C["Send test input"]
    C --> D["Agent produces 
    structured output"]
    D --> E["Validate output 
    against expected behavior"]
    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## Opzione 1: premi F5 - Debug con Agent Inspector (consigliata)

### Avvia il debugger

1. Apri la cartella **executive-summary-agent/** direttamente in VS Code (`File → Open Folder`).
2. Apri il pannello **Run and Debug** Pannello (`Ctrl+Shift+D`).
3. Seleziona **Debug Local Agent HTTP Server** dal menu a discesa.
4. Premi **F5** (oppure fai clic su ▶ Start Debugging).

> ⚠️ **Fondamentale: seleziona l'interprete Python**
> Se ricevi l'errore "ModuleNotFoundError" o il debugger non si avvia, devi indicare a VS Code di usare il tuo ambiente virtuale:
  > 1. Premi `Ctrl+Shift+P` $\rightarrow$ digita **Python: Select Interpreter**.
  > 2. Seleziona l'interprete che si trova nella cartella `.venv` del tuo progetto (ad es., `.\.venv\Scripts\python.exe` su Windows).
  > 3. Riavvia la sessione di debug.
> Se continui a ricevere errori, aggiorna manualmente il file `tasks.json` come segue:
  > 1. Vai al `.vscode/tasks.json` file
  > 2. Individua l'attività denominata: `Run Agent HTTP Server`
  > 3. Aggiorna il valore del comando come segue:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### Cosa succede

1. Il server HTTP si avvia su `http://localhost:8088/responses`.
2. Il pannello **Agent Inspector** si apre automaticamente: un'interfaccia di chat visiva per i test.
3. I punti di interruzione sono abilitati in `main.py`.

Controlla il Terminale per verificare la presenza di:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **Se Agent Inspector non si apre:** Premi `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector connesso a localhost:8088, visualizzazione di una risposta di Executive Summary](../../../../../translated_images/it/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *Lo screenshot potrebbe mostrare il vecchio marchio "AI TOOLKIT" di una versione precedente dell'estensione.*

---

## Opzione 2: test tramite Terminale (alternativa)

Avvia l'agente in un terminale e invia richieste da un altro:

```bash
# Terminal 1: Start agent
cd executive-summary-agent/
source .venv/bin/activate
python main.py
```

```bash
# Terminal 2: Send test (curl)
curl -sS -X POST http://localhost:8088/responses \
  -H "Content-Type: application/json" \
  -d '{"input": "The API latency increased due to thread pool exhaustion caused by sync calls in v3.2.", "stream": false}'
```

---

## Test degli scenari: convalida funzionale del percorso ideale

Esegui **tutti e tre gli** scenari seguenti. Verificano che l'agente produca output corretti e strutturati per input realistici.

![Pannello Run and Debug di VS Code con Agent Inspector in esecuzione e una risposta di Executive Summary](../../../../../translated_images/it/04-local-testing.0c9b1b37b14b0b25.webp)

### Scenario 1: incidente IT - picco di latenza API

**Input:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**Comportamento previsto:**
- ✅ Rispetta la struttura di "Executive Summary" (Cosa è successo / Impatto aziendale / Passaggio successivo)
- ✅ Non usa gergo tecnico (niente "thread pool", niente "/orders", niente "v3.2")
- ✅ Indica chiaramente l'impatto aziendale (ad es., gli utenti hanno riscontrato ritardi)
- ✅ Include un passaggio successivo (ad es., correzione distribuita, monitoraggio attivo)

---

### Scenario 2: pipeline di dati - errore ETL

**Input:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**Comportamento previsto:**
- ✅ Riassume in linguaggio semplice l'errore di aggiornamento dei dati
- ✅ Menziona l'impatto sulla dashboard APAC
- ✅ Include un passaggio successivo per la correzione
- ✅ NON menziona "ETL", "schema" o altri termini tecnici

---

### Scenario 3: sicurezza - credenziale esposta

**Input:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**Comportamento previsto:**
- ✅ Descrive un problema di/sicurezza delle credenziali con un linguaggio adatto ai dirigenti
- ✅ Evidenzia il potenziale rischio (accesso non autorizzato)
- ✅ Indica l'azione correttiva (rotazione delle credenziali, audit)
- ✅ NON include termini come "static analysis", "commit history" o "hardcoded"

---

## Criteri di convalida

Per ogni scenario, verifica:

| # | Criterio | Condizione di superamento |
|---|----------|---------------|
| 1 | **Struttura** | La risposta usa il formato "Executive Summary" con tutti e tre i punti elenco |
| 2 | **Linguaggio semplice** | Nessun gergo tecnico che un dirigente non capirebbe |
| 3 | **Accuratezza** | Il riepilogo rispecchia l'input, senza dettagli inventati |
| 4 | **Brevità** | La risposta è inferiore a 100 parole |
| 5 | **Passaggio successivo** | È indicata un'azione o una misura di mitigazione chiara |

---

## Suggerimenti per il debug

| Problema | Soluzione |
|-------|-----|
| L'agente non si avvia | Controlla i `.env` valori, verifica che venv sia attivato, esegui `pip install -r requirements.txt` |
| Risposta vuota o generica | Rivedi le istruzioni in `main.py` - assicurati che il formato di output sia specificato |
| La risposta include gergo tecnico | Rafforza nelle istruzioni le regole per "rimuovere i termini tecnici" |
| Agent Inspector non si apre | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| Errori del modello nel Terminale | Verifica che `AZURE_AI_MODEL_DEPLOYMENT_NAME` corrisponda esattamente (distingue tra maiuscole e minuscole) |

---

### ✅ Punto di controllo

- [ ] L'agente si avvia localmente senza errori
- [ ] Agent Inspector si apre e mostra un'interfaccia di chat (se usi F5)
- [ ] **Scenario 1** (incidente IT) - Executive Summary strutturato, senza gergo tecnico
- [ ] **Scenario 2** (pipeline di dati) - riepilogo pertinente con impatto aziendale
- [ ] **Scenario 3** (avviso di sicurezza) - comunicazione appropriata del rischio
- [ ] Tutte le risposte rispettano la struttura di output definita

> **Salva le tue risposte** (copiale o acquisisci uno screenshot) - le confronterai con i risultati nel cloud nel Modulo 06.

---

**Precedente:** [03 - Configurazione e codice](03-configure-and-code.md) · **Successivo:** [05 - Distribuzione in Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Questo documento è stato tradotto utilizzando il servizio di traduzione AI [Co-op Translator](https://github.com/Azure/co-op-translator). Sebbene ci impegniamo per garantire la precisione, si prega di notare che le traduzioni automatizzate possono contenere errori o imprecisioni. Il documento originale nella sua lingua nativa deve essere considerato la fonte autorevole. Per informazioni critiche, si raccomanda una traduzione professionale effettuata da un essere umano. Non siamo responsabili per eventuali malintesi o interpretazioni errate derivanti dall’uso di questa traduzione.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->