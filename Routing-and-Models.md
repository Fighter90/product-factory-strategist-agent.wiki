# Routing-and-Models — маршрутизация и модели
> 🇬🇧 English: [[Routing-and-Models-EN]]


> Источник: `config/models.json`, AGENTS.md (раздел 4), docs/ARCHITECTURE.md. Принцип: «модель под задачу» —
> дешёвые на шаблонные операции, сильные на синтез. Код и инструкции агента читают только `config/models.json`.

## Сценарии маршрутизации (pfs route)

Перед началом работы `pfs route ["запрос"]` классифицирует запрос по **6 сценариям**:

`retention` (удержание) · `go_to_market` (вывод на рынок) · `messaging` (коммуникация) ·
`monetization` (монетизация) · `growth` (рост) · `keep_or_kill` (закрыть/оставить)

Результат: сценарий → список обязательных карт по шагам → план моделей. Ворота: уверенность **≥ medium**,
иначе — уточняющий вопрос руководителю (`--override <сценарий>` исправляет вручную; субагент `router`
классифицирует дёшево, когда уверенность low).

## Профили моделей (profiles)

| Профиль | Для какой среды | fast | balanced | deep | frontier |
|---|---|---|---|---|---|
| `claude` (активный) | Claude Code / Agent SDK | claude-haiku-5-5 | claude-sonnet-5-5 | claude-opus-5-5 | claude-fable-5-1 |
| `cursor-mixed` | Cursor / Windsurf / Copilot (несколько провайдеров — заполните под свой тариф) | haiku | sonnet | opus | opus |
| `ru-local` | российский контур (GigaCode/Кодик): впишите модели своего провайдера, цены — в `pricing.json` | GigaChat-2-Lite | GigaChat-2-Pro | GigaChat-2-Max | GigaChat-2-Max |

```bash
pfs models            # таблица: какая модель на какую задачу
pfs models use ru-local   # переключить профиль
pfs models sync       # прописать модели в frontmatter субагентов Claude Code
```

## Матрица «задача → уровень» (tasks)

| Уровень | Задачи | Почему |
|---|---|---|
| **fast** | `route`, `extract`, `classify_claim`, `judge`*, `synthetic_respondent` | шаблонный выбор из вариантов, массовые выписки, классификация, оценка по рубрике |
| **balanced** | `desk_research`, `data_analysis`, `ux_analysis`, `interview_analysis`, `comms_copy`, `validation_plan`, `revisit` | много инструментальных вызовов; расчёты делает скрипт, модель — план и интерпретация |
| **deep** | `intake`, `situation`, `options`, `red_team`, `strategy` | ядро ценности: понять размытый запрос, синтез картины, содержательно разные варианты, атака |
| **frontier** | `final_review` (опционально, флаг `--critical`) | только для решений с высокой ценой ошибки |

\* `judge` при спорной оценке эскалируется на balanced.

## Правила эскалации (escalation_rules)

1. `pfs check` после шага даёт ошибки **дважды подряд** → повторить шаг моделью уровнем выше и записать:
   `pfs models escalate <задача> --reason "…"`.
2. Оценщик (`judge`) ставит пограничный балл (в пределах ±1 от порога) → перепроверка на balanced.
3. Источник длиннее **150 тыс. токенов** → сначала `extract` на fast, затем синтез на deep **по выпискам**,
   а не по всему тексту.
4. **Экономный режим** (просьба руководителя): `pfs route --economy` понижает deep→balanced для
   situation/options — **кроме** `red_team` (атаку дешевле делать хорошо сразу).

## Субагенты и модели

Модели прописаны в frontmatter `.claude/agents/*.md` и синхронизируются с профилем командой
`pfs models sync`: `router`/`evidence-auditor`/`synthetic-respondent` — fast (haiku); `researcher`/
`data-analyst`/`ux-analyst`/`comms-strategist` — balanced (sonnet); `red-team` — deep (opus).
Подробнее — [[Subagents]].

## Стоимость (cost)

```bash
pfs cost [--transcript session.jsonl] [--window]   # токены из транскриптов Claude Code × pricing.json
pfs log "Ручная правка" --usd 0.8 --human-minutes 15  # ручные записи для других сред
```

Дедуп по `message.id` (включая субагентов) — повторный подсчёт не задваивает сумму; хук Stop делает это
автоматически в конце сессии.

См. также: [[Architecture]] · [[Subagents]] · [[Hooks]]
