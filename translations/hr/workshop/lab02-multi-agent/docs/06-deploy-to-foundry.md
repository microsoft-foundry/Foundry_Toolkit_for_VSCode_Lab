# Modul 6 – Implementacija u Foundry Agent Service

⏱️ ~10 min

U ovom modulu implementirate lokalno testirani tijek rada s više agenata u [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) kao **Hosted Agent**. Postupak implementacije izrađuje Dockerovu sliku spremnika, šalje je u [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)i stvara verziju hostiranog agenta u [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Ključna razlika u odnosu na laboratorij 01:** Postupak implementacije je isti. Foundry tretira vaš tijek rada s više agenata kao jedan hostirani agent – složenost je unutar spremnika, ali postupak implementacije je isti `/responses` krajnja točka.

### Tijek implementacije

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Provjera preduvjeta

Prije implementacije provjerite svaku od sljedećih stavki:

1. **Agent prolazi lokalne testove osnovne funkcionalnosti:**
   - Dovršili ste oba testa osnovne funkcionalnosti u [Modulu 5](05-test-locally.md) i tijek rada proizveo je cjelovit izlaz s karticama nedostataka i URL-ovima za Microsoft Learn.

2. **Imate ulogu [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) za implementaciju vam je potrebna barem uloga** (Foundry Project Manager **u opsegu projekta** Napomena):

   > **Uloge RBAC-a u Foundryju nedavno su preimenovane –:** Foundry User **Foundry Owner**, **i**, Foundry Project Manager **prethodno su se zvale Azure AI User, Azure AI Owner i Azure AI Project Manager. ID-jevi uloga i dozvole ostali su nepromijenjeni.** Provjerite na portalu

   - Azure Portal [→ svoj Foundry](https://portal.azure.com) projekt **resurs →** Kontrola pristupa **IAM (Dodjele uloga)** → **→ potvrdite da je** Foundry User **ili viša uloga** (navedena za vaš račun.) Prijavljeni ste u Azure u VS Codeu

3. **Provjerite ikonu Računi u donjem lijevom kutu VS Codea. Trebalo bi biti vidljivo ime vašeg računa.:**
   - ima ispravne vrijednosti

4. **`agent.yaml` Otvorite:**
   - i provjerite: `PersonalCareerCopilot/agent.yaml` je
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` nije **naveden ovdje – Foundry ga dodaje tijekom izvođenja. Treba biti deklariran samo** . `AZURE_AI_MODEL_DEPLOYMENT_NAME` ima ispravne verzije

5. **`requirements.txt` 1. korak: Pokretanje implementacije:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Mogućnost A: Implementacija iz Agent Inspectora

### preporučeno (Ako je agent pokrenut pritiskom na F5 i Agent Inspector je otvoren:)

Pogledajte

1. gornji desni kut **ploče Agent Inspector.** Kliknite gumb
2. Implementiraj **ikona oblaka sa strelicom prema gore ↑** Otvorit će se čarobnjak za implementaciju. (Gornji desni kut Agent Inspectora s gumbom Implementiraj).
3. ikona oblaka

![Mogućnost B: Implementacija iz palete naredbi (Pritisnite)](../../../../../translated_images/hr/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### da biste otvorili

1. Paletu naredbi `Ctrl+Shift+P` Upišite: **Foundry Toolkit: Deploy Hosted Agent**.
2. i odaberite ga. **Otvorit će se čarobnjak za implementaciju.** 2. korak: Konfiguriranje implementacije
3. 2.1 Odabir ciljnog projekta

---

## Na padajućem popisu prikazuju se vaši projekti u Foundryju.

### Odaberite projekt koji ste koristili tijekom cijele radionice

1. npr.
2. 2.2 Odabir datoteke agenta spremnika (Zatražit će se da odaberete ulaznu točku agenta. `workshop-agents`).

### Dođite do

1. i odaberite
2. 2.3 Konfiguriranje resursa `workshop/lab02-multi-agent/PersonalCareerCopilot/` Postavka **`main.py`**.

### Preporučena vrijednost

| Napomene | Način implementacije | Spremnik |
|---------|------------------|-------|
| **preporučeno** | **ili** (Kod) Spremnik izrađuje Dockerovu sliku; Kod prenosi izvorni kod kao ZIP datoteku **pretpregled** | Registar spremnika (Zadani ACR) |
| **Foundry će ga izraditi i upravljati njime umjesto vas** | **CPU** | Zadana vrijednost. Tijekovima rada s više agenata ne treba više CPU-a jer su pozivi modelu ograničeni I |
| **O-propusnošću** | `0.5` | Memorija/Zadana vrijednost. Povećajte je ako dodate alate za obradu velikih količina podataka |
| **3. korak: Potvrda i implementacija** | `1.0Gi` | Čarobnjak prikazuje sažetak implementacije. |

---

## Pregledajte ga i kliknite

1. Potvrdi i implementiraj
2. Pratite tijek u VS Codeu. **Što se događa tijekom implementacije**.
3. Pratite ploču

### Izlaz

u VS Codeu **odaberite padajući izbornik „Microsoft Foundry”** Izrada Dockerove slike (– izrađuje spremnik iz vašeg):

1. **Slanje Dockerove slike** – šalje sliku u ACR `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **1–3 minute pri prvoj implementaciji** Registracija agenta (– Foundry stvara hostirani agent koristeći).

3. **metapodatke. Ime agenta je** Pokretanje spremnika `agent.yaml` – spremnik se pokreće u infrastrukturi kojom upravlja Foundry, uz identitet kojim upravlja sustav. `PersonalCareerCopilot`.

4. **Prva implementacija traje dulje** Docker šalje sve slojeve

> **. Naknadne implementacije ponovno upotrebljavaju predmemorirane slojeve pa su brže.** (Napomene specifične za agente s više agenata)Sva četiri agenta nalaze se u jednom spremniku

### Foundry vidi jedan hostirani agent. Graf WorkflowBuildera izvršava se interno.

- **MCP pozivi idu prema van.** Spremnik mora imati pristup internetu kako bi se povezao s
- **. Infrastruktura kojom upravlja Foundry to omogućuje prema zadanim postavkama..** Upravljani identitet `https://learn.microsoft.com/api/mcp`Foundry automatski stvara
- **[namjenski Entra identitet za svakog agenta](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** za svaki hostirani agent prilikom implementacije. U hostiranom okruženju **se automatski razrješava u identitet tog agenta – nije potrebno ručno konfigurirati upravljani identitet.** 4. korak: Provjera statusa implementacije `DefaultAzureCredential` Otvorite bočnu traku

---

## Foundry Toolkit

1. kliknite ikonu Foundry Toolkit na traci aktivnosti **U odjeljku svojeg projekta pod** Moji resursi (kliknite).
2. Agenti **a zatim odaberite karticu**, Hostirani agent **.**, Kliknite **PersonalCareerCopilot** ili naziv svog agenta
3. Otvorit će se **okruženje za testiranje hostiranog agenta** (na kartici).
4. Pojedinosti. Provjerite **Pojedinosti implementacije** Status **Okruženje za testiranje hostiranog agenta otvoreno je na kartici Pojedinosti, a u odjeljku Pojedinosti implementacije status agenta prikazuje se kao Running** Status **Značenje** → **aktivno**:

![Agent je pokrenut i spreman za prihvaćanje zahtjeva](../../../../../translated_images/hr/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| stvaranje | Spremnik se pokreće |
|--------|---------|
| **pričekajte 30–60 sekundi** | nije uspjelo |
| **Pokretanje spremnika nije uspjelo** | provjerite zapisnike – pogledajte u nastavku (Napomena) |
| **Na kartici** | Pojedinosti (mogu se prikazivati oznake kao što su „Running” ili „Started”, dok temeljni status API-ja glasi) |

> **. Oba prikaza označavaju isto stanje.:** Pokretanje agenata s više agenata traje dulje **nego pokretanje agenta s jednim agentom jer se pri pokretanju spremnika stvaraju četiri instance agenta.** do 2 minute je uobičajeno. `active`/`creating`Pokretanje agenta s više agenata traje dulje

> **od pokretanja agenta s jednim agentom jer se pri pokretanju spremnika stvaraju četiri instance agenta.** do 2 minute je uobičajeno. `creating` Uobičajene pogreške pri implementaciji i njihova rješenja

---

## Pogreška 1: Dozvola odbijena –

### Rješenje `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Dodijelite ulogu:** Foundry User **[prethodno](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** Azure AI User (na razini **projekta. Pogledajte**) Modul 8 – Otklanjanje poteškoća **za upute korak po korak.** Pogreška 2: Docker nije pokrenut [Rješenje](08-troubleshooting.md) Pokrenite Docker Desktop.

### Pričekajte da se prikaže poruka „Docker Desktop is running”.

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Provjerite::**
1. Windows
2. Provjerite je li u postavkama Docker Desktopa omogućen pozadinski sustav WSL 2.
3. Pokušajte ponovno. `docker info`
4. **Pogreška 3: pip install ne uspijeva tijekom izrade Dockerove slike:** Rješenje
5. Provjerite podudara li se

### s ovim:

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Ako izrada i dalje ne uspije, vaša Dockerova mreža možda blokira PyPI. Provjerite:** postavke proxy poslužitelja. `requirements.txt` Pogreška 4: Alat MCP ne radi u hostiranom agentu
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Ako Gap Analyzer nakon implementacije prestane generirati URL-ove za Microsoft Learn: `docker info` Osnovni uzrok

### Mrežna pravila možda blokiraju odlazni HTTPS promet iz spremnika.

Rješenje

**To obično nije problem u zadanoj konfiguraciji Foundryja.:** Ako se to dogodi, provjerite blokira li NSG u virtualnoj mreži projekta Foundry odlazni HTTPS promet.

**Alat MCP ima ugrađene rezervne URL-ove pa će agent i dalje stvarati izlaz:**
1. bez aktivnih URL-ova
2. Kontrolna točka
3. Naredba za implementaciju dovršena je bez pogrešaka u VS Codeu (Agent se prikazuje na kartici).

---

### Hostirani agent

- [ ] kada kliknete
- [ ] Agenti **u svojem projektu na bočnoj traci Foundry Toolkit** Ime agenta je **ili ime koje ste odabrali** Status spremnika prikazuje
- [ ] Started `PersonalCareerCopilot` (ili)
- [ ] Running **Ako se pojave pogreške** Utvrđujete pogrešku, primijenili ste rješenje i uspješno ponovno implementirali agenta **Prethodno**
- [ ] (05 – Lokalno testiranje) Sljedeće

---

**07 – Provjera u okruženju za testiranje →:** [Modul 6 – Implementacija u Foundry Agent Service](05-test-locally.md) · **10 min:** [10 min](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Napomena**:
Ovaj dokument je preveden korištenjem AI prevoditeljskog servisa [Co-op Translator](https://github.com/Azure/co-op-translator). Iako težimo točnosti, imajte na umu da automatski prijevodi mogu sadržavati greške ili netočnosti. Izvorni dokument na izvornom jeziku treba smatrati autoritativnim izvorom. Za važne informacije preporuča se profesionalni ljudski prijevod. Nismo odgovorni za bilo kakva nesporazumevanja ili pogrešne interpretacije koje proizlaze iz korištenja ovog prijevoda.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->