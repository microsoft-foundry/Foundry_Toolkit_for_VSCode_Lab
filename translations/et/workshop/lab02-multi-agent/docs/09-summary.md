# Moodul 9 – kokkuvõte ja järgmised sammud

⏱️ ~5 min

**Palju õnne!** Olete loonud, testinud ja (kui valisite raja A) juurutanud mitme agendiga töövoo, kasutades Microsoft Foundryt ja VS Code'i Foundry tööriistakomplekti.

---

## Mida lõite

See **Resume → Job Fit Evaluator** – mitme agendiga majutatud töövoog, mis:
- Võtab HTTP kaudu vastu CV ja ametijuhendi (`POST /responses`)
- Käitab järjestikuses konveieris nelja spetsialiseeritud agenti – iga agent edastab andmed, mida järgmine vajab
- Tagastab sobivusskoori (0–100 koos jaotusega), oskuste ja sertifikaatide puudujääkide loendi ning isikupärastatud õpiteekonna, kus on iga puudujäägi jaoks Microsoft Learni tegelikud lingid
- Kutsub Microsoft Learn MCP serverit (`https://learn.microsoft.com/api/mcp`) et hankida iga tuvastatud oskuste puudujäägi jaoks ametlikke õppematerjale
- Töötab ühe konteinerisse pakendatud majutatud agendina Microsoft Foundry Agent Service'is

---

## Õpitud põhimõisted

| Põhimõiste | Mida harjutasite |
|---------|-------------------|
| **Mitme agendi orkestreerimine** | `WorkflowBuilder` järjestikune konveier, milles kasutatakse `add_edge()` |
| **Agentide spetsialiseerumine** | Neli kindla fookusega agenti saavad paremini hakkama kui üks üldotstarbeline agent |
| **Sisu suunamise muster** | ResumeParser toimib ka suunajana – see säilitab ametijuhendi teksti `[JOB DESCRIPTION PASS-THROUGH]` jaotises, et järgnevad agendid sellele ligi pääseksid (on vajalik, sest `context_mode="last_agent"` tähendab, et ainult `start_executor` näeb kasutaja algset sõnumit) |
| **Sisu edastamise muster** | JD Agent edastab ametijuhendi `[PARSED RESUME PASS-THROUGH]` edasi, et MatchingAgent saaks mõlemad profiilid; nii välditakse fännisissevooluga graafide põhjustatud OR-semantika topeltkäivitust |
| **MCP-tööriistade integreerimine** | `@tool` + `streamable_http_client` välise MCP-serveri kutsumine |
| **Majutatud agendi elutsükkel** | Malliprojekti loomine → seadistamine → kohalik testimine → juurutamine → pilves kontrollimine |
| **`context_mode="last_agent"`** | Iga täitur näeb ainult oma otsese eelkäija väljundit |
| **Foundry tööriistakomplekti töövoog** | Malliprojekti loomise viisard, Agent Inspector, Workflow Visualizer, juurutamine ühe klõpsuga |

---

## Mida tegite

<details open>
<summary><strong>🅰️ Rada A – Foundry tellimus</strong></summary>

- [x] Kontrollisite, et labori 01 seadistus – projekt, mudel ja RBAC – on endiselt aktiivne
- [x] Lõite Workflowsi malli abil mitme agendiga projekti
- [x] Kirjutasite nelja agendi juhised (ResumeParser, JD Agent, MatchingAgent, GapAnalyzer)
- [x] Integreerisite Microsoft Learn MCP tööriista `streamable_http_client`
- [x] Ühendasite töövoograafi, kasutades `WorkflowBuilder` (järjestikust konveierit koos sisu edastamisega)
- [x] Testisite kohalikult kahe suitsutestiga (Agent Inspectorit) – sobivusskoor, puudujääkide kaardid ja MCP URL-id
- [x] Juurutasite Foundry Agent Service'i (konteinerisse pakendatud, hallatav identiteet)
- [x] Kontrollisite pilve mänguväljakul, et tulemuste struktuur on kohalike tulemustega kooskõlas

</details>

<details open>
<summary><strong>🅱️ Rada B – Foundry Local</strong></summary>

- [x] Kontrollisite, et labori 01 seadistus on korras: Foundry Local töötab kohaliku mudeliga
- [x] Lõite Workflowsi malli abil mitme agendiga projekti
- [x] Kirjutasite nelja agendi juhised ja ühendasite töövoograafi
- [x] Integreerisite Microsoft Learn MCP tööriista
- [x] Testisite kohalikult kahe suitsutestiga
- [x] Kontrollisite mitme agendi toimimist ilma pilveressursse vajamata

