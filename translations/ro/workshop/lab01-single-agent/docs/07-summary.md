# Modulul 7 - Rezumat și pașii următori

⏱️ ~5 min

**Felicitări!** Ai creat, testat și (dacă urmezi Calea A) ai implementat un agent AI găzduit, folosind Microsoft Foundry și Foundry Toolkit pentru VS Code.

---

## Ce ai creat

Un agent **"Explică-mi ca unui director"** care:
- Primește prin HTTP rapoarte tehnice despre incidente sau actualizări operaționale (`POST /responses`)
- Le transformă în rezumate pe înțelesul tuturor, destinate conducerii
- Respectă un format de ieșire structurat (Ce s-a întâmplat / Impactul asupra afacerii / Următorul pas)
- Refuză solicitările în afara subiectului și tentativele de injectare a promptului
- Rulează ca agent găzduit, containerizat, în Microsoft Foundry Agent Service

---

## Concepte-cheie învățate

| Concept | Ce ai exersat |
|---------|-------------------|
| **Arhitectura Agent Framework** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` pipeline |
| **Ciclul de viață al unui agent găzduit** | Schelet → Configurare → Testare locală → Implementare → Verificare în cloud |
| **Proiectarea prompturilor de sistem** | Rol, public, formatul de ieșire, reguli, constrângeri de siguranță și exemple |
| **Diferențe între local și găzduit** | Identitate (acreditări personale vs. identitate gestionată), punct final, cale de rețea |
| **Limite de siguranță** | Protecție împotriva injectării prompturilor, respectarea rolului, gestionarea adecvată a cazurilor-limită |
| **Fluxul de lucru Foundry Toolkit** | Crearea proiectului, implementarea modelului, generarea scheletului agentului, Agent Inspector, implementare cu un singur clic |

---

## Ce ai finalizat

### Calea A (abonament Foundry)

- [x] Ai configurat Foundry Toolkit și ai creat un proiect Foundry cu un model implementat
- [x] Ai generat scheletul unui agent găzduit, cu o structură de proiect creată automat
- [x] Ai redactat instrucțiuni structurate pentru agent, cu reguli de siguranță
- [x] Ai testat local cu 3 scenarii funcționale (Agent Inspector)
- [x] Ai implementat agentul în Foundry Agent Service (containerizat)
- [x] Ai verificat în playground-ul cloud cu 4 teste pentru cazuri-limită/de siguranță

### Calea B (Foundry Local)

- [x] Ai configurat Foundry Toolkit cu un punct final pentru un model local
- [x] Ai generat scheletul unui proiect de agent găzduit
- [x] Ai redactat instrucțiuni structurate pentru agent, cu reguli de siguranță
- [x] Ai testat local cu 3 scenarii funcționale
- [x] Ai validat comportamentul agentului fără a avea nevoie de resurse cloud

---

## Pașii următori

### Continuă să înveți

| Resursă | Descriere |
|----------|-------------|
| **[Laboratorul 02 - Orchestrarea mai multor agenți](../../lab02-multi-agent/docs/README.md)** | Creează un flux de lucru cu 4 agenți (CV → Evaluator de potrivire cu postul) cu modele de orchestrare |
| **[Adaugă instrumente agentului tău](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Conectează API-uri, baze de date sau funcții personalizate prin Catalogul de instrumente |
| **[Adaugă cunoștințe (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Oferă agentului tău o bază solidă cu documente, depozite vectoriale sau căutare Bing |
| **[Documentația Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | Referința completă a platformei |
| **[Referința SDK-ului Agent Framework](https://learn.microsoft.com/agent-framework/)** | Documentația API pentru pachetul `agent-framework` pachetului |
| **[Foundry Toolkit - Noutăți](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Note de lansare și jurnalul modificărilor extensiei |

### Idei pentru a-ți extinde agentul

- **Adaugă un instrument pentru dată** - Permite-i agentului să includă în rezumate contextul „la data de astăzi”
- **Conectează-te la o bază de date cu incidente** - Preia detalii reale despre incidente printr-o funcție de instrument
- **Adaugă un instrument de fundamentare Bing** - Permite-i agentului să caute știri recente pentru context suplimentar
- **Încearcă modele diferite** - Compară `gpt-4.1` cu `gpt-4.1-mini` calitatea rezultatelor
- **Evaluează cu Foundry** - Folosește funcția Evaluations pentru a măsura calitatea agentului la scară largă

### Pentru utilizatorii Căii B: trecerea la implementarea în cloud

Când ești gata să implementezi în cloud:
1. Obține un abonament Azure ([azure.microsoft.com/gratuit](https://azure.microsoft.com/free/))
2. Parcurge [Modulul 01, Configurare](01-setup.md#step-2-set-up-based-on-your-access) (creează proiectul, implementează modelul, atribuie RBAC)
3. Actualizează-ți `.env` cu punctul final al proiectului Foundry și numele implementării modelului
4. Continuă cu [Modulul 05 - Implementarea în Foundry](05-deploy-to-foundry.md)

---

## Curățarea resurselor (opțional)

Dacă vrei să elimini resursele Azure create în timpul acestui atelier:

### Opțiunea 1: Șterge grupul de resurse (elimină totul)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Opțiunea 2: Șterge doar agentul găzduit

1. Deschide [ai.azure.com](https://ai.azure.com) → proiectul tău → **Build** → **Agents**.
2. Fă clic pe agentul tău → fă clic pe **Ștergere**.

### Opțiunea 3: Șterge implementarea modelului

1. În bara laterală Foundry, extinde proiectul → **Modele**.
2. Fă clic dreapta pe implementarea modelului → **Ștergere**.

> **Notă privind costurile:** Agenții găzduiți generează costuri doar când rulează. Dacă oprești sau ștergi agentul, nu se mai percep costuri recurente. Implementarea modelului poate genera un cost mic pentru capacitatea rezervată - șterge-o dacă nu mai ai nevoie de ea.

---

**Anterior:** [06 - Verificare în Playground](06-verify-in-playground.md) · **Următorul:** [08 - Depanare (Referință) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Declinare a responsabilității**:
Acest document a fost tradus folosind serviciul de traducere AI [Co-op Translator](https://github.com/Azure/co-op-translator). În timp ce ne străduim pentru acuratețe, vă rugăm să rețineți că traducerile automate pot conține erori sau inexactități. Documentul original în limba sa nativă trebuie considerat sursa autorizată. Pentru informații critice, se recomandă traducerea profesională realizată de un om. Nu ne asumăm responsabilitatea pentru eventualele neînțelegeri sau interpretări greșite care decurg din utilizarea acestei traduceri.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->