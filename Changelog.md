> Источник: https://github.com/Fighter90/product-factory-strategist/blob/main/CHANGELOG.md

# Changelog

Формат — Keep a Changelog; версионирование — SemVer.

## 1.0.1 — 2026-11-05 (вечер)

### Added
- Workflow v2: шаг discovery (персоны/JTBD), библиотека вопросных блоков (`pfs questions`, `config/question_blocks.json`),
  обязательные карты шага (`pfs step` печатает `kb.cards_for`).
- 27 скилов product-skills + интеграции sdd/deck/deep-research/premortem/board-of-directors/hallmark — всего 45; docs/SKILLS.md.
- Личная библиотека скиллов (~59: дизайн, маркетинг, наука, документы/медиа, режимы мышления, мета)
  + hallmark, board-of-directors, premortem, REA — всего 106 навыков.
- База знаний 72 карты: Double Diamond, Lean Canvas, обзор фреймворков (RICE/ICE/WSJF, HADI, AARRR/HEART/Кано),
  Feynman deep-research skill.
- Домен strategyproduct.ru (cname + site/CNAME), GitHub Release v1.0.0 с whl/sdist assets.
- README RU/EN v2 (mermaid-архитектура, модель данных, research framework), лендинг site/ RU/EN (параллакс,
  i18n-переключатель), Lovable-проект документации.
- kids-guard: второй сквозной прогон (5 вариантов A–E, red team, D001, six-pager, аудит 20/22).
- `pfs next`, `pfs source refresh`, `pfs data funnel/stats`, `pfs interview`, `pfs media`, `pfs ux scaffold`,
  `pfs export --deck` + 8 новых MCP-инструментов.
- retry с бэкоффом в fetch_url.

## 1.0.0 — 2026-11-05

### Added
- **База знаний из 7 учебных курсов** — 69 методических карт (`knowledge/methods/`): стратегии роста, юнит-экономика
  и traction-модели, продуктовый менеджмент, UX и клиентские метрики, анализ данных (A/B, SQL, дашборды,
  прогнозирование, ML), платформенные решения, Gen AI в продуктах; только методики и алгоритмы, без брендов.
- **Six-pager отчёт** `pfs export --six-pager` — FAQ-1…FAQ-6 (состояние, персоны, инициативы, тактики, план,
  метрики) + таблица Excel-приложений; собирается из документов 02/03/04/06.
- **Excel-приложения на формулах** `pfs calc [all|unit-econ|growth|cohort|market]` — юнит-экономика
  (CM/LTV/CAC/пейбек + чувствительность), модель роста 12 мес, когортное удержание, PAM→TAM→SAM→SOM + PESTEL;
  лист «Ввод» + формулы, параметры в `calcs.json`, расчёты идут фоном (субагент data-analyst).
- **XLSX-писатель на stdlib** (`tools/pfs/xlsx.py`) — формулы, процентный формат, стили, кэш значений; ноль зависимостей.
- **Markdown → DOCX конвертер** `pfs docx` и docx-версии документации: HELP и README на русском и английском (`docs/docx/`).
- **Сайт документации** `site/index.html` (RU/EN, переключатель языка, раздел «Справка») + GitHub Pages workflow.
- **Linear-интеграция**: MCP-сервер `mcp-server-linear` из `.env` (ключ не коммитится); рабочая программа — задачи PRO-5…PRO-16.
- **GitLab CI** `.gitlab-ci.yml` (unittest + doctor) и GitHub Pages workflow.
- **Пакет**: `pyproject.toml`, entry point `pfs`, Python ≥ 3.9, ноль runtime-зависимостей.
- Тесты six-pager, Excel-писателя и docx-конвертера (21 тест).

### Base (до 1.0)
- 10-шаговый процесс с человеком в контуре (intake/choice/decision); реестр утверждений C###/S### с силой A–D;
  автопроверка `pfs check --strict`; влияние изменений `impact`; замещение/отзыв `supersede/retract/rebase`;
  решения и мониторинг `decision due`; маршрутизация моделей `config/models.json`; 12 навыков, 8 субагентов, 4 хука;
  MCP-сервер pfs (10 инструментов); демо-проект `demo-antispam` (19 источников, 42 активных утверждения, $18,79).


## 2026-11-07 · six-pager формата референса + генератор

- Six-pager CVStart (RU/EN, MD/PDF/DOCX) переведён на **формат референса стратегии роста**:
  подпункты 1.1/1.2 (обзор рынка, таблица конкурентов с рисками), 2.1/2.2 (персоны, барьеры по этапам),
  инициативы-драйверы «Первый/Второй драйвер», матрица тактик «Инициатива|Фокус|Потребности|Решения»,
  план с распределением вклада в %, KPI в двух плоскостях бизнес/продукт, сноски-источники; без скриншотов.
- Генератор `pfs export --six-pager` строит этот формат из живых данных проекта: авто-сноски из
  sources.jsonl, юнит-экономика из calcs.json, блок решения из decisions.jsonl.
- Спецификация детализации: knowledge/templates/SIX_PAGER_PROMPT.md (в репозитории).
- Мобильная полировка лендинга strategyproduct.ru; исправлен JS-баг счётчиков (rAF вне IIFE);
  тесты 103 OK; check --strict 100/100.
