# Модул 2 - Създаване на основа за мултиагентен проект

⏱️ ~5 мин

В този модул използвате [Foundry Toolkit за VS Code](https://aka.ms/foundrytk), за да **създадете основа за мултиагентен проект**. Съветникът генерира `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env` и конфигурация за дебъгване във VS Code - така че можете да се съсредоточите върху свързването на работния процес с 4 агента в Модул 3.

> **Ключова концепция:** Основата е работещ скелет с един агент. Вие заменяте примерната логика с `WorkflowBuilder` графа в Модул 3. Не пишете шаблона от нулата.

> **Примерна имплементация:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) е пълен работещ пример. Използвайте го, за да сравнявате своята работа по пътя.

### Поток на съветника за основата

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

## Стъпка 1: Отворете съветника Create Hosted Agent

1. Натиснете `Ctrl+Shift+P`, за да отворите **Command Palette**.
2. Въведете: **Foundry Toolkit: Create new Hosted Agent** и го изберете.
3. Съветникът се отваря на раздела **Agent Details**.

> **Алтернатива:** Кликнете върху иконата **Foundry Toolkit** в лентата с дейности → кликнете върху иконата **+** до **Hosted Agents** → **Create New Hosted Agent**.

---

## Стъпка 2: Изберете настройки

![Create Hosted Agent from Sample - Agent Details tab with Workflows template selected](../../../../../translated_images/bg/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. В лявата навигационна/опционална секция изберете следното:

| Меню | Избор | Забележки |
|--------|-----------|-------|
| **Език** | Python | Поддържа се и C# (.NET) |
| **Фреймуърк** | Agent Framework | Предоставя `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **Тип API** | Response API | `POST /responses` - платформа управлява историята, поддръжка на стрийминг |
| **Шаблон** | **Workflows** | Обработва заявки чрез последователност от няколко агента |

2. След като изберете, кликнете **Next**

![Create Hosted Agent from Sample - Create tab showing PersonalCareerCopilot as the folder name](../../../../../translated_images/bg/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. В следващия прозорец изберете следното:

| Меню | Избор | Забележки |
|--------|-----------|-------|
| **Работно папка** | Прегледайте до целевата папка | напр. `workshop/lab02-multi-agent/` в това репо |
| **Име на агента** | `PersonalCareerCopilot` | Това става име на директорията на проекта |
| **Деплоймент на модел** | Изберете вашия деплойнат модел | напр. `gpt-4.1-mini` от Лаб 01 |

4. Кликнете **Create**, за да създадете основата на проекта. VS Code генерира файловете и отваря папката.

> **Съвет:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) балансира добре скорост и качество за мултиагентна разработка.

---

## Стъпка 3: Прегледайте генерирания проект

След като създаването завърши, проверете, че виждате тези файлове в Explorer (`Ctrl+Shift+E`):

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

> **Важно:** Отворете тази създадена папка директно във VS Code, така че `.vscode/launch.json` и `tasks.json` да се приложат правилно при дебъгване с F5.

### Обяснение на ключови файлове

| Файл | Цел |
|------|---------|
| `agent.yaml` | Декларира `kind: hosted`, картографира env променливи, дефинира протокола `/responses` |
| `main.py` | Скелет: един `FoundryChatClient` → `Agent` → `ResponsesHostServer`. Заменяте го с 4 агента + `WorkflowBuilder` в Модул 3 |
| `Dockerfile` | `python:3.12-slim`, инсталира `requirements.txt`, отваря порт 8088, стартира `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **Референция:** Вижте [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) и [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) за пълното генерирано съдържание.

---

### ✅ Контролен списък

- [ ] Съветникът за основа завършен - новата папка на проекта се вижда в Explorer
- [ ] Всички очаквани файлове присъстват: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` показва `kind: hosted` и `protocol: responses`
- [ ] `main.py` импортира `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] Създадената папка е отворена като корен на работното пространство във VS Code
- [ ] Разбирате, че `main.py` е скелет - `WorkflowBuilder` се добавя в Модул 3

---

**Предишен:** [01 - Разберете мултиагентна архитектура](01-understand-multi-agent.md) · **Следващ:** [03 - Конфигуриране на агенти и среда →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Отказ от отговорност**:
Този документ е преведен с помощта на AI преводачески услуга [Co-op Translator](https://github.com/Azure/co-op-translator). Въпреки че се стремим към точност, моля имайте предвид, че автоматизираните преводи могат да съдържат грешки или неточности. Оригиналният документ на неговия роден език трябва да се счита за авторитетен източник. За критична информация се препоръчва професионален човешки превод. Ние не носим отговорност за каквито и да е недоразумения или неправилни тълкувания, произтичащи от използването на този превод.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->