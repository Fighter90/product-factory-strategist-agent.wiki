# Submission — описание работы для жюри

> Структура документа повторяет [docs/SUBMISSION.md](https://github.com/Fighter90/product-factory-strategist/blob/main/docs/SUBMISSION.md).
> Конвертация в PDF: `pandoc docs/SUBMISSION.md -o submission.pdf` или «Печать → PDF» из GitHub.
> Скриншоты для PDF: `projects/демо/outputs/img/` (продукт RU/EN), six-pager PDF: `SIX_PAGER_RU.pdf` / `SIX_PAGER_EN.pdf`.

## 1. Что это и как запустить

Репозиторий-агент для руководителя цифрового продукта: превращает размытый запрос и разнородные
материалы в проверяемую картину ситуации, ≥3 содержательно разных варианта (вкл. «оставить как есть»
и «закрыть») и согласованные продуктовую и коммуникационную стратегии с планом проверки; после
решения — сопровождение (основания, обязательства, пересмотр).

Запуск: Python 3.9+ без пакетов → `python3 -m tools.pfs doctor` → открыть папку в Claude Code
и написать задачу. Подробно — README репозитория и [[Quick-Setup]].

## 2. Архитектура

См. [[Architecture]] и `docs/ARCHITECTURE.md`. Кратко:

- **Процесс:** route → intake ⏸ → sources → research → discovery → situation → options (+red team) →
  choice ⏸ → strategy → validation → review → decision ⏸ → monitoring. ⏸ — решает человек; остальное
  агент ведёт сам и отмечает шаги в `state.json`.
- **Инструменты:** CLI `pfs` (stdlib Python): состояние и продолжение, реестр источников (загрузка
  сайтов/PDF/DOCX/XLSX/CSV/медиа, дедупликация, детектор внедрённых инструкций, разрешённые домены,
  защита от SSRF), реестр утверждений с правилами, quality gate, анализ влияния, решения, стоимость,
  поиск по базе знаний, профиль данных и когорты, маршрутизация сценариев и моделей. Те же функции —
  по MCP (`.mcp.json`).
- **Контекст и знания:** инструкции (AGENTS.md, skills, agents) / методические знания (knowledge/ —
  88 карт RU + 16 EN-зеркал + INDEX_EN.md) / настройки (config/) / материалы проекта
  (projects/*/sources) / состояние (state.json, *.jsonl) / результаты (outputs/) — раздельно. Агент
  не грузит базу целиком: `pfs route` даёт список карт, `pfs kb search` — разделы карт (BM25).
- **Хуки (5):** SessionStart (контекст проекта при новом чате), PreToolUse/WebFetch (разрешённые
  домены), PostToolUse (журнал, детектор инструкций в веб-ответах, автопроверка документа),
  Stop (стоимость), `_common`.

## 3. Модели, сервисы и инструменты

| Компонент | Для чего | Где настроено |
|---|---|---|
| Claude Opus 5.5 (`deep`) | intake, картина ситуации, варианты, red team, стратегия | config/models.json |
| Claude Sonnet 5.5 (`balanced`) | desk research, анализ данных/UX/интервью, коммуникационные формулировки, план проверки, пересмотр | config/models.json |
| Claude Haiku 5.5 (`fast`) | классификация запроса, выписки, тип утверждений, оценка по рубрике, ИИ-респонденты | config/models.json |
| Claude Fable 5.1 (`frontier`, опционально) | финальная проверка решений с высокой ценой ошибки (`--critical`) | config/models.json |
| Профили `cursor-mixed`, `ru-local` | перенос в Cursor/российский контур (GigaChat и т.п.) | `pfs models use <профиль>` |
| Claude Code | среда исполнения: агентный цикл, WebSearch/WebFetch, skills, subagents, hooks, MCP | CLAUDE.md, .claude/ |
| WebSearch / WebFetch среды | поиск и чтение открытых источников | — |
| pfs CLI + MCP-сервер (Python stdlib) | гарантии проверяемости, состояние, стоимость | tools/pfs |
| pdftotext / pypdf (необязательно) | извлечение текста из PDF | — |
| unittest | 103 теста инструментов | tests/ |

Подробнее — [[Routing-and-Models]].

## 4. Ключевые промпты и инструкции

- Главные инструкции: `AGENTS.md` — 8 неизменных правил, таблица 12 шагов с воротами, модели,
  прозрачность.
- Навыки (120): `strategist` (точка входа), `intake`, `research`, `situation`, `options`, `strategy`,
  `validation-plan`, `interviews`, `ux-review`, `data-analysis`, `decision-support` и другие —
  `.claude/skills/`.
- Субагенты (8): `researcher`, `red-team`, `evidence-auditor`, `synthetic-respondent`, `data-analyst`,
  `ux-analyst`, `comms-strategist`, `router` — `.claude/agents/`.
- Рубрика качества: `knowledge/rubrics/strategy_quality.md`; шаблоны выходов: `knowledge/templates/`.
- Методическая база: 88 карт RU + 16 EN-зеркал в `knowledge/` — стратегия и рост · юнит-экономика и
  монетизация · продуктовый менеджмент · UX и клиентские метрики · анализ данных · платформенные
  решения · Gen AI + набор «PM approaches» (Continuous Discovery, PMF Survey, Lean Startup, North Star
  Playbook, Crossing the Chasm, Dual-Track Agile, Wardley Mapping, жизненный цикл продукта).
  Навигация — [[Knowledge-Base]], `knowledge/INDEX.md`.

## 5. Реализованные возможности дополнительного уровня

| Возможность | Как реализовано | Подтверждение в демо CVStart |
|---|---|---|
| Интервью и модельные респонденты | skill `interviews`, гайд-шаблон, субагент `synthetic-respondent`; `origin synthetic` → только гипотезы (правило в коде) | 2 ИИ-персоны (Sarah 32, EN-сегмент; Markus 35, Берлин) → S009–S010 → гипотезы C017/C018 |
| Изображения, аудио, видео | регистрация медиа как источника + описание только видимого | скриншоты CVStart (RU/EN) в `outputs/img/`; сайт и README → S001–S002 |
| Анализ UX | skill `ux-review`, каркас 10 эвристик, субагент `ux-analyst` | материал для разбора: скриншоты продукта RU/EN |
| Анализ данных | `pfs data profile/cohort/funnel/stats`, скрипты в analysis/ с командой воспроизведения | синтетическая воронка [S008]: `analysis/gen_synthetic.py` → `synthetic_funnel.csv` |
| Поддержка решений | `pfs decision add/due/done/status/rebase`: основания C###, ответственные, метрики, триггеры, обязательства | D001 + `pfs decision due` |
| Пересмотр при новых данных | `claim supersede/retract/rebase` + `pfs impact` + `check` ловит ссылки на отозванное | реестр `claims.jsonl` (20 утверждений C001–C020); механизм покрыт тестами |
| Маршрутизация | `pfs route` (сценарий, карты, вопросы), `config/models.json` (модель под задачу, эскалация, экономия, профили) | план моделей в демо |
| Навыки, хуки, субагенты | 120 навыков / 5 хуков / 8 субагентов | весь демо-прогон |
| MCP и CLI | CLI `pfs` (25+ команд) + MCP-сервер `pfs-strategist` (18 инструментов) | демо-прогон идёт через CLI+MCP |
| База знаний | 88 карт RU + 16 EN-зеркал, BM25-поиск, связи `related`, проверка битых ссылок | `pfs kb search` |
| Устойчивость к сбоям | атомарная запись, идемпотентные команды, явные ошибки сети, журнал | лимит API во время сборки: субагенты продолжены с места остановки |
| Переносимость | состояние в файлах; AGENTS.md + .cursor/rules + copilot-instructions + MCP | — |
| Сравнение с исходным способом | `docs/demo/compare.py` против ответа обычного чата | [[Comparison-with-chat]] |

## 6. Демо-проект: CVStart — 12 шагов, синтетика, помощь человека

**Задача:** «Разработать коммерческую версию cvstart.org и стратегию вывода на рынок на весь мир».
Продукт: [cvstart.org](https://cvstart.org/) ([github.com/Fighter90/career-ops-ui](https://github.com/Fighter90/career-ops-ui)) —
открытый (MIT) AI-конструктор резюме и поиска вакансий: скан ~129 джоб-бордов, AI-скоринг 0.0–5.0,
CV Studio, PDF/DOCX, cover letters, трекер, карта вакансий; 100% локально; 18 LLM-провайдеров BYOK;
19 языков; ~7 602 автотеста; монетизации нет. Ось сравнения — платящие подписчики и ARR; ограничения:
MIT-core остаётся бесплатным, соло-разработчик, сохранить доверие локального режима.
Результат: [REPORT.md](https://github.com/Fighter90/product-factory-strategist/blob/main/projects/%D0%B4%D0%B5%D0%BC%D0%BE/outputs/REPORT.md),
six-pager на двух языках — [SIX_PAGER_RU](https://github.com/Fighter90/product-factory-strategist/blob/main/projects/%D0%B4%D0%B5%D0%BC%D0%BE/outputs/SIX_PAGER_RU.md)
и [SIX_PAGER_EN](https://github.com/Fighter90/product-factory-strategist/blob/main/projects/%D0%B4%D0%B5%D0%BC%D0%BE/outputs/SIX_PAGER_EN.md),
каждый в трёх форматах (MD/PDF/DOCX — детальный текст комитета с выводами и расчётами), Excel-модель — 4 книги
в `outputs/attachments/`.

**Как шла работа (12 шагов, по журналу `log.jsonl`):** route → сценарий вывода на рынок → intake
(≤3 вопроса руководителю: коммерциализация + GTM · ось платящие/ARR · ограничения «MIT-core, соло,
локальный режим») → 10 источников (S001–S011): сайт и README продукта, рынок resume builders
($1,2–2,4 млрд — диапазон, агрегаторы расходятся ×2), AI-сегмент CAGR 13,1%, конкуренты (Zety,
resume.io, Novoresume, Kickresume, Enhancv, Teal, Rezi — $8–40/мес с автопродлениями, языки EN+5),
онлайн-рекрутинг $37,97 млрд (2025), ATS у 98% F500 → 20 утверждений с типами и силой A–D (12 фактов,
4 гипотезы, 4 допущения) → дискавери: 2 ИИ-персоны (Sarah 32, software engineer, EN-сегмент;
Markus 35, PM, Берлин) — origin=synthetic, только гипотезы → ситуация с честными пробелами
(внутренних метрик hosted-версии нет — её ещё не существует) → **5 вариантов A–E, включая «оставить
как есть» и «закрыть коммерческую ветку»** → red team субагент: 15 возражений + 5 скрытых допущений
(20 ударов), встроены порогами → выбор руководителя: **вариант B — hosted freemium SaaS**
(Free BYOK / Pro $12 / Unlimited $29; opt-in облако при локальном MIT-core; честный прайсинг без
автопродлений; волны локалей EN → DE/ES/PT-BR → JA/ZH) → обе стратегии с таблицей «обещание →
подтверждение» → план проверки 90 дней (продолжить ≥40 платящих / изменить 20–40 / остановить <20
при activation <35%; контр-метрики: звёзды GitHub, GDPR-жалобы, NPS ≥30, инференс free ≤$200/мес) →
**review: check --strict 100/100** → решение D001 (бета в 3 EN-гео к 2026-12-15; пересмотр 2027-02-10;
основания C019/C013/C014/C016/C005/C006) → monitoring открыт.

| Показатель | Значение |
|---|---|
| Источники / утверждения | 10 источников (S001–S011, из них 3 синтетических/модельных); 20 утверждений C001–C020 |
| Варианты и red team | 5 вариантов; 20 ударов red team (15 возражений + 5 скрытых допущений) |
| Excel | 4 книги на формулах; пересчёт при открытии |
| Качество | `check --strict` 100/100 |
| Помощь человека | 3 обязательные паузы: подтверждение брифа, выбор варианта B, утверждение решения D001 |
| Синтетика — честно | персоны (S009–S010) и воронка (S008) помечены origin=synthetic: гипотезы и метод, не доказательство спроса — чекер факты на них не пускает |

**Экономика hosted-версии** [C016]: ARPU $29 → контрибуция $21,75; LTV ≈ $271,88; LTV/CAC ≈ 4,5;
брейк-евен ≈ 69 платящих. Синтетическая воронка [S008] (метод, не прогноз): к нед. 12 — 53 платящих,
MRR $1 537; воспроизводится скриптом `analysis/gen_synthetic.py` → `analysis/synthetic_funnel.csv`.

Разбор демо по шагам — [[Demo-CVStart]]; сравнение с ответом обычного чата — [[Comparison-with-chat]].

## 7. Как проверить

```bash
python3 -m unittest discover -s tests            # 103 теста, OK
python3 -m tools.pfs doctor                      # окружение и база знаний
python3 -m tools.pfs --project демо check --strict   # 100/100
python3 -m tools.pfs --project демо status       # шаг monitoring
open projects/демо/outputs/REPORT.md             # отчёт с реестрами
```

Полная инструкция с ожидаемым выводом — [[Verification]].

## Ограничения

- Агент — это инструкции для LLM-среды: качество зависит от модели; детерминированы только
  инструменты (`pfs`).
- Веб-поиск — средствами среды; часть сайтов блокирует автоматическую загрузку (тогда
  `--text-file` + URL).
- Синтетические интервью не доказывают спрос; реальные интервью проводит человек, в репозиторий —
  без ПДн.
- Мультимодальность — средствами модели среды; инструменты хранят описание, а не распознают
  изображения/аудио сами.
- Стоимость автоматически считается только для Claude Code (по транскриптам); для других сред —
  `pfs log --usd`.
- Проверка `numbers_need_tags` — эвристика (регулярные выражения): возможны ложные предупреждения;
  ошибки — только по правилам.
- Роутер сценариев — по ключевым словам; при низкой уверенности нужен уточняющий вопрос или субагент
  `router`.
- Субагенты Claude Code, созданные в ходе сессии, подхватываются после её перезапуска.

См. также: [[Home]] · [[Architecture]] · [[Demo-CVStart]] · [[Compliance]] · [[Verification]]
