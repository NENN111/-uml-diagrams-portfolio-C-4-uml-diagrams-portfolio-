# UML-модель системы «Ветвь здоровья»

Репозиторий-витрина UML-диаграмм, извлечённых из практических работ по дисциплине «Анализ и концептуальное моделирование систем».

Предметная область — автоматизированная система онлайн-записи массажного салона «Ветвь здоровья». Модель последовательно раскрывает систему от требований и предметных сущностей до поведения, программных компонентов и физического развёртывания.

## Состав

| Практика | Диаграмма | Файл |
|---:|---|---|
| 2 | Варианты использования | [`practice-02-use-case.png`](diagrams/practice-02-use-case.png) |
| 3 | Классы анализа | [`practice-03-analysis-classes.png`](diagrams/practice-03-analysis-classes.png) |
| 4 | Классы проектирования | [`practice-04-design-classes.png`](diagrams/practice-04-design-classes.png) |
| 5–6 | Последовательность: создание записи клиентом | [`practice-05-sequence-booking.png`](diagrams/practice-05-sequence-booking.png) |
| 5–6 | Последовательность: работа массажиста | [`practice-06-sequence-massagist.png`](diagrams/practice-06-sequence-massagist.png) |
| 5–6 | Кооперация: работа массажиста | [`practice-06-communication-massagist.png`](diagrams/practice-06-communication-massagist.png) |
| 7 | Деятельность: обработка записи | [`practice-07-activity-booking.png`](diagrams/practice-07-activity-booking.png) |
| 8 | Состояния записи | [`practice-08-state-appointment.png`](diagrams/practice-08-state-appointment.png) |
| 9 | Компоненты | [`practice-09-components.png`](diagrams/practice-09-components.png) |
| 10 | Развёртывание | [`practice-10-deployment.png`](diagrams/practice-10-deployment.png) |

Практика №1 задаёт предметную область и функциональные требования, но отдельной UML-диаграммы не содержит.

## Галерея

### Требования

![Диаграмма вариантов использования](diagrams/practice-02-use-case.png)

### Статическая структура

![Диаграмма классов анализа](diagrams/practice-03-analysis-classes.png)

![Диаграмма классов проектирования](diagrams/practice-04-design-classes.png)

### Поведение и взаимодействия

![Диаграмма последовательности — создание записи](diagrams/practice-05-sequence-booking.png)

![Диаграмма последовательности — работа массажиста](diagrams/practice-06-sequence-massagist.png)

![Диаграмма кооперации — работа массажиста](diagrams/practice-06-communication-massagist.png)

![Диаграмма деятельности — обработка записи](diagrams/practice-07-activity-booking.png)

![Диаграмма состояний записи](diagrams/practice-08-state-appointment.png)

### Реализация

![Диаграмма компонентов](diagrams/practice-09-components.png)

![Диаграмма развёртывания](diagrams/practice-10-deployment.png)

## Анализ

Краткий разбор связности моделей, покрытия требований и замечаний к нотации находится в [`docs/analysis.md`](docs/analysis.md). Соответствие файлов исходным отчётам зафиксировано в [`docs/sources.md`](docs/sources.md).

## Примечание

Диаграммы сохранены в исходном растровом виде без перерисовки. Исходные DOCX не включены в репозиторий: они содержат титульные страницы и персональные данные, не нужные для демонстрации UML-артефактов.
