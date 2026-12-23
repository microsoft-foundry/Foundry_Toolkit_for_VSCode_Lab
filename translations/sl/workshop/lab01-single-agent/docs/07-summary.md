# Modul 7 – Povzetek in naslednji koraki

⏱️ ~5 min

**Čestitke!** Zgradili, preizkusili in (če ste izbrali pot A) uvedli gostujočega agenta z umetno inteligenco z uporabo Microsoft Foundry in Foundry Toolkit za VS Code.

---

## Kaj ste zgradili

Agenta za **"Razloži, kot da sem vodilni"** ki:
- prek HTTP sprejema tehnična poročila o incidentih ali operativne posodobitve (`POST /responses`)
- jih pretvori v povzetke za vodstvo v preprostem jeziku
- upošteva strukturirano obliko izhoda (Kaj se je zgodilo / Vpliv na poslovanje / Naslednji korak)
- zavrača zahteve, ki niso povezane s temo, in poskuse vbrizgavanja pozivov
- deluje kot vsebnikiziran gostujoči agent v storitvi Microsoft Foundry Agent Service

---

## Ključni naučeni koncepti

| Koncept | Kaj ste preizkusili |
|---------|-------------------|
| **Arhitektura Agent Framework** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` cevovod |
| **Življenjski cikel gostujočega agenta** | Osnutek → Konfiguracija → Lokalno preizkušanje → Uvedba → Preverjanje v oblaku |
| **Oblikovanje sistemskega poziva** | Vloga, ciljna skupina, oblika izhoda, pravila, varnostne omejitve in primeri |
| **Razlike med lokalno in gostovano izvedbo** | Identiteta (osebna poverilnica v primerjavi z upravljano identiteto), končna točka, omrežna pot |
| **Varnostne meje** | Zaščita pred vbrizgavanjem pozivov, dosledno upoštevanje vloge, ustrezno obravnavanje robnih primerov |
| **Potek dela v Foundry Toolkit** | Ustvarjanje projektov, uvedba modela, priprava ogrodja agenta, Agent Inspector, uvedba z enim klikom |

---

## Kaj ste dokončali

### Pot A (Naročnina Foundry)

- [x] Nastavili ste Foundry Toolkit in ustvarili projekt Foundry z uvedenim modelom
- [x] Pripravili ste ogrodje gostujočega agenta z samodejno ustvarjeno strukturo projekta
- [x] Napisali ste strukturirana navodila za agenta z varnostnimi pravili
- [x] Lokalno ste preizkusili 3 funkcionalne scenarije (Agent Inspector)
- [x] Uvedli ste agenta v Foundry Agent Service (v vsebniku)
- [x] Preverili ste ga v oblačnem igrišču s 4 preizkusi robnih primerov za/varnost

### Pot B (Foundry Local)

- [x] Nastavili ste Foundry Toolkit z lokalno končno točko modela
- [x] Pripravili ste projekt ogrodja gostujočega agenta
- [x] Napisali ste strukturirana navodila za agenta z varnostnimi pravili
- [x] Lokalno ste preizkusili 3 funkcionalne scenarije
- [x] Preverili ste delovanje agenta brez potrebe po oblačnih virih

---

## Naslednji koraki

### Nadaljujte z učenjem

| Vir | Opis |
|----------|-------------|
| **[Laboratorijska vaja 02 – Orkestracija več agentov](../../lab02-multi-agent/docs/README.md)** | Ustvarite potek dela s 4 agenti (Ujemanje življenjepisa z delovnim mestom) z vzorci orkestracije |
| **[Dodajte orodja svojemu agentu](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Povežite API-je, zbirke podatkov ali funkcije po meri prek kataloga orodij |
| **[Dodajte znanje (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Agenta opremite z dokumenti, vektorskimi shrambami ali iskanjem Bing |
| **[Dokumentacija za Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | Celoten referenčni priročnik za platformo |
| **[Referenčni priročnik za Agent Framework SDK](https://learn.microsoft.com/agent-framework/)** | Dokumentacija API-ja za `agent-framework` paket |
| **[Foundry Toolkit – novosti](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Opombe ob izdaji razširitve in dnevnik sprememb |

### Zamisli za razširitev agenta

- **Dodajte orodje za datum** – Agent naj v povzetke vključi kontekst »na današnji dan«
- **Povežite se z zbirko podatkov o incidentih** – Z orodno funkcijo pridobite podrobnosti o resničnih incidentih
- **Dodajte orodje za iskanje Bing** – Agent naj poišče nedavne novice za dodaten kontekst
- **Preizkusite različne modele** – Primerjajte kakovost izhodov modelov `gpt-4.1` v primerjavi z `gpt-4.1-mini` kakovostjo izhodov
- **Ocenite s Foundry** – Uporabite funkcijo Evaluations za merjenje kakovosti agenta v velikem obsegu

### Za uporabnike poti B: prehod na uvedbo v oblak

Ko boste pripravljeni na uvedbo v oblak:
1. Pridobite naročnino Azure ([azure.microsoft.com/brezplačno](https://azure.microsoft.com/free/))
2. Dokončajte [Modul 01, Nastavitev](01-setup.md#step-2-set-up-based-on-your-access) (ustvarite projekt, uvedite model in dodelite RBAC)
3. Posodobite svoj `.env` s končno točko projekta Foundry in imenom uvedenega modela
4. Nadaljujte z [Modul 05 – Uvedba v Foundry](05-deploy-to-foundry.md)

---

## Počistite vire (izbirno)

Če želite odstraniti vire Azure, ustvarjene med to delavnico:

### Možnost 1: Izbrišite skupino virov (odstrani vse)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Možnost 2: Izbrišite samo gostujočega agenta

1. Odprite [ai.azure.com](https://ai.azure.com) → svoj projekt → **Ustvarjanje** → **Agenti**.
2. Kliknite svojega agenta → kliknite **Izbriši**.

### Možnost 3: Izbrišite uvedbo modela

1. V stranski vrstici Foundry razširite svoj projekt → **Modeli**.
2. Z desno miškino tipko kliknite uvedbo modela → **Izbriši**.

> **Opomba glede stroškov:** Stroški gostujočih agentov nastanejo samo med njihovim delovanjem. Če agenta ustavite ali izbrišete, nadaljnjih stroškov ni. Uvedba modela lahko povzroča manjše stroške zaradi rezervirane zmogljivosti – če je ne potrebujete več, jo izbrišite.

---

**Prejšnje:** [06 – Preverjanje v igrišču](06-verify-in-playground.md) · **Naslednje:** [08 – Odpravljanje težav (Referenca) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Omejitev odgovornosti**:
Ta dokument je bil preveden z uporabo AI prevajalske storitve [Co-op Translator](https://github.com/Azure/co-op-translator). Čeprav si prizadevamo za natančnost, vas prosimo, da upoštevate, da avtomatizirani prevodi lahko vsebujejo napake ali netočnosti. Izvirni dokument v njegovem izvirnem jeziku je treba obravnavati kot avtoritativni vir. Za kritične informacije je priporočljiv strokovni človeški prevod. Ne odgovarjamo za morebitna nesporazume ali napačne interpretacije, ki izhajajo iz uporabe tega prevoda.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->