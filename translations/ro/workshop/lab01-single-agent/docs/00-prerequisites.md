# Modulul 0 - Introducere

⏱️ ~10 min

> [!WARNING]
> **Previzualizare și limitări:** [Agenții găzduiți](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) sunt în prezent în **previzualizare publică** - nu sunt recomandați pentru sarcini de producție. Fiți conștienți de următoarele:
> - **Regiunile suportate sunt limitate** - verificați [disponibilitatea regiunii](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) înainte de a crea resurse. Dacă alegeți o regiune neacceptată, implementarea va eșua.
> - Pachetul `agent-framework-foundry-hosting` este pre-lansare - API-urile pot suferi modificări între versiuni.
> - Limite de scalare: agenții găzduiți suportă 0–5 replici (inclusiv scalare la zero).
> - Unele funcționalități prezentate în acest atelier pot suferi modificări pe măsură ce serviciul se apropie de GA.

## Ce vei construi

În acest atelier, vei construi un agent **„Explică-mi ca unui Executiv”** - un agent AI găzduit care preia actualizări tehnice complexe și le rescrie ca rezumate simple, în limba engleză, pentru executivi.

```mermaid
flowchart LR
    A["🧑‍💻 You send a\ntechnical update"] --> B["🤖 Executive Summary\nAgent"]
    B --> C["📝 Plain-English\nexecutive summary"]
```

**Agentul folosește:**
- **Microsoft Agent Framework** - pentru logica și structura agentului
- **Foundry Toolkit pentru VS Code** - pentru scaffold, testare locală și implementare
- **Un model AI** (de exemplu, `gpt-4.1-mini/gpt-5-mini`) - pentru generarea rezumatelor

La finalul acestui laborator, vei avea un agent funcțional pe care îl poți testa local prin Agent Inspector și, opțional, implementa în cloud.

---

## Ce sunt agenții găzduiți?

Un **agent găzduit** este un agent AI care rulează ca un serviciu gestionat în Microsoft Foundry. În loc să gestionezi propria infrastructură, împachetezi codul agentului într-un container iar Foundry se ocupă de scalare, găzduire și expunerea lui printr-un endpoint HTTP standard.

| Concept | Ce înseamnă |
|---------|--------------|
| **Agent** | Codul tău Python care primește un mesaj de la utilizator, apelează un model AI și returnează un răspuns structurat |
| **Găzduit** | Foundry rulează containerul tău pentru tine - fără VM-uri, fără Kubernetes, fără infrastructură de gestionat |
| **Protocol de răspunsuri** | Un API HTTP standard (`POST /responses`) pe care orice client îl poate apela pentru a interacționa cu agentul tău |
| **Agent Inspector** | O interfață de testare locală (încorporată în Foundry Toolkit) care îți permite să discuți cu agentul înainte de implementare |

În acest atelier, vei ajunge de la zero la un agent complet găzduit - sau te poți opri la testarea locală dacă preferi.

---

## Alege-ți calea

> ⚠️ **Alege o cale înainte de a continua.** Alegerea ta determină ce unelte să instalezi și ce module să urmezi. Poți schimba de la Calea B → Calea A mai târziu, dacă obții un abonament.

<details open>
<summary><strong>🅰️ Calea A - Cloud Azure (necesită abonament Azure)</strong></summary>

| | Detalii |
|---|---|
| **Pentru cine este?** | Ai un abonament Azure activ și poți crea resurse Foundry |
| **Model** | Azure OpenAI prin Foundry (de exemplu, `gpt-4.1-mini/gpt-5-mini`) |
| **Module acoperite** | Toate modulele (00–07) |
| **Implementare în cloud?** | ✅ Da - implementare completă end-to-end |

</details>

<details open>
<summary><strong>🅱️ Calea B - Local / nivel gratuit (nu necesită abonament Azure)</strong></summary>

| | Detalii |
|---|---|
| **Pentru cine este?** | MVP-uri, studenți sau oricine fără acces la Azure |
| **Model** | **Foundry Local** (gratuit, rulează pe calculatorul tău) |
| **Module acoperite** | Modulele 00–04 (se sare peste implementare și verificare cloud) |
| **Implementare în cloud?** | ❌ Nu - doar testare locală prin Agent Inspector |

</details>

---

## Toate căile: Unelte necesare

Instalează fiecare unealtă de mai jos. După instalare, verifică dacă funcționează rulând comanda de verificare.

| # | Unealtă | Versiune | Instalare | Verificare (Rezultat așteptat) |
|---|---------|-----------|-----------|-------------------------------|
| 1 | **Visual Studio Code** | Ultima | [code.visualstudio.com](https://code.visualstudio.com/) | Se deschide fără erori |
| 2 | **Python** | 3.12 sau mai mare | [python.org/downloads](https://www.python.org/downloads/) | `python --version` $\rightarrow$ `Python 3.12.x` |
| 3 | **Foundry Toolkit pentru VS Code** | Ultima | ID extensie: `ms-windows-ai-studio.windows-ai-studio` | Pictograma Foundry în Activity Bar |
| 4 | **Extensia Python pentru VS Code** | Ultima | ID extensie: `ms-python.python` | Instalată în panoul Extensii |

> [!TIP]
> **Sfaturi pro pentru instalare:**
> - **Python PATH (Windows):** Verifică întotdeauna opțiunea **"Add Python to PATH"** pe primul ecran al instalatorului Python. Fără asta, `python` nu va fi recunoscut în terminal.
> - **Mai multe versiuni Python:** Dacă ai instalat atât Python 3.10 cât și 3.12, folosește `python3.12 -m venv .venv` pentru a te asigura că versiunea corectă este utilizată în mediul virtual.
> - **Docker WSL 2 (Windows):** În timpul instalării Docker Desktop, asigură-te că backend-ul **WSL 2** este selectat. Docker cu Hyper-V este mai lent și poate cauza probleme la construirea containerelor Foundry.
> - **Docker nu pornește?** Așteaptă 30–60 de secunde după lansarea Docker Desktop. Rulează `docker info` - dacă vezi „Cannot connect to the Docker daemon,” înseamnă că Docker încă se inițializează.
> - **Extensiile VS Code nu se încarcă?** După instalarea extensiilor, reîncarcă fereastra: `Ctrl+Shift+P` → `Developer: Reload Window`.

> **Utilizatori Windows:** Verificați **"Add Python to PATH"** în timpul instalării Python.



**În continuare:** [01 - Configurare →](01-setup.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Declinare a responsabilității**:
Acest document a fost tradus folosind serviciul de traducere AI [Co-op Translator](https://github.com/Azure/co-op-translator). În timp ce ne străduim pentru acuratețe, vă rugăm să rețineți că traducerile automate pot conține erori sau inexactități. Documentul original în limba sa nativă trebuie considerat sursa autorizată. Pentru informații critice, se recomandă traducerea profesională realizată de un om. Nu ne asumăm responsabilitatea pentru eventualele neînțelegeri sau interpretări greșite care decurg din utilizarea acestei traduceri.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->