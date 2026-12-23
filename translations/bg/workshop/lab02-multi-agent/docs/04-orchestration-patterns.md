# Модул 4 - Шаблони за оркестрация

⏱️ ~10 мин

В този модул ще разгледате шаблоните за оркестрация, използвани в Resume Job Fit Evaluator, и ще научите как да четете, модифицирате и разширявате графа на работния процес. Разбирането на тези шаблони е от съществено значение за отстраняване на проблеми с потока на данни и изграждане на собствени [мултиагентни работни процеси](https://learn.microsoft.com/agent-framework/workflows/).

---

## Шаблон 1: Последователна верига

Основният шаблон в работния процес е **последователна верига** – изходът на всеки агент директно се подава към следващия.

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

В кода всяко извикване на `add_edge()` създава една стъпка в веригата:

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **Защо последователна, а не fan-out/fan-in?** `WorkflowBuilder` използва **OR-семантика** за входящите ребра: downstream изпълнителят се активира веднага щом **някой** предшественик завърши. Ако `matching_executor` имаше две входящи ребра (от `resume_executor` и `jd_executor`), той щеше да се задейства два пъти – веднъж когато ResumeParser завърши и отново когато JD Agent завърши – причинявайки GapAnalyzer да работи два пъти и изходът да се появи два пъти. Последователната верига изцяло избягва това.

## Шаблон 2: Препращане на съдържание

Понеже `context_mode="last_agent"` означава, че всеки изпълнител вижда само изхода на своя **директен предшественик**, агентите в последователна верига трябва изрично да предават напред всички данни, от които downstream агентите се нуждаят.

В този работен процес:
- **ResumeParser** копира длъжностната характеристика дословно в `[JOB DESCRIPTION PASS-THROUGH]` (за да може JD Agent да я намери).
- **JD Agent** копира `[PARSED RESUME]` дословно в `[PARSED RESUME PASS-THROUGH]` (за да може MatchingAgent да сравни двата профила).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

Всяка секция за препращане трябва да се копира **дословно** – обобщаването или парафразирането я чупи downstream агента, който разчита на нея.

---

## Пълният граф

Комбинирането на последователната верига и шаблоните за препращане на съдържанието произвежда пълния работен процес:

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

Agent Inspector показва същата структура на графа, когато агентът работи локално. Вижте [Модул 5 - Тестване локално](05-test-locally.md) за екранни снимки.

---

## Четене на кода на WorkflowBuilder

Графът на работния процес се изгражда в функцията `main()` в [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py). Трите извиквания на `add_edge()` изграждат последователната верига:

| № | Ребро | Ефект |
|---|-------|---------|
| 1 | `resume_executor → jd_executor` | JD Agent получава `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgent получава `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzer получава доклад за съвместимост + списък с пропуски |

---

## Модифициране на графа

### Добавяне на нов агент

За да добавите пети агент (например **InterviewPrepAgent** след GapAnalyzer):

1. Дефинирайте константа `INTERVIEW_PREP_INSTRUCTIONS`.
2. Създайте обекти `Agent` + `AgentExecutor` (същия шаблон като съществуващите четири).
3. Добавете `.add_edge(gap_executor, interview_exec)` в `WorkflowBuilder`.
4. Обновете `output_executors=[interview_exec]`.

> **Важно:** `start_executor` е единственият агент, който получава необработен потребителски вход. Всички останали агенти получават изход от своя upstream ръб.

---

## Чести грешки в графа

| Грешка | Симптом | Поправка |
|--------|---------|---------|
| Липсващо ребро към `output_executors` | Агентът работи, но изходът е празен | Уверете се, че има път от `start_executor` до всеки агент в `output_executors` |
| Циклична зависимост | Безкраен цикъл или тайм-аут | Проверете, че нито един агент не се подава обратно към upstream агент |
| Агент в `output_executors` без входящо ребро | Празен изход | Добавете поне едно `add_edge(source, that_agent)` |
| Множество `output_executors` без fan-in | Изходът съдържа отговор само на един агент | Използвайте един изходен агент за агрегиране или приемете множествен изход |
| Липсващо `start_executor` | `ValueError` при построяване | Винаги задавайте `start_executor` в `WorkflowBuilder()` |

---

## Отстраняване на грешки в графа

### Използване на Agent Inspector

1. Стартирайте агента локално с F5.
2. Отворете Agent Inspector (`Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**).
3. Изпратете тестово съобщение.
4. В панела за отговор на инспектора потърсете **стрийминг изхода** - той показва приноса на всеки агент в последователност.


### Използване на логване

Добавете логване към `main.py`, за да проследите потока на данни:

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

Сървърните логове показват реда на изпълнение на агентите и извикванията на MCP инструментите:

```
INFO:agent_framework:Executing agent: ResumeParser
INFO:agent_framework:Executing agent: JobDescriptionAgent
INFO:agent_framework:Executing agent: MatchingAgent
INFO:agent_framework:Executing agent: GapAnalyzer
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Kubernetes")
POST https://learn.microsoft.com/api/mcp → 200
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Terraform")
POST https://learn.microsoft.com/api/mcp → 200
```

---

### Контролна точка

- [ ] Можете да идентифицирате двата шаблона за оркестрация в работния процес: последователна верига и препращане на съдържание
- [ ] Разбирате защо `context_mode="last_agent"` изисква изрично препращане на данни между агентите
- [ ] Можете да четете кода на `WorkflowBuilder` и да съпоставяте всяко извикване на `add_edge()` с визуалния граф
- [ ] Знаете как да добавяте нов агент в края на конвейера
- [ ] Можете да идентифицирате често срещани грешки в графа и техните симптоми

---

**Предишен:** [03 - Конфигуриране на агенти и среда](03-configure-agents.md) · **Следващ:** [05 - Тестване локално →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Отказ от отговорност**:
Този документ е преведен с помощта на AI преводачески услуга [Co-op Translator](https://github.com/Azure/co-op-translator). Въпреки че се стремим към точност, моля имайте предвид, че автоматизираните преводи могат да съдържат грешки или неточности. Оригиналният документ на неговия роден език трябва да се счита за авторитетен източник. За критична информация се препоръчва професионален човешки превод. Ние не носим отговорност за каквито и да е недоразумения или неправилни тълкувания, произтичащи от използването на този превод.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->