# Модул 5 - Тестване локално

⏱️ ~15 мин

В този модул ще стартирате мултиагентския работен процес локално, ще го тествате с Agent Inspector и ще проверите дали всичките четири агента и инструментът MCP работят правилно преди да ги разположите.

---

## Стъпка 1: Стартирайте сървъра на агента

### Опция А: Използване на VS Code задача (препоръчително)

1. Отворете `workshop/lab02-multi-agent/PersonalCareerCopilot/` като папка във VS Code.
2. Натиснете `Ctrl+Shift+P` → въведете **Tasks: Run Task** → изберете **Run Agent HTTP Server**.
3. Задачата стартира сървъра с debugpy, прикрепен на порт `5679` и агента на порт `8088`.
4. Изчакайте изходът да покаже стартовото съобщение, последвано от съобщението за готовност на сървъра (между тях се появяват други логове):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### Опция Б: Използване на F5 (режим на отстраняване на грешки)

1. Натиснете `F5` → изберете **Debug Local Agent HTTP Server**.
2. Сървърът стартира с пълна поддръжка на прекъсвания - полезно за инспектиране на отговорите на MCP или изхода на агента.

---

## Стъпка 2: Отворете Agent Inspector

1. Натиснете `Ctrl+Shift+P` → въведете **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector се отваря като панел във VS Code, свързан към `http://localhost:8088`.
3. Трябва да видите интерфейса на агента, готов да приема съобщения.

