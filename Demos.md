# Demos — демо-прогоны

> **Актуальные демо — прогоны версии 1.5.1 (7 декабря 2026):** [[Demo-Runs]] — «Удержание подписки домашних
> тренировок» (RU, `projects/удержание-подписки-домашних-тренировок/`) и [[Demo-Runs-EN]] — «Trial-to-paid decline
> in invoicing SaaS» (EN, `projects/trial-to-paid-decline-in-invoicing-saas/`). Six-pager:
> [RU](https://strategyproduct.ru/assets/docs/fitness/SIX_PAGER.pdf) · [EN](https://strategyproduct.ru/assets/docs/invoicing/SIX_PAGER.pdf);
> пошаговый разбор — https://strategyproduct.ru/demo.html. Ниже — прогоны ранних версий, сохранены для истории.

> В репозитории три проекта: текущее демо **«Связь для близких»**
> (`projects/связь-для-близких-и-собственных-устройств/`), архивный прогон **CVStart — коммерческая
> версия и глобальный GTM** (`projects/демо/`) и его вариант **«вывод на европейский рынок»**
> (`projects/вывод-проекта-на-европейский-рынок-cvstart-org/`). Материалы прежних демо (demo-antispam,
> kids-guard) удалены из репозитория; они остались в истории коммитов и в [[Changelog]].

## «Связь для близких» — бриф заказчика (версия 1.2, архив)

**Задание:** «Ваша команда отвечает за услуги вымышленного мобильного оператора. Одни клиенты помогают
близким со связью. Другие обслуживают несколько собственных номеров. Решите, кому помочь в первую
очередь, что именно изменить и почему оператору стоит вложить в это деньги». Ответ по брифу — одна
записка из пяти частей ([BRIEF_RESPONSE.md](https://github.com/Fighter90/product-factory-strategist-agent/blob/main/projects/связь-для-близких-и-собственных-устройств/outputs/BRIEF_RESPONSE.md)).

**Прогон в двух строках:** 12/12 шагов · 4 источника (2 ИИ-респондента помечены synthetic) ·
26 активных утверждений (10 факт · 8 допущение · 4 гипотеза · 4 вывода) · 5 вариантов A–E · red team
20 ударов (15 возражений + 5 скрытых допущений) · выбор B «Предупреждение до перебоя» ·
`check --strict` 0 ошибок · решение D001 accepted (пересмотр 2027-04-30).

**Полный разбор:** [[Demo-Connection-Loved-Ones]].

## CVStart — коммерческая версия и глобальный GTM cvstart.org (архив)

**Задание:** «Разработать коммерческую версию проекта cvstart.org (open-source AI-конструктор резюме
и поиск вакансий) и стратегию вывода на рынок на весь мир». Продукт: https://cvstart.org
([github.com/Fighter90/career-ops-ui](https://github.com/Fighter90/career-ops-ui), MIT).
Ось сравнения — платящие подписчики и ARR; ограничения: MIT-core остаётся бесплатным, соло-разработчик,
сохранить доверие локального режима.

**Полный разбор с цифрами:** [[Demo-CVStart]] · английская версия: [[Demo-CVStart-EN]].

### Прогон в двух строках

- 12 шагов · 10 источников (S001–S011, из них 3 синтетических) · 20 утверждений (C001–C020:
  12 фактов, 4 гипотезы, 4 допущения) · 5 вариантов A–E · 20 ударов red team (15 возражений +
  5 скрытых допущений) · обе стратегии · план проверки 90 дней · решение D001 ·
  `pfs check --strict` 100/100.
- Итог: выбор варианта B «hosted freemium SaaS» (Free BYOK / Pro $12 / Unlimited $29; opt-in облако
  при локальном MIT-core; честный прайсинг без автопродлений; волны локалей EN → DE/ES/PT-BR → JA/ZH);
  экономика модели: ARPU $29, CM $21,75, LTV ≈ $271,88, LTV/CAC ≈ 4,5, брейк-евен ≈ 69 платящих;
  пороги: продолжить ≥ 40 платящих / изменить 20–40 / остановить < 20 при activation < 35%.

## Что смотреть в `projects/демо`

| Где | Что там | Что искать |
|---|---|---|
| `outputs/REPORT.md` | полный отчёт со всеми реестрами | связка «число → тег [C###] → источник [S###] → файл источника»; приложения A–E |
| `outputs/SIX_PAGER_RU.md`, `SIX_PAGER_EN.md` (+ `.pdf`, `.docx`) | six-pager для комитета, FAQ-1…6 | два языка со скриншотами соответствующей локали |
| `outputs/00_brief.md` … `07_quality_review.md` | документы шагов | как выглядит выход каждого из 12 шагов |
| `outputs/03_options.md` | 5 вариантов A–E с возражениями red team и таблицей сравнения | возражения «без смягчения», скрытые допущения, митигации внутри варианта B |
| `outputs/06_validation_plan.md` | план проверки | 5 обязательных разделов, числовые пороги, контрметрики |
| `outputs/attachments/` | 4 книги Excel | лист «Ввод»: поменяйте ARPU/churn/CAC — формулы пересчитаются при открытии |
| `claims.jsonl` | реестр утверждений | типы fact/hypothesis/assumption, сила A–D, основания |
| `decisions.jsonl` | решение D001 | основания, метрика «0 → ≥40 к 2027-02-10», обязательство K1, триггеры пересмотра |
| `log.jsonl` | журнал действий | что и когда делал агент на каждом шаге |
| `state.json` | состояние | шаг monitoring, ответы руководителя на вопросы intake |
| `interviews/synthetic/` | 2 ИИ-интервью (Sarah, Markus) | пометка synthetic: гипотезы, не доказательство спроса |
| `analysis/` | генератор синтетической воронки | `gen_synthetic.py` → `synthetic_funnel.csv` (источник S008, seed=7, воспроизводим) |

## Ключевые документы — прямые ссылки на репозиторий

- Отчёт: [REPORT.md](https://github.com/Fighter90/product-factory-strategist/blob/main/projects/%D0%B4%D0%B5%D0%BC%D0%BE/outputs/REPORT.md)
- Six-pager RU / EN: [SIX_PAGER_RU.md](https://github.com/Fighter90/product-factory-strategist/blob/main/projects/%D0%B4%D0%B5%D0%BC%D0%BE/outputs/SIX_PAGER_RU.md) ·
  [SIX_PAGER_EN.md](https://github.com/Fighter90/product-factory-strategist/blob/main/projects/%D0%B4%D0%B5%D0%BC%D0%BE/outputs/SIX_PAGER_EN.md)
- Варианты: [03_options.md](https://github.com/Fighter90/product-factory-strategist/blob/main/projects/%D0%B4%D0%B5%D0%BC%D0%BE/outputs/03_options.md) ·
  План проверки: [06_validation_plan.md](https://github.com/Fighter90/product-factory-strategist/blob/main/projects/%D0%B4%D0%B5%D0%BC%D0%BE/outputs/06_validation_plan.md)

## Как повторить на своей задаче

```bash
python3 -m tools.pfs use демо                        # переключиться на демо и осмотреться
python3 -m tools.pfs status                          # где остановились (шаг monitoring)
python3 -m tools.pfs next                            # что решать сейчас
python3 -m tools.pfs new "Название" "Запрос дословно" # свой проект с нуля
```

Дальше — откройте папку репозитория в Claude Code (или другой среде с поддержкой AGENTS.md) и напишите
задачу: агент ведёт шаги сам и останавливается на intake, choice и decision. Сценарий под ваш запрос
подберёт `pfs route "запрос"`, модели под задачи — `pfs models`.

## Маршрут чтения демо под вашу роль

| Кто вы | Что открыть первым | Что искать |
|---|---|---|
| Жюри / оценщик | `REPORT.md` → six-pager RU → `pfs check --strict` | связка чисел с реестрами, паузы человека, оценка качества 100/100 |
| Продакт-менеджер | `03_options.md` → `06_validation_plan.md` → `decisions.jsonl` | как выглядят варианты с red team, пороги и решение с обязательствами |
| Инженер / интегратор | `log.jsonl` → `state.json` → `analysis/gen_synthetic.py` | машина состояний шагов, воспроизводимость данных, хуки |
| Скептик | [[Demo-CVStart]] → «Ошибки по пути», [[Comparison-with-chat]] | честные ограничения: синтетика помечена, диапазоны вместо удобных чисел, сдвиги реестров пойманы инструментами |

## Как показать демо за 10 минут (сценарий)

1. `python3 -m tools.pfs --project демо status` — 12 шагов пройдены, шаг monitoring (1 мин).
2. `open projects/демо/outputs/SIX_PAGER_RU.md` — шесть вопросов комитета с числами и тегами (3 мин).
3. `projects/демо/outputs/03_options.md` — варианты A–E с ударами red team по рекомендуемому (2 мин).
4. `projects/демо/outputs/06_validation_plan.md` — пороги продолжить/изменить/остановить (1 мин).
5. `python3 -m tools.pfs --project демо check --strict` — 100/100 (1 мин).
6. `pfs decision due` — живое обязательство K1 и дата пересмотра D001 (1 мин).
7. Вопросы — [[Demo-CVStart]], [[Compliance]], [[Comparison-with-chat]] (1 мин).

## Исторические прогоны (удалены из репозитория)

| Проект | Что было | Где смотреть |
|---|---|---|
| demo-antispam | защита от спама/мошеннических звонков; полный цикл с REPORT, six-pager и Excel; сравнение с ответом обычного чата: 87% против 0% проверяемых чисел ([docs/demo/comparison.md](https://github.com/Fighter90/product-factory-strategist/blob/main/docs/demo/comparison.md)) | история коммитов, [[Changelog]] |
| kids-guard | семейная подписка «родительский контроль»; 5 вариантов A–E, D001, `check` 100/100 | история коммитов, [[Changelog]] |

Методика сравнения агента с обычным чатом (и что она показала) — [[Comparison-with-chat]].

См. также: [[Demo-Connection-Loved-Ones]] · [[Demo-CVStart]] · [[Verification]] · [[Compliance]] · [[Submission]]
