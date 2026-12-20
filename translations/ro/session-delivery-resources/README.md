# Cum se desfășoară această sesiune

Vă mulțumim că susțineți această sesiune!

Înainte de a susține atelierul, vă rugăm:

1. Citiți integral acest document și toate resursele incluse.
2. Urmăriți înregistrarea sesiunii și prezentarea de la un capăt la altul a atelierului.
3. Parcurgeți integral, pe propriul computer, ambele laboratoare practice **cel puțin o dată** înainte de eveniment.
4. Verificați proiectul Microsoft Foundry, implementările de modele și cotele.
5. Contactați responsabilul dacă ceva nu este clar.

---

## Rezumatul fișierului

| Resursă                      | Link                                                                             | Descriere                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Prezentarea atelierului           | [Prezentarea atelierului](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | Diapozitivele prezentării pentru acest atelier, cu notele prezentatorului și videoclipurile demonstrative încorporate        |
| Înregistrarea sesiunii    | _Va fi furnizată de responsabil_                                               | Înregistrarea introducerii atelierului și a prezentării diapozitivelor                                              |
| Înregistrarea atelierului de la un capăt la altul | _Va fi furnizată de responsabil_                                               | Înregistrarea integrală a ambelor laboratoare din perspectiva unui participant                              |
| Documentația atelierului        | [Depozit](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | Depozitul cu sursele, fișierele README ale laboratoarelor și modulele pas cu pas                                       |
| Laboratorul 01 - agent unic         | [Laboratorul 01](../workshop/lab01-single-agent/README.md)                               | Laborator practic: creați, testați și implementați agentul *Explain Like I'm an Executive* găzduit     |
| Laboratorul 02 - flux de lucru multi-agent | [Laboratorul 02](../workshop/lab02-multi-agent/README.md)                                | Laborator practic: creați fluxul de lucru cu 4 agenți *Resume to Job Fit Evaluator* de lucru                     |
| Demonstrația 1: Agent executiv             | [agentul din Lab01](../../../workshop/lab01-single-agent/agent)                                              | Demonstrația Lab 01: transformați jargonul tehnic într-un rezumat pentru directori                          |
| Demonstrația 2: Resume to Job Fit Evaluator | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | Demonstrația Lab 02: flux de lucru cu 4 agenți care evaluează potrivirea dintre CV și post și generează recomandări     |

> **Notă pentru formatori:** Linkurile către diapozitive și videoclipuri vor fi adăugate după publicarea înregistrărilor. Până atunci, contactați responsabilul (consultați [Contacte](#contacts)) pentru cele mai recente materiale.

---

## Începeți

Acest atelier îi învață pe dezvoltatori să creeze, să testeze și să implementeze agenți AI în **Microsoft Foundry Agent Service** ca **agenți găzduiți** integral din VS Code, folosind extensia **Microsoft Foundry Toolkit** .

Atelierul este împărțit în mai multe secțiuni, inclusiv diapozitive, **2 demonstrații live**, și **2 laboratoare practice**.

### Program

#### Desfășurare completă (aproximativ 2 ore)

| Durată            | Descriere                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | Introducere: agenți găzduiți, Foundry Agent Service și setul de instrumente         |
| 10:00 - 20:00   | Demonstrație: Agentul executiv de la un capăt la altul                                     |
| 20:00 - 60:00   | Laboratorul 01 - agent unic (creare, testare locală, implementare, playground)     |
| 60:00 - 110:00  | Laboratorul 02 - flux de lucru multi-agent (Resume to Job Fit Evaluator)         |
| 110:00 - 120:00 | Încheiere, întrebări și răspunsuri și resurse pentru învățare continuă                       |

#### Desfășurare scurtă (aproximativ 75 de minute)

| Durată          | Descriere                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | Introducere și prezentare generală                                           |
| 10:00 - 20:00 | Demonstrație: Agentul executiv                                        |
| 20:00 - 70:00 | Numai Laboratorul 01 (îndrumați participanții către Lab 02 pentru parcurgere în ritm propriu)        |
| 70:00 - 75:00 | Încheiere și întrebări și răspunsuri                                              |

### Pregătire

| Resursă                       | Link                                                                                          | Descriere                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| Documentația atelierului         | [Depozit](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | Documentația atelierului și codul sursă                 |
| Instrucțiuni pentru Lab 01            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | Laborator practic: agent găzduit unic                 |
| Instrucțiuni pentru Lab 02            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | Laborator practic: flux de lucru multi-agent                |
| Listă de verificare a cerințelor preliminare        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | Instrumentele, conturile și accesul Azure necesare        |
| Ghid de pornire rapidă pentru agenți găzduiți (azd) | [Aflați](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | Ghidul oficial de pornire rapidă pentru implementarea unui agent găzduit cu `azd` |
| Disponibilitatea regională a agenților găzduiți | [Aflați](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | Regiunile acceptate pentru agenții găzduiți (previzualizare)     |

### Cerințe preliminare pentru formator

Înainte de prezentare, asigurați-vă că aveți:

- Un **abonament Azure** cu permisiunea de a crea resurse (Rolul Proprietar sau Colaborator într-un grup de resurse).
- Acces la un **proiect Microsoft Foundry** dintr-o [regiune care acceptă agenți găzduiți](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Cotă pentru **gpt-4.1** (sau **gpt-4.1-mini**) în proiectul Foundry.
- Următoarele instrumente instalate:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Extensia Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (Opțional)
  - Python 3.12 sau o versiune ulterioară

Rulați [ghidul de pornire rapidă pentru agenți găzduiți cu `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) cel puțin o dată înainte de prezentare, astfel încât să aveți un proiect Foundry, o implementare de model și un Azure Container Registry funcționale, la care să vă puteți referi dacă un participant întâmpină dificultăți.

---

## Prezentarea diapozitivelor

Prezentarea urmează același flux ca laboratoarele. Puncte de discuție sugerate pentru fiecare secțiune:

| Secțiune                     | Mesaj-cheie                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| Titlu și agendă            | Prezentați atelierul ca pe o tranziție de la *VS Code la Foundry* fără a fi nevoie să schimbați portalul.                                |
| De ce agenți găzduiți?          | Rulare gestionată, implementare bazată pe ACR, API compatibil cu OpenAI, `/responses` limitat la proiectele Foundry.        |
| Diagrama arhitecturii        | Parcurgeți [arhitectura din README](../README.md#architecture): scheletul proiectului, Inspector, ACR, Agent Service.   |
| Anatomia unui agent găzduit   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` - rolul fiecărui fișier.                              |
| Demonstrație live: Agentul executiv  | Treceți la VS Code și rulați [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) demonstrația de la un capăt la altul (consultați [Demonstrația 1](#demo-1-executive-agent)). |
| Demonstrație live: Resume to Job Fit Evaluator | Treceți la VS Code și rulați [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) demonstrația cu 4 agenți (consultați [Demonstrația 2](#demo-2-resume-to-job-fit-evaluator)). |
| Prezentarea Lab 01                | Predați activitatea participanților. Indicați [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| modelele multi-agent        | Secvențial vs. concurent vs. transfer - prezentare generală înainte de începerea Lab 02.                                           |
| Prezentarea Lab 02                | Predați activitatea participanților. Indicați [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| Încheiere și resurse       | Linkuri pentru învățare continuă din secțiunea [Resurse suplimentare](#additional-resources) .                      |

---

## Demonstrații

În desfășurare sunt incluse două demonstrații live. Rezervați câte 10 minute pentru fiecare.

| Demonstrație | Laborator | Fișiere | Ce se prezintă |
|------|-----|-------|--------------|
| Agentul executiv | Lab 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | Agent găzduit unic; transformarea jargonului tehnic într-un rezumat pentru directori |
| Resume to Job Fit Evaluator | Lab 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | Orchestrare cu 4 agenți; evaluarea potrivirii dintre CV și post și generarea unei recomandări |

### Demonstrația 1: Agentul executiv

Un agent autonom în [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). Folosiți-l pentru o demonstrație de 10 minute înainte de Lab 01.

1. Deschideți [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) și parcurgeți definiția agentului (solicitarea de sistem, modelul, cadrul).
2. Apăsați `F5` pentru a lansa **Agent Inspector** local.
3. Lipiți solicitarea exemplu din [README](../README.md#see-it-in-action) și prezentați răspunsul sub formă de rezumat pentru directori.
4. Prezentați [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) și [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) pentru a explica artefactele implementării.
5. Demonstrați fluxul de implementare (creare Docker, încărcare în ACR, creare agent găzduit) fără să așteptați finalizarea.

### Demonstrația 2: Resume to Job Fit Evaluator

Un flux de lucru cu 4 agenți în [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). Folosiți-l pentru o demonstrație de 10 minute înainte de Lab 02.

1. Deschideți [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) și arătați cum sunt conectați cei patru agenți într-o orchestrare secvențială.
2. Apăsați `F5` pentru a lansa **Agent Inspector** pentru fluxul de lucru multi-agent.
3. Lipiți o descriere scurtă a postului și un CV exemplu în chatul Inspectorului.
4. Parcurgeți fluxul cu patru agenți: analizatorul CV-ului, extractorul cerințelor postului, evaluatorul potrivirii și generatorul de recomandări.
5. Arătați cum rezultatul fiecărui subagent devine contextul agentului următor, evidențiind modelul de transfer.
6. Prezentați [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) pentru a compara cu echivalentul cu un singur agent din Demonstrația 1.

---

## Sfaturi pentru desfășurare

- **Stabiliți din timp așteptările.** Agenții găzduiți sunt în previzualizare - menționați de la început restricțiile regionale și cotele, pentru ca participanții să nu fie luați prin surprindere în timpul laboratorului.
- **Rulați mai întâi activitatea pentru cerințele preliminare.** Ambele laboratoare includ o activitate `Validate prerequisites` VS Code - rugați participanții să o ruleze înainte de a scrie cod.
- **Păstrați Agent Inspector vizibil.** Cele mai multe momente de tip „aha” apar când participanții văd cum se aprinde `/responses` indicatorul ciclului local dus-întors.
- **Pregătiți un proiect de rezervă.** Dacă proiectul Foundry al unui participant atinge limita de cotă, puneți la dispoziție un proiect preconfigurat pentru etapa de implementare, în loc să blocați întreaga sală.
- **Formați perechi de participanți.** Lab 02 (multi-agent) este semnificativ mai ușor când participanții pot discuta orchestrarea cu un partener.
- **Folosiți modulele documentației ca puncte de verificare.** Folderul fiecărui laborator, `docs/` este împărțit în module numerotate - folosiți-le ca puncte naturale de pauză.
- **Descărcați în prealabil imaginea Docker de bază** pe computerele partajate pentru laborator, ca să evitați limitările de rată ale registrului.

---

## Depanarea în timpul desfășurării

| Simptom                                      | Primul lucru de încercat                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector nu se poate conecta               | Confirmați că portul `8088` este liber și că activitatea `Run Agent HTTP Server` rulează.               |
| Depanatorul nu reușește să se atașeze                     | Verificați dacă portul `5679` este liber; reporniți VS Code dacă `debugpy` este deja ocupat.                           |
| `azd up` eșuează cu o eroare de autentificare               | Rulați `az login` și `azd auth login`, asigurați-vă că este selectat locatarul corect.                              |
| Implementarea se blochează la încărcarea în ACR                 | Verificați dacă Docker Desktop rulează și dacă utilizatorul are `AcrPush` permisiuni pentru registru.                              |
| Modelul returnează 404 / deployment-not-found     | Numele implementării modelului din `agent.yaml` trebuie să corespundă implementării din proiectul Foundry.              |
| Agentul găzduit rămâne blocat în `Provisioning`         | Verificați dacă regiunea proiectului [acceptă agenți găzduiți](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) și dacă există cotă disponibilă. |
| Playground returnează 401                       | Reautentificați extensia Foundry din bara de activități VS Code.                                     |

Pentru îndrumări mai detaliate, fiecare laborator include propriul `08-troubleshooting.md` document - îndrumați participanții către acesta:

- Lab 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- Lab 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## Personalizarea acestei sesiuni

Puteți adapta atelierul pentru publicul dumneavoastră. Variante obișnuite:

- **Public format din specialiști backend:** acordați mai mult timp pentru `agent.yaml`, Docker și ACR; scurtați demonstrația playground.
- **Public format din dezvoltatori fără experiență de programare:** rămâneți în interfața extensiei Foundry pentru crearea scheletului; reduceți pașii CLI.
- **Sesiune de 60 de minute pe un singur flux:** susțineți doar introducerea, demonstrația și Lab 01.
- **Doar pentru atelier (fără diapozitive) format:** deschideți ambele fișiere README ale laboratoarelor și folosiți-le ca scenariu principal.

Dacă extindeți laboratoarele, vă rugăm să contribuiți modificările înapoi printr-un PR, astfel încât și alți formatori să beneficieze de ele.

---

## Resurse suplimentare

- [Documentația Microsoft Foundry](https://learn.microsoft.com/azure/ai-foundry/)
- [Prezentare generală a agenților găzduiți](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Ghid de pornire rapidă: implementați primul agent găzduit (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Implementarea unui agent găzduit (ghid practic)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit pentru VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## Contacte

Dacă aveți întrebări despre susținerea acestei sesiuni, vă rugăm să deschideți o problemă în [depozitul atelierului](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) și să îl menționați pe responsabil.

| Rol                | Nume           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Responsabil / de contact| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Declinare a responsabilității**:
Acest document a fost tradus folosind serviciul de traducere AI [Co-op Translator](https://github.com/Azure/co-op-translator). În timp ce ne străduim pentru acuratețe, vă rugăm să rețineți că traducerile automate pot conține erori sau inexactități. Documentul original în limba sa nativă trebuie considerat sursa autorizată. Pentru informații critice, se recomandă traducerea profesională realizată de un om. Nu ne asumăm responsabilitatea pentru eventualele neînțelegeri sau interpretări greșite care decurg din utilizarea acestei traduceri.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->