</details>

---

## Järgmised sammud

### Jätkake õppimist

| Ressurss | Kirjeldus |
|----------|-------------|
| **[Agent Framework SDK viitedokumentatsioon](https://learn.microsoft.com/agent-framework/)** | API dokumentatsioon `agent-framework-foundry`, `WorkflowBuilder`, `AgentExecutor` |
| **[MCP-tööriistade kataloog](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)** | Ühendage agendid teiste MCP-serveritega (Bing, GitHub, kohandatud) |
| **[Lisage teadmisi (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Andke agentidele konteksti dokumentide, vektorsalvede või Bingi otsingu abil |
| **[Foundry hindamised](https://learn.microsoft.com/azure/foundry/concepts/evaluation-overview)** | Mõõtke automatiseeritud hindajate abil agentide kvaliteeti suures mahus |
| **[Microsoft Foundry dokumentatsioon](https://learn.microsoft.com/azure/foundry/)** | Platvormi täielik viitedokumentatsioon |
| **[Foundry Toolkit – mis on uut](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Laienduse väljalaskemärkmed ja muudatuste logi |

### Ideid töövoo laiendamiseks

- **Lisage viies agent** – intervjuu ettevalmistamise abiline, kes koostab puudujääkide aruande põhjal tõenäolisi intervjuuküsimusi
- **Lisage Bingi kontekstiotsingu tööriist** – lubage JD Agentil otsida sarnaseid töökuulutusi, et nõudeid täiendada
- **Ühendage CV-andmebaasiga** – tooge kandidaatide profiilid andmebaasist kohandatud `@tool`
- **Proovige erinevaid mudeleid** – võrrelge `gpt-4.1` versus `gpt-4.1-mini` väljundikvaliteeti ja latentsust
- **Hinnake Foundry abil** – kasutage hindamisfunktsiooni sobivusaruannete hindamiseks võrdlusandmestiku alusel

### Raja B kasutajatele: minge üle pilvejuurutusele

Kui olete valmis pilve juurutama:
1. Hankige Azure'i tellimus ([azure.microsoft.com/tasuta](https://azure.microsoft.com/free/))
2. Tehke läbi [labor 01, moodul 01](../../lab01-single-agent/docs/01-setup.md) (projekti loomine, mudeli juurutamine, RBAC-i määramine)
3. Uuendage oma `.env` Foundry projekti lõpp-punkti ja mudelijuurutuse nimega
4. Jätkake moodulist [moodul 06 – juurutamine Foundrysse](06-deploy-to-foundry.md)

---

## Ressursside puhastamine (valikuline)

Kui soovite selle töötoa käigus loodud Azure'i ressursid eemaldada:

### 1. võimalus: kustutage ressursirühm (eemaldab kõik)

```powershell
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### 2. võimalus: kustutage ainult majutatud agent

1. Avage [ai.azure.com](https://ai.azure.com) → oma projekt → **Koosta** → **Agendid**.
2. Otsige üles **PersonalCareerCopilot** → klõpsake **Kustuta**.

### 3. võimalus: kustutage mudelijuurutus

1. Laiendage Foundry külgribal oma projekti → **Mudelid**.
2. Paremklõpsake mudelijuurutusel → **Kustuta**.

> **Märkus kulude kohta:** Majutatud agendid tekitavad kulusid ainult töötamise ajal. Kui peatate või kustutate agendi, ei kaasne sellega jooksvaid kulusid. Mudelijuurutus võib tekitada väikese tasu reserveeritud mahu eest – kui olete lõpetanud, kustutage see.

---

**Eelmine:** [08 – tõrkeotsing](08-troubleshooting.md) · **Avaleht:** [Labori 02 README](../README.md) · [Töötoa avaleht](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Lahtiütlus**:
See dokument on tõlgitud kasutades AI tõlketeenust [Co-op Translator](https://github.com/Azure/co-op-translator). Kuigi me püüdleme täpsuse poole, palun pange tähele, et automatiseeritud tõlgetes võib esineda vigu või ebatäpsusi. Originaaldokument selle emakeeles tuleks pidada autoriteetseks allikaks. Olulise teabe puhul soovitatakse kasutada professionaalset inimtõlget. Me ei vastuta selle tõlkega seotud eksimustest või valesti mõistmistest.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->