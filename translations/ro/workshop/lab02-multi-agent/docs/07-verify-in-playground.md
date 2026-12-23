# Modulul 7 - Verificare în Playground

⏱️ ~10 min

În acest modul, testezi fluxul de lucru multi-agent implementat în VS Code și Foundry Portal, confirmând că agentul se comportă la fel ca în testarea locală.

---

## De ce să testezi din nou după implementare?

Mediul găzduit diferă de cel local în câteva moduri importante:

| | Local | Găzduit |
|--|-------|--------|
| **Identitate** | Autentificarea ta personală (`DefaultAzureCredential`) | Identitate Entra dedicată pentru fiecare agent (configurată automat la implementare) |
| **Punct final** | `http://localhost:8088/responses` | URL gestionat de Foundry Agent Service |
| **Rețea** | Mașina ta → Azure OpenAI + MCP | Rețeaua backbone Azure (latență mai mică) |

O variabilă de mediu configurată greșit, o problemă RBAC sau un apel MCP de ieșire blocat se va manifesta mai întâi aici.

---

## Opțiunea A: Testare în VS Code Playground (recomandat ca prim pas)

### Pasul 1: Navighează la agentul găzduit

1. Fă clic pe pictograma **Foundry Toolkit** din bara de activități.
2. Sub **Resursele mele**, fă clic pe **Agenți** sub proiectul tău, selectează fila **Agent găzduit** apoi fă clic pe agentul tău.

