# Стратег Фабрики продуктов — Wiki

## 🎬 Demo videos (RU 4:22 · EN 4:16)

Demo project 'Connection for loved ones' (customer brief): full 12-step run — 26 claims, red team 20 hits, decision D001.

| RU (4:22) | EN (4:16) |
|---|---|
| [![RU](https://github.com/Fighter90/product-factory-strategist-agent/raw/main/assets/video-ru-poster.png)](https://github.com/Fighter90/product-factory-strategist-agent/raw/main/video/svyaz-overview-RU.mp4) | [![EN](https://github.com/Fighter90/product-factory-strategist-agent/raw/main/assets/video-en-poster.png)](https://github.com/Fighter90/product-factory-strategist-agent/raw/main/video/svyaz-overview-EN.mp4) |

Details: [Demo-Videos](Demo-Videos) · Screenshots and architecture: [Architecture](Architecture)


> 🇬🇧 English: [[Home-EN]]


ИИ-агент для руководителя цифрового продукта: от размытого запроса («почему падает удержание», «кому продавать
новый сервис», «что сказать аудитории») — к **проверяемой** картине ситуации, содержательно разным вариантам
и согласованным продуктовой и коммуникационной стратегиям. После решения агент хранит его основания, следит
за обязательствами и пересматривает выводы при новых данных.

Цепочка доказательности: **S###** (источники) → **C###** (утверждения с типом и силой A–D) → **D###** (решения
с обязательствами и пересмотром). Без источника факт записать нельзя — это гарантирует код, а не уговоры.

- Репозиторий: https://github.com/Fighter90/product-factory-strategist
- Сайт документации: https://strategyproduct.ru · Интерактивный разбор демо: strategyproduct.ru/demo.html
- Модель в цифрах: **12 шагов** процесса · **111 карт (RU + 111 EN-зеркал)** базы знаний · **102 навыка** · **10 субагентов** · **5 хуков** · **18 MCP-инструментов** · **949 тестов** · CLI на чистом Python (ноль зависимостей)

---

## Карта вики

### Начало работы
- [[Quick-Setup]] — установка за 5 минут: clone → doctor → тесты → первая задача
- [[FAQ]] — частые вопросы и troubleshooting
- [[Roadmap]] — планы развития: EN-зеркала знаний, интеграции

### Как устроен агент
- [[Architecture]] — слои, 12 шагов, гарантии в коде
- [[Routing-and-Models]] — маршрутизация задач, профили моделей, эскалация
- [[Knowledge-Base]] — 111 карт (RU + 111 EN-зеркал), BM25-поиск, полный EN-индекс
- [[Skills]] — 102 навыка: структура, вызов, группы

### Компоненты
- [[Subagents]] — 10 субагентов: роли и модели
- [[Hooks]] — SessionStart / PreToolUse / PostToolUse / Stop
- [[MCP-Server]] — 18 инструментов pfs-strategist + Linear/Lovable/Rea

### Справочник
- [[CLI-Reference]] — полный каталог команд

### Процесс и результаты
- [[Validation-Plans]] — план проверки: метрика, база, срок, контрметрики, критерии
- [[Decisions-and-Monitoring]] — D###, обязательства, `pfs decision due`, пересмотр
- [[Demo-Connection-Loved-Ones]] — текущее демо: бриф заказчика «Связь для близких» — 12/12 шагов, 26 утверждений, red team 20, D001
- [[Demo-CVStart]] — прежнее демо (архив): сквозной прогон CVStart (six-pager RU/EN, 100/100)

### Прозрачность и документы
- [[Help-RU]] / [[Help-EN]] — полные руководства пользователя
- [[Compliance]] — безопасность, данные, анти-инъекции
- [[Verification]] — как проверялась сборка
- [[Changelog]] — история версий
- [[Submission]] — материалы релиза v1.0.0
- [[Lovable]] — web-дека и лендинг на Lovable
- [[Demos]] — демо-проекты: где что лежит

---

## Быстрый старт

```bash
git clone https://github.com/Fighter90/product-factory-strategist.git
cd product-factory-strategist
python3 -m tools.pfs doctor                     # окружение
python3 -m unittest discover -s tests           # 949 тестов
# откройте папку в Claude Code / Cursor / OpenCode и напишите задачу:
# «Платная защита от спама теряет подписчиков. Что делать и что говорить абонентам?»
```

Агент сам создаст проект и ведёт процесс: прогресс виден строкой `Шаг N/12 · …`. Вы решаете в трёх точках:
**бриф** (шаг 0), **выбор варианта** (шаг 6), **утверждение решения** (шаг 10). После перерыва откройте новый
чат — хук SessionStart сам подаст состояние. Подробности — [[Quick-Setup]].
