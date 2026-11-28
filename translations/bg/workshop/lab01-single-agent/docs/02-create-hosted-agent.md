# Модул 2 - Създаване на нов хостван агент

⏱️ ~5 мин

В този модул използвате Foundry Toolkit, за да **създадете структурата на проект за хостван агент**. Създадената структура генерира цялата проектна структура - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt` и конфигурация за отстраняване на грешки във VS Code, така че да можете да се съсредоточите върху персонализирането на поведението на агента.

> **Ключова концепция:** Папката `agent/` в този урок е пример за това, което генерира Foundry Toolkit. Вие не пишете тези файлове ръчно.

### Поток на асистента за scaffold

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

## Стъпка 1: Отворете асистента за създаване на хостван агент

1. Натиснете `Ctrl+Shift+P`, за да отворите **Command Palette**.
2. Въведете: **Foundry Toolkit: Create new Hosted Agent** и го изберете.

> **Алтернатива: Създаване чрез Foundry Portal**
> Ако предпочитате браузъра, можете да създадете проекта си на [https://ai.azure.com](https://ai.azure.com). След като проектът е създаден, се върнете във VS Code и използвайте страничната лента на **Foundry Toolkit**, за да се свържете с него.

> **Алтернатива:** В страничната лента на Foundry Toolkit задръжте над **Agents** под вашия проект, кликнете върху иконата **+**, след което изберете **Create in Code With Template**.

## Стъпка 2: Изберете настройки

![Създаване на хостван агент от образец - раздел Agent Details, показващ филтрите за език, фреймуърк, протокол и шаблон](../../../../../translated_images/bg/02-hosted-agents-sample.0aabd1638936c591.webp)

1. В лявата навигационна/опционална част изберете следното:

| Меню | Избор | Бележки |
|--------|-----------|-------|
| **Език** | Python | Поддържа се и C# |
| **Фреймуърк** | Agent Framework | Прост начален пункт, използвайки Agent Framework SDK |
| **Тип API** | Response API | `POST /responses` - разговорен, с управлявана от платформата история |
| **Шаблон** | Basic | Прост начален пункт, използвайки Agent Framework SDK |

2. След като изберете, кликнете върху **Next**

![Създаване на хостван агент - раздел Create, показващ опции Workspace Folder, Folder Name и Environment Setup](../../../../../translated_images/bg/02-create-hosted-agents.9f10b6a566df3053.webp)

3. В следващия прозорец изберете следното:

| Меню | Избор | Бележки |
|--------|-----------|-------|
| **Работна папка** | Изберете целева папка | например `/workspace/Foundry_Toolkit_for_VSCode_Lab/` или под папка в това репо |
| **Име на агента** | Въведете име | например `executive-summary-agent` |
| **Настройка на средата** | пропуснете настройката за сега |  |

Кликнете **create**, за да създадете агента. Ще бъде създадена нова папка с името на хоствания агент.

## Стъпка 3: Прегледайте генерирания проект

След като scaffold-ът завърши, проверете дали виждате тези файлове в Explorer (`Ctrl+Shift+E`):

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

### Обяснение на ключовите файлове

| Файл | Цел |
|------|---------|
| `agent.yaml` | Декларира агента като `kind: hosted`, картографира променливи на средата, дефинира протокола `/responses` |
| `main.py` | Създава `FoundryChatClient` → увива го в `Agent` с инструкции → предоставя чрез `ResponsesHostServer` на порт 8088 |
| `Dockerfile` | Използва `python:3.12-slim`, инсталира зависимости, отваря порт 8088, изпълнява `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **Важно:** Отворете scaffold-натата папка на агента директно във VS Code (самата папка `agent/`), така че `.vscode/launch.json` и `tasks.json` да работят правилно за отстраняване на грешки с F5.

---

### ✅ Контролна точка

- [ ] Създаден scaffold-нат проект със всички очаквани файлове
- [ ] `agent.yaml` показва `kind: hosted` и `protocol: responses`
- [ ] `main.py` импортира `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] Папката на агента е отворена във VS Code като корен на работната област

---

**Предишен:** [01 - Настройка](01-setup.md) · **Следващ:** [03 - Конфигуриране и кодиране →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Отказ от отговорност**:
Този документ е преведен с помощта на AI преводачески услуга [Co-op Translator](https://github.com/Azure/co-op-translator). Въпреки че се стремим към точност, моля имайте предвид, че автоматизираните преводи могат да съдържат грешки или неточности. Оригиналният документ на неговия роден език трябва да се счита за авторитетен източник. За критична информация се препоръчва професионален човешки превод. Ние не носим отговорност за каквито и да е недоразумения или неправилни тълкувания, произтичащи от използването на този превод.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->