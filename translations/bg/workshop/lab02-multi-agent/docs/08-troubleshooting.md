# Модул 8 - Отстраняване на неизправности

Този модул разглежда често срещани грешки, корекции и стратегии за отстраняване на грешки, специфични за работния процес с множество агенти.

## Проблеми с изхода на агента

### GapAnalyzer казва „Все още нямам съответстващия отчет“

**Симптом:** Отговорът на GapAnalyzer ви подканя да поставите съответстващ отчет със „Липсващи умения“ и „Проблеми със сертификатите“. Това се случва дори когато сте изпратили както резюме, така и описание на работата.

**Причина:** Текстът на JD не е бил предаден на JD Agent. При `context_mode="last_agent"`, `resume_executor` е единственият изпълнител, който вижда оригиналното съобщение от потребителя. Ако `RESUME_PARSER_INSTRUCTIONS` не включва текста на JD в изхода си, JD Agent няма JD за анализиране, MatchingAgent не може да изчисли оценка за съответствие и GapAnalyzer получава безсмислен вход.

**Диагноза:**

В логовете на сървъра потърсете спана на MatchingAgent. Ако съдържа:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
преминаването е липсващо или повредено.

**Корекция:** Потвърдете, че `RESUME_PARSER_INSTRUCTIONS` в `main.py` съдържа `[JOB DESCRIPTION PASS-THROUGH]` секция и правилото:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
Потвърдете също, че `JOB_DESCRIPTION_INSTRUCTIONS` съдържа `[PARSED RESUME PASS-THROUGH]` правило за ретранслиране:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
Ако някой от блоковете с инструкции е шаблон от съветника за скеле, заменете го с пълната версия от [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent извежда „Не може да се изчисли оценката за съответствие - не е предоставен JD“

Това е същата основна причина, както горе. MatchingAgent получи изхода на JD Agent, но секцията `[PARSED RESUME PASS-THROUGH]` липсваше или беше празна, така че не можеше да сравни двата профила. Потвърдете:
1. `JOB_DESCRIPTION_INSTRUCTIONS` включва правилото за ретранслиране: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` инструктира агента да търси `[JD REQUIREMENTS]` и `[PARSED RESUME PASS-THROUGH]` секции.

Заменете и двата блока с инструкции с пълните версии от [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### Отговорът се появява два пъти

**Симптом:** Изходът от GapAnalyzer (или целият изход на конвейера) се появява два пъти в отговора на Agent Inspector.

**Причина:** `WorkflowBuilder` използва OR-семантика за входящи ребра - изпълнител надолу по веригата се активира веднага щом **някой** от предшествениците завърши. Ако `matching_executor` има два входящи ребра (едно от `resume_executor` и едно от `jd_executor`), той се активира два пъти: веднъж когато ResumeParser завърши и пак когато JD Agent завърши. След това GapAnalyzer също работи два пъти.

**Корекция:** Уверете се, че графът `WorkflowBuilder` е строго последователен конвейер без фанове ин:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

Ако имате разхвърляна `.add_edge(resume_executor, matching_executor)` линия, премахнете я. `[PARSED RESUME PASS-THROUGH]` ретранслаторът в изхода на JD Agent вече дава достъп на MatchingAgent до резюмето.

---

## Проблеми с околната среда и конфигурацията

### Липсващи или грешни стойности на `.env`

Файлът `.env` трябва да е в директорията `PersonalCareerCopilot/` (на същото ниво като `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

Очаквано съдържание на `.env`:

**Път A - Foundry Cloud:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**Път B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> И двата пътя използват `FOUNDRY_PROJECT_ENDPOINT`. Стойността се различава: облакът използва `https://` Foundry краен пункт; локалният използва `http://localhost:5273/v1`. Стартирайте `foundry model list`, за да потвърдите точния псевдоним на модела за Път B.

> **Как да намерите своя `FOUNDRY_PROJECT_ENDPOINT`:** 
- Отворете страничната лента Foundry Toolkit в VS Code → кликнете с десен бутон върху проекта си → **Copy Project Endpoint**. 
- Или отидете в [Azure Portal](https://portal.azure.com) → вашия Foundry проект → **Overview** → **Project endpoint**.

> **Как да намерите своя `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** В страничната лента на Foundry Toolkit разширете проекта → **Models** → намерете името на внедрения модел (напр. `gpt-4.1-mini`).

### Приоритет на променливите на средата

`main.py` използва `load_dotenv(override=True)`, което означава:

| Приоритет | Източник | Печели при зададени и двата? |
|-----------|----------|----------------------------|
| 1 (най-висок) | файл `.env` | Да |
| 2 | Shell / променлива на средата на контейнера | Използва се когато същият ключ не присъства в `.env` |

В локална разработка това прави `.env` източник на истината (редактирането на `.env` веднага влияе на изпълненията). При хоствано внедряване Foundry вкарва променливите на средата на нивото на контейнера; тъй като `.env` не е част от внедреното изображение за тази лабораторна настройка, използват се инжектираните стойности на контейнера.

---

## Съвместимост на версиите

### Матрица на версиите на пакетите

Работният процес с множество агенти изисква специфични версии на пакети. Несъвпадащите версии причиняват грешки по време на изпълнение.

| Пакет | Изисквана версия | Команда за проверка |
|-------|-----------------|--------------------|
| `agent-framework-foundry` | последна | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | последна | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | последна | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### Чести грешки с версиите

**`ImportError: cannot import name 'WorkflowBuilder' from 'agent_framework'`**

```powershell
# Fix: reinstall agent-framework-foundry
pip install agent-framework-foundry agent-framework-foundry-hosting
```

**`AttributeError: module 'mcp.client' has no attribute 'streamable_http'`**

```powershell
# Fix: upgrade mcp package
pip install mcp --upgrade
```

### Проверете всички версии наведнъж

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

Очакван изход:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## Проблеми с внедряването

### Контейнерът не стартира след внедряване

1. **Проверете логовете на контейнера:**
   - Отворете страничната лента Foundry Toolkit → под проекта си кликнете върху **Agents** → раздел **Hosted Agent** → кликнете върху своя агент. Проверете **Status** в раздела **Details**, след което отворете раздела **Playground** и използвайте раздела **Logs** в панела **Session Details**, за да видите изхода на контейнера.
   - Потърсете трасета на Python или грешки за липсващи модули.

2. **Чести причини за неуспешно стартиране на контейнера:**

   | Грешка в логовете | Причина | Корекция |
   |-------------------|---------|---------|
   | `ModuleNotFoundError` | липсва пакет `requirements.txt` | Добавете пакета, внедрете отново |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | не са зададени променливите на средата `agent.yaml` или `.env` | Актуализирайте `agent.yaml` → секция `environment_variables` (хоствана) или `.env` (локална) |
   | `azure.identity.CredentialUnavailableError` | Managed Identity не е конфигурирана | Foundry го задава автоматично - уверете се, че внедрявате чрез разширението |
   | `OSError: port 8088 already in use` | Dockerfile излага погрешен порт или има конфликт на портове | Проверете `EXPOSE 8088` в Dockerfile и `CMD ["python", "main.py"]` |
   | Контейнерът излиза с код 1 | Непревзета грешка в `main()` | Тествайте локално първо ([Модул 5](05-test-locally.md)), за да улавяте грешки преди внедряване |

3. **Внедрете отново след корекция:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent** → изберете същия агент → внедрете нова версия.

### Внедряването отнема твърде много време

Контейнерите с множество агенти отнемат по-дълго време за стартиране, защото създават 4 инстанции на агент при стартиране. Нормални времена за стартиране:

| Етап | Очаквана продължителност |
|-------|-------------------------|
| Създаване на изображение на контейнера | 1-3 минути |
| Изпращане на изображението до ACR | 30-60 секунди |
| Стартиране на контейнера (единен агент) | 15-30 секунди |
| Стартиране на контейнера (множество агенти) | 30-120 секунди |
| Агент достъпен в Playground | 1-2 минути след "Started" |

> Ако статусът „Pending“ се задържи повече от 5 минути, проверете логовете на контейнера за грешки.

---

## Проблеми с RBAC и разрешения

### `403 Forbidden` или `AuthorizationFailed`

Трябва да имате ролята **[Foundry User](https://aka.ms/foundry-ext-project-role)** във вашия Foundry проект (преди наричана **Azure AI User** - ID на ролята без промяна):

1. Отидете в [Azure Portal](https://portal.azure.com) → вашия ресурс **проект** на Foundry.
2. Кликнете върху **Access control (IAM)** → **Role assignments**.
3. Потърсете името си → потвърдете, че **Foundry User** (или наследеното наименование **Azure AI User**) е в списъка.
4. Ако липсва: **Add** → **Add role assignment** → потърсете **Foundry User** → задайте на вашия акаунт.

Вижте документацията [RBAC за Microsoft Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) за подробности.

### Внедрен модел не е достъпен

Ако агентът връща грешки, свързани с модела:

1. Потвърдете, че моделът е внедрен: странична лента Foundry → разширете проекта → **Models** → проверете дали `gpt-4.1-mini` (или вашия модел) има статус **Succeeded**.
2. Потвърдете, че името на внедряването съвпада: сравнете `AZURE_AI_MODEL_DEPLOYMENT_NAME` в `.env` (или `agent.yaml`) с действителното име на внедряването в страничната лента.
3. Ако внедряването е изтекло (безплатен план): внедрете отново от [Каталог на моделите](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog**).

---

## Проблеми с Foundry Local (Път B)

### Foundry Local услугата не работи

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| Симптом | Причина | Корекция |
|---------|---------|---------|
| Проверка на здравето връща `503` | Услугата не е стартирана | `foundry local start` или кликнете върху **Start** в страничната лента на Foundry Toolkit |
| Проверката на здравето изтича | Моделът все още се зарежда | Изчакайте 30–60 секунди след стартиране; по-големите модели отнемат повече време |
| `StatusCode: 404` на `/v1/health` | Грешен порт | По подразбиране е `5273`. Проверете `foundry local status` за действителния порт |
| Недостатъчни ресурси | Foundry Local изисква ~4 GB RAM свободни | Затворете други приложения |
| Изтеглянето на модела се проваля | Малко дисково пространство | Моделите са 2–8 GB. Освободете място, след това `foundry model pull <name>` |

### Несъответствие на името на модела

```powershell
# List downloaded models and their exact aliases
foundry model list
```

Задайте `AZURE_AI_MODEL_DEPLOYMENT_NAME` в `.env` на точния псевдоним, показан (напр. `phi-4-mini`, а не `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` при локално изпълнение (Път B)

`main.py` в лаба използва `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`. Foundry Local изисква тази променлива да сочи към локалната услуга - **не към** `AZURE_AI_PROJECT_ENDPOINT`. Уверете се, че вашият `.env` съдържа:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP инструментът все още прави изходящо повикване (Път B)

Това е очаквано. Инструментът `search_microsoft_learn_for_plan` получава учебни ресурси от `https://learn.microsoft.com/api/mcp`. **Само заявката за име на умение** пътува по мрежата – резюмето и текстът на JD се обработват изцяло на вашето устройство и никога не се предават. Ако е необходим пълен офлайн режим, добавете резервен `try/except` в инструмента, който връща статичен URL `learn.microsoft.com`, когато крайният пункт не е достъпен.

---

## Получаване на помощ

Ако сте заклещени след опитите за корекции по-горе:

1. **Проверете логовете на сървъра** - Повечето грешки произвеждат трасета на Python в терминала. Прочетете пълното проследяване.
2. **Търсете съобщението за грешка** - Копирайте текста на грешката и потърсете в [Microsoft Q&A за Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **Отворете доклад за проблем** - Файловайте проблем в [репозитория на лабораторията](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) с:
   - Съобщението за грешка или скрийншот
   - Версиите на вашите пакети (`pip list | Select-String "agent-framework"`)
   - Вашата версия на Python (`python --version`)
   - Дали проблемът е локален или след внедряване

---

### Контролна точка

- [ ] Знаете как да проверите и коригирате конфигурационни проблеми с `.env`
- [ ] Можете да проверите дали версиите на пакетите съвпадат с изискваната матрица
- [ ] Знаете как да проверите логовете на контейнера за неуспехи при внедряване
- [ ] Можете да проверите RBAC ролите в Azure Portal

---

**Предишен:** [07 - Verify in Playground](07-verify-in-playground.md) · **Следващ:** [09 - Summary →](09-summary.md) · **Начало:** [Lab 02 README](../README.md) · [Workshop Home](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Отказ от отговорност**:
Този документ е преведен с помощта на AI преводачески услуга [Co-op Translator](https://github.com/Azure/co-op-translator). Въпреки че се стремим към точност, моля имайте предвид, че автоматизираните преводи могат да съдържат грешки или неточности. Оригиналният документ на неговия роден език трябва да се счита за авторитетен източник. За критична информация се препоръчва професионален човешки превод. Ние не носим отговорност за каквито и да е недоразумения или неправилни тълкувания, произтичащи от използването на този превод.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->