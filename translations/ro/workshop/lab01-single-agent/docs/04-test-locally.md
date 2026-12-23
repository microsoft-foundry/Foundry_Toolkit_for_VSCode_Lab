# Modulul 4 - Testare locală

⏱️ ~10 min

În acest modul, rulezi agentul local și verifici că funcționează corect folosind **teste funcționale pe traseul ideal**. Vei folosi Agent Inspector (interfața vizuală) sau apeluri HTTP directe pentru a confirma că agentul produce răspunsuri structurate și exacte.

### Fluxul de testare locală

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

## Opțiunea 1: Apasă F5 - Depanare cu Agent Inspector (recomandată)

### Pornește depanatorul

1. Deschide folderul **executive-summary-agent/** direct în VS Code (`File → Open Folder`).
2. Deschide panoul **Rulare și depanare** panoul (`Ctrl+Shift+D`).
3. Selectează **Depanare server HTTP pentru agent local** din meniul derulant.
4. Apasă **F5** (sau fă clic pe ▶ Start Debugging).

> ⚠️ **Important: Selectează interpretorul Python**
> Dacă primești eroarea „ModuleNotFoundError” sau depanatorul nu pornește, trebuie să configurezi VS Code să folosească mediul virtual:
  > 1. Apasă `Ctrl+Shift+P` $\rightarrow$ tastează **Python: Select Interpreter**.
  > 2. Selectează interpretorul aflat în folderul proiectului `.venv` folder (de exemplu, `.\.venv\Scripts\python.exe` pe Windows).
  > 3. Repornește sesiunea de depanare.
> Dacă primești în continuare erori, actualizează manual fișierul `tasks.json` după cum urmează:
  > 1. Navighează la `.vscode/tasks.json` fișier
  > 2. Accesează sarcina etichetată: `Run Agent HTTP Server`
  > 3. Actualizează valoarea comenzii după cum urmează:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### Ce se întâmplă

1. Serverul HTTP pornește pe `http://localhost:8088/responses`.
2. Panoul **Agent Inspector** se deschide automat - o interfață vizuală de chat pentru testare.
3. Punctele de întrerupere sunt activate în `main.py`.

Urmărește Terminalul pentru:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **Dacă Agent Inspector nu se deschide:** Apasă `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector conectat la localhost:8088, afișând un răspuns de tip Executive Summary](../../../../../translated_images/ro/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *Captura de ecran poate afișa marca mai veche „AI TOOLKIT” dintr-o versiune anterioară a extensiei.*

---

## Opțiunea 2: Testare prin Terminal (alternativă)

Pornește agentul într-un terminal și trimite solicitări din altul:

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

## Teste de scenarii: Validare funcțională pe traseul ideal

Rulează **toate cele trei** scenarii de mai jos. Acestea verifică dacă agentul produce rezultate corecte și structurate pentru intrări realiste.

![Panoul Run and Debug din VS Code, cu Agent Inspector pornit și un răspuns de tip executive summary](../../../../../translated_images/ro/04-local-testing.0c9b1b37b14b0b25.webp)

### Scenariul 1: Incident IT - Creștere bruscă a latenței API-ului

**Intrare:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**Comportament așteptat:**
- ✅ Respectă structura „Executive Summary” (Ce s-a întâmplat / Impactul asupra afacerii / Pasul următor)
- ✅ Nu folosește jargon tehnic (fără „thread pool”, fără „/orders”, fără „v3.2”)
- ✅ Precizează clar impactul asupra afacerii (de exemplu, utilizatorii au întâmpinat întârzieri)
- ✅ Include un pas următor (de exemplu, remedierea a fost implementată, monitorizarea este activă)

---

### Scenariul 2: Pipeline de date - Eșec ETL

**Intrare:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**Comportament așteptat:**
- ✅ Rezumă eșecul reîmprospătării datelor într-un limbaj simplu
- ✅ Menționează impactul asupra tabloului de bord APAC
- ✅ Include un pas următor pentru remediere
- ✅ NU menționează „ETL”, „schema” sau alți termeni tehnici

---

### Scenariul 3: Securitate - Acreditare expusă

**Intrare:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**Comportament așteptat:**
- ✅ Descrie o problemă de securitate legată de o/acreditare, într-un limbaj potrivit pentru directori
- ✅ Evidențiază riscul potențial (acces neautorizat)
- ✅ Precizează măsura de remediere (rotirea acreditărilor, audit)
- ✅ NU include termeni precum „static analysis”, „commit history” sau „hardcoded”

---

## Criterii de validare

Pentru fiecare scenariu, verifică:

| # | Criteriu | Condiție de reușită |
|---|----------|---------------|
| 1 | **Structură** | Răspunsul folosește formatul „Executive Summary” și include toate cele trei puncte |
| 2 | **Limbaj simplu** | Fără jargon tehnic pe care un director nu l-ar înțelege |
| 3 | **Acuratețe** | Rezumatul reflectă intrarea - fără detalii inventate |
| 4 | **Concizie** | Răspunsul are mai puțin de 100 de cuvinte |
| 5 | **Pasul următor** | Este menționată o acțiune sau o măsură de atenuare clară |

---

## Sfaturi pentru depanare

| Problemă | Remediere |
|-------|-----|
| Agentul nu pornește | Verifică `.env` valorile, asigură-te că mediul virtual este activat, apoi rulează `pip install -r requirements.txt` |
| Răspuns gol sau generic | Verifică instrucțiunile din `main.py` - asigură-te că formatul de ieșire este specificat |
| Răspunsul include jargon | Consolidează regulile „elimină termenii tehnici” din instrucțiuni |
| Agent Inspector nu se deschide | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| Erori ale modelului în Terminal | Verifică dacă `AZURE_AI_MODEL_DEPLOYMENT_NAME` corespunde exact (sensibil la majuscule și minuscule) |

---

### ✅ Punct de verificare

- [ ] Agentul pornește local fără erori
- [ ] Agent Inspector se deschide și afișează o interfață de chat (dacă folosești F5)
- [ ] **Scenariul 1** (incident IT) - Executive Summary structurat, fără jargon
- [ ] **Scenariul 2** (pipeline de date) - rezumat relevant, cu impact asupra afacerii
- [ ] **Scenariul 3** (alertă de securitate) - comunicare adecvată a riscului
- [ ] Toate răspunsurile respectă structura de ieșire definită

> **Salvează-ți răspunsurile** (copie sau captură de ecran) - le vei compara cu rezultatele din cloud în Modulul 06.

---

**Anterior:** [03 - Configurare și cod](03-configure-and-code.md) · **Următorul:** [05 - Implementare în Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Declinare a responsabilității**:
Acest document a fost tradus folosind serviciul de traducere AI [Co-op Translator](https://github.com/Azure/co-op-translator). În timp ce ne străduim pentru acuratețe, vă rugăm să rețineți că traducerile automate pot conține erori sau inexactități. Documentul original în limba sa nativă trebuie considerat sursa autorizată. Pentru informații critice, se recomandă traducerea profesională realizată de un om. Nu ne asumăm responsabilitatea pentru eventualele neînțelegeri sau interpretări greșite care decurg din utilizarea acestei traduceri.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->