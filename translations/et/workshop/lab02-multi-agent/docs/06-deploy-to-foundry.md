# Moodul 6 – juurutamine Foundry Agent Service'i

⏱️ ~10 min

Selles moodulis juurutate kohapeal testitud mitme agendiga töövoo [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) kui **majutatud agent**. Juurutusprotsess koostab Dockeri konteineripildi, laadib selle üles [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)ning loob majutatud agendi versiooni teenuses [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Peamine erinevus laborist 01:** Juurutusprotsess on identne. Foundry käsitleb teie mitme agendiga töövoogu ühe majutatud agendina – keerukus on konteineri sees, kuid juurutusliides on sama `/responses` lõpp-punkt.

### Juurutustorustik

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Eeltingimuste kontroll

Enne juurutamist kontrollige kõiki allolevaid punkte:

1. **Agent läbib kohalikud suitsutestid::**
   - Olete läbinud mõlemad suitsutestid [moodulis 5](05-test-locally.md) ja töövoog andis täieliku väljundi koos lünkkaartide ja Microsoft Learn URL-idega.

2. **Teil on roll [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) .** (juurutamiseks vajate vähemalt rolli **Foundry Project Manager** projekti ulatuses):

   > **Märkus:** Foundry RBAC-rollid nimetati hiljuti ümber – **Foundry User**, **Foundry Owner**, ja **Foundry Project Manager** olid varem nimega Azure AI User, Azure AI Owner ja Azure AI Project Manager. Rolli ID-d ja õigused pole muutunud.

   - Kontrollige seda [Azure Portalist](https://portal.azure.com) → oma Foundry **projekti** ressurss → **Access control (IAM)** → **Role assignments** → kinnitage, et **Foundry User** (või kõrgem roll) on teie kontole määratud.

3. **Olete VS Code'is Azure'isse sisse logitud:**
   - Kontrollige VS Code'i vasakus alanurgas ikooni Accounts. Seal peaks olema näha teie konto nimi.

4. **`agent.yaml` sisaldab õigeid väärtusi:**
   - Avage `PersonalCareerCopilot/agent.yaml` ja kontrollige järgmist:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` on **pole** siin loetletud – Foundry lisab selle käitusajal. Deklareerida tuleb ainult `AZURE_AI_MODEL_DEPLOYMENT_NAME` deklareerimine on vajalik.

5. **`requirements.txt` sisaldab õigeid versioone:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## 1. samm: alustage juurutamist

### Variant A: juurutage Agent Inspectorist (soovitatav)

Kui agent töötab klahviga F5 ja Agent Inspector on avatud:

1. Vaadake **Agent Inspectori paneeli** paremat ülanurka.
2. Klõpsake nuppu **Juuruta** nuppu (pilveikooni, millel on ülespoole suunatud nool ↑).
3. Avaneb juurutusviisard.

![Agent Inspectori paremas ülanurgas on näha nupp Juuruta (pilveikoon)](../../../../../translated_images/et/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Variant B: juurutage käsupaletist

1. Vajutage klahvikombinatsiooni `Ctrl+Shift+P` avamiseks **käsupalett**.
2. Tippige: **Foundry Toolkit: Deploy Hosted Agent** ja valige see.
3. Avaneb juurutusviisard.

---

## 2. samm: juurutuse konfigureerimine

### 2.1 Sihtprojekti valimine

1. Rippmenüüs kuvatakse teie Foundry projektid.
2. Valige projekt, mida kasutasite kogu töötoa jooksul (nt `workshop-agents`).

### 2.2 Konteineri agendifaili valimine

1. Teil palutakse valida agendi sisenemispunkt.
2. Liikuge asukohta `workshop/lab02-multi-agent/PersonalCareerCopilot/` ja valige **`main.py`**.

### 2.3 Ressursside konfigureerimine

| Säte | Soovitatav väärtus | Märkused |
|---------|------------------|-------|
| **Juurutusmeetod** | **Konteiner** (soovitatav) või **Kood** | Konteiner loob Dockeri pildi; kood laadib lähtekoodi üles ZIP-failina (eelvaade) |
| **Konteineriregister** | **Vaikimisi ACR** | Foundry loob ja haldab selle teie eest |
| **CPU** | `0.5` | Vaikimisi. Mitme agendiga töövood ei vaja rohkem CPU-d, sest mudelikutsed on I/O-mahukad |
| **Mälu** | `1.0Gi` | Vaikimisi. Suurendage seda, kui lisate suuri andmetöötlustööriistu |

---

## 3. samm: kinnitage ja juurutage

1. Viisard kuvab juurutuse kokkuvõtte.
2. Vaadake üle ja klõpsake nuppu **Kinnita ja juuruta**.
3. Jälgige edenemist VS Code'is.

### Mis juhtub juurutamise ajal

Jälgige VS Code'i **Output** paneeli (ja valige rippmenüüst „Microsoft Foundry”):

1. **Dockeri koostamine** – koostab konteineri teie `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Dockeri üleslaadimine** – laadib pildi üles ACR-i (Esimesel juurutamisel kulub 1–3 minutit).

3. **Agendi registreerimine** – Foundry loob majutatud agendi, kasutades `agent.yaml` metaandmeid. Agendi nimi on `PersonalCareerCopilot`.

4. **Konteineri käivitamine** – konteiner käivitub Foundry hallatavas taristus süsteemi hallatava identiteediga.

> **Esimene juurutamine võtab kauem aega** (Docker laadib üles kõik kihid). Järgmistes juurutustes kasutatakse vahemällu salvestatud kihte uuesti ja need on kiiremad.

### Märkused mitme agendiga töövoogude kohta

- **Kõik neli agenti asuvad ühes konteineris.** Foundry näeb üht majutatud agenti. WorkflowBuilderi graaf töötab konteineri sees.
- **MCP-kutsed suunduvad väljapoole.** Konteiner vajab internetiühendust, et jõuda `https://learn.microsoft.com/api/mcp`. Foundry hallatav taristu võimaldab seda vaikimisi.
- **[Hallatav identiteet](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry loob automaatselt **igale agendile eraldi Entra identiteedi** igale majutatud agendile juurutamise ajal. Majutatud keskkonnas `DefaultAzureCredential` lahendub see automaatselt selle agendi identiteediks – hallatavat identiteeti pole vaja käsitsi konfigureerida.

---

## 4. samm: kontrollige juurutuse olekut

1. Avage **Foundry Toolkit** külgriba (klõpsake Foundry Toolkit ikooni tegevusribal).
2. Oma projekti all jaotises **My Resources**, klõpsake **Agents**, seejärel valige vahekaart **Hosted Agent** .
3. Klõpsake **PersonalCareerCopilot** (või oma agendi nime).
4. Avaneb **Hosted agent playground** vahekaardil **Details** . Kontrollige **Deployment Details** → **olekut.**:

![Majutatud agendi mänguväljak on avatud vahekaardil Details ja jaotises Deployment Details on agendi olekuks märgitud Running](../../../../../translated_images/et/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Olek | Tähendus |
|--------|---------|
| **aktiivne** | Agent töötab ja on päringute vastuvõtmiseks valmis |
| **loomisel** | Konteiner käivitub (oodake 30–60 sekundit) |
| **nurjunud** | Konteineri käivitamine nurjus (kontrollige logisid – vt allpool) |

> **Märkus:** Vahekaardil **Details** võidakse kuvada silte, nagu „Running” või „Started”, samas kui aluseks oleva API olek kasutab väärtust `active`/`creating`. Mõlemad kuvad tähistavad sama olekut.

> **Mitme agendiga süsteemi käivitamine võtab kauem aega** kui ühe agendiga süsteemil, sest konteiner loob käivitamisel 4 agendi eksemplari. `creating` kuni 2 minutit on normaalne.

---

## Levinud juurutusvead ja lahendused

### Viga 1: juurdepääs keelatud – `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Lahendus:** Määrake roll **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** roll (mida varem nimetati **Azure AI User**) järgmisel **projekti** tasemel. Vt [Moodul 8 – tõrkeotsing](08-troubleshooting.md) üksikasjalikke juhiseid.

### Viga 2: Docker ei tööta

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Lahendus:**
1. Käivitage Docker Desktop.
2. Oodake, kuni kuvatakse „Docker Desktop is running”.
3. Kontrollige: `docker info`
4. **Windowsis:** Veenduge, et Docker Desktopi seadetes oleks WSL 2 taustaprogramm lubatud.
5. Proovige uuesti.

### Viga 3: pip install nurjub Dockeri koostamise ajal

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Lahendus:** Veenduge, et `requirements.txt` ühtiks:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Kui koostamine ikka nurjub, võib teie Dockeri võrk PyPI-d blokeerida. Kontrollige `docker info` puhverserveri seadeid.

### Viga 4: MCP-tööriist nurjub majutatud agendis

Kui Gap Analyzer lõpetab pärast juurutamist Microsoft Learn URL-ide väljastamise:

**Algpõhjus:** Võrgupoliitika võib blokeerida konteinerist väljuva HTTPS-liikluse.

**Lahendus:**
1. Tavaliselt pole see Foundry vaikesätete puhul probleem.
2. Kui see juhtub, kontrollige, kas Foundry projekti virtuaalvõrgus on NSG, mis blokeerib väljamineva HTTPS-liikluse.
3. MCP-tööriistal on sisseehitatud varu-URL-id, seega agent väljastab tulemuse ikkagi (ilma reaalajas URL-ideta).

---

### Kontrollpunkt

- [ ] Juurutuskäsk lõppes VS Code'is vigadeta
- [ ] Agent kuvatakse vahekaardil **Hosted Agent** kui klõpsate nupul **Agents** Foundry Toolkitu külgribal oma projekti all
- [ ] Agendi nimi on `PersonalCareerCopilot` (või teie valitud nimi)
- [ ] Konteineri olek näitab **Started** või **Running**
- [ ] (Vigade korral) Tuvastasite vea, rakendasite lahenduse ja juurutasite edukalt uuesti

---

**Eelmine:** [05 – Testi kohapeal](05-test-locally.md) · **Järgmine:** [07 – Kontrolli mänguväljakul →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Lahtiütlus**:
See dokument on tõlgitud kasutades AI tõlketeenust [Co-op Translator](https://github.com/Azure/co-op-translator). Kuigi me püüdleme täpsuse poole, palun pange tähele, et automatiseeritud tõlgetes võib esineda vigu või ebatäpsusi. Originaaldokument selle emakeeles tuleks pidada autoriteetseks allikaks. Olulise teabe puhul soovitatakse kasutada professionaalset inimtõlget. Me ei vastuta selle tõlkega seotud eksimustest või valesti mõistmistest.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->