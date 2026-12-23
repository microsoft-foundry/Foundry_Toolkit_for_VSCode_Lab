# Modul 6 – Uvedba v Foundry Agent Service

⏱️ ~10 min

V tem modulu uvedete svoj lokalno preizkušeni potek dela z več agenti v [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) kot **Hosted Agent**. Postopek uvedbe zgradi sliko vsebnika Docker, jo potisne v [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)ter ustvari različico gostovanega agenta v [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Ključna razlika v primerjavi z Lab 01:** Postopek uvedbe je enak. Foundry obravnava vaš potek dela z več agenti kot enega gostovanega agenta – kompleksnost je znotraj vsebnika, vendar je način uvedbe enak `/responses` končni točki.

### Cevovod uvedbe

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Preverjanje predpogojev

Pred uvedbo preverite vse spodnje elemente:

1. **Agent uspešno opravi lokalne osnovne preizkuse:**
   - Opravili ste oba osnovna preizkusa v [Modulu 5](05-test-locally.md) in potek dela je ustvaril popoln izhod s karticami vrzeli in URL-ji Microsoft Learn.

2. **Imate vlogo [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) za uvedbo** (potrebujete najmanj vlogo **Foundry Project Manager** na ravni projekta):

   > **Opomba:** Vloge RBAC za Foundry so bile nedavno preimenovane – **Foundry User**, **Foundry Owner**, in **Foundry Project Manager** so se prej imenovale Azure AI User, Azure AI Owner in Azure AI Project Manager. ID-ji vlog in dovoljenja so nespremenjeni.

   - Preverite v [Azure Portal](https://portal.azure.com) → vašem viru **projekta** → **Nadzor dostopa (IAM)** → **Dodelitve vlog** → potrdite, da je **Foundry User** (ali višja vloga) navedena za vaš račun.

3. **V VS Code ste prijavljeni v Azure:**
   - Preverite ikono Računi v spodnjem levem kotu VS Code. Vidno mora biti ime vašega računa.

4. **`agent.yaml` ima pravilne vrednosti:**
   - Odprite `PersonalCareerCopilot/agent.yaml` in preverite:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` je **ni** naveden tukaj – Foundry ga vstavi med izvajanjem. Naveden mora biti samo `AZURE_AI_MODEL_DEPLOYMENT_NAME` .

5. **`requirements.txt` ima pravilne različice:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## 1. korak: Začnite uvedbo

### Možnost A: Uvedba iz orodja Agent Inspector (priporočeno)

Če se agent izvaja s tipko F5 in je odprto orodje Agent Inspector:

1. Poglejte v **zgornji desni kot** podokna Agent Inspector.
2. Kliknite gumb **Uvedi** ikono oblaka s puščico navzgor ↑ (Odpre se čarovnik za uvedbo.).
3. Čarovnik za uvedbo se odpre.

![Zgornji desni kot orodja Agent Inspector z gumbom Uvedi (ikona oblaka)](../../../../../translated_images/sl/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Možnost B: Uvedba iz palete ukazov

1. Pritisnite `Ctrl+Shift+P` za odprtje **palete ukazov**.
2. Vnesite: **Foundry Toolkit: Deploy Hosted Agent** in izberite ta ukaz.
3. Odpre se čarovnik za uvedbo.

---

## 2. korak: Konfigurirajte uvedbo

### 2.1 Izberite ciljni projekt

1. Na spustnem seznamu so prikazani vaši projekti Foundry.
2. Izberite projekt, ki ste ga uporabljali med delavnico (npr. `workshop-agents`).

### 2.2 Izberite datoteko agenta za vsebnik

1. Pozvani boste, da izberete vstopno točko agenta.
2. Pomaknite se do `workshop/lab02-multi-agent/PersonalCareerCopilot/` in izberite **`main.py`**.

### 2.3 Konfigurirajte vire

| Nastavitev | Priporočena vrednost | Opombe |
|---------|------------------|-------|
| **Način uvedbe** | **Vsebnik** (priporočeno) ali **Koda** | Vsebnik zgradi sliko Docker; Koda naloži izvorno kodo kot datoteko ZIP (predogled) |
| **Register vsebnikov** | **Privzeti ACR** | Foundry ga ustvari in upravlja namesto vas |
| **CPE** | `0.5` | Privzeto. Poteki dela z več agenti ne potrebujejo več procesorske moči, ker so klici modela omejeni z I/O |
| **Pomnilnik** | `1.0Gi` | Privzeto. Povečajte vrednost, če dodate orodja za obdelavo velikih količin podatkov |

---

## 3. korak: Potrdite in uvedite

1. Čarovnik prikaže povzetek uvedbe.
2. Preglejte ga in kliknite **Potrdi in uvedi**.
3. Spremljajte napredek v VS Code.

### Kaj se zgodi med uvedbo

Spremljajte podokno **Izhod** v VS Code (izberite spustni seznam »Microsoft Foundry«):

1. **Gradnja Docker** – zgradi vsebnik iz vaše `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Potiskanje Docker** – potisne sliko v ACR (1–3 minute pri prvi uvedbi).

3. **Registracija agenta** – Foundry ustvari gostovanega agenta z uporabo `agent.yaml` metapodatkov. Ime agenta je `PersonalCareerCopilot`.

4. **Zagon vsebnika** – vsebnik se zažene v upravljani infrastrukturi Foundry z identiteto, ki jo upravlja sistem.

> **Prva uvedba traja dlje** (Docker potisne vse plasti). Pri naslednjih uvedbah se ponovno uporabijo predpomnjene plasti, zato so hitrejše.

### Opombe za agente z več agenti

- **Vsi štirje agenti so v enem vsebniku.** Foundry vidi enega samega gostovanega agenta. Graf WorkflowBuilder se izvaja znotraj njega.
- **Klici MCP so odhodni.** Vsebnik potrebuje dostop do interneta, da doseže `https://learn.microsoft.com/api/mcp`. Upravljana infrastruktura Foundry ga privzeto zagotavlja.
- **[Upravljana identiteta](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry samodejno ustvari **namensko identiteto Entra za vsakega agenta** za vsakega gostovanega agenta ob uvedbi. V gostovanem okolju se `DefaultAzureCredential` samodejno razreši v identiteto tega agenta – ročna konfiguracija upravljane identitete ni potrebna.

---

## 4. korak: Preverite stanje uvedbe

1. Odprite stransko vrstico **Foundry Toolkit** – kliknite ikono Foundry Toolkit v vrstici dejavnosti (Pod svojim projektom v razdelku).
2. Moji viri **kliknite**, Agenti **in nato izberite zavihek**, Gostovani agent **.** Kliknite
3. PersonalCareerCopilot **ali ime svojega agenta** (Odpre se).
4. igrišče gostovanega agenta **na zavihku** Podrobnosti **. Preverite** Podrobnosti uvedbe **Stanje** → **Igrišče gostovanega agenta je odprto na zavihku Podrobnosti, kjer je v razdelku Podrobnosti uvedbe prikazano stanje agenta »Running«**:

![Stanje](../../../../../translated_images/sl/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Pomen | aktiven |
|--------|---------|
| **Agent se izvaja in je pripravljen sprejemati zahteve** | ustvarjanje |
| **Vsebnik se zaganja** | počakajte 30–60 sekund (ni uspelo) |
| **Vsebnika ni bilo mogoče zagnati** | preverite dnevnike – glejte spodaj (Opomba) |

> **Na zavihku:** Podrobnosti **so lahko prikazane oznake, kot sta »Running« ali »Started«, medtem ko API v ozadju uporablja stanje** . Obe oznaki pomenita isto stanje. `active`/`creating`Zagon agenta z več agenti traja dlje

> **kot zagon agenta z enim agentom, ker se ob zagonu vsebnika ustvarijo 4 primerki agentov.** Trajanje do 2 minuti je običajno. `creating` Pogoste napake pri uvedbi in rešitve

---

## Napaka 1: Dostop zavrnjen –

### Rešitev `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Dodelite vlogo:** Foundry User **[na](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** ravni projekta ((prej **Azure AI User**) ). Glejte **Modul 8 – Odpravljanje težav** za navodila po korakih. [Napaka 2: Docker se ne izvaja](08-troubleshooting.md) Rešitev

### Zaženite Docker Desktop.

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Počakajte, da se prikaže »Docker Desktop is running«.:**
1. Preverite:
2. Windows
3. V nastavitvah Docker Desktop preverite, ali je omogočeno zaledje WSL 2. `docker info`
4. **Poskusite znova.:** Napaka 3: pip install ne uspe med gradnjo Docker
5. Rešitev

### Preverite, ali se

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**ujema::** Če gradnja še vedno ne uspe, omrežje Docker morda blokira PyPI. Preverite `requirements.txt` nastavitve posredniškega strežnika.
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Napaka 4: Orodje MCP v gostovanem agentu ne deluje `docker info` Če analizator vrzeli po uvedbi neha ustvarjati URL-je Microsoft Learn:

### Osnovni vzrok

Omrežni pravilnik morda blokira odhodni HTTPS iz vsebnika.

**Rešitev:** Pri privzeti konfiguraciji Foundry to običajno ni težava.

**Če se to zgodi, preverite, ali navidezno omrežje projekta Foundry vsebuje NSG, ki blokira odhodni HTTPS.:**
1. Orodje MCP ima vgrajene nadomestne URL-je, zato bo agent še vedno ustvaril izhod
2. brez delujočih URL-jev
3. Kontrolna točka (Ukaz za uvedbo se je v VS Code končal brez napak).

---

### Agent je prikazan na zavihku

- [ ] Gostovani agent
- [ ] ko kliknete **Agenti** pod svojim projektom v stranski vrstici Foundry Toolkit **Ime agenta je** ali izbrano ime
- [ ] Stanje vsebnika prikazuje `PersonalCareerCopilot` (Started)
- [ ] ali **Running** Če pride do napak **Napako ste prepoznali, odpravili in uspešno znova izvedli uvedbo**
- [ ] (Prejšnji korak) 05 – Lokalno preizkušanje

---

**Naslednji korak:** [07 – Preverjanje v igrišču →](05-test-locally.md) · **Prejšnji:** [Naslednji](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Omejitev odgovornosti**:
Ta dokument je bil preveden z uporabo AI prevajalske storitve [Co-op Translator](https://github.com/Azure/co-op-translator). Čeprav si prizadevamo za natančnost, vas prosimo, da upoštevate, da avtomatizirani prevodi lahko vsebujejo napake ali netočnosti. Izvirni dokument v njegovem izvirnem jeziku je treba obravnavati kot avtoritativni vir. Za kritične informacije je priporočljiv strokovni človeški prevod. Ne odgovarjamo za morebitna nesporazume ali napačne interpretacije, ki izhajajo iz uporabe tega prevoda.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->