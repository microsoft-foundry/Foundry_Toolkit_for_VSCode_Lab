# Modulul 5 - Testare locală

⏱️ ~15 min

În acest modul, vei rula local fluxul de lucru cu mai mulți agenți, îl vei testa cu Agent Inspector și vei verifica dacă toți cei patru agenți și instrumentul MCP funcționează corect înainte de implementare.

---

## Pasul 1: Pornește serverul agenților

### Opțiunea A: Folosind sarcina din VS Code (recomandat)

1. Deschide `workshop/lab02-multi-agent/PersonalCareerCopilot/` ca folder în VS Code.
2. Apasă `Ctrl+Shift+P` → tastează **Tasks: Run Task** → selectează **Run Agent HTTP Server**.
3. Sarcina pornește serverul cu debugpy atașat la portul `5679` și agentul la portul `8088`.
4. Așteaptă ca în rezultat să apară mesajul de pornire, urmat de mesajul propriu al serverului care indică faptul că este gata (între acestea pot apărea alte linii de jurnal):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### Opțiunea B: Folosind F5 (modul de depanare)

1. Apasă `F5` → selectează **Debug Local Agent HTTP Server**.
2. Serverul pornește cu suport complet pentru puncte de întrerupere – util pentru inspectarea răspunsurilor MCP sau a rezultatelor agenților.

---

## Pasul 2: Deschide Agent Inspector

1. Apasă `Ctrl+Shift+P` → tastează **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector se deschide ca panou VS Code conectat la `http://localhost:8088`.
3. Ar trebui să vezi interfața agentului, gata să primească mesaje.