![Agent Inspector отворен и готов - Playground показва началното съобщение](../../../../../translated_images/bg/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Ако Agent Inspector не се отваря:** Уверете се, че сървърът е напълно стартиран (виждате `Running on http://0.0.0.0:8088` лог). Ако порт 5679 е зает, вижте [Модул 8 - Отстраняване на проблеми](08-troubleshooting.md).

---

## Стъпка 2б: (По избор) Отворете Workflow Visualizer

Foundry Toolkit включва визуализатор на работния процес в реално време **Workflow Visualizer**, който показва как агентите взаимодействат по време на изпълнението на графа. Това е особено полезно за отстраняване на проблеми с множество агенти.

1. Натиснете `Ctrl+Shift+P` → въведете **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. Отваря се нов раздел в VS Code, показващ текущия изпълняващ се граф.
3. Когато изпращате съобщения в Agent Inspector, визуализаторът се обновява автоматично - зелени възли показват завършени агенти, а анимирани ръбове показват потока от данни между тях.

> **Конфликт на порт:** Ако портът на визуализатора е вече използван, променете го в VS Code Settings → **Extensions** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## Стъпка 3: Стартирайте базови тестове

Стартирайте тези два теста по ред. Всеки тества постепенно повече от работния процес.

### Тест 1: Базово резюме + описание на работата

Поставете следното в Agent Inspector:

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

**Очаквана структура на изхода:**

Отговорът трябва да съдържа изхода от всички четири агенти последователно:

1. **Изход от Resume Parser** - Два означени раздела: `[PARSED RESUME]` (профил на кандидата с групирани умения) и `[JOB DESCRIPTION PASS-THROUGH]` (текст на JD дума по дума, който захранва JD агента)
2. **Изход от JD Agent** - Структурирани изисквания с разделени основни срещу предпочитани умения
3. **Изход от Matching Agent** - Оценка за съвместимост (0-100) с подробности, съвпадащи умения, липсващи умения, пропуски
4. **Изход от Gap Analyzer** - Индивидуални карти за пропуски за всяко липсващо умение, всяка с URL адреси от Microsoft Learn

![Agent Inspector, показващ пълен отговор с оценка за съвместимост, карти за пропуски и URL адреси към Microsoft Learn](../../../../../translated_images/bg/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Agent Inspector панел с отговор, показващ ресурси за обучение с връзки към Microsoft Learn](../../../../../translated_images/bg/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### Какво да проверите в Тест 1

| Проверка | Очаквано | Успешно? |
|-------|----------|-------|
| Отговорът съдържа оценка за съвместимост | Число между 0-100 с подробности | |
| Изброени са съвпадащите умения | Python, CI/CD (частично), и др. | |
| Изброени са липсващите умения | Azure, Kubernetes, Terraform, и др. | |
| Има карти за пропуски за всяко липсващо умение | Една карта на умение | |
| Присъстват URL адреси към Microsoft Learn | Реални `learn.microsoft.com` връзки | |
| Няма съобщения за грешки в отговора | Чист структурирани изход | |

### Тест 2: Краен случай - кандидат с висока съвместимост

Поставете резюме, което много добре съвпада с JD, за да проверите дали GapAnalyzer обработва сценарии с висока съвместимост:

```
Resume:
Alex Chen
Senior Cloud Engineer with 7 years of experience.
Skills: Python, Azure (AKS, Functions, DevOps), Kubernetes, Terraform, CI/CD (GitHub Actions, Azure Pipelines), Go, Prometheus, Grafana, cost optimization.
Certifications: Azure Solutions Architect Expert, Azure DevOps Engineer Expert.
Led infrastructure migration to Azure for 3 enterprise clients.
Education: M.S. Computer Science, Tech University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Очаквано поведение:**
- Оценката за съвместимост трябва да бъде **80+** (повечето умения съвпадат)
- Картите за пропуски трябва да са насочени към полиране/подготовка за интервю, а не към основно обучение
- Инструкциите на GapAnalyzer казват: "Ако съвместимостта е >= 80, съсредоточете се върху полиране/готовност за интервю"

---

## Стъпка 4: Тествайте с ваши собствени данни (по избор)

Опитайте да поставите собственото си резюме и реално описание на работа. Това помага да се провери:

- Агентите обработват различни формати на резюме (хронологично, функционално, хибридно)
- JD агентът обработва различни стилове на JD (точкови списъци, параграфи, структурирано)
- MCP инструментът връща релевантни ресурси за реални умения
- Картите за пропуски са персонализирани спрямо вашия конкретен опит

> **Поверителност - Път A (Foundry cloud):** Текстът на резюмето и JD се изпращат към вашето Azure OpenAI внедряване за обработка. Те не се записват или съхраняват от инфраструктурата на работилницата. Използвайте фиктивни имена (например "Jane Doe"), ако предпочитате.
>
> **Поверителност - Път B (Foundry Local):** Всички четири изчисления на агентите се изпълняват изцяло на вашето устройство. Вашето резюме и текстът на описанието на работата **никога не напускат машината ви**. Единственото външно повикване е MCP инструментът, който извлича ресурси от `https://learn.microsoft.com/api/mcp`; тази заявка съдържа само името на умението, без ваши лични данни.

---

### Контролен пункт

- [ ] Сървърът е стартиран успешно на порт `8088` (лог показва `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector е отворен и свързан с агента
- [ ] Тест 1: Пълен отговор с оценка за съвместимост, съвпадащи/липсващи умения, карти за пропуски и URL адреси към Microsoft Learn
- [ ] Тест 2: Кандидат с висока съвместимост получава оценка 80+ с препоръки за полиране
- [ ] Всички карти за пропуски са налични (една за всяко липсващо умение, без съкращения)
- [ ] Няма грешки или стек трасове в терминала на сървъра

---

**Предишна:** [04 - Orchestration Patterns](04-orchestration-patterns.md) · **Следваща:** [06 - Deploy to Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Отказ от отговорност**:
Този документ е преведен с помощта на AI преводачески услуга [Co-op Translator](https://github.com/Azure/co-op-translator). Въпреки че се стремим към точност, моля имайте предвид, че автоматизираните преводи могат да съдържат грешки или неточности. Оригиналният документ на неговия роден език трябва да се счита за авторитетен източник. За критична информация се препоръчва професионален човешки превод. Ние не носим отговорност за каквито и да е недоразумения или неправилни тълкувания, произтичащи от използването на този превод.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->