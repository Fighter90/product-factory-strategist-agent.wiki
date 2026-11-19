# Demo-Connection-Loved-Ones — демо «Связь для близких» (бриф заказчика)

> Текущее демо-проект агента: полный 12-шаговый прогон на брифе заказчика (учебный рынок мобильного
> оператора). Прежнее демо CVStart — архив: [[Demo-CVStart]].
> Источник фактов: `projects/связь-для-близких-и-собственных-устройств/` — всё ниже снимок реестров
> (`state.json`, `claims.jsonl`, `decisions.jsonl`, `log.jsonl`) и outputs, не пересказ по памяти.

## Задание (бриф заказчика, дословно)

> «Ваша команда отвечает за услуги вымышленного мобильного оператора. Одни клиенты помогают близким со
> связью. Другие обслуживают несколько собственных номеров. Решите, кому помочь в первую очередь, что
> именно изменить и почему оператору стоит вложить в это деньги. Подготовьте план на ближайший год и
> задайте ориентир на конец третьего года работы».

Два решения руководителя по брифу: к концу Q1 — выделять ли людей и деньги на пилот; к концу Q2 —
расширять ли охват, менять ли предложение или продолжать наблюдение. Оси: валовая прибыль планового
года ≥285 млн руб. (база «без изменений» — 279 [C002]); ограничения из-за исчерпания 12% → 9% [C013].
По брифу ответ даётся **одной запиской из пяти частей** — расчёты рядом с решениями, все числа
с тегами источников: [BRIEF_RESPONSE.md](https://github.com/Fighter90/product-factory-strategist-agent/blob/main/projects/связь-для-близких-и-собственных-устройств/outputs/BRIEF_RESPONSE.md).

## Прогон в двух строках

- **12/12 шагов** — все статусы done; в середине прогона перерыв: новый чат → хук SessionStart подал
  `pfs status` → продолжение с того же места (показано в ролике).
- **4 источника** S001–S004: бриф заказчика [S001]; 2 ИИ-респондента — организатор и владелец роутера
  [S002–S003], помечены `origin=synthetic` (только гипотезы, чекер факт на них не пускает); макет
  кабинета [S004] (`pfs media add`, описание только видимого).
- **26 активных утверждений** C001–C027: 10 факт · 8 допущение · 4 гипотеза · 4 вывода. История
  реестра сохраняется (C018 замещена через `claim supersede`).
- **5 вариантов A–E**, включая «оставить как есть» и «закрыть услугу».
- **Red team: 20 ударов** — 15 возражений + 5 скрытых допущений, встроены порогами в вариант B
  [C021–C026].
- **`pfs check --strict`: 0 ошибок** (98/100; единственное предупреждение — ложное, текст брифа S001
  проверен вручную). Six-pager RU/EN — 0 ошибок линтера.
- **D001 accepted** — пересмотр 2027-04-30, 4 обязательства на трекинге (`pfs decision due`).
- **3 обязательные паузы человека**: подтверждение брифа (intake), выбор варианта B (choice),
  утверждение решения (decision).

**Решение D001:** запустить пилот «Предупреждение до перебоя» (вариант B) — предупреждение организатору
при низком остатке участника (~20% на 3 дня) и предстоящем платеже, гранулярные согласия. A/B-пилот на
600 семейных группах (6 недель набора + 14 дней наблюдения, ITT, рандомизация по семьям). Расширение
планового года — только при эффекте ≥−3 п.п.; владельцы нескольких номеров — вторая очередь Q3–Q4.
Основания: C013, C016, C017, C003, C015, C027.

## Видео (RU 4:22 · EN 4:16)

| RU (4:22) | EN (4:16) |
|---|---|
| [![RU](https://github.com/Fighter90/product-factory-strategist-agent/raw/main/assets/video-ru-poster.png)](https://github.com/Fighter90/product-factory-strategist-agent/raw/main/video/svyaz-overview-RU.mp4) | [![EN](https://github.com/Fighter90/product-factory-strategist-agent/raw/main/assets/video-en-poster.png)](https://github.com/Fighter90/product-factory-strategist-agent/raw/main/video/svyaz-overview-EN.mp4) |

Разбор роликов и скриншоты (`pfs status` 12/12, `pfs check --strict`, схема архитектуры) — [[Demo-Videos]].

## Пакет результатов

| Артефакт | Где |
|---|---|
| Записка из 5 частей (ответ по брифу) | [BRIEF_RESPONSE.md](https://github.com/Fighter90/product-factory-strategist-agent/blob/main/projects/связь-для-близких-и-собственных-устройств/outputs/BRIEF_RESPONSE.md) |
| Полный отчёт | [REPORT.md](https://github.com/Fighter90/product-factory-strategist-agent/blob/main/projects/связь-для-близких-и-собственных-устройств/outputs/REPORT.md) (MD/DOCX/PDF) |
| Six-pager для комитета | [SIX_PAGER](https://github.com/Fighter90/product-factory-strategist-agent/blob/main/projects/связь-для-близких-и-собственных-устройств/outputs/SIX_PAGER.md) · [SIX_PAGER_EN](https://github.com/Fighter90/product-factory-strategist-agent/blob/main/projects/связь-для-близких-и-собственных-устройств/outputs/SIX_PAGER_EN.md) (MD/DOCX) |
| Excel-модель | 4 книги на формулах — `outputs/attachments/` (юнит-экономика, модель роста, когорты, размер рынка) |
| Дека | `outputs/presentations/deck.html` (16:9) |
| Карта пакета за 60 секунд | [DEMO_README.md](https://github.com/Fighter90/product-factory-strategist-agent/blob/main/projects/связь-для-близких-и-собственных-устройств/DEMO_README.md) |
| Реестры | [claims.jsonl](https://github.com/Fighter90/product-factory-strategist-agent/blob/main/projects/связь-для-близких-и-собственных-устройств/claims.jsonl) · [decisions.jsonl](https://github.com/Fighter90/product-factory-strategist-agent/blob/main/projects/связь-для-близких-и-собственных-устройств/decisions.jsonl) |

Воспроизводимый расчёт экономики: `analysis/economics.py` → `economics_out.txt` — сценарии
+6,75/+4,5/+1,5/−1,5/−3,5 млн [C003, C021].

## Как посмотреть самому

```bash
git clone https://github.com/Fighter90/product-factory-strategist.git
cd product-factory-strategist
python3 -m tools.pfs use связь-для-близких-и-собственных-устройств
python3 -m tools.pfs status            # 12/12, D001 на трекинге
python3 -m tools.pfs check --strict    # 0 ошибок
python3 -m tools.pfs decision due      # обязательства и дата пересмотра
```

См. также: [[Demos]] · [[Demo-Videos]] · [[Demo-CVStart]] (архив) · [[Verification]] · [[Comparison-with-chat]]