![Agent Inspector deschis și gata – Playground afișează mesajul de întâmpinare](../../../../../translated_images/ro/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Dacă Agent Inspector nu se deschide:** Asigură-te că serverul a pornit complet (vei vedea `Running on http://0.0.0.0:8088` log). Dacă portul 5679 este ocupat, consultă [Modulul 8 - Depanare](08-troubleshooting.md).

---

## Pasul 2b: (Opțional) Deschide Workflow Visualizer

Foundry Toolkit include un instrument de vizualizare a fluxului de lucru în timp real, numit **Workflow Visualizer** care arată cum interacționează agenții pe măsură ce graful se execută. Este deosebit de util pentru depanarea fluxurilor de lucru cu mai mulți agenți.

1. Apasă `Ctrl+Shift+P` → tastează **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. Se deschide o filă nouă în VS Code, care afișează graful de execuție în timp real.
3. Pe măsură ce trimiți mesaje în Agent Inspector, vizualizatorul se actualizează automat – nodurile verzi indică agenții care au terminat, iar muchiile animate arată datele care circulă între ei.

> **Conflict de porturi:** Dacă portul vizualizatorului este deja utilizat, schimbă-l în Setări VS Code → **Extensii** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## Pasul 3: Rulează testele smoke

Rulează aceste două teste în ordine. Fiecare testează progresiv o parte mai amplă a fluxului de lucru.

### Testul 1: CV de bază + descrierea postului

Lipește următorul text în Agent Inspector:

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

**Structura așteptată a rezultatului:**

Răspunsul ar trebui să conțină rezultatele tuturor celor patru agenți, în ordine:

1. **Rezultatul Resume Parser** - Două secțiuni etichetate: `[PARSED RESUME]` (profilul candidatului cu competențele grupate) și `[JOB DESCRIPTION PASS-THROUGH]` (textul exact al JD, care este transmis către JD Agent)
2. **Rezultatul JD Agent** - Cerințe structurate, cu competențele obligatorii separate de cele preferate
3. **Rezultatul Matching Agent** - Scorul de potrivire (0-100) cu detalierea acestuia, competențele potrivite, competențele lipsă și lacunele
4. **Rezultatul Gap Analyzer** - Carduri individuale pentru fiecare competență lipsă, fiecare cu URL-uri Microsoft Learn

![Agent Inspector afișând răspunsul complet, cu scorul de potrivire, cardurile pentru lacune și URL-urile Microsoft Learn](../../../../../translated_images/ro/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Panoul de răspuns Agent Inspector afișând resurse de învățare cu linkuri Microsoft Learn](../../../../../translated_images/ro/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### Ce trebuie verificat în Testul 1

| Verificare | Rezultat așteptat | Trecut? |
|-------|----------|-------|
| Răspunsul conține un scor de potrivire | Un număr între 0 și 100, cu detalierea scorului | |
| Competențele potrivite sunt enumerate | Python, CI/CD (parțial), etc. | |
| Competențele lipsă sunt enumerate | Azure, Kubernetes, Terraform etc. | |
| Există carduri pentru fiecare competență lipsă | Un card pentru fiecare competență | |
| Sunt incluse URL-uri Microsoft Learn | Linkuri `learn.microsoft.com` reale | |
| Nu există mesaje de eroare în răspuns | Rezultat structurat și clar | |

### Testul 2: Caz-limită – candidat cu potrivire ridicată

Lipește un CV care se potrivește îndeaproape cu JD-ul pentru a verifica dacă GapAnalyzer gestionează scenariile cu potrivire ridicată:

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

**Comportament așteptat:**
- Scorul de potrivire ar trebui să fie **80+** (majoritatea competențelor corespund)
- Cardurile pentru lacune ar trebui să se concentreze pe perfecționare/și pregătirea pentru interviu, nu pe învățarea noțiunilor fundamentale
- Instrucțiunile GapAnalyzer precizează: „Dacă scorul de potrivire >= 80, concentrează-te pe perfecționare/și pregătirea pentru interviu”

---

## Pasul 4: Testează cu propriile date (opțional)

Încearcă să lipești propriul CV și o descriere reală a postului. Astfel poți verifica dacă:

- Agenții gestionează diferite formate de CV (cronologic, funcțional, hibrid)
- JD Agent gestionează diferite stiluri de JD (liste cu marcatori, paragrafe, structură formală)
- Instrumentul MCP returnează resurse relevante pentru competențe reale
- Cardurile pentru lacune sunt personalizate în funcție de experiența ta

> **Confidențialitate - Calea A (Foundry cloud):** Textul CV-ului și al JD-ului este trimis către implementarea ta Azure OpenAI pentru inferență. Nu este înregistrat și nici stocat de infrastructura atelierului. Folosește nume fictive (de exemplu, „Jane Doe”) dacă preferi.
>
> **Confidențialitate - Calea B (Foundry Local):** Toate cele patru inferențe ale agenților se execută integral pe dispozitivul tău. Textul CV-ului și al descrierii postului **nu părăsește niciodată dispozitivul tău**. Singurul apel extern este cel al instrumentului MCP, care preia resurse de la `https://learn.microsoft.com/api/mcp`; interogarea conține doar numele competenței, nu datele tale personale.

---

### Punct de verificare

- [ ] Serverul a pornit cu succes pe portul `8088` (jurnalul afișează `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector s-a deschis și s-a conectat la agent
- [ ] Testul 1: Răspuns complet cu scorul de potrivire, competențele potrivite/și cele lipsă, cardurile pentru lacune și URL-urile Microsoft Learn
- [ ] Testul 2: Candidatul cu potrivire ridicată obține un scor de cel puțin 80, cu recomandări axate pe perfecționare
- [ ] Toate cardurile pentru lacune sunt prezente (unul pentru fiecare competență lipsă, fără trunchiere)
- [ ] Nu există erori sau urme de stivă în terminalul serverului

---

**Anterior:** [04 - Modele de orchestrare](04-orchestration-patterns.md) · **Următorul:** [06 - Implementare în Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Declinare a responsabilității**:
Acest document a fost tradus folosind serviciul de traducere AI [Co-op Translator](https://github.com/Azure/co-op-translator). În timp ce ne străduim pentru acuratețe, vă rugăm să rețineți că traducerile automate pot conține erori sau inexactități. Documentul original în limba sa nativă trebuie considerat sursa autorizată. Pentru informații critice, se recomandă traducerea profesională realizată de un om. Nu ne asumăm responsabilitatea pentru eventualele neînțelegeri sau interpretări greșite care decurg din utilizarea acestei traduceri.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->