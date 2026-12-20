# Moduuli 6 – Ota käyttöön Foundry Agent Servicessä

⏱️ ~10 min

Tässä moduulissa otat paikallisesti testatun moniagenttityönkulkusi käyttöön palvelussa [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) muodossa **Hosted Agent**. Käyttöönottoprosessi muodostaa Docker-säilökuvan ja lähettää sen palveluun [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)ja luo isännöidyn agentin version palveluun [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Keskeinen ero laboratorioon 01:** Käyttöönottoprosessi on sama. Foundry käsittelee moniagenttityönkulkuasi yhtenä isännöitynä agenttina – monimutkaisuus on säilön sisällä, mutta käyttöönoton rajapinta on sama `/responses` päätepiste.

### Käyttöönottoputki

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Edellytysten tarkistus

Varmista ennen käyttöönottoa, että kaikki seuraavat kohdat täyttyvät:

1. **Agentti läpäisee paikalliset savutestit:**
   - Suoritit molemmat savutestit osiossa [Moduuli 5](05-test-locally.md) ja työnkulku tuotti täydellisen tulosteen aukkokortteineen ja Microsoft Learn -URL-osoitteineen.

2. **Sinulla on rooli [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) käyttöoikeusrooli** (Käyttöönottoon tarvitset vähintään roolin **Foundry Project Manager** projektin tasolla):

   > **Huomautus:** Foundryn RBAC-roolien nimet muutettiin hiljattain – **Foundry User**, **Foundry Owner**, ja **Foundry Project Manager** niiden aiemmat nimet olivat Azure AI User, Azure AI Owner ja Azure AI Project Manager. Roolitunnukset ja käyttöoikeudet eivät ole muuttuneet.

   - Tarkista palvelussa [Azure Portal](https://portal.azure.com) → Foundry- **projektisi** resurssi → **Käyttöoikeuksien hallinta (IAM)** → **Roolimääritykset** → varmista, että **Foundry User** (tai korkeampi rooli) näkyy tililläsi.

3. **Olet kirjautuneena Azureen VS Codessa:**
   - Tarkista VS Coden vasemmassa alakulmassa oleva Tilit-kuvake. Tilisi nimen pitäisi näkyä.

4. **`agent.yaml` sisältää oikeat arvot:**
   - Avaa `PersonalCareerCopilot/agent.yaml` ja tarkista:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` on **ei** ei ole tässä luettelossa – Foundry lisää sen suorituksen aikana. Vain `AZURE_AI_MODEL_DEPLOYMENT_NAME` on määritettävä.

5. **`requirements.txt` sisältää oikeat versiot:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Vaihe 1: Aloita käyttöönotto

### Vaihtoehto A: Ota käyttöön Agent Inspectorista (suositeltu)

Jos agentti on käynnissä F5-näppäimellä ja Agent Inspector on avoinna:

1. Katso paneelin **oikeaa yläkulmaa** Agent Inspectorissa.
2. Napsauta **Ota käyttöön** painiketta (pilvikuvake, jossa on ylöspäin osoittava nuoli ↑).
3. Käyttöönotto-ohjattu toiminto avautuu.

![Agent Inspectorin oikea yläkulma, jossa näkyy Ota käyttöön -painike (pilvikuvake)](../../../../../translated_images/fi/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Vaihtoehto B: Ota käyttöön komentovalikoimasta

1. Paina `Ctrl+Shift+P` avataksesi **komentovalikoiman**.
2. Kirjoita: **Foundry Toolkit: Deploy Hosted Agent** ja valitse se.
3. Käyttöönotto-ohjattu toiminto avautuu.

---

## Vaihe 2: Määritä käyttöönotto

### 2.1 Valitse kohdeprojekti

1. Avattavassa valikossa näkyvät Foundry-projektisi.
2. Valitse projekti, jota olet käyttänyt koko työpajan ajan (esim. `workshop-agents`).

### 2.2 Valitse agentin säilötiedosto

1. Sinua pyydetään valitsemaan agentin aloituspiste.
2. Siirry kohteeseen `workshop/lab02-multi-agent/PersonalCareerCopilot/` ja valitse **`main.py`**.

### 2.3 Määritä resurssit

| Asetus | Suositeltu arvo | Huomautukset |
|---------|------------------|-------|
| **Käyttöönottotapa** | **Säilö** (suositeltu) tai **Koodi** | Säilö muodostaa Docker-kuvan; Koodi lataa lähdekoodin ZIP-tiedostona (esikatselu) |
| **Säilörekisteri** | **Oletusarvoinen ACR** | Foundry luo ja hallinnoi rekisteriä puolestasi |
| **Suoritin** | `0.5` | Oletus. Moniagenttityönkulut eivät tarvitse lisää suoritintehoa, koska mallikutsut ovat I/O-sidonnaisia |
| **Muisti** | `1.0Gi` | Oletus. Lisää muistia, jos lisäät suuria tietojenkäsittelytyökaluja |

---

## Vaihe 3: Vahvista ja ota käyttöön

1. Ohjattu toiminto näyttää käyttöönoton yhteenvedon.
2. Tarkista tiedot ja napsauta **Vahvista ja ota käyttöön**.
3. Seuraa edistymistä VS Codessa.

### Mitä käyttöönoton aikana tapahtuu

Seuraa VS Coden **Tuloste** paneelia (valitse avattavasta valikosta ”Microsoft Foundry”):

1. **Docker-koonti** – Muodostaa säilön lähdekoodistasi `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker-lähetys** – Lähettää kuvan ACR:ään (1–3 minuuttia ensimmäisellä käyttöönotolla).

3. **Agentin rekisteröinti** – Foundry luo isännöidyn agentin käyttäen `agent.yaml` metatietoja. Agentin nimi on `PersonalCareerCopilot`.

4. **Säilön käynnistys** – Säilö käynnistyy Foundryn hallinnoimassa infrastruktuurissa järjestelmän hallinnoiman identiteetin avulla.

> **Ensimmäinen käyttöönotto kestää kauemmin** (Docker lähettää kaikki kerrokset). Seuraavissa käyttöönotoissa hyödynnetään välimuistissa olevia kerroksia, joten ne ovat nopeampia.

### Moniagenttikohtaisia huomioita

- **Kaikki neljä agenttia ovat yhdessä säilössä.** Foundry näkee yhden isännöidyn agentin. WorkflowBuilder-kaavio suoritetaan sisäisesti.
- **MCP-kutsut suuntautuvat ulospäin.** Säilö tarvitsee internet-yhteyden kohteeseen pääsemiseksi `https://learn.microsoft.com/api/mcp`. Foundryn hallinnoima infrastruktuuri tarjoaa tämän oletusarvoisesti.
- **[Hallittu identiteetti](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry luo automaattisesti **kullekin agentille oman Entra-identiteetin** jokaiselle isännöidylle agentille käyttöönoton yhteydessä. Isännöidyssä ympäristössä `DefaultAzureCredential` ratkeaa automaattisesti tämän agentin identiteetiksi – hallitun identiteetin määritystä ei tarvitse tehdä manuaalisesti.

---

## Vaihe 4: Tarkista käyttöönoton tila

1. Avaa **Foundry Toolkit** sivupalkki (napsauta Foundry Toolkit -kuvaketta toimintopalkissa).
2. Projektisi alta kohdassa **Omat resurssit**, napsauta **Agentit**, ja valitse sitten **Isännöity agentti** -välilehti.
3. Napsauta **PersonalCareerCopilot** (tai agenttisi nimeä).
4. Isännöidyn agentin **leikkikenttä** avautuu **Tiedot** -välilehdessä. Tarkista **Käyttöönoton tiedot** → **Tila**:

![Isännöidyn agentin leikkikenttä avoinna Tiedot-välilehdessä; Käyttöönoton tiedot näyttää agentin tilaksi Käynnissä](../../../../../translated_images/fi/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Tila | Merkitys |
|--------|---------|
| **aktiivinen** | Agentti on käynnissä ja valmis vastaanottamaan pyyntöjä |
| **luodaan** | Säilö käynnistyy (odota 30–60 sekuntia) |
| **epäonnistui** | Säilön käynnistys epäonnistui (tarkista lokit – katso alta) |

> **Huomautus:** Tiedot-välilehdessä näkyy **Tiedot** -välilehdessä voi näkyä tunnisteita, kuten ”Running” tai ”Started”, vaikka taustalla olevan API:n tila käyttää arvoa `active`/`creating`. Molemmat näyttötavat ilmaisevat samaa tilaa.

> **Moniagentin käynnistyminen kestää kauemmin** kuin yksittäisen agentin, koska säilö luo käynnistyessään neljä agentti-instanssia. `creating` enintään kahden minuutin ajan on normaalia.

---

## Yleisiä käyttöönottovirheitä ja niiden korjauksia

### Virhe 1: Käyttöoikeus evätty – `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Korjaus:** Määritä rooli **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** käyttöoikeusrooli (aiemmin nimeltään **Azure AI User**) projektin **tasolla. Katso** ohjeet [Moduuli 8 – Vianmääritys](08-troubleshooting.md) vaiheittaiset ohjeet.

### Virhe 2: Docker ei ole käynnissä

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Korjaus:**
1. Käynnistä Docker Desktop.
2. Odota, kunnes näkyviin tulee ”Docker Desktop is running”.
3. Varmista: `docker info`
4. **Windows:** Varmista, että WSL 2 -taustajärjestelmä on käytössä Docker Desktopin asetuksissa.
5. Yritä uudelleen.

### Virhe 3: pip install epäonnistuu Docker-koonnin aikana

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Korjaus:** Varmista, että `requirements.txt` vastaa:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Jos koonti epäonnistuu edelleen, Docker-verkkosi saattaa estää yhteyden PyPI:hin. Tarkista `docker info` välityspalvelimen asetukset.

### Virhe 4: MCP-työkalu epäonnistuu isännöidyssä agentissa

Jos Gap Analyzer lakkaa tuottamasta Microsoft Learn -URL-osoitteita käyttöönoton jälkeen:

**Juurisyy:** Verkkokäytäntö saattaa estää säilön lähtevän HTTPS-liikenteen.

**Korjaus:**
1. Tämä ei yleensä ole ongelma Foundryn oletusmäärityksessä.
2. Jos näin käy, tarkista, estääkö Foundry-projektin virtuaaliverkon NSG lähtevän HTTPS-liikenteen.
3. MCP-työkalussa on sisäänrakennetut varalla olevat URL-osoitteet, joten agentti tuottaa silti tulosteen (ilman toimivia URL-osoitteita).

---

### Tarkistuspiste

- [ ] Käyttöönottokomento suoritettiin virheittä VS Codessa
- [ ] Agentti näkyy **Isännöity agentti** -välilehdessä, kun napsautat **Agentit** Foundry Toolkitin sivupalkissa projektisi alla
- [ ] Agentin nimi on `PersonalCareerCopilot` (tai itse valitsemasi nimi)
- [ ] Säilön tila on **Started** tai **Running**
- [ ] (Jos ilmenee virheitä) tunnistit virheen, korjasit sen ja otit agentin uudelleen käyttöön onnistuneesti

---

**Edellinen:** [05 – Testaa paikallisesti](05-test-locally.md) · **Seuraava:** [07 – Vahvista leikkikentässä →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vastuuvapauslauseke**:
Tämä asiakirja on käännetty käyttämällä tekoälypohjaista käännöspalvelua [Co-op Translator](https://github.com/Azure/co-op-translator). Vaikka pyrimme tarkkuuteen, otathan huomioon, että automaattiset käännökset saattavat sisältää virheitä tai epätarkkuuksia. Alkuperäinen asiakirja sen alkuperäiskielellä on virallinen lähde. Tärkeissä asioissa suositellaan ammattimaista ihmiskäännöstä. Emme ole vastuussa tämän käännöksen käytöstä aiheutuvista väärinymmärryksistä tai tulkinnoista.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->