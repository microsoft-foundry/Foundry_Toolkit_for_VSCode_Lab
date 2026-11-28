# Laborator 02 - Flux de lucru Multi-Agent: Evaluator Potrivire CV → Job  

## Prezentare generală  

În acest laborator practic, vei construi o **aplicație multi-agent orientată pe flux de lucru** folosind Foundry Toolkit în VS Code și o vei implementa în Microsoft Foundry Agent Service.  

**Ce vei construi:** un Evaluator Potrivire CV → Job care parsează un CV și descrierea jobului, evaluează potrivirea și generează o hartă personalizată de învățare folosind resurse Microsoft Learn.  

---  

## Arhitectură  

```mermaid
flowchart TD
    A["User Input"] --> B["Resume Parser"]
    B -->|"[PARSED RESUME] + [JOB DESCRIPTION PASS-THROUGH]"| C["Job Description Agent"]
    C -->|"[JD REQUIREMENTS] + [PARSED RESUME PASS-THROUGH]"| D["Matching Agent"]
    D -->|fit report + gaps| E["Gap Analyzer + Microsoft Learn MCP"]
    E -->|fit score + roadmap| F["Output"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
    style F fill:#4A90D9,color:#fff
```
  
**Cum funcționează:**  
1. Utilizatorul lipește un CV și o descriere a jobului.  
2. **ResumeParser** parsează CV-ul și copiază JD verbatim într-o secțiune `[JOB DESCRIPTION PASS-THROUGH]`.  
3. **JD Agent** extrage cerințele structurate din pasaj, apoi transmite mai departe `[PARSED RESUME]` ca `[PARSED RESUME PASS-THROUGH]`.  
4. **MatchingAgent** compară `[PARSED RESUME PASS-THROUGH]` vs `[JD REQUIREMENTS]` și produce un scor de potrivire.  
5. **GapAnalyzer** transformă lacunele într-o hartă practică și accesează linkuri reale Microsoft Learn prin MCP.  

---  

## Cerințe preliminare  

Completează mai întâi Laboratorul 01:  

- [Laborator 01 - Agent unic](../lab01-single-agent/README.md)  

---  

## Partea 1: Citește modulele în ordine  

Vezi calea completă de învățare în:  

- [Documentația Laborator 2 - Cerințe preliminare](docs/00-prerequisites.md)  
- [Documentația Laborator 2 - Calea completă de învățare](docs/README.md)  
- [Ghid de rulare PersonalCareerCopilot](PersonalCareerCopilot/README.md)  

---  

## Partea 2: Construiește și testează fluxul de lucru  

1. Folosește expertul Foundry Toolkit pentru a genera proiectul bazat pe fluxul de lucru.  
2. Copiază blocurile de prompt și graficul fluxului de lucru din `PersonalCareerCopilot/main.py` în spațiul tău de lucru.  
3. Rulează local cu Agent Inspector și verifică toți cei patru agenți plus instrumentul MCP.  
4. Implementează agentul găzduit în Foundry când testarea locală are succes.  

---  

## Modele de orchestrare  

Laboratorul 02 folosește un **pipeline secvențial**: outputul fiecărui agent alimentează următorul, iar fluxul de lucru returnează răspunsul agentului final. Două modele fac acest lucru posibil:  

- **Lanț secvențial** - `WorkflowBuilder` conectează ResumeParser → JD Agent → MatchingAgent → GapAnalyzer cu o singură apelare `add_edge()` per pas  
- **Transmiterea conținutului** - pentru că fiecare agent vede doar outputul direct de la predecesorul său, ResumeParser și JD Agent copiază datele de care agenții următori au nevoie în secțiuni etichetate de pasaj  

Documentația explică și de ce laboratorul nu folosește fan-out/fan-in și cum să extinzi graficul cu un alt agent.  

Vezi [docs/04-orchestration-patterns.md](docs/04-orchestration-patterns.md).  

---  

**Anterior:** [Laborator 01 - Agent unic](../lab01-single-agent/README.md) · **Înapoi la:** [Pagina principală Workshop](../../README.md)  

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Declinare a responsabilității**:
Acest document a fost tradus folosind serviciul de traducere AI [Co-op Translator](https://github.com/Azure/co-op-translator). În timp ce ne străduim pentru acuratețe, vă rugăm să rețineți că traducerile automate pot conține erori sau inexactități. Documentul original în limba sa nativă trebuie considerat sursa autorizată. Pentru informații critice, se recomandă traducerea profesională realizată de un om. Nu ne asumăm responsabilitatea pentru eventualele neînțelegeri sau interpretări greșite care decurg din utilizarea acestei traduceri.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->