# Architecture — архитектура агента (Архитектура)

![Architecture: 12 steps + knowledge layers](https://github.com/Fighter90/product-factory-strategist-agent/raw/main/assets/architecture.png)

> 🇬🇧 English: [[Architecture-EN]]


> Источники: docs/ARCHITECTURE.md, AGENTS.md, README.md. Главная идея: всё, что должно быть надёжным
> и проверяемым, вынесено из «памяти модели» в **детерминированный код и файлы**.

## 1. Принцип (Principle)

LLM-среда (Claude Code / Cursor / OpenCode / Codex / Windsurf / Copilot) — «мозг» и исполнитель: она выбирает
следующее действие, ищет, читает, пишет. Репозиторий даёт ей:

| Компонент | Где | Роль |
|---|---|---|
| Правила и процесс | `AGENTS.md` | 12-шаговый процесс, правила доказательности, шпаргалка команд |
| Процедуры | `.claude/skills/` (102) | методики шагов и прикладные техники |
| Помощники | `.claude/agents/` (10) | роли с ограниченным доступом и своей моделью |
| Знания | `knowledge/` | 111 карт (RU) + 111 EN-зеркал — методы, шаблоны, рубрика качества |
| Инструменты с гарантиями | `tools/pfs` CLI/MCP | учёт источников, типы утверждений, проверки, состояние |
| События | `.claude/hooks/` (5) | автоматика начала/конца сессии, домены, журнал, стоимость |

```
                 ┌──────────────── LLM-среда (Claude Code / Cursor / OpenCode…) ────────────────┐
 Руководитель ⇄  │ AGENTS.md (правила, процесс) → skills (процедуры) → subagents (роли, модели) │
   продукта      └───────┬───────────────────────────┬──────────────────────────┬───────────────┘
                         │ CLI / MCP                 │ hooks (события)          │ WebSearch/WebFetch
                         ▼                           ▼                          ▼
            tools/pfs: state · sources · claims · check · impact · decisions · cost · kb ·
                       data · route · models · calc · export · docx
                         │
     ┌───────────────────┼──────────────────────────┬──────────────────────────┐
     ▼                   ▼                          ▼                          ▼
 knowledge/          config/                  projects/<slug>/               docs/
 (карты, шаблоны,    (models, pricing,        sources/ claims.jsonl state.json
  рубрика, INDEX)     quality_gate)           decisions.jsonl log.jsonl outputs/
```

## 2. Четыре слоя, которые нельзя перепутать (Layers)

1. **Инструкции** — `AGENTS.md`, `.claude/skills/`, `.claude/agents/` (меняет методолог через PR).
2. **Методические знания** — `knowledge/` (карты, шаблоны, рубрики; меняет методолог).
3. **Материалы проекта** — `projects/<slug>/` (sources/, analysis/, interviews/, outputs/).
4. **Состояние задачи** — `state.json`, `claims.jsonl`, `decisions.jsonl`, `log.jsonl`, `costs.json`.

Прежний ответ агента не становится фактом: он хранится как `inference` с основаниями (C###). При отзыве
основания `pfs check` помечает все места, где на него ссылаются.

## 3. 12 шагов процесса (Workflow)

Фазы двойного романа: Discover (0–3) → Define (4–6) → Develop (7–9) → Deliver (10–12).

```mermaid
flowchart TD
  Q["запрос руководителя"] --> R["route: сценарий · карты · модели"]
  R --> S0["0 intake: бриф"] --> S1["1 sources"] --> S2["2 research"] --> S3["3 discovery"] --> S4["4 situation"] --> S5["5 options + red team"] --> S6{{"6 choice: ЧЕЛОВЕК"}} --> S7["7 strategy"] --> S8["8 validation"] --> S9["9 review + six-pager"] --> S10{{"10 decision: ЧЕЛОВЕК"}} --> S11["11 monitoring"]
  S11 -->|"новые данные"| REF["impact → supersede → rebase"]
```

| # | Шаг | Что делает агент | Карты (обязательные) | Ворота |
|---|---|---|---|---|
| 0 | intake | ≤3 вопроса, бриф, допущения → `00_brief.md` | M-brief-hypotheses, M-customers, M-jtbd | **человек подтверждает** |
| 1 | sources | Сайты/PDF/DOCX/XLSX/CSV → S###, дедуп, защита | M-source-criticism, M-research-types | домены разрешены |
| 2 | research | План от вопросов, меняющих решение; расчёты; интервью | M-research-types, M-quant-methods, M-ab-testing, M-sql-for-pm | вопросы закрыты или пробел назван |
| 3 | discovery | Персоны, JTBD, альтернативы пользователя | M-jtbd, M-audience-research, M-customers | сегмент зафиксирован |
| 4 | situation | Известно / не знаем / противоречия → `02_situation.md` | M-source-criticism, M-external-environment, M-competitors | `pfs check` |
| 5 | options | ≥3 варианта + red team + фальсификаторы → `03_options.md` | M-goals-drivers-bets, M-risks, M-double-diamond, M-lean-canvas | check + red team |
| 6 | choice | Сравнение и рекомендация | M-decision-daci | **человек выбирает** |
| 7 | strategy | Продуктовая + коммуникационная → `04/05` | M-usp, M-product-communication, M-monetization, M-unit-economics | обещания ↔ продукт |
| 8 | validation | Метрика, база, срок, контрметрики → `06` | M-ab-testing, M-success-metrics | 5 разделов |
| 9 | review | `pfs check` + рубрика + six-pager с Excel | M-six-pager, M-source-criticism | рубрика ≥ 16/22 |
| 10 | decision | Основания, ответственные, обязательства | M-decision-daci, M-model-validation | **человек утверждает** |
| 11 | monitoring | Сроки, новые данные, пересмотр | M-loyalty-metrics | `pfs decision due` пуст |

На каждом шаге агент читает обязательные карты (`pfs step` печатает список) и проходит **вопросный блок**
(`pfs questions <шаг>`, 1–3 вопроса руководителю; пропуск — только через журнал).

## 4. Гарантии, зашитые в код (Guarantees in code)

Не «пожелания в промпте», а проверки в `tools/pfs`:

- **Факт без источника недопустим** — `claim add --kind fact` отклоняется без `--source S###`.
- **Синтетика ≠ доказательство** — факт не записывается на источнике с `origin=synthetic` или `origin=agent`.
- **Вывод только из утверждений** — `inference` требует `--from C###,…`; сила вывода не выше слабейшего входа.
- **Домены проекта** — `project.json → allowed_sources` проверяется **до** запроса (hook PreToolUse + CLI).
- **SSRF-защита и дедуп** — блокировка приватных адресов; повторный URL/SHA-256 не создаёт дубль.
- **Детектор фраз-инструкций** — «команды» в текстах источников помечаются и не исполняются (PostToolUse).
- **Секреты не читаются** — `.ssh`, ключи, `.env` отклоняются при регистрации источников.
- **Атомарная запись** — все файлы состояния: tmp + rename.
- **Идемпотентность** — повторная команда после сбоя не создаёт дублей (источник, утверждение, шаг, стоимость).
- **Quality gate** — `pfs check --strict`: числа без тегов C###, мёртвые ссылки, обязательные разделы, «синтетика как факт».

## 5. Контекст и память (Context & memory)

- **Не грузить всё в контекст:** BM25-поиск `pfs kb search` → 1–3 карты; объёмное чтение — субагенту
  `researcher`, его отчёт возвращается ID утверждений.
- **Длинные источники** лежат в `sources/S###.md`; в контекст попадают выписки (claims) и цитаты ≤15 слов.
- **Память между сеансами** = файлы; хук SessionStart подаёт `status` + `decision due`.
- **Устойчивость к сбоям:** сетевые ошибки — явная ошибка с подсказкой `--text-file`, не тихий пропуск.

## 6. Переносимость (Portability)

Всё состояние — обычные файлы (JSON/JSONL/Markdown) внутри репозитория. Проект переносится копированием папки
или `git clone` и продолжается в любой среде, читающей `AGENTS.md`. Модели меняются профилем:
`pfs models use <профиль>` → см. [[Routing-and-Models]].

См. также: [[Hooks]] · [[Subagents]] · [[MCP-Server]] · [[Knowledge-Base]]
