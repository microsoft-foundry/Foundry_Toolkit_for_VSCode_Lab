# 2. modul - Új hosztolt ügynök létrehozása

⏱️ ~5 perc

Ebben a modulban a Foundry Toolkit segítségével **hosztolt ügynök projekt alapvázat hozol létre**. Az alapváz generálja a teljes projektstruktúrát – `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt` és a VS Code hibakereső konfigurációt –, így az ügynök viselkedésének testreszabására koncentrálhatsz.

> **Kulcsfogalom:** A laborban található `agent/` mappa a Foundry Toolkit által generált példát mutatja. Ezeket a fájlokat nem te írod kézzel.

### Alapváz varázsló menete

```mermaid
flowchart LR
    A["Command Palette:
    Create new Hosted Agent"] --> B["Language:
    Python"]
    B --> C["Framework:
    Agent Framework"]
    C --> D["API type:
    Response API"]
    D --> E["Template:
    Basic"]
    E --> F["Workspace folder
    & agent name"]
    F --> G["Generated project"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#7B68EE,color:#fff
    style E fill:#7B68EE,color:#fff
    style F fill:#7B68EE,color:#fff
    style G fill:#27AE60,color:#fff
```

---

## 1. lépés: Nyisd meg a Create Hosted Agent varázslót

1. Nyomd meg a `Ctrl+Shift+P`-t a **Parancs paletta** megnyitásához.
2. Írd be: **Foundry Toolkit: Create new Hosted Agent** és válaszd ki.

> **Alternatíva: Létrehozás a Foundry Portálon keresztül**
> Ha inkább a böngészőt használod, létrehozhatod a projektedet a [https://ai.azure.com](https://ai.azure.com) oldalon. Miután a projekt elkészül, térj vissza a VS Code-ba, és a **Foundry Toolkit** oldalsávjával csatlakozz hozzá.

> **Alternatíva:** A Foundry Toolkit oldalsávjában vidd az egeret a projekted alatti **Agents** fölé, kattints a **+** ikonra, majd válaszd a **Create in Code With Template** opciót.

## 2. lépés: Állítsd be a beállításokat

![Create Hosted Agent from Sample - Agent Details tab showing Language, Framework, Protocol, and Template filters](../../../../../translated_images/hu/02-hosted-agents-sample.0aabd1638936c591.webp)

1. A bal oldali navigációs/beállítási panelen válaszd ki a következőket:

| Menü | Kiválasztás | Megjegyzések |
|--------|-----------|-------|
| **Nyelv** | Python | C# is támogatott |
| **Keretrendszer** | Agent Framework | Egyszerű kiindulási pont az Agent Framework SDK-val |
| **API típus** | Response API | `POST /responses` - beszélgetős, platform által kezelt előzményekkel |
| **Sablon** | Basic | Egyszerű kiindulási pont az Agent Framework SDK-val |

2. Amint kiválasztottad, kattints a **Next** gombra

![Create Hosted Agent - Create tab showing Workspace Folder, Folder Name, and Environment Setup options](../../../../../translated_images/hu/02-create-hosted-agents.9f10b6a566df3053.webp)

3. A következő ablakban válaszd ki a következőket:

| Menü | Kiválasztás | Megjegyzések |
|--------|-----------|-------|
| **Munkaterület mappa** | Célnak megfelelő mappa kiválasztása | pl. `/workspace/Foundry_Toolkit_for_VSCode_Lab/` vagy ennek a repo-nak egy almappája |
| **Ügynök neve** | Név megadása | pl. `executive-summary-agent` |
| **Környezeti beállítás** | Jelenleg ugord át a beállítást |  |

Kattints a **create**-re az ügynök létrehozásához. Egy új mappa fog létrejönni az ügynök nevével.

## 3. lépés: Nézd át a generált projektet

Az alapváz elkészülte után ellenőrizd, hogy a következő fájlokat látod-e a Navigátorban (`Ctrl+Shift+E`):

```
📂 executive-summary-agent/
├── .env                ← Environment variables (placeholders)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Agent entry point (your main code)
└── requirements.txt    ← Python dependencies
```

### Fontos fájlok magyarázata

| Fájl | Cél |
|------|---------|
| `agent.yaml` | Az ügynök `kind: hosted`-ként való deklarálása, környezeti változók leképezése, `/responses` protokoll definiálása |
| `main.py` | Létrehoz egy `FoundryChatClient` → becsomagolja egy `Agent`-be utasításokkal → `ResponsesHostServer` szolgálja ki a 8088-as porton |
| `Dockerfile` | Használja `python:3.12-slim`, telepíti a függőségeket, kinyitja a 8088-as portot, futtatja `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **Fontos:** Nyisd meg közvetlenül az alapozott ügynök mappáját a VS Code-ban (magát a `agent/` mappát), hogy a `.vscode/launch.json` és a `tasks.json` helyesen működjenek az F5-ös hibakereséshez.

---

### ✅ Ellenőrzőpont

- [ ] Az alapváz projekt elkészült minden várt fájllal
- [ ] `agent.yaml` megjeleníti `kind: hosted`-t és `protocol: responses`-t
- [ ] `main.py` importálja `Agent`-t, `FoundryChatClient`-at, `ResponsesHostServer`-et
- [ ] Az ügynök mappa nyitva van VS Code-ban munkaterület gyökerűként

---

**Előző:** [01 - Beállítás](01-setup.md) · **Következő:** [03 - Konfiguráció & Kód →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->