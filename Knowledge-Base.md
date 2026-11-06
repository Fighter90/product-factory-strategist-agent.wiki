# Knowledge-Base — база методических знаний
> 🇬🇧 English: [[Knowledge-Base-EN]]


> Источник: knowledge/README.md, knowledge/INDEX.md, knowledge/INDEX_EN.md. Поиск: `pfs kb search`.

## Что это

**Постоянные методические знания** агента: как проводить исследование, ставить цели, строить стратегию.
Не зависят от конкретного проекта и не меняются в ходе работы над задачей. Материалы проектов лежат отдельно
(`projects/<slug>/`), правила процесса — в `AGENTS.md`.

| Папка | Что внутри | Кто меняет |
|---|---|---|
| `knowledge/methods/` | методические карты — одна карта = один метод (RU-канон) | методолог, через PR |
| `knowledge/methods_en/` | EN-зеркала ключевых карт (PM approaches) | методолог |
| `knowledge/templates/` | шаблоны выходных документов (ситуация, варианты, стратегии, план проверки) | методолог |
| `knowledge/rubrics/` | критерии качества для агента и субагента-оценщика | методолог |
| `knowledge/INDEX.md` | навигация: какая карта нужна на каком шаге | `pfs kb index` |
| `knowledge/INDEX_EN.md` | английская навигация по всей базе | `pfs kb index` |

**Объём:** 88 карт (RU + 16 EN-зеркал) по категориям (RU-канон), 16 EN-зеркал PM-подходов. Категории:

- стратегия и рост · юнит-экономика и монетизация · продуктовый менеджмент
- UX и клиентские метрики · анализ данных и эксперименты · платформенные решения · Gen AI в продукте

Каждая карта — **только методика и алгоритм, без брендов**. Поле `sources` — происхождение материала;
домашние работы и персональные данные не включаются. Поверх категорий — фреймворковый слой:
**Double Diamond** (маппинг на 12 шагов), **Lean Canvas** (9 ячеек с C###), обзор фреймворков
(RICE/ICE/WSJF, HADI, AARRR/HEART/Кано, «фаза → инструмент»).

## Формат карты (Card format)

```markdown
---
id: M-<тема>                # латиница, kebab-case, например M-jtbd
title: Название метода
course: strategy | pm | product | ux | data | ai | skills | synthesis
sources: ["происхождение материала"]   # без названий компаний
stages: [intake, research, situation, options, strategy, validation, review, after-decision]
tags: [конкуренты, jtbd]
related: [M-competitors, M-market-sizing]
---
# Название
## Когда применять          # 1–3 предложения: какой вопрос закрывает
## Суть                     # ключевые понятия своими словами
## Процедура                # нумерованные шаги для агента
## Шаблон / чек-лист        # таблица полей
## Типичные ошибки          # как заметить
## Вопросы, которые могут изменить решение
## Связанные карты          # id связанных: M-jtbd, M-…
```

Правила: одна карта — 60–250 строк; язык — русский (англ. термины в скобках при первом упоминании);
формулы метрик — с единицами и периодом. Связи `related` проверяются `pfs kb index` на битые ссылки.

## EN-зеркала и INDEX_EN (English mirrors)

Канон — русский: карты ищутся и читаются как RU, так и EN. В `knowledge/methods_en/` лежат английские
резюме ключевых PM-подходов (16 карт): Continuous Discovery, PMF Survey (Sean Ellis), Lean Startup,
North Star Playbook, Crossing the Chasm, Dual-Track Agile, Wardley Mapping, Strategy by lifecycle,
Van Westendorp, Prioritization RICE/WSJF, Event Taxonomy, Retention Curves, GTM Launch, GenAI Evals,
GenAI Feature Patterns, Positioning by Dunford. `knowledge/INDEX_EN.md` — английская навигация:
сначала раздел «PM approaches (EN summaries available)», затем полный список карт с EN-заголовками.
Зеркала добавляются постепенно (`more EN mirrors are added progressively`).

## Поиск и навигация (Search)

```bash
pfs kb search "когортный анализ удержания"    # BM25 с русским стеммингом по разделам карт
pfs kb search "unit economics churn"          # поиск работает по RU и EN совместно
pfs kb show M-unit-economics                  # показать карту целиком
pfs kb index                                  # пересобрать INDEX.md, проверить связи
```

Принципы работы с контекстом: агент **не читает базу целиком** — `pfs route` сразу даёт список карт под
сценарий, `pfs step` печатает обязательные карты шага, поиск возвращает 1–3 релевантные карты.

## Обязательные карты шагов (Stage cards)

На каждом шаге процесса агент обязан прочитать карты, привязанные к шагу через `stages`:

| Шаг | Обязательные карты |
|---|---|
| intake | M-brief-hypotheses, M-customers, M-jtbd |
| sources | M-source-criticism, M-research-types |
| research | M-research-types, M-quant-methods, M-ab-testing, M-sql-for-pm |
| discovery | M-jtbd, M-audience-research, M-customers |
| situation | M-source-criticism, M-external-environment, M-competitors |
| options | M-goals-drivers-bets, M-risks, M-double-diamond, M-lean-canvas |
| choice | M-decision-daci |
| strategy | M-usp, M-product-communication, M-monetization, M-unit-economics |
| validation | M-ab-testing, M-success-metrics |
| review | M-six-pager, M-source-criticism |
| decision | M-decision-daci, M-model-validation |
| monitoring | M-loyalty-metrics |

## Пересмотр знаний проекта (Revision, не базы)

База знаний — постоянна; пересматриваются **утверждения проекта**: `pfs claim supersede` / `retract`
сохраняют историю, `pfs impact` показывает затронутые выводы, `pfs claim rebase` перенаправляет выводы
на замены оснований. Подробнее — [[Decisions-and-Monitoring]].

См. также: [[Architecture]] · [[Skills]] (правило: при конфликте карта приоритетнее процедуры навыка).