![Playground-ul agentului găzduit deschis în fila Details, cu Deployment Details afișând starea agentului ca Running](../../../../../translated_images/ro/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Pasul 2: Verifică starea

1. Playground-ul **agentului găzduit** se deschide în fila **Details** .
2. Verifică dacă **Deployment Details** → **Status** este **activă** (VS Code poate afișa „Running” sau „Started” - ambele indică aceeași stare de pregătire).

### Pasul 3: Deschide Playground

1. Fă clic pe fila **Playground** .
2. Se deschide o fereastră de chat într-o filă VS Code.

### Pasul 4: Rulează testele de bază

Rulează cele trei teste de bază de mai jos - Testul 1 reutilizează promptul din [Modulul 5](05-test-locally.md). Tastează fiecare mesaj în caseta de introducere din Playground și apasă **Trimite** (sau **Enter**).

#### Testul 1 - CV complet + JD (flux standard)

Lipește promptul complet pentru CV + JD din Modulul 5, Testul 1 (Jane Doe + Senior Cloud Engineer la Contoso Ltd).

**Așteptări:**
- Scor de potrivire cu calculul detaliat (scară de 100 de puncte)
- Secțiunea Competențe potrivite
- Secțiunea Competențe lipsă
- **Un card pentru fiecare competență lipsă** cu URL-uri Microsoft Learn
- Plan de învățare cu calendar

#### Testul 2 - Test scurt și rapid (date de intrare minime)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Așteptări:**
- Scor de potrivire mai mic (< 40)
- Evaluare sinceră cu un parcurs de învățare etapizat
- Mai multe carduri cu lacune (AWS, Kubernetes, Terraform, CI/CD, lacună de experiență)

#### Testul 3 - Candidat cu potrivire ridicată

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Așteptări:**
- Scor de potrivire ridicat (≥ 80)
- Concentrare pe pregătirea pentru interviu și perfecționare
- Puține sau niciun card cu lacune
- Calendar scurt, axat pe pregătire

### Pasul 5: Compară cu rezultatele locale

Deschide notițele sau fila de browser din Modulul 5 în care ai salvat răspunsurile locale. Pentru fiecare test:

- Răspunsul are aceeași **structură** (scor de potrivire, carduri cu lacune, plan de învățare)?
- Respectă aceeași **grilă de evaluare** (defalcare pe 100 de puncte)?
- Sunt **URL-urile Microsoft Learn** încă prezente în cardurile cu lacune?
- Există **un card pentru fiecare competență lipsă** (fără trunchiere?)?

> **Diferențele minore de formulare sunt normale** - modelul este nedeterminist. Concentrează-te pe structură, consecvența punctajului și utilizarea instrumentului MCP.

---

## Opțiunea B: Testare în Foundry Portal

Foundry Portal [oferă](https://ai.azure.com) un playground web, util pentru partajarea cu colegii sau părțile interesate.

### Pasul 1: Deschide Foundry Portal

1. Deschide browserul și navighează la [https://ai.azure.com](https://ai.azure.com).
2. Conectează-te cu același cont Azure pe care l-ai folosit pe parcursul atelierului.

### Pasul 2: Navighează la proiectul tău

1. Pe pagina principală, caută **Proiecte recente** în bara laterală din stânga.
2. Fă clic pe numele proiectului tău (de exemplu, `workshop-agents`).
3. Dacă nu îl vezi, fă clic pe **Toate proiectele** și caută-l.

### Pasul 3: Găsește agentul implementat

1. În navigarea din stânga a proiectului, fă clic pe **Build** → **Agenți** (sau caută secțiunea **Agenți** .).
2. Ar trebui să vezi o listă de agenți. Găsește agentul implementat (de exemplu, `PersonalCareerCopilot`).
3. Fă clic pe numele agentului pentru a deschide pagina cu detaliile acestuia.

### Pasul 4: Deschide Playground

1. Pagina agentului se deschide în fila **Playground** . Dacă este selectată altă filă, fă clic pe **Playground**.
2. Verifică dacă selectorul **Version** din dreapta sus afișează versiunea pe care tocmai ai implementat-o.
3. Se deschide o interfață de chat.

### Pasul 5: Rulează aceleași teste de bază

Repetă toate cele 3 teste din secțiunea VS Code Playground de mai sus. Compară fiecare răspuns cu rezultatele locale (Modulul 5) și cu rezultatele din VS Code Playground (Opțiunea A de mai sus).

---

## Verificare specifică pentru multi-agent

Pe lângă corectitudinea de bază, verifică aceste comportamente specifice fluxurilor multi-agent:

### Executarea instrumentului MCP

| Verificare | Cum se verifică | Condiție de reușită |
|-------|---------------|----------------|
| Apelurile MCP reușesc | Cardurile cu lacune conțin `learn.microsoft.com` URL-uri | URL-uri reale, nu mesaje de rezervă |
| Mai multe apeluri MCP | Fiecare lacună cu prioritate ridicată/sau medie are resurse | Nu doar primul card cu lacune |
| Funcționează alternativa MCP | Dacă lipsesc URL-urile, verifică dacă apare textul alternativ | Agentul generează în continuare carduri cu lacune (cu sau fără URL-uri) |

### Coordonarea agenților

| Verificare | Cum se verifică | Condiție de reușită |
|-------|---------------|----------------|
| Au rulat toți cei 4 agenți | Rezultatul conține scorul de potrivire ȘI cardurile cu lacune | Scorul provine de la MatchingAgent, iar cardurile de la GapAnalyzer |
| Execuție secvențială | Timpul de răspuns este rezonabil (< 2 min) | Dacă durează > 3 min, verifică erorile din jurnalul terminalului |
| Integritatea fluxului de date | Cardurile cu lacune fac referire la competențe din raportul de potrivire | Nu există competențe inventate care să nu apară în JD |

---

## Grilă de validare

Folosește această grilă pentru a evalua comportamentul găzduit al fluxului tău de lucru multi-agent:

| # | Criteriu | Condiție de reușită | Trecut? |
|---|----------|---------------|-------|
| 1 | **Corectitudine funcțională** | Agentul răspunde la CV + JD cu un scor de potrivire și o analiză a lacunelor | |
| 2 | **Consecvența punctajului** | Scorul de potrivire folosește o scară de 100 de puncte, cu calcul detaliat | |
| 3 | **Completitudinea cardurilor cu lacune** | Un card pentru fiecare competență lipsă (fără trunchiere sau combinare) | |
| 4 | **Integrarea instrumentului MCP** | Cardurile cu lacune includ URL-uri Microsoft Learn reale | |
| 5 | **Consecvența structurală** | Structura rezultatului corespunde între execuțiile locale și cele găzduite | |
| 6 | **Timp de răspuns** | Agentul găzduit răspunde în cel mult 2 minute pentru o evaluare completă | |
| 7 | **Fără erori** | Fără erori HTTP 500, expirări de timp sau răspunsuri goale | |

> „Trecut” înseamnă că toate cele 7 criterii sunt îndeplinite pentru toate cele 3 teste de bază în cel puțin un playground (VS Code sau Portal).

---

## Depanarea problemelor din Playground

| Simptom | Cauză probabilă | Remediere |
|---------|-------------|-----|
| Playground nu se încarcă | Containerul nu este în starea `active` corespunzătoare | Revino la [Modulul 6](06-deploy-to-foundry.md), verifică starea implementării. Așteaptă dacă `creating` |
| Agentul returnează un răspuns gol | Numele implementării modelului nu corespunde | Verifică dacă `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` se potrivește cu modelul implementat |
| Agentul returnează un mesaj de eroare | [Permisiunea](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) RBAC lipsește | Atribuie rolul **[Foundry User](https://aka.ms/foundry-ext-project-role)** (anterior Azure AI User) la nivelul proiectului |
| Nu există URL-uri Microsoft Learn în cardurile cu lacune | Traficul de ieșire MCP este blocat sau serverul MCP nu este disponibil | Verifică dacă containerul poate accesa `learn.microsoft.com`. Consultă [Modulul 8](08-troubleshooting.md) |
| Un singur card cu lacune (trunchiat) | Lipsește blocul „CRITICAL” din instrucțiunile GapAnalyzer | Consultă [Modulul 3, Pasul 2.4](03-configure-agents.md) |
| Scorul de potrivire diferă foarte mult față de cel local | A fost implementat un model sau un set de instrucțiuni diferit | Compară `agent.yaml` variabilele de mediu cu cele locale `.env`. Reimplementează dacă este necesar |
| „Agent not found” în Portal | Implementarea încă se propagă sau a eșuat | Așteaptă 2 minute și reîmprospătează pagina. Dacă tot nu apare, reimplementează din [Modulul 6](06-deploy-to-foundry.md) |

---

### Punct de control

- [ ] Agentul a fost testat în VS Code Playground - toate cele 3 teste de bază au trecut
- [ ] Agentul a fost testat în [Foundry Portal](https://ai.azure.com) Playground - toate cele 3 teste de bază au trecut
- [ ] Răspunsurile sunt consecvente structural cu testarea locală (scor de potrivire, carduri cu lacune, plan de învățare)
- [ ] URL-urile Microsoft Learn sunt prezente în cardurile cu lacune (Instrumentul MCP funcționează în mediul găzduit)
- [ ] Un card pentru fiecare competență lipsă (fără trunchiere)
- [ ] Nu au apărut erori sau expirări de timp în timpul testării
- [ ] Grila de validare a fost completată (toate cele 7 criterii sunt îndeplinite)

---

**Anterior:** [06 - Implementarea în Foundry](06-deploy-to-foundry.md) · **Următorul:** [08 - Depanare →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Declinare a responsabilității**:
Acest document a fost tradus folosind serviciul de traducere AI [Co-op Translator](https://github.com/Azure/co-op-translator). În timp ce ne străduim pentru acuratețe, vă rugăm să rețineți că traducerile automate pot conține erori sau inexactități. Documentul original în limba sa nativă trebuie considerat sursa autorizată. Pentru informații critice, se recomandă traducerea profesională realizată de un om. Nu ne asumăm responsabilitatea pentru eventualele neînțelegeri sau interpretări greșite care decurg din utilizarea acestei traduceri.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->