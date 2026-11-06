# Compliance — соответствие заданию
> 🇬🇧 English: [[Compliance-EN]]


> Синхронизировано с [docs/COMPLIANCE.md](https://github.com/Fighter90/product-factory-strategist/blob/main/docs/COMPLIANCE.md).
> Дата проверки: 06.11.2026. **Правило:** каждая строка — проверяемое доказательство (файл или команда),
> а не декларация. Счётчики репозитория сверены командами из раздела «Как проверить».

## Точные счётчики репозитория (сверено 06.11.2026)

| Счётчик | Значение | Проверка |
|---|---|---|
| Тесты | **103** (`OK`) | `python3 -m unittest discover -s tests` |
| Карты знаний | **88 RU** (`knowledge/methods/`) + **16 EN-зеркал** (`knowledge/methods_en/`) + `knowledge/INDEX_EN.md` | `ls knowledge/methods \| wc -l` → 88; `ls knowledge/methods_en \| wc -l` → 16 |
| Навыки | **120** | `ls .claude/skills \| wc -l` → 120 |
| Субагенты | **8** | `ls .claude/agents \| wc -l` → 8 |
| Хуки | **5** (`session_start`, `pre_web`, `post_tool`, `stop`, `_common`) | `ls .claude/hooks \| wc -l` → 5 |
| MCP-инструменты | **18** | `tools/pfs/mcp_server.py` |
| Внешние зависимости | **0** (Python stdlib) | `pyproject.toml`; `pip` не нужен |

Сводка: **12 шагов · 88 карт RU + 16 EN-зеркал · 120 навыков · 8 субагентов · 5 хуков · 18 MCP ·
103 теста · 0 зависимостей.**

---

## 1. Обязательный минимум задания

| Требование | Статус | Доказательство (файл/команда) |
|---|---|---|
| Поставить задачу, ≤3 вопроса | ✓ | `.claude/skills/intake/`, `pfs ask`/`pfs answer`; демо: `projects/демо/outputs/00_brief.md` |
| Собрать материалы, источник у каждого сведения | ✓ | `tools/pfs/sources.py` + `tools/pfs/extract.py`: URL/PDF/DOCX/XLSX/CSV/медиа, дедуп по URL/SHA-256, SSRF-защита; демо: 10 источников S001–S011 (`pfs source list`) |
| Провести исследование (план от вопросов, меняющих решение) | ✓ | `projects/демо/outputs/01_research_plan.md`; реестр `projects/демо/claims.jsonl` — 20 утверждений C001–C020 с типами (fact/hypothesis/forecast/assumption/inference) и силой A–D (`tools/pfs/claims.py`) |
| ≥3 содержательно разных варианта, вкл. «оставить как есть» и «закрыть» | ✓ | `projects/демо/outputs/03_options.md` — варианты A–E; `config/quality_gate.json` → `min_options: 3`, `status_quo_keywords`, `exit_keywords` |
| Возражения по каждому варианту | ✓ | субагент `.claude/agents/red-team.md`; демо: 20 ударов (15 возражений + 5 скрытых допущений), встроены порогами в `06_validation_plan.md` |
| Факты ≠ гипотезы (и ≠ синтетика) | ✓ | `tools/pfs/claims.py` — факт без источника не записывается, синтетика фактами не считается; тест: `python3 -m unittest tests.test_claims` |
| Продуктовая стратегия | ✓ | `projects/демо/outputs/04_product_strategy.md`; обязательные разделы в `config/quality_gate.json` |
| Коммуникационная стратегия | ✓ | `projects/демо/outputs/05_comms_strategy.md`; таблица «обещание → подтверждение» (`promise_table_section` в quality_gate.json) |
| План проверки | ✓ | `projects/демо/outputs/06_validation_plan.md` — 5 обязательных разделов, проверяются `pfs check` |
| Workflow с паузами человека | ✓ | 12 шагов в `tools/pfs/core.py` + AGENTS.md (таблица шагов с воротами); паузы на шагах 0/6/10 |
| Порядок в знаниях (инструкции ≠ знания ≠ материалы ≠ состояние) | ✓ | `AGENTS.md`, `knowledge/`, `projects/<slug>/`, `state.json` — раздельно; `docs/ARCHITECTURE.md` §3 |
| Продолжение после перерыва | ✓ | `.claude/hooks/session_start.py` подаёт `pfs status` при новом чате; состояние в `projects/демо/state.json` |
| Прозрачность | ✓ | `projects/демо/log.jsonl` (что сделано), `claims.jsonl` (на чём основано), `decisions.jsonl`, `pfs impact C###`, `pfs cost` |

Каждая строка — не «возможность есть», а «вот файл, где это реализовано, и вот команда/артефакт, который
это показывает». Для демо-пунктов доказательство — файлы `projects/демо/`, воспроизводимые командами
из [[Verification]].

---

## 2. Дополнительный уровень

| Возможность | Реализация | Доказательство |
|---|---|---|
| Интервью и модельные респонденты | `tools/pfs/participate.py` (`guide`, `save`), skill `interviews`, субагент `synthetic-respondent`; `--origin synthetic` → только hypothesis | демо: 2 ИИ-персоны — `projects/демо/interviews/synthetic/` (Sarah, Markus) → S009–S010 |
| Медиа-источники (изображения/аудио/видео) | `pfs media add` — описание «только видимое/слышимое» становится источником | `tools/pfs/participate.py` (`media`); тест: `python3 -m unittest tests.test_participate` |
| UX-анализ | skill `ux-review`, `pfs ux scaffold` — каркас 10 эвристик | демо: скриншоты RU/EN — `projects/демо/outputs/img/` |
| Анализ данных | `pfs data profile/cohort/funnel/stats`, `--save` для воспроизводимости | демо: `projects/демо/analysis/gen_synthetic.py` → `synthetic_funnel.csv` (источник S008) |
| Поддержка решений | `pfs decision add/due/done/status/rebase`: основания C###, ответственный, метрика «X→Y @дата», обязательства | демо: D001 — `projects/демо/decisions.jsonl` (1 запись), `pfs decision due` |
| Пересмотр при новых данных | `pfs claim supersede/retract/rebase` + `pfs impact` (источник → утверждение → вывод → строка → решение); `check` ловит ссылки на отозванное | `python3 -m tools.pfs --project демо impact C016` |
| Маршрутизация сценариев и моделей | `pfs route` (сценарий → карты → план моделей), `config/models.json` (fast/balanced/deep, эскалация, `--economy`) | `python3 -m tools.pfs route "запрос"` |
| Навыки / хуки / субагенты | `.claude/skills/` (120), `.claude/hooks/` (5), `.claude/agents/` (8) | `ls`-команды из шапки страницы |
| MCP + CLI | CLI `python3 -m tools.pfs` (25+ подкоманд); MCP `tools/pfs/mcp_server.py` — 18 инструментов (stdio JSON-RPC) | `python3 -m tools.pfs --help`; `.mcp.json` → pfs-strategist |
| База знаний с поиском | 88 карт RU + 16 EN-зеркал + `INDEX_EN.md`; BM25 с русским стеммингом (`pfs kb search`), связи `related` проверяет `pfs kb index` | `python3 -m tools.pfs doctor` — число карт |
| Excel-приложения на формулах | `pfs calc all` → 4 книги (лист «Ввод» + формулы, пересчёт при открытии) | `projects/демо/outputs/attachments/` — 4 файла xlsx |
| Six-pager для комитета | `pfs export --six-pager` (FAQ-1…6) | демо: SIX_PAGER_RU и SIX_PAGER_EN, каждый в трёх форматах (MD/PDF/DOCX) |
| Отчёты и конвертация | `pfs export` (REPORT.md), `pfs export --deck`, `pfs docx` (Markdown → Word, без зависимостей) | `projects/демо/outputs/REPORT.md`, `docs/docx/` |
| Устойчивость к сбоям | атомарная запись (`tools/pfs/core.py`), идемпотентные команды, `--text-file` для JS-сайтов | `python3 -m unittest discover -s tests` → OK |
| Переносимость | состояние — файлы (JSON/JSONL/MD); AGENTS.md + CLAUDE.md + `.cursor/rules/` + `.mcp.json` | `git ls-files .cursor .claude .mcp.json` |

---

## 3. Демо: CVStart

Проект `projects/демо` — полный 12-шаговый прогон: **коммерческая версия + глобальный GTM для
[cvstart.org](https://cvstart.org/) ([github.com/Fighter90/career-ops-ui](https://github.com/Fighter90/career-ops-ui))** —
открытый (MIT) AI-конструктор резюме и поиска вакансий: скан ~129 джоб-бордов, AI-скоринг 0.0–5.0,
CV Studio, PDF/DOCX, cover letters, трекер, карта вакансий; 100% локально; 18 LLM-провайдеров BYOK;
19 языков; ~7 602 автотеста; монетизации нет.

- **Задание:** «Разработать коммерческую версию cvstart.org и стратегию вывода на рынок на весь мир»;
  ось — платящие подписчики и ARR; ограничения: MIT core, соло-разработчик, сохранить доверие
  локального режима.
- **Рынок** [S004–S007]: resume builders $1,2–2,4 млрд (диапазон — агрегаторы расходятся ×2);
  AI-сегмент CAGR 13,1%; онлайн-рекрутинг $37,97 млрд (2025); ATS у 98% F500; 7 конкурентов
  $8–40/мес с автопродлениями (Zety, resume.io, Novoresume, Kickresume, Enhancv, Teal, Rezi),
  языки EN+5.
- **Варианты A–E** (`03_options.md`), выбран **B — hosted freemium SaaS**: Free BYOK / Pro $12 /
  Unlimited $29; opt-in облако при локальном MIT-core; честный прайсинг без автопродлений; волны
  локалей EN → DE/ES/PT-BR → JA/ZH. Red team: 15 возражений + 5 скрытых допущений (20 ударов),
  интегрированы.
- **Экономика** [C016]: ARPU $29, CM $21,75, LTV ≈ $271,88, LTV/CAC ≈ 4,5, брейк-евен ≈ 69 платящих;
  синтетическая воронка [S008]: к нед. 12 — 53 платящих, MRR $1 537 (метод, не прогноз).
- **Проверка** (`06_validation_plan.md`): 90 дней, продолжить ≥ 40 платящих / изменить 20–40 /
  остановить < 20 при activation < 35%; контр-метрики: звёзды GitHub, GDPR-жалобы, NPS ≥ 30,
  инференс free ≤ $200/мес.
- **Решение D001** (`decisions.jsonl`): бета в 3 EN-гео к 2026-12-15; пересмотр 2027-02-10; основания
  C019/C013/C014/C016/C005/C006.
- **Счётчики прогона:** 12 шагов · 10 источников S001–S011 · 20 утверждений C001–C020 (12 фактов,
  4 гипотезы, 4 допущения) · 5 вариантов · 20 ударов red team · 4 книги Excel · `check --strict`
  100/100 · решение D001.
- **Синтетика помечена** `origin=synthetic` (S008–S010) — гипотезы и метод, не факты; инструмент
  не даёт записать на неё факт.
- **Артефакты:** `outputs/00…07_*.md`, `REPORT.md`, `SIX_PAGER_RU.md/.pdf/.docx` + `SIX_PAGER_EN.md/.pdf/.docx`
  (детальный текст комитета с выводами и расчётами — без скриншотов), `outputs/attachments/` (4 xlsx), `outputs/img/` (скриншоты
  RU/EN), `interviews/synthetic/` (2 ИИ-интервью), `analysis/` (gen_synthetic.py, synthetic_funnel.csv,
  md_to_pdf.py).

Полный разбор демо — [[Demo-CVStart]].

---

## 3а. Требования к работе

| Требование | Где реализовано | Доказательство |
|---|---|---|
| Среды | Claude Code (полно), Cursor (`.cursor/rules` + MCP), Codex/OpenCode/Copilot/Windsurf (AGENTS.md), Lovable как интеграция | таблица сред в `docs/HELP.md`; `ls .cursor/rules` → strategist.mdc |
| Запуск по инструкции | `git clone` → `python3 -m tools.pfs doctor` → `python3 -m unittest discover -s tests`; Python 3.9+ без `pip install` | живой прогон: doctor ok, unittest → 103 теста `OK` |
| Экономичность | `config/models.json`: fast/balanced/deep по задачам; `pfs route --economy`; длинные источники — выписка на fast; `pfs kb search` вместо чтения всей базы; фоновые субагенты | `python3 -m tools.pfs models` → таблица; escalation_rules в models.json |
| Удобство | `pfs status --brief`, `pfs next` («что решать сейчас»), `pfs ask/answer`, хуки-автоматика, HELP RU/EN + troubleshooting | `python3 -m tools.pfs next --help`; `docs/HELP.md`, `docs/HELP_EN.md` |
| Данные и безопасность | `allowed_sources` + блок домена до запроса (`.claude/hooks/pre_web.py`), SSRF-защита, отказ от `.ssh`/секретов/XML-бомб, детектор фраз-инструкций, `.env` вне git | `git check-ignore .env` → игнорируется; негативные тесты в [[Verification]] |

---

## 3б. Известные ограничения (не дефекты)

Из `docs/VERIFICATION.md` и `docs/SUBMISSION.md` — зафиксированы честно, влияют на интерпретацию
результатов, а не на работоспособность:

- Качество рассуждений зависит от модели среды; детерминированы только инструменты `pfs`.
- Часть сайтов блокирует автозагрузку — текст добавляется вручную через `--text-file`.
- Синтетические интервью дают гипотезы, а не доказательство спроса (правило закреплено в коде).
- Автоучёт стоимости — только по транскриптам Claude Code; в других средах — `pfs log --usd`.
- `numbers_need_tags` — эвристика с возможными ложными предупреждениями; ошибки — только по правилам.
- Роутер сценариев — по ключевым словам; при низкой уверенности — уточняющий вопрос.

---

## 5. Чего в матрице нет (честно)

| Пункт | Статус | Комментарий |
|---|---|---|
| Видео-демонстрация | не записано | сценарий готов: `docs/VIDEO_SCRIPT.md` (≤10 минут, по шагам с командами) — задача на команде проекта |
| Внешняя человеческая оценка демо CVStart | не проводилась | оценка шага 9 выполнена субагентом evidence-auditor по рубрике; внешняя — не заявляется как сделанная |
| Качество рассуждений LLM | не детерминировано | детерминированы только инструменты `pfs`; модели под задачи — `config/models.json` |
| Реальные затраты hosted-версии из демо | не существуют | экономика демо — модель на допущениях [C016], проверка спроектирована на 90 дней беты |

## 6. Карта «требование → страница вики»

| Если хотите проверить… | Страница |
|---|---|
| демо целиком, с числами и ошибками по пути | [[Demo-CVStart]] |
| какие команды запускать и что ждать в выводе | [[Verification]] |
| план проверки: 5 разделов, пороги, контрметрики | [[Validation-Plans]] |
| решения D###, обязательства, пересмотр | [[Decisions-and-Monitoring]] |
| чем агент отличается от чата | [[Comparison-with-chat]] |
| внутренности одного шага (options) | [[Workflow-Walkthrough]] |
| безопасность, домены, секреты | [[Security-and-Privacy]] |
| гейты качества (`config/quality_gate.json`) | [[Quality-Gates]] |

---

## 4. Как проверить

```bash
# 1. Тесты инструментов (103, без установки пакетов)
python3 -m unittest discover -s tests

# 2. Quality gate демо-проекта (100/100)
python3 -m tools.pfs --project демо check --strict

# 3. Состояние демо (12-й шаг — monitoring) и счётчики
python3 -m tools.pfs --project демо status

# 4. Счётчики репозитория
ls .claude/skills | wc -l          # 120
ls .claude/agents | wc -l          # 8
ls .claude/hooks | wc -l           # 5
ls knowledge/methods | wc -l       # 88
ls knowledge/methods_en | wc -l    # 16
```

Ожидаемый вывод каждой команды и что он означает — [[Verification]]. Методика независимой проверки
репозитория «свежим clone» — там же.

См. также: [[Verification]] · [[Demo-CVStart]] · [[Quality-Gates]] · [[Security-and-Privacy]]
