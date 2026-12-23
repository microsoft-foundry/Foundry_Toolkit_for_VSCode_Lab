# PersonalCareerCopilot - Резюме → Оценител на съвместимост с работа

Многоагентско приложение, фокусирано върху работния процес, което оценява колко добре резюме съответства на описание на работна позиция и след това генерира персонализирана учебна пътна карта за запълване на пропуските.

---

## Агенти

| Агент | Роля | Инструменти |
|-------|------|-------|
| **ResumeParser** | Извлича структурирани умения, опит, сертификати от текста на резюмето | - |
| **JobDescriptionAgent** | Извлича изисквани/предпочитани умения, опит, сертификати от описание на работа | - |
| **MatchingAgent** | Сравнява профила с изискванията → оценка на съвместимостта (0-100) + съвпаднали/липсващи умения | - |
| **GapAnalyzer** | Изгражда персонализирана учебна пътна карта с ресурси от Microsoft Learn | `search_microsoft_learn_for_plan` (MCP) |

## Работен процес

```mermaid
flowchart LR
    UserInput["User Input: Resume + Job Description"] --> ResumeParser
    ResumeParser -- "parsed resume + JD relay" --> JobDescriptionAgent
    JobDescriptionAgent -- "JD requirements + resume relay" --> MatchingAgent
    MatchingAgent -- "fit report + gaps" --> GapAnalyzerMCP["Gap Analyzer +\nMicrosoft Learn MCP"]
    GapAnalyzerMCP --> FinalOutput["Final Output:\nFit Score + Roadmap"]
```

---

## Бърз старт

### 1. Настройка на средата

Тази папка е референтната реализация на базирания на работен процес шаблон за лаборатория 02. Нея `main.py` използва съществуващите блокове с подсказки плюс `WorkflowBuilder`, за да свърже четирите агенти заедно.

```powershell
cd workshop\lab02-multi-agent\PersonalCareerCopilot
python -m venv .venv
.\.venv\Scripts\Activate.ps1          # Windows PowerShell
# source .venv/bin/activate            # macOS / Linux
pip install -r requirements.txt
```

### 2. Конфигуриране на удостоверения

Създайте `.env` файл в тази папка:

```powershell
copy .env .env.bak 2>$null; echo $null > .env
```

Редактирайте `.env`:

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

| Стойност | Къде да я намерите |
|-------|------------------|
| `FOUNDRY_PROJECT_ENDPOINT` | Лента с инструменти Foundry → десен бутон върху проекта ви → **Копиране на EndPoint на проекта** |
| `AZURE_AI_MODEL_DEPLOYMENT_NAME` | Лента с инструменти Foundry → разгънете проекта → **Модели + крайни точки** → име на внедряване |

### 3. Стартирайте локално

```powershell
python -m debugpy --listen 127.0.0.1:5679 main.py --port 8088
```

Или използвайте задачата във VS Code: `Ctrl+Shift+P` → **Задачи: Стартирай задача** → **Стартирай HTTP сървър на агент**.

За дебъгване с F5, използвайте **Дебъг локален HTTP сървър на агент**.

### 4. Тествайте с Agent Inspector

Отворете Agent Inspector: `Ctrl+Shift+P` → **Foundry Toolkit: Отвори Agent Inspector**.

Поставете този тестов подсказ:

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Очаквано:** оценка за съвместимост (0-100), съвпаднали/липсващи умения и персонализирана учебна пътна карта с URL адреси от Microsoft Learn.

### 5. Внедряване във Foundry

`Ctrl+Shift+P` → **Foundry Toolkit: Внедри хостван агент** → изберете вашия проект → потвърдете.

---

## Структура на проекта

```
PersonalCareerCopilot/
├── .env                ← Your credentials (git-ignored)
├── agent.yaml          ← Hosted agent definition (name, resources, env vars)
├── Dockerfile          ← Container image for Foundry deployment
├── main.py             ← 4-agent workflow (instructions, MCP tool, WorkflowBuilder)
└── requirements.txt    ← Python dependencies
```

## Ключови файлове

### `agent.yaml`

Дефинира хоствания агент за Foundry Agent Service:
- `kind: hosted` - стартира се като управляван контейнер
- `protocols` - `responses` протокол с `version: 2.0.0`, експонирайки HTTP крайна точка `/responses`
- `environment_variables` - `AZURE_AI_MODEL_DEPLOYMENT_NAME` е деклариран тук; `FOUNDRY_PROJECT_ENDPOINT` се инжектира автоматично при внедряване

### `main.py`

Съдържа:
- **Инструкции за агента** - четири `*_INSTRUCTIONS` константи, по една за всеки агент
- **Инструмент MCP** - `search_microsoft_learn_for_plan()` извиква `https://learn.microsoft.com/api/mcp` чрез Streamable HTTP
- **Създаване на агент** - четири инстанции `Agent()` + `AgentExecutor()` споделящи един `FoundryChatClient`
- **Граф на работния процес** - `WorkflowBuilder` свързва агентите в последователна линия: ResumeParser → JD Agent → MatchingAgent → GapAnalyzer
- **Стартиране на сървъра** - `ResponsesHostServer` стартира на порт 8088

### `requirements.txt`

| Пакет | Цел |
|---------|----------|
| `agent-framework-foundry` | Ядрен runtime: `Agent`, `AgentExecutor`, `WorkflowBuilder`, `@tool`, `FoundryChatClient` |
| `agent-framework-foundry-hosting` | `ResponsesHostServer` + интеграция за хостинг в Foundry |
| `mcp<2,>=1.24.0` | Клиент MCP за GapAnalyzer (`streamable_http_client`) |
| `debugpy` | Python дебъгване (F5 във VS Code) |

---

## Отстраняване на проблеми

| Проблем | Решение |
|-------|-----|
| `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` или `KeyError: 'AZURE_AI_MODEL_DEPLOYMENT_NAME'` | Създайте `.env` с включени както `FOUNDRY_PROJECT_ENDPOINT`, така и `AZURE_AI_MODEL_DEPLOYMENT_NAME` |
| `ModuleNotFoundError: No module named 'agent_framework'` | Активирайте venv и стартирайте `pip install -r requirements.txt` |
| Няма Microsoft Learn URL адреси в изхода | Проверете интернет връзката към `https://learn.microsoft.com/api/mcp` |
| Само 1 карта за пропуск (съкратена) | Проверете дали `GAP_ANALYZER_INSTRUCTIONS` включва блока `CRITICAL:` |
| Порт 8088 вече се използва | Спрете други сървъри: `netstat -ano \| findstr :8088` |

За подробно отстраняване на проблеми вижте [Модул 8 - Отстраняване на проблеми](../docs/08-troubleshooting.md).

---

**Пълен урок:** [Документи Лаб 02](../docs/README.md) · **Обратно към:** [README Лаб 02](../README.md) · [Начална страница на Работилницата](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Отказ от отговорност**:
Този документ е преведен с помощта на AI преводачески услуга [Co-op Translator](https://github.com/Azure/co-op-translator). Въпреки че се стремим към точност, моля имайте предвид, че автоматизираните преводи могат да съдържат грешки или неточности. Оригиналният документ на неговия роден език трябва да се счита за авторитетен източник. За критична информация се препоръчва професионален човешки превод. Ние не носим отговорност за каквито и да е недоразумения или неправилни тълкувания, произтичащи от използването на този превод.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->