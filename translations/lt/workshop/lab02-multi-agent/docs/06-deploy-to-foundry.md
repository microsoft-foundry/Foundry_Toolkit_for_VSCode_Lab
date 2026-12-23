# 6 modulis – Diegimas į Foundry Agent Service

⏱️ ~10 min.

Šiame modulyje įdiegsite vietoje išbandytą kelių agentų darbo eigą į [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) kaip **priglobtą agentą**. Diegimo proceso metu sukuriamas „Docker“ konteinerio atvaizdas, jis įkeliamas į [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)ir sukuriama priglobto agento versija [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Pagrindinis skirtumas nuo 01 laboratorinio darbo:** Diegimo procesas yra toks pat. Foundry jūsų kelių agentų darbo eigą laiko vienu priglobtu agentu – sudėtingumas slypi konteineryje, tačiau diegimo sąsaja nesikeičia `/responses` pabaigos taškas.

### Diegimo eiga

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Būtinųjų sąlygų patikra

Prieš diegdami patikrinkite kiekvieną toliau nurodytą punktą:

1. **Agentas sėkmingai atlieka vietines patikras:**
   - Atlikote abi patikras [5 modulyje](05-test-locally.md) ir darbo eiga pateikė išsamią išvestį su spragų kortelėmis bei Microsoft Learn URL adresais.

2. **Jums priskirtas vaidmuo [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) vaidmuo** (norint diegti, jums reikia bent vaidmens **Foundry Project Manager** projekto apimtyje):

   > **Pastaba:** Foundry RBAC vaidmenys neseniai pervadinti – **Foundry User**, **Foundry Owner**, ir **Foundry Project Manager** anksčiau vadinosi Azure AI User, Azure AI Owner ir Azure AI Project Manager. Vaidmenų ID ir teisės nepasikeitė.

   - Patikrinkite [Azure portale](https://portal.azure.com) → savo Foundry **projekto** išteklių → **prieigos valdymas (IAM)** → **vaidmenų priskyrimai** → įsitikinkite, kad **Foundry User** (arba aukštesnis vaidmuo) priskirtas jūsų paskyrai.

3. **Esate prisijungę prie Azure per VS Code:**
   - Patikrinkite paskyrų piktogramą VS Code apatiniame kairiajame kampe. Turėtų būti matomas jūsų paskyros pavadinimas.

4. **`agent.yaml` turi teisingas reikšmes:**
   - Atidarykite `PersonalCareerCopilot/agent.yaml` ir patikrinkite:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` yra **ne** čia nurodytas – Foundry jį įterpia vykdymo metu. Reikia deklaruoti tik `AZURE_AI_MODEL_DEPLOYMENT_NAME` .

5. **`requirements.txt` turi tinkamas versijas:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## 1 žingsnis: pradėkite diegimą

### A parinktis: diegimas iš Agent Inspector (rekomenduojama)

Jei agentas paleistas paspaudus F5 ir atidarytas Agent Inspector:

1. Pažiūrėkite į Agent Inspector skydelio **viršutinį dešinįjį kampą** .
2. Spustelėkite **diegimo** mygtuką (debesies piktograma su rodykle aukštyn ↑).
3. Atidaromas diegimo vedlys.

![Agent Inspector viršutinis dešinysis kampas, kuriame matomas diegimo mygtukas (debesies piktograma)](../../../../../translated_images/lt/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### B parinktis: diegimas iš komandų paletės

1. Paspauskite `Ctrl+Shift+P` ir atidarykite **komandų paletę**.
2. Įveskite: **Foundry Toolkit: Deploy Hosted Agent** ir pasirinkite šią komandą.
3. Atidaromas diegimo vedlys.

---

## 2 žingsnis: sukonfigūruokite diegimą

### 2.1 Pasirinkite tikslinį projektą

1. Išplečiamajame sąraše rodomi jūsų Foundry projektai.
2. Pasirinkite projektą, kurį naudojote viso praktinio užsiėmimo metu (pvz., `workshop-agents`).

### 2.2 Pasirinkite konteinerio agento failą

1. Jūsų bus paprašyta pasirinkti agento įvesties tašką.
2. Eikite į `workshop/lab02-multi-agent/PersonalCareerCopilot/` ir pasirinkite **`main.py`**.

### 2.3 Konfigūruokite išteklius

| Parametras | Rekomenduojama reikšmė | Pastabos |
|---------|------------------|-------|
| **Diegimo metodas** | **Konteineris** (rekomenduojama) arba **Kodas** | Pasirinkus „Konteineris“ sukuriamas „Docker“ atvaizdas; pasirinkus „Kodas“ šaltinio kodas įkeliamas kaip ZIP failas (peržiūros) |
| **Konteinerių registras** | **Numatytasis ACR** | Foundry jį sukuria ir tvarko už jus |
| **CPU** | `0.5` | Numatytoji reikšmė. Kelių agentų darbo eigoms nereikia daugiau CPU, nes modelio iškvietimai yra I/O apriboti |
| **Atmintis** | `1.0Gi` | Numatytoji reikšmė. Padidinkite, jei pridedate didelių duomenų apdorojimo įrankių |

---

## 3 žingsnis: patvirtinkite ir įdiekite

1. Vedlyje rodoma diegimo suvestinė.
2. Peržiūrėkite ją ir spustelėkite **Patvirtinti ir įdiegti**.
3. Stebėkite eigą VS Code.

### Kas vyksta diegimo metu

Stebėkite VS Code **išvesties** skydelį (išplečiamajame sąraše pasirinkite „Microsoft Foundry“):

1. **„Docker“ atvaizdo kūrimas** – konteineris kuriamas iš jūsų `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **„Docker“ atvaizdo įkėlimas** – atvaizdas įkeliamas į ACR (Pirmasis diegimas trunka 1–3 minutes).

3. **Agento registravimas** – Foundry sukuria priglobtą agentą, naudodama `agent.yaml` metaduomenis. Agento pavadinimas yra `PersonalCareerCopilot`.

4. **Konteinerio paleidimas** – konteineris paleidžiamas Foundry valdomoje infrastruktūroje ir naudoja sistemos valdomą tapatybę.

> **Pirmasis diegimas trunka ilgiau** („Docker“ įkelia visus sluoksnius). Vėlesnių diegimų metu naudojami talpykloje esantys sluoksniai, todėl jie vyksta greičiau.

### Pastabos apie kelių agentų sistemą

- **Visi keturi agentai yra viename konteineryje.** Foundry mato vieną priglobtą agentą. WorkflowBuilder grafas vykdomas viduje.
- **MCP iškvietimai vykdomi į išorę.** Konteineriui reikalinga interneto prieiga, kad jis galėtų pasiekti `https://learn.microsoft.com/api/mcp`. Pagal numatytuosius nustatymus Foundry valdoma infrastruktūra ją suteikia.
- **[Valdoma tapatybė](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry automatiškai sukuria **atskirą kiekvieno agento Entra tapatybę** kiekvienam priglobtam agentui diegimo metu. Priglobtoje aplinkoje `DefaultAzureCredential` automatiškai nurodo šio agento tapatybę – nereikia rankiniu būdu konfigūruoti valdomos tapatybės.

---

## 4 žingsnis: patikrinkite diegimo būseną

1. Atidarykite **Foundry Toolkit** šoninę juostą (spustelėkite Foundry Toolkit piktogramą veiklos juostoje).
2. Po savo projektu, skiltyje **Mano ištekliai**, spustelėkite **Agentai**, tada pasirinkite skirtuką **Priglobtas agentas** .
3. Spustelėkite **PersonalCareerCopilot** (arba savo agento pavadinimą).
4. Atidaroma **priglobto agento bandymų aplinka** skirtuke **Išsami informacija** . Patikrinkite **diegimo informaciją** → **būseną**:

![Priglobto agento bandymų aplinka atidaryta skirtuke „Išsami informacija“, o skiltyje „Diegimo informacija“ nurodyta agento būsena „Veikia“](../../../../../translated_images/lt/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Būsena | Reikšmė |
|--------|---------|
| **aktyvus** | Agentas veikia ir yra pasirengęs priimti užklausas |
| **kuriamas** | Konteineris paleidžiamas (palaukite 30–60 sekundžių) |
| **nepavyko** | Konteinerio paleisti nepavyko (patikrinkite žurnalus – žr. toliau) |

> **Pastaba:** Skirtuke **Išsami informacija** gali būti rodomos tokios žymos kaip „Veikia“ arba „Paleista“, nors pagrindinės API būsena naudoja `active`/`creating`. Abu rodiniai nurodo tą pačią būseną.

> **Kelių agentų sistema paleidžiama ilgiau** nei vieno agento sistema, nes paleidžiant konteinerį sukuriami 4 agentų egzemplioriai. `creating` Iki 2 minučių yra normalu.

---

## Dažnos diegimo klaidos ir jų sprendimai

### 1 klaida: prieiga uždrausta – `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Sprendimas:** Priskirkite vaidmenį **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** vaidmenį (anksčiau vadintą **Azure AI User**) projekto **lygiu. Žr.** 8 modulį – trikčių šalinimas [ir nuoseklias instrukcijas.](08-troubleshooting.md) 2 klaida: „Docker“ neveikia

### Sprendimas

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Paleiskite Docker Desktop.:**
1. Palaukite, kol bus rodoma „Docker Desktop is running“.
2. Patikrinkite:
3. Windows `docker info`
4. **Įsitikinkite, kad Docker Desktop nustatymuose įjungta WSL 2 posistemė.:** Bandykite dar kartą.
5. 3 klaida: nepavyksta vykdyti pip install kuriant „Docker“ atvaizdą

### Sprendimas

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Patikrinkite, ar:** atitinka: `requirements.txt` Jei atvaizdo vis tiek nepavyksta sukurti, jūsų „Docker“ tinklas gali blokuoti PyPI. Patikrinkite
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

tarpinio serverio nustatymus. `docker info` 4 klaida: MCP įrankis neveikia priglobtame agente

### Jei įdiegus „Gap Analyzer“ nebegeneruoja Microsoft Learn URL adresų:

Pagrindinė priežastis

**Tinklo politika gali blokuoti konteinerio išeinantį HTTPS srautą.:** Sprendimas

**Paprastai taip nutinka ne dėl numatytosios Foundry konfigūracijos.:**
1. Jei taip nutinka, patikrinkite, ar Foundry projekto virtualiajame tinkle NSG neblokuoja išeinančio HTTPS srauto.
2. MCP įrankyje yra integruotų atsarginių URL adresų, todėl agentas vis tiek pateiks išvestį
3. be veikiančių URL adresų (Patikros taškas).

---

### Diegimo komanda VS Code įvykdyta be klaidų

- [ ] Agentas rodomas skirtuke
- [ ] Priglobtas agentas **spustelėjus** Agentai **Foundry Toolkit šoninėje juostoje, po savo projektu** Agento pavadinimas yra
- [ ] arba jūsų pasirinktas pavadinimas `PersonalCareerCopilot` (Konteinerio būsena rodoma kaip)
- [ ] Paleista **arba** Veikia **Jei įvyko klaidų**
- [ ] (Nustatėte klaidą, pritaikėte sprendimą ir sėkmingai įdiegėte iš naujo) Ankstesnis

---

**05 – vietinis testavimas:** [Kitas](05-test-locally.md) · **07 – patikra bandymų aplinkoje →:** [07 – patikra bandymų aplinkoje →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Atsakomybės apribojimas**:
Šis dokumentas buvo išverstas naudojant dirbtinio intelekto vertimo paslaugą [Co-op Translator](https://github.com/Azure/co-op-translator). Nors siekiame tikslumo, prašome atkreipti dėmesį, kad automatiniai vertimai gali turėti klaidų ar netikslumų. Originalus dokumentas jo gimtąja kalba laikomas autoritetingu šaltiniu. Svarbiai informacijai rekomenduojama naudoti profesionalų žmogiškąjį vertimą. Mes neatsakome už jokius nesusipratimus ar neteisingą interpretaciją, kilusią naudojantis šiuo vertimu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->