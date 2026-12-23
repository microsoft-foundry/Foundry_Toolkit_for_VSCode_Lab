# Modulo 7 - Riepilogo e prossimi passi

⏱️ ~5 min

**Complimenti!** Hai creato, testato e (se hai seguito il percorso A) distribuito un agente IA ospitato usando Microsoft Foundry e Foundry Toolkit per VS Code.

---

## Cosa hai creato

Un **"Spiega come se parlassi a un dirigente"** agente che:
- Riceve segnalazioni tecniche di incidenti o aggiornamenti operativi tramite HTTP (`POST /responses`)
- Li traduce in riepiloghi per dirigenti in un linguaggio semplice
- Segue un formato di output strutturato (Cosa è successo / Impatto aziendale / Passaggio successivo)
- Rifiuta richieste fuori tema e tentativi di prompt injection
- Viene eseguito come agente ospitato containerizzato in Microsoft Foundry Agent Service

---

## Concetti chiave appresi

| Concetto | Cosa hai messo in pratica |
|---------|-------------------|
| **Architettura di Agent Framework** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` pipeline |
| **Ciclo di vita dell'agente ospitato** | Impalcatura → Configurazione → Test locale → Distribuzione → Verifica nel cloud |
| **Progettazione dei prompt di sistema** | Ruolo, pubblico, formato di output, regole, vincoli di sicurezza ed esempi |
| **Differenze tra locale e ospitato** | Identità (credenziale personale vs identità gestita)endpoint, percorso di rete |
| **Limiti di sicurezza** | Difesa dai prompt injection, rispetto del ruolo, gestione appropriata dei casi limite |
| **Flusso di lavoro di Foundry Toolkit** | Creazione del progetto, distribuzione del modello, scaffolding dell'agente, Agent Inspector, distribuzione con un clic |

---

## Cosa hai completato

### Percorso A (sottoscrizione Foundry)

- [x] Configurato Foundry Toolkit e creato un progetto Foundry con un modello distribuito
- [x] Creato la struttura di un agente ospitato con struttura del progetto generata automaticamente
- [x] Scritto istruzioni strutturate per l'agente con regole di sicurezza
- [x] Testato localmente con 3 scenari funzionali (Agent Inspector)
- [x] Distribuito in Foundry Agent Service (containerizzato)
- [x] Verificato nel playground cloud con 4 test di casi limite/di sicurezza

### Percorso B (Foundry Local)

- [x] Configurato Foundry Toolkit con un endpoint di modello locale
- [x] Creato la struttura di un progetto di agente ospitato
- [x] Scritto istruzioni strutturate per l'agente con regole di sicurezza
- [x] Testato localmente con 3 scenari funzionali
- [x] Convalidato il comportamento dell'agente senza bisogno di risorse cloud

---

## Prossimi passi

### Continua ad apprendere

| Risorsa | Descrizione |
|----------|-------------|
| **[Laboratorio 02 - Orchestrazione multi-agente](../../lab02-multi-agent/docs/README.md)** | Crea un flusso di lavoro con 4 agenti (Valutatore di compatibilità tra curriculum e offerta di lavoro) con modelli di orchestrazione |
| **[Aggiungi strumenti al tuo agente](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Connetti API, database o funzioni personalizzate tramite Tool Catalog |
| **[Aggiungi conoscenze (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Fornisci basi informative al tuo agente con documenti, archivi vettoriali o ricerca Bing |
| **[Documentazione di Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | Riferimento completo della piattaforma |
| **[Riferimento SDK di Agent Framework](https://learn.microsoft.com/agent-framework/)** | Documentazione API per `agent-framework` package |
| **[Foundry Toolkit - Novità](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Note sulla versione dell'estensione e registro delle modifiche |

### Idee per estendere il tuo agente

- **Aggiungi uno strumento per la data** - Consenti all'agente di includere il contesto «alla data di oggi» nei riepiloghi
- **Connettiti a un database degli incidenti** - Recupera dettagli reali sugli incidenti tramite una funzione strumento
- **Aggiungi uno strumento di grounding Bing** - Consenti all'agente di cercare notizie recenti per avere ulteriore contesto
- **Prova modelli diversi** - Confronta `gpt-4.1` vs. `gpt-4.1-mini` qualità dell'output
- **Valuta con Foundry** - Usa la funzionalità Evaluations per misurare la qualità dell'agente su larga scala

### Per gli utenti del percorso B: passa alla distribuzione cloud

Quando sei pronto a distribuire nel cloud:
1. Ottieni una sottoscrizione Azure ([azure.microsoft.com/gratuita](https://azure.microsoft.com/free/))
2. Completa [Modulo 01, configurazione](01-setup.md#step-2-set-up-based-on-your-access) (crea progetto, distribuisci modello, assegna RBAC)
3. Aggiorna il tuo `.env` con l'endpoint del progetto Foundry e il nome della distribuzione del modello
4. Continua da [Modulo 05 - Distribuisci in Foundry](05-deploy-to-foundry.md)

---

## Pulizia delle risorse (facoltativo)

Se vuoi rimuovere le risorse Azure create durante questo workshop:

### Opzione 1: Elimina il gruppo di risorse (rimuove tutto)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Opzione 2: Elimina solo l'agente ospitato

1. Apri [ai.azure.com](https://ai.azure.com) → il tuo progetto → **Crea** → **Agenti**.
2. Fai clic sul tuo agente → fai clic su **Elimina**.

### Opzione 3: Elimina la distribuzione del modello

1. Nella barra laterale di Foundry, espandi il progetto → **Modelli**.
2. Fai clic con il pulsante destro del mouse sulla distribuzione del modello → **Elimina**.

> **Nota sui costi:** Gli agenti ospitati comportano costi solo quando sono in esecuzione. Se interrompi o elimini l'agente, non ci sono costi ricorrenti. La distribuzione del modello può comportare un piccolo costo per la capacità riservata: eliminala se hai finito.

---

**Precedente:** [06 - Verifica nel Playground](06-verify-in-playground.md) · **Successivo:** [08 - Risoluzione dei problemi (Riferimento) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Questo documento è stato tradotto utilizzando il servizio di traduzione AI [Co-op Translator](https://github.com/Azure/co-op-translator). Sebbene ci impegniamo per garantire la precisione, si prega di notare che le traduzioni automatizzate possono contenere errori o imprecisioni. Il documento originale nella sua lingua nativa deve essere considerato la fonte autorevole. Per informazioni critiche, si raccomanda una traduzione professionale effettuata da un essere umano. Non siamo responsabili per eventuali malintesi o interpretazioni errate derivanti dall’uso di questa traduzione.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->