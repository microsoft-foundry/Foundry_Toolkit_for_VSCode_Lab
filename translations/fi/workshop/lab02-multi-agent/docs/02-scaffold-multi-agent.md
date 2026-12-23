# Moduuli 2 – Moniagenttiprojektin pohjustaminen

⏱️ ~5 min

Tässä moduulissa käytät [Foundry Toolkit for VS Code](https://aka.ms/foundrytk) -työkalua **pohjustamaan moniagenttiprojektin**. Ohjattu toiminto luo `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`sekä VS Coden virheenkorjausmäärityksen, jotta voit keskittyä neljän agentin työnkulun kytkemiseen moduulissa 3.

> **Keskeinen käsite:** Pohjustus on toimiva runko, jossa on yksi agentti. Korvaat paikkamerkkilogiikan moduulin 3 `WorkflowBuilder` kaaviolla. Sinun ei tarvitse kirjoittaa pohjakoodia alusta alkaen.

> **Viitetoteutus:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) on toimiva esimerkki kokonaisesta toteutuksesta. Vertaa omaa työtäsi siihen työn edetessä.

### Ohjatun pohjustuksen vaiheet

```mermaid
flowchart LR
    A[Command Palette: Create New Hosted Agent] --> B[Language: Python]
    B --> C[API Type: Response API]
    C --> D[Template: Workflows]
    D --> E[Select Model]
    E --> F[Workspace Folder and Agent Name]
    F --> G[Generated Project]
```

---

## Vaihe 1: Avaa Create Hosted Agent -ohjattu toiminto

1. Avaa `Ctrl+Shift+P` -näppäimellä **komentopaletti**.
2. Kirjoita: **Foundry Toolkit: Create new Hosted Agent** ja valitse se.
3. Ohjattu toiminto avautuu **Agent Details** -välilehdelle.

> **Vaihtoehtoisesti:** napsauta **Foundry Toolkit** -kuvaketta toimintopalkissa → napsauta **+** -kuvaketta kohdan **Hosted Agents** → **vieressä valitaksesi Create New Hosted Agent.**.

---

## Vaihe 2: Valitse asetukset

![Create Hosted Agent from Sample – Agent Details -välilehti, jossa Workflows-malli on valittuna](../../../../../translated_images/fi/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. Valitse vasemman reunan navigoinnin/vaihtoehdoista seuraavat:

| Valikko | Valinta | Huomautuksia |
|--------|-----------|-------|
| **Kieli** | Python | C# (.NET) myös tuettu |
| **Kehys** | Agent Framework | Tarjoaa `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **API-tyyppi** | Response API | `POST /responses` – alustan hallinnoima historia ja suoratoistotuki |
| **Malli** | **Workflows** | Käsittelee pyynnöt useiden agenttien kautta peräkkäin |

2. Kun olet valinnut asetukset, napsauta **Next**

![Create Hosted Agent from Sample – Create-välilehti, jossa kansion nimenä näkyy PersonalCareerCopilot](../../../../../translated_images/fi/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. Valitse seuraavassa ikkunassa seuraavat:

| Valikko | Valinta | Huomautuksia |
|--------|-----------|-------|
| **Työtilan kansio** | Selaa kohdekansioon | esim. `workshop/lab02-multi-agent/` tässä repositoriossa |
| **Agentin nimi** | `PersonalCareerCopilot` | Tästä tulee projektihakemiston nimi |
| **Mallin käyttöönotto** | Valitse käyttöön otettu mallisi | esim. `gpt-4.1-mini` Lab 01:stä |

4. Luo projekti napsauttamalla **Create** pohjustaaksesi sen. VS Code luo tiedostot ja avaa kansion.

> **Vinkki:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) tarjoaa hyvän tasapainon nopeuden ja laadun välillä moniagenttikehityksessä.

---

## Vaihe 3: Tutki luotua projektia

Kun pohjustus on valmis, varmista, että näet nämä tiedostot Resurssienhallinnassa (`Ctrl+Shift+E`):

```
📂 <your-agent-name>/
├── .azdignore          ← Files excluded from Azure Developer CLI deployments
├── .dockerignore       ← Files excluded from Docker builds
├── .env                ← Environment variables (placeholders - fill in Module 3)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted, protocol: responses)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Stub agent entry point (replace with WorkflowBuilder in Module 3)
└── requirements.txt    ← Python dependencies
```

> **Tärkeää:** Avaa tämä pohjustettu kansio suoraan VS Codessa, jotta `.vscode/launch.json` ja `tasks.json` toimivat oikein F5-virheenkorjauksessa.

### Keskeisten tiedostojen selitykset

| Tiedosto | Tarkoitus |
|------|---------|
| `agent.yaml` | Määrittää `kind: hosted`, yhdistää ympäristömuuttujat ja määrittää `/responses` protokollan |
| `main.py` | Runko: yksi `FoundryChatClient` → `Agent` → `ResponsesHostServer`. Korvaat tämän neljällä agentilla ja `WorkflowBuilder` moduulissa 3 |
| `Dockerfile` | `python:3.12-slim`, asentaa `requirements.txt`, avaa portin 8088 ja suorittaa `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **Viite:** Katso [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) ja [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) luodun sisällön täydellinen versio.

---

### ✅ Tarkistuspiste

- [ ] Ohjattu pohjustus on valmis – uusi projektikansio näkyy Resurssienhallinnassa
- [ ] Kaikki odotetut tiedostot ovat paikallaan: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` sisältää `kind: hosted` ja `protocol: responses`
- [ ] `main.py` tuo `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] Pohjustettu kansio on avattu VS Coden työtilan juurena
- [ ] Ymmärrät, että `main.py` on runko – `WorkflowBuilder` lisätään moduulissa 3

---

**Edellinen:** [01 – Tutustu moniagenttiarkkitehtuuriin](01-understand-multi-agent.md) · **Seuraava:** [03 – Määritä agentit ja ympäristö →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vastuuvapauslauseke**:
Tämä asiakirja on käännetty käyttämällä tekoälypohjaista käännöspalvelua [Co-op Translator](https://github.com/Azure/co-op-translator). Vaikka pyrimme tarkkuuteen, otathan huomioon, että automaattiset käännökset saattavat sisältää virheitä tai epätarkkuuksia. Alkuperäinen asiakirja sen alkuperäiskielellä on virallinen lähde. Tärkeissä asioissa suositellaan ammattimaista ihmiskäännöstä. Emme ole vastuussa tämän käännöksen käytöstä aiheutuvista väärinymmärryksistä tai tulkinnoista.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->