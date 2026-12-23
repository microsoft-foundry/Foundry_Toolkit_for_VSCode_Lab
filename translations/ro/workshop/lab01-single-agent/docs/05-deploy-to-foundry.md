# Modulul 5 - Implementare pe Serviciul Agent Foundry

⏱️ ~10 min

> ⚠️ **Utilizatorii Path B:** Acest modul necesită un abonament Foundry. Dacă folosiți Foundry Local, săriți la [Modulul 07 - Rezumat](07-summary.md). Ați finalizat cu succes fluxul de lucru pentru dezvoltare locală!

În acest modul, implementați agentul testat local pe Microsoft Foundry ca un **Agent Găzduit**. Implementarea construiește o imagine de container, o împinge către Azure Container Registry și pornește agentul în infrastructura gestionată de Foundry.

### Fluxul de implementare

```mermaid
flowchart LR
    A["Dockerfile
    main.py"] -->|docker build| B["Container
    Image"]
    B -->|docker push| C["Azure Container
    Registry (ACR)"]
    C -->|register agent| D["Foundry Agent
    Service"]
    D -->|start container| E["/responses
    endpoint ready"]

    style A fill:#9B59B6,color:#fff
    style B fill:#9B59B6,color:#fff
    style C fill:#E67E22,color:#fff
    style D fill:#3498DB,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## Verificarea precondițiilor

Înainte de implementare, verificați:

- [ ] Agentul trece toate cele 3 scenarii locale din [Modulul 04](04-test-locally.md)
- [ ] Aveți rolul **Azure AI User** la nivel de proiect ([Modulul 01, atribuirea RBAC](01-setup.md#deploy-a-model--assign-rbac))
- [ ] Sunteți autentificat în Azure în VS Code (pictograma Conturi afișează numele dvs.)

---

## Pasul 1: Porniți implementarea

### Opțiunea A: Implementați din Agent Inspector (recomandat)

Dacă Agent Inspector este deschis (după testare):
1. Faceți clic pe butonul **Deploy** din colțul din dreapta sus (pictogramă nor ↑).

### Opțiunea B: Implementați din Command Palette

1. Apăsați `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent**.

---

## Pasul 2: Configurați implementarea

Expertul vă solicită:

![Project Config](../../../../../translated_images/ro/05-foundry-project-setup.ca6ad16a6484e054.webp)

| Solicitare | Selecție |
|--------|-----------|
| **Abonament** | Abonamentul dvs. Azure |
| **Proiect țintă** | Proiectul dvs. Foundry (de ex., `workshop-agents`) |

Faceți clic pe **următorul** pentru a configura agentul.

![Basics config](../../../../../translated_images/ro/05-configure-basics.4d5f3d6b0d96f033.webp)

| Solicitare | Selecție |
|--------|-----------|
| **Metoda de implementare** | Container |
| **Registry container** | **ACR implicit** (Microsoft Foundry creează și gestionează unul pentru dvs.) |
| **Implementați către** | Agent nou (nume, `executive-summary-agent`) |

Faceți clic pe **următorul** pentru a revizui și implementa agentul.

![Review and deploy](../../../../../translated_images/ro/05-review-deploy.12b449d426bff886.webp)

| Solicitare | Selecție |
|--------|-----------|
| **CPU și memorie** | **0.5 nuclee CPU, 1.0 Gi memorie** (implicit - suficient pentru atelier) |

---

## Pasul 3: Implementați și monitorizați

1. Faceți clic pe **Deploy**.
2. Urmăriți panoul **Output** (selectați **Microsoft Foundry** din meniul dropdown).
3. Implementarea parcurge aceste etape:
   - **Construire Docker** - creează container din Dockerfile-ul dvs.
   - **Push Docker** - împinge imaginea în ACR (1–3 min la prima implementare)
   - **Înregistrare agent** - creează agent găzduit în Foundry
   - **Pornire container** - pornește cu identitate gestionată de sistem

4. Când este complet, apare o notificare:
   > **executive-summary-agent este implementat cu succes.** `View logs` `Run agent`

5. Faceți clic pe **Run agent** pentru a deschide Agent Playground.

![Deployment success showing Agent Playground with Running status](../../../../../translated_images/ro/05-deployed-asset.b59e6a5eef31c0b1.webp)

### Valori de stare a implementării

| Stare | Semnificație |
|--------|---------|
| **Running** | Container gata, agentul răspunde |
| **Pending** | Container în pornire - așteptați 30–60 secunde |
| **Failed** | Verificați jurnalele (vedeți depanarea mai jos) |

---

## Erori comune la implementare

| Eroare | Cauza principală | Remediere |
|-------|-----------|-----|
| `agents/write` permisiune refuzată | Lipsă rolul **Utilizator Azure AI** la nivel de proiect | [Modul 01, Atribuire RBAC](01-setup.md#deploy-a-model--assign-rbac) |
| Docker nu rulează | Docker Desktop nu este pornit | Porniți Docker Desktop → verificați `docker info` |
| Autorizare ACR | Identitate gestionată nu poate extrage imaginea | Vezi [Modul 08 - Depanare](08-troubleshooting.md) |

---

### ✅ Punct de control

- [ ] Implementarea s-a finalizat fără erori
- [ ] Agentul apare pe fila **Agent găzduit** când faci clic pe **Agenți** în cadrul proiectului tău în bara laterală Foundry Toolkit
- [ ] Starea containerului arată **Rulează**
- [ ] Fila Agent Playground este deschisă afișând detalii despre agent și URL-ul endpointului

---

**Anterior:** [04 - Testează local](04-test-locally.md) · **Următor:** [06 - Verifică în Playground →](06-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Declinare a responsabilității**:
Acest document a fost tradus folosind serviciul de traducere AI [Co-op Translator](https://github.com/Azure/co-op-translator). În timp ce ne străduim pentru acuratețe, vă rugăm să rețineți că traducerile automate pot conține erori sau inexactități. Documentul original în limba sa nativă trebuie considerat sursa autorizată. Pentru informații critice, se recomandă traducerea profesională realizată de un om. Nu ne asumăm responsabilitatea pentru eventualele neînțelegeri sau interpretări greșite care decurg din utilizarea acestei traduceri.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->