# Configurare: extensia, proiectul și modelul

⏱️ ~15 min

În acest modul, instalați și verificați extensia Foundry Toolkit, creați (sau vă conectați la) un proiect Foundry și implementați un model pe care îl va folosi agentul.

## Pasul 1: Instalați Foundry Toolkit

**Foundry Toolkit pentru VS Code** este extensia principală pentru acest atelier. Oferă crearea proiectelor, implementarea modelelor, generarea scheletului agenților, testarea locală (Agent Inspector), precum și implementarea în cloud — totul din VS Code.

1. Deschideți VS Code, apoi apăsați `Ctrl+Shift+X` pentru a deschide panoul **Extensii** .
2. Căutați **Foundry Toolkit**.
3. Instalați **Foundry Toolkit pentru VS Code** (Editor: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. După instalare, pictograma **Foundry Toolkit** apare în bara de activități (din bara laterală din stânga).

> *Notă: În versiunile mai vechi ale extensiei, bara de activități poate afișa „AI TOOLKIT”. Funcționalitatea este identică.*

![Pictograma Foundry Toolkit selectată în bara de activități VS Code, cu bara laterală afișând My Resources (proiect cu Models, Agents, Tools, Knowledge și Evaluations) și Developer Tools](../../../../../translated_images/ro/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Pasul 2: Configurați în funcție de accesul dvs.

> **Alegeți calea:** Extindeți secțiunea de mai jos care corespunde configurației dvs. Trebuie să parcurgeți doar **o** singură cale.

<details>
<summary><strong>🅰️ Calea A — Azure cloud (necesită un abonament Azure)</strong></summary>

### Azure CLI

1. Instalați de la [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Verificați: `az --version` (așteptați-vă la versiunea 2.80.0 sau mai recentă).
3. Conectați-vă: `az login`

### Opțiuni de autentificare

Microsoft Agent Framework [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) utilizează [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) care încearcă mai multe metode de autentificare, în ordine. Alegeți-o pe cea potrivită pentru mediul dvs.:

#### Opțiunea 1: Conturi VS Code (recomandată pentru ateliere)
1. Faceți clic pe pictograma **Conturi** — (silueta unei persoane) din colțul din stânga jos al VS Code.
2. Selectați **Conectați-vă pentru a utiliza Microsoft Foundry** (sau **Conectați-vă cu Azure**).
3. Se deschide un browser — conectați-vă cu contul Azure care are acces la abonamentul dvs.
4. Reveniți la VS Code. Numele contului ar trebui să apară în colțul din stânga jos.

#### Opțiunea 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Opțiunea 3: Entitate principală de serviciu (Enterprise/CI)
Pentru medii cu acces restricționat sau CI/În pipeline-urile CD, setați aceste variabile de mediu în fișierul `.env` :
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Cum `DefaultAzureCredential` funcționează:** Încearcă mai întâi variabilele de mediu, apoi identitatea gestionată, apoi conectarea prin VS Code și, în cele din urmă, Azure CLI — și o folosește pe prima care reușește. Consultați [documentația lanțului de acreditări](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Instalați: `winget install microsoft.azd` (Windows) sau consultați [documentația de instalare](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Verificați: `azd version`
3. Conectați-vă: `azd auth login`

### Docker Desktop (opțional)

Docker este necesar numai dacă doriți să creați local containere. Extensia Foundry gestionează automat compilările în timpul implementării.

1. Instalați de la [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Verificați: `docker info`

### Abonament Azure și RBAC

1. Conectați-vă la [portal.azure.com](https://portal.azure.com).
2. Navigați la **Abonamente** și confirmați că cel puțin unul este **Activ**.
3. Notați **ID-ul abonamentului** — veți avea nevoie de el în Modulul 01.

![Panoul Abonamente din Azure Portal, care afișează un abonament activ cu ID-ul abonamentului](../../../../../translated_images/ro/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### Tabelul scenariilor RBAC

[Agent găzduit](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) implementarea necesită **permisiuni pentru acțiuni asupra datelor** pe care rolurile standard Azure `Owner` și `Contributor` nu le **includ. Folosiți tabelul de mai jos pentru a stabili de ce roluri aveți nevoie:** utilizate

| Scenariu | Roluri necesare | Unde se atribuie |
|----------|---------------|----------------------|
| Crearea unui proiect Foundry nou | **Azure AI Owner** pentru resursa Foundry | Resursa Foundry în Azure Portal |
| Implementarea într-un proiect existent (resurse noi) | **Azure AI Owner** + **Contributor** pentru abonament | Abonament + resursa Foundry |
| Implementarea într-un proiect configurat complet | **Reader** pentru cont + **Azure AI User** pentru proiect | Cont + Proiect în Azure Portal |
| Doar testare locală (fără implementare) | **Azure AI User** pentru proiect | Proiect în Azure Portal |

> **Ideea principală:** Rolurile Azure `Owner` și `Contributor` acoperă doar permisiunile de *gestionare* a (operațiunilor ARM). Aveți nevoie de [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (sau de un rol superior) pentru *acțiuni asupra datelor* precum `agents/write` necesare pentru a crea și implementa agenți.

## Conectați-vă la un proiect Foundry sau creați unul

![Comenzile Foundry Toolkit din Paleta de comenzi VS Code](../../../../../translated_images/ro/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Apăsați `Ctrl+Shift+P` → tastați **Foundry Toolkit: Create Project** → selectați comanda.
2. Selectați **abonamentul Azure** din meniul derulant.
3. Selectați sau creați un **grup de resurse** (de exemplu, `rg-hosted-agents-workshop`).
4. Selectați o **regiune** care acceptă agenți găzduiți: `East US`, `West US 2`sau `Sweden Central`. Consultați [disponibilitatea regiunilor](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Introduceți un nume pentru proiect (de exemplu, `workshop-agents`).
6. Așteptați 2–5 minute pentru furnizare. În VS Code apare o notificare de progres.
7. După finalizare, proiectul apare în bara laterală **Foundry Toolkit** sub **My Resources**.

![Bara laterală Foundry Toolkit, cu proiectul în My Resources și nodurile Models și Agents](../../../../../translated_images/ro/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Implementați un model și atribuiți RBAC

Agentul găzduit are nevoie de un model AI pentru a genera răspunsuri.

#### Matricea de selecție a modelelor
În funcție de nevoile dvs., puteți alege dintre diferite niveluri de modele:

| Model | Recomandat pentru | Cost | Note |
|-------|----------|------|-------|
| `gpt-4.1` | Răspunsuri de înaltă calitate și nuanțate | Mai ridicat | Cele mai bune rezultate, recomandat pentru testarea finală |
| `gpt-4.1-mini/gpt-5-mini` | Iterare rapidă, cost mai mic | Mai scăzut | Potrivit pentru dezvoltarea în cadrul atelierului și testarea rapidă |
| `gpt-4.1-nano` | Sarcini simple | Cel mai scăzut | Cea mai rentabilă opțiune, dar oferă răspunsuri mai simple |

1. Apăsați `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (sau faceți clic pe **Model Catalog** în bara laterală, sub **Developer Tools** → **Discover**).
2. Căutați **gpt-4.1** în catalog.
3. Găsiți **OpenAI GPT-4.1-mini** (sau `gpt-5-mini` pentru o calitate mai bună) și faceți clic pe **Deploy**.

![Catalogul de modele, care afișează modelele gpt-4.1 disponibile pentru implementare în Microsoft Foundry](../../../../../translated_images/ro/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. În configurația implementării:
   - **Numele implementării:** Păstrați valoarea implicită sau introduceți un nume personalizat. **Rețineți acest nume.**
   - **Destinație:** Selectați **Deploy to Foundry Toolkit** → alegeți proiectul.
5. Faceți clic pe **Deploy** și așteptați 1–3 minute.

> **Recomandare:** Folosiți `gpt-4.1-mini/gpt-5-mini` pentru atelier — este rapid, accesibil ca preț și oferă rezultate bune.

### Notați valorile

După implementare, notați aceste două valori (veți avea nevoie de ele în Modulul 03):

| Valoare | Unde o găsiți |
|-------|-----------------|
| **Punctul final al proiectului** | Faceți clic pe proiect în bara laterală → vizualizarea detaliilor afișează URL-ul (de exemplu, `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Numele implementării modelului** | Extindeți proiectul → **Models** → numele de lângă modelul implementat (de exemplu, `gpt-4.1-mini/gpt-5-mini`) |

### Atribuiți rolul RBAC

> ⚠️ **Acesta este pasul omis cel mai des.** Fără rolul corect, implementarea din Modulul 05 va eșua.

#### De ce rol am nevoie?
În funcție de scenariul dvs., aveți nevoie de următoarele combinații de roluri:

| Scenariu | Roluri necesare | Unde se atribuie |
|----------|---------------|----------------------|
| Crearea unui proiect Foundry nou | **Azure AI Owner** pentru resursa Foundry | Resursa Foundry în Azure Portal |
| Implementarea într-un proiect existent (resurse noi) | **Azure AI Owner** + **Contributor** pentru abonament | Abonament + resursa Foundry |
| Implementarea într-un proiect configurat complet | **Reader** pentru cont + **Azure AI User** pentru proiect | Cont + Proiect în Azure Portal |

**Ideea principală:** Rolurile Azure `Owner` și `Contributor` acoperă doar permisiunile de *gestionare* . Aveți nevoie de **Azure AI User** (sau de un rol superior) pentru *acțiuni asupra datelor* precum `agents/write` cele necesare pentru a crea și implementa agenți.

1. Deschideți [portal.azure.com](https://portal.azure.com).
2. Căutați **proiectul Foundry** dvs. → faceți clic pe rezultatul de tip **"proiect Foundry Toolkit"** (NU contul părinte).
3. Faceți clic pe **Control acces (IAM)** în navigarea din stânga.
4. Faceți clic pe **+ Adăugare** → **Adăugare atribuire de rol**.
5. **fila Rol:** Căutați **Azure AI User**, selectați-l, apoi faceți clic pe **Următorul**.
6. **fila Membri:** Selectați **Utilizator, grup sau entitate principală de serviciu** → faceți clic pe **+ Selectare membri** → găsiți-vă și selectați-vă → faceți clic pe **Selectare**.
7. Faceți clic pe **Revizuire și atribuire** → **Revizuire și atribuire** din nou.
8. **Așteptați 1–2 minute** pentru propagare.

> **De ce acest rol?** Rolurile Azure `Owner`/`Contributor` acordă doar permisiuni de gestionare. Rolul **Azure AI User** acordă `agents/write` acțiunea asupra datelor necesară pentru a crea și implementa agenți. Consultați [documentația RBAC Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Pagina Access Control IAM din Azure Portal, care afișează atribuirea rolului Azure AI User](../../../../../translated_images/ro/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Calea B — locală / nivel gratuit (nu este necesar un abonament Azure)</strong></summary>

### Foundry Local

Foundry Local vă permite să rulați modele AI pe propriul computer — nu este necesar un cont cloud. Puteți accesa modelele Foundry Local folosind Foundry Toolkit prin catalogul de modele, astfel:

1. Accesați extensia Foundry Toolkit.
2. În navigarea Foundry Toolkit, accesați **Developer Tools** > și selectați **Model Catalog**
3. În fereastra nouă, selectați **local** din bara de navigare. 
4. Derulați în jos până la **Phi 4 Mini,** și faceți clic pe **butonul de adăugare** va apărea o fereastră pop-up care indică faptul că modelul se descarcă.
5. După descărcarea modelului, puteți trece la pasul următor.

</details>

### ✅ Punct de verificare


- [ ] `Ctrl+Shift+P` → „Foundry Toolkit” afișează comenzile disponibile
- [ ] Extensia Foundry Toolkit este instalată, iar bara laterală se încarcă fără erori
- [ ] VS Code se deschide și funcționează corect
- [ ] `python --version` afișează versiunea 3.12 sau mai recentă
- [ ] Pictograma Foundry Toolkit este vizibilă în bara de activități VS Code
- [ ] **Calea A:** `az login` reușește, abonamentul este activ
- [ ] **Calea B:** Foundry Local rulează (`foundry local status`)
- [ ] **Calea A:** Proiectul Foundry este vizibil în bara laterală, modelul este implementat, rolul Azure AI User este atribuit
- [ ] **Calea B:** Foundry Local rulează cu un model
- [ ] Ați notat **punctul final** și **numele implementării modelului**



**Anterior:** [00 - Cerințe preliminare](00-prerequisites.md) · **Următorul:** [02 - Crearea unui agent găzduit →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Declinare a responsabilității**:
Acest document a fost tradus folosind serviciul de traducere AI [Co-op Translator](https://github.com/Azure/co-op-translator). În timp ce ne străduim pentru acuratețe, vă rugăm să rețineți că traducerile automate pot conține erori sau inexactități. Documentul original în limba sa nativă trebuie considerat sursa autorizată. Pentru informații critice, se recomandă traducerea profesională realizată de un om. Nu ne asumăm responsabilitatea pentru eventualele neînțelegeri sau interpretări greșite care decurg din utilizarea acestei traduceri.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->