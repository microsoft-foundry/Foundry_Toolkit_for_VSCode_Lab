# Modyul 0 - Panimula

⏱️ ~10 minuto

> [!WARNING]
> **Preview at mga Limitasyon:** [Mga Naka-host na Agent](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) ay kasalukuyang nasa **pampublikong preview** - hindi inirerekomenda para sa mga workload sa production. Tandaan ang mga sumusunod:
> - **Limitado ang mga sinusuportahang rehiyon** - tingnan ang [availability ng rehiyon](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) bago gumawa ng mga resource. Kung pipili ka ng hindi sinusuportahang rehiyon, mabibigo ang deployment.
> - Ang `agent-framework-foundry-hosting` package ay pre-release - maaaring magbago ang mga API sa pagitan ng mga bersyon.
> - Mga limitasyon sa scale: sinusuportahan ng mga naka-host na agent ang 0–5 replica (kasama ang scale-to-zero).
> - Maaaring magbago ang ilang feature na ipinapakita sa workshop na ito habang papalapit ang serbisyo sa GA.

## Ang gagawin mo

Sa workshop na ito, gagawa ka ng **"Ipaliwanag na Para Bang Ehekutibo Ako"** agent - isang naka-host na AI agent na kukuha ng mga komplikadong teknikal na update at muling isusulat ang mga ito bilang mga buod para sa ehekutibo sa payak na Ingles.

```mermaid
flowchart LR
    A["🧑‍💻 You send a\ntechnical update"] --> B["🤖 Executive Summary\nAgent"]
    B --> C["📝 Plain-English\nexecutive summary"]
```

**Ginagamit ng agent ang:**
- **Microsoft Agent Framework** - para sa lohika at estruktura ng agent
- **Foundry Toolkit for VS Code** - para gumawa ng paunang balangkas, magsagawa ng lokal na pagsubok, at mag-deploy
- **Isang AI model** (hal., `gpt-4.1-mini/gpt-5-mini`) - para bumuo ng mga buod

Sa pagtatapos ng lab na ito, magkakaroon ka ng gumaganang agent na masusubukan mo nang lokal gamit ang Agent Inspector, at maaari mo rin itong i-deploy sa cloud kung gusto mo.

---

## Ano ang mga naka-host na agent?

Ang **naka-host na agent** ay isang AI agent na tumatakbo bilang pinamamahalaang serbisyo sa Microsoft Foundry. Sa halip na pamahalaan ang sarili mong imprastraktura, ilalagay mo ang code ng agent mo sa isang container at Foundry ang bahala sa pag-scale, pagho-host, at paglalantad nito sa pamamagitan ng karaniwang HTTP endpoint.

| Konsepto | Kahulugan |
|---------|--------------|
| **Agent** | Ang Python code mo na tumatanggap ng mensahe ng user, tumatawag sa isang AI model, at nagbabalik ng nakaayos na tugon |
| **Naka-host** | Pinapatakbo ng Foundry ang container mo - walang VM, walang Kubernetes, at walang imprastrakturang kailangang pamahalaan |
| **Protokol ng mga tugon** | Isang karaniwang HTTP API (`POST /responses`) na maaaring tawagan ng kahit anong client para makipag-ugnayan sa agent mo |
| **Agent Inspector** | Isang lokal na UI para sa pagsubok (na nakapaloob sa Foundry Toolkit) na nagbibigay-daan sa pakikipag-chat sa agent mo bago ito i-deploy |

Sa workshop na ito, magsisimula ka sa wala at gagawa ng ganap na naka-host na agent - o maaari kang huminto sa lokal na pagsubok kung iyon ang gusto mo.

---

## Piliin ang landas mo

> ⚠️ **Pumili ng isang landas bago magpatuloy.** Tinutukoy ng pinili mo kung aling mga tool ang ii-install at kung aling mga module ang naaangkop. Maaari kang lumipat mula Path B → Path A sa ibang pagkakataon kung magkakaroon ka ng subscription.

<details open>
<summary><strong>🅰️ Path A - Azure cloud (nangangailangan ng Azure subscription)</strong></summary>

| | Mga detalye |
|---|---|
| **Para kanino ito?** | Mayroon kang aktibong Azure subscription at maaari kang gumawa ng mga Foundry resource |
| **Model** | Azure OpenAI sa pamamagitan ng Foundry (hal., `gpt-4.1-mini/gpt-5-mini`) |
| **Mga saklaw na module** | Lahat ng module (00–07) |
| **Mag-deploy sa cloud?** | ✅ Oo - kumpletong deployment mula simula hanggang dulo |

</details>

<details open>
<summary><strong>🅱️ Path B - Lokal / libreng tier (hindi kailangan ng Azure subscription)</strong></summary>

| | Mga detalye |
|---|---|
| **Para kanino ito?** | Mga MVP, estudyante, o sinumang walang access sa Azure |
| **Model** | **Foundry Local** (libre, tumatakbo sa makina mo) |
| **Mga saklaw na module** | Mga Module 00–04 (laktawan ang deployment at pag-verify sa cloud) |
| **Mag-deploy sa cloud?** | ❌ Hindi - lokal na pagsubok lang gamit ang Agent Inspector |

</details>

---

## Lahat ng landas: Mga kinakailangang tool

I-install ang bawat tool sa ibaba. Pagkatapos mag-install, tiyaking gumagana ito sa pamamagitan ng pagpapatakbo ng check command.

| # | Tool | Bersyon | Pag-install | Pag-verify (Inaasahang Output) |
|---|------|---------|---------|---------------------------|
| 1 | **Visual Studio Code** | Pinakabago | [code.visualstudio.com](https://code.visualstudio.com/) | Bubukas nang walang mga error |
| 2 | **Python** | 3.12 o mas bago| [python.org/mga download](https://www.python.org/downloads/) | `python --version` $\rightarrow$ `Python 3.12.x` |
| 3 | **Foundry Toolkit for VS Code** | Pinakabago | Extension ID: `ms-windows-ai-studio.windows-ai-studio` | Icon ng Foundry sa Activity Bar |
| 4 | **Python extension para sa VS Code** | Pinakabago | Extension ID: `ms-python.python` | Naka-install sa panel ng Extensions |

> [!TIP]
> **Mga pro tip sa pag-install:**
> - **Python PATH (Windows):** Palaging tiyaking naka-check ang **"Add Python to PATH"** sa unang screen ng installer ng Python. Kung hindi ito gagawin, `python` hindi makikilala sa terminal mo.
> - **Maramihang bersyon ng Python:** Kung parehong naka-install ang Python 3.10 at 3.12, gamitin ang `python3.12 -m venv .venv` para matiyak na ang tamang bersyon ang ginagamit para sa virtual environment mo.
> - **Docker WSL 2 (Windows):** Sa pag-install ng Docker Desktop, tiyaking napili ang **WSL 2 backend** Mas mabagal ang Docker na gumagamit ng Hyper-V at maaari itong magdulot ng mga isyu sa pagbuo ng mga Foundry container.
> - **Hindi nagsisimula ang Docker?** Maghintay nang 30–60 segundo pagkatapos ilunsad ang Docker Desktop. Patakbuhin ang `docker info` - kung makita mo ang "Cannot connect to the Docker daemon," nagsisimula pa lang ang Docker.
> - **Hindi naglo-load ang mga extension ng VS Code?** Pagkatapos mag-install ng mga extension, i-reload ang window: `Ctrl+Shift+P` → `Developer: Reload Window`.

> **Para sa mga gumagamit ng Windows:** Tiyaking naka-check ang **"Add Python to PATH"** habang ini-install ang Python.



**Susunod:** [01 - Setup →](01-setup.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Pagtatanggi**:
Ang dokumentong ito ay isinalin gamit ang serbisyo ng AI translation na [Co-op Translator](https://github.com/Azure/co-op-translator). Bagama't nagsusumikap kami para sa katumpakan, pakatandaan na ang awtomatikong pagsasalin ay maaaring maglaman ng mga pagkakamali o hindi pagkakatugma. Ang orihinal na dokumento sa orihinal nitong wika ang dapat ituring na pangunahing sanggunian. Para sa mahahalagang impormasyon, inirerekomenda ang propesyonal na pagsasalin ng tao. Hindi kami mananagot sa anumang maling pagkakaintindi o maling interpretasyon na nagmula sa paggamit ng pagsasaling ito.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->