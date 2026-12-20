# Näin pidät tämän työpajan

Kiitos, että pidät tämän työpajan!

Ennen työpajan pitämistä:

1. Lue tämä dokumentti ja kaikki siihen sisältyvät materiaalit kokonaan.
2. Katso työpajan pitämisen tallenne ja työpajan alusta loppuun esittelevä läpikäynti.
3. Käy molemmat käytännön harjoitukset alusta loppuun läpi omalla koneellasi **vähintään kerran** ennen tapahtumaa.
4. Varmista, että Microsoft Foundry -projektisi, mallien käyttöönotot ja kiintiöt ovat kunnossa.
5. Ota yhteyttä ylläpitäjään, jos jokin on epäselvää.

---

## Tiedoston yhteenveto

| Resurssi                      | Linkki                                                                             | Kuvaus                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Työpajan esityskalvot           | [Työpajan esityskalvot](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | Työpajan esityskalvot, joissa on esittäjän muistiinpanot ja upotettuja esittelyvideoita        |
| Työpajan pitämisen tallenne    | _Ylläpitäjä toimittaa_                                               | Työpajan johdannon ja esityskalvojen läpikäynnin tallenne                                              |
| Työpajan läpikäynti alusta loppuun | _Ylläpitäjä toimittaa_                                               | Molempien harjoitusten läpikäynti alusta loppuun oppijan näkökulmasta                              |
| Työpajan dokumentaatio        | [Tietovarasto](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | Lähdetietovarasto, harjoitusten README-tiedostot ja vaiheittaiset moduulit                                       |
| Harjoitus 01 – yksittäinen agentti         | [Harjoitus 01](../workshop/lab01-single-agent/README.md)                               | Käytännön harjoitus: rakenna, testaa ja ota käyttöön *Selitä kuin johtajalle* isännöity agentti     |
| Harjoitus 02 – moniagenttinen työnkulku | [Harjoitus 02](../workshop/lab02-multi-agent/README.md)                                | Käytännön harjoitus: rakenna neljän agentin *Ansioluettelon ja työpaikan yhteensopivuuden arvioija* työnkulku                     |
| Esittely 1: johtaja-agentti             | [Lab01-agentti](../../../workshop/lab01-single-agent/agent)                                              | Harjoituksen 01 esittely: muunna tekninen jargon johtotason yhteenvedoksi                          |
| Esittely 2: ansioluettelon ja työpaikan yhteensopivuuden arvioija | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | Harjoituksen 02 esittely: neljän agentin työnkulku, joka pisteyttää ansioluettelon ja työpaikan yhteensopivuuden ja tuottaa suosituksia     |

> **Kouluttajien huomio:** Esityskalvojen ja videoiden linkit lisätään, kun tallenteet on julkaistu. Sitä ennen pyydä uusimmat materiaalit ylläpitäjältä (katso [Yhteystiedot](#contacts)) .

---

## Aloitus

Tässä työpajassa kehittäjät oppivat rakentamaan, testaamaan ja ottamaan käyttöön tekoälyagentteja **Microsoft Foundry Agent Serviceen** käyttämällä **isännöityinä agentteina** kokonaan VS Codesta käsin **Microsoft Foundry Toolkit -laajennusta** käyttäen.

Työpaja on jaettu useisiin osioihin, joihin kuuluu esityskalvoja, **2 live-esittelyä**, ja **2 käytännön harjoitusta**.

### Aikataulu

#### Koko työpaja (noin 2 tuntia)

| Aika            | Kuvaus                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | Johdanto: isännöidyt agentit, Foundry Agent Service ja työkalupakki         |
| 10:00 - 20:00   | Esittely: johtaja-agentti alusta loppuun                                     |
| 20:00 - 60:00   | Harjoitus 01 – yksittäinen agentti (rakenna, testaa paikallisesti, ota käyttöön ja kokeile leikkikentällä)     |
| 60:00 - 110:00  | Harjoitus 02 – moniagenttinen työnkulku (Ansioluettelon ja työpaikan yhteensopivuuden arvioija)         |
| 110:00 - 120:00 | Yhteenveto, kysymykset ja vastaukset sekä jatko-opiskelumateriaalit                       |

#### Lyhyt työpaja (noin 75 minuuttia)

| Aika          | Kuvaus                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | Johdanto ja yleiskatsaus                                           |
| 10:00 - 20:00 | Esittely: johtaja-agentti                                        |
| 20:00 - 70:00 | Vain harjoitus 01 (ohjaa osallistujat tekemään harjoituksen 02 omaan tahtiinsa)        |
| 70:00 - 75:00 | Yhteenveto ja kysymykset ja vastaukset                                              |

### Valmistautuminen

| Resurssi                       | Linkki                                                                                          | Kuvaus                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| Työpajan dokumentaatio         | [Tietovarasto](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | Työpajan dokumentaatio ja lähdekoodi                 |
| Harjoituksen 01 ohjeet            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | Käytännön harjoitus: yksittäinen isännöity agentti                 |
| Harjoituksen 02 ohjeet            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | Käytännön harjoitus: moniagenttinen työnkulku                |
| Edellytysten tarkistuslista        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | Tarvittavat työkalut, tilit ja Azure-käyttöoikeudet        |
| Isännöityjen agenttien pika-aloitus (azd) | [Lue](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | Virallinen pika-aloitus isännöidyn agentin käyttöönottoon työkalulla `azd` |
| Isännöityjen agenttien alueellinen saatavuus | [Lue](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | Isännöidyille agenteille tuetut alueet (esiversio)     |

### Kouluttajan edellytykset

Varmista ennen työpajan pitämistä, että sinulla on:

- Azure- **tilaus** ja oikeus luoda resursseja (Omistajan tai osallistujan rooli resurssiryhmässä).
- Käyttöoikeus **Microsoft Foundry -projektiin** sellaisella [alueella, joka tukee isännöityjä agentteja](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Kiintiö käytettävissä mallille **gpt-4.1** (tai **gpt-4.1-mini**) Foundry-projektissasi.
- Seuraavat asennetut työkalut:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Microsoft Foundry Toolkit -laajennus](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (Valinnainen)
  - Python 3.12 tai uudempi

Suorita [isännöityjen agenttien pika-aloitus käyttäen `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) vähintään kerran ennen työpajan pitämistä, jotta sinulla on varmasti toimiva Foundry-projekti, mallin käyttöönotto ja Azure Container Registry, joihin voit viitata, jos oppija juuttuu ongelmaan.

---

## Esityskalvojen läpikäynti

Esityksen rakenne noudattaa harjoitusten kulkua. Tässä ehdotettuja puheenaiheita kuhunkin osioon:

| Osio                     | Keskeinen viesti                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| Otsikko ja ohjelma            | Kehystä työpaja kokonaisuutena *VS Codesta Foundryyn* ilman tarvetta siirtyä portaalista toiseen.                                |
| Miksi isännöityjä agentteja?          | Hallittu suoritusympäristö, ACR-pohjainen käyttöönotto ja OpenAI-yhteensopiva `/responses` API, joka on rajattu Foundry-projekteihin.        |
| Arkkitehtuurikaavio        | Käy läpi [README-arkkitehtuuri](../README.md#architecture): runko, Inspector, ACR ja Agent Service.   |
| Isännöidyn agentin rakenne   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` – mitä kukin tiedosto tekee.                              |
| Live-esittely: johtaja-agentti  | Siirry VS Codeen ja suorita [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) esittely alusta loppuun (katso [Esittely 1](#demo-1-executive-agent)). |
| Live-esittely: ansioluettelon ja työpaikan yhteensopivuuden arvioija | Siirry VS Codeen ja suorita [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) neljän agentin esittely (katso [Esittely 2](#demo-2-resume-to-job-fit-evaluator)). |
| Harjoituksen 01 esittely                | Anna työ osallistujille. Osoita [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| Moniagenttiset mallit        | Peräkkäinen suoritus vs. rinnakkainen suoritus vs. luovutus – esittele ennen harjoituksen 02 alkua.                                           |
| Harjoituksen 02 esittely                | Anna työ osallistujille. Osoita [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| Yhteenveto ja resurssit       | Jatko-opiskeluun tarkoitetut linkit [Lisäresurssit](#additional-resources) -osiosta.                      |

---

## Esittelyt

Työpajaan sisältyy kaksi live-esittelyä. Varaa kumpaankin 10 minuuttia.

| Esittely | Harjoitus | Tiedostot | Esiteltävä sisältö |
|------|-----|-------|--------------|
| Johtaja-agentti | Harjoitus 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | Yksittäinen isännöity agentti; muunna tekninen jargon johtotason yhteenvedoksi |
| Ansioluettelon ja työpaikan yhteensopivuuden arvioija | Harjoitus 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | Neljän agentin orkestrointi; pisteytä ansioluettelon ja työpaikan yhteensopivuus ja tuota suositus |

### Esittely 1: johtaja-agentti

Itsenäinen agentti tiedostossa [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). Käytä tätä 10 minuutin esittelynä ennen harjoitusta 01.

1. Avaa [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) ja käy läpi agentin määritys (järjestelmäkehote, malli, kehys).
2. Paina `F5` käynnistääksesi **Agent Inspectorin** paikallisesti.
3. Liitä näytekehote [README-tiedostosta](../README.md#see-it-in-action) ja näytä johtotason yhteenvetovastaus.
4. Näytä [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) ja [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) selittääksesi käyttöönoton artefaktit.
5. Esittele käyttöönoton kulku (Docker-koonti, ACR:ään siirto ja isännöidyn agentin luonti) odottamatta toiminnon valmistumista.

### Esittely 2: ansioluettelon ja työpaikan yhteensopivuuden arvioija

Neljän agentin työnkulku tiedostossa [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). Käytä tätä 10 minuutin esittelynä ennen harjoitusta 02.

1. Avaa [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) ja näytä, miten neljä agenttia on yhdistetty peräkkäiseksi orkestroinniksi.
2. Paina `F5` käynnistääksesi **Agent Inspectorin** moniagenttista työnkulkua varten.
3. Liitä Inspectorin keskusteluun lyhyt työpaikkakuvaus ja esimerkkiansioluettelo.
4. Käy läpi neljän agentin putki: ansioluettelon jäsennin, työpaikkavaatimusten poimija, sopivuuden pisteyttäjä ja suosituksen laatija.
5. Osoita, miten kunkin ala-agentin tulosteesta tulee seuraavan agentin konteksti, ja korosta luovutusmallia.
6. Näytä [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) verrataksesi sitä esittelyn 1 yksittäistä agenttia vastaavaan toteutukseen.

---

## Työpajan pitämisen vinkit

- **Aseta odotukset varhain.** Isännöidyt agentit ovat esiversiossa – kerro alueellisista rajoituksista ja kiintiöistä jo aluksi, jotta osallistujille ei tule yllätyksiä harjoituksen aikana.
- **Suorita ensin edellytysten tarkistustehtävä.** Molemmat harjoitukset sisältävät `Validate prerequisites` VS Code -tehtävän – pyydä osallistujia suorittamaan se ennen koodin kirjoittamista.
- **Pidä Agent Inspector näkyvissä.** Useimmat oivallukset syntyvät, kun oppijat näkevät paikallisen `/responses` edestakaisen tiedonsiirron toiminnassa.
- **Pidä varaprojekti valmiina.** Jos oppijan Foundry-projektin kiintiö tulee täyteen, anna käyttöönottoa varten valmiiksi määritetty projekti sen sijaan, että koko ryhmä joutuisi odottamaan.
- **Muodosta osallistujista pareja.** Harjoitus 02 (moniagenttinen) on huomattavasti helpompi, kun oppijat voivat keskustella orkestroinnista parinsa kanssa.
- **Käytä dokumentaation moduuleja tarkistuspisteinä.** Kummankin harjoituksen `docs/` kansio on jaettu numeroituihin moduuleihin – käytä niitä luontevina taukokohtina.
- **Lataa Dockerin peruskuva valmiiksi** yhteiskäyttöisillä harjoituskoneilla, jotta vältät rekisterin nopeusrajoitukset.

---

## Vianmääritys työpajan aikana

| Oire                                      | Ensimmäinen kokeiltava toimenpide                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector ei saa yhteyttä               | Varmista, että portti `8088` on vapaa ja että `Run Agent HTTP Server` tehtävä on käynnissä.               |
| Virheenkorjaus ei onnistu                     | Tarkista, että portti `5679` on vapaa; käynnistä VS Code uudelleen, jos `debugpy` on jo varattu.                           |
| `azd up` epäonnistuu todennusvirheeseen               | Suorita `az login` ja `azd auth login`, varmista, että oikea vuokraaja on valittuna.                              |
| Käyttöönotto juuttuu ACR:ään siirrettäessä                 | Tarkista, että Docker Desktop on käynnissä ja että käyttäjällä on `AcrPush` rekisteriin.                              |
| Malli palauttaa 404-virheen / deployment-not-found     | Tiedostossa määritetyn mallin käyttöönoton nimen `agent.yaml` on vastattava Foundry-projektin käyttöönottoa.              |
| Isännöity agentti juuttuu tilaan `Provisioning`         | Varmista, että projektin alue [tukee isännöityjä agentteja](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) ja että kiintiötä on käytettävissä. |
| Leikkikenttä palauttaa 401-virheen                       | Todenna Foundry-laajennus uudelleen VS Coden toimintopalkista.                                     |

Lisäohjeita varten jokaisen harjoituksen mukana tulee oma `08-troubleshooting.md` dokumenttinsa – ohjaa oppijat sinne:

- Harjoitus 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- Harjoitus 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## Tämän työpajan mukauttaminen

Voit mukauttaa työpajaa yleisöllesi sopivaksi. Tässä tavallisia vaihtoehtoja:

- **Taustajärjestelmien kehittäjille:** käytä enemmän aikaa aiheisiin `agent.yaml`, Docker ja ACR; lyhennä leikkikenttäesittelyä.
- **Kansalaiskehittäjille:** pysy Foundry-laajennuksen käyttöliittymässä rungon luontia varten; vähennä CLI-vaiheita.
- **Yhden ohjelman 60 minuutin osuus:** pidä vain johdanto, esittely ja harjoitus 01.
- **Vain työpajamuotoinen (ei dioja) toteutus:** avaa molempien laboratorioiden README-tiedostot ja käytä niitä ensisijaisena käsikirjoituksena.

Jos laajennat harjoituksia, palauta muutokset PR:nä, jotta muutkin kouluttajat voivat hyötyä niistä.

---

## Lisämateriaalit

- [Microsoft Foundryn dokumentaatio](https://learn.microsoft.com/azure/ai-foundry/)
- [Isännöityjen agenttien yleiskatsaus](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Pika-aloitus: ota ensimmäinen isännöity agenttisi käyttöön (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Ota isännöity agentti käyttöön (käyttöohje)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## Yhteystiedot

Jos sinulla on kysyttävää tämän session pitämisestä, avaa issue [työpajan repositoriossa](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) ja merkitse ylläpitäjä.

| Rooli                | Nimi           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Ylläpitäjä / yhteystiedot| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vastuuvapauslauseke**:
Tämä asiakirja on käännetty käyttämällä tekoälypohjaista käännöspalvelua [Co-op Translator](https://github.com/Azure/co-op-translator). Vaikka pyrimme tarkkuuteen, otathan huomioon, että automaattiset käännökset saattavat sisältää virheitä tai epätarkkuuksia. Alkuperäinen asiakirja sen alkuperäiskielellä on virallinen lähde. Tärkeissä asioissa suositellaan ammattimaista ihmiskäännöstä. Emme ole vastuussa tämän käännöksen käytöstä aiheutuvista väärinymmärryksistä tai tulkinnoista.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->