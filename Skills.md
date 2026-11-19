# Skills — 102 навыка
> 🇬🇧 English: [[Skills-EN]]


> Источник: `.claude/skills/` (102 папки), README.md, docs/SKILLS.md. Навыки не заменяют процесс и `pfs` —
> это библиотека техник, которые подключаются там, где нужны.

## Четыре группы (Groups)

```mermaid
flowchart TB
  SK["102 навыка"] --> B["Базовые 13 — шаги процесса"]
  SK --> P["Product-skills 27 — процедуры методов"]
  SK --> L["Личная библиотека 58 — дизайн · маркетинг · наука · документы/медиа · режимы мышления · мета"]
  SK --> INT["Интеграции 4"]
```

### 1. Базовые (13) — по шагам процесса

`intake` · `research` · `situation` · `options` · `strategy` · `validation-plan` · `decision-support` ·
`data-analysis` · `interviews` · `ux-review` · `six-pager` · `deep-research` · `strategist` (точка входа)

### 2. Product-skills (27) — операционализация методов базы знаний

`market-sizing` · `unit-economics` · `traction-modeling` · `solution-design` · `problem-design` ·
`mvp-pilot-launch` · `roadmap-okr` · `growth-drivers` · `growth-effects` · `growth-frameworks` ·
`business-models` · `competitor-analysis` · `product-bets` · `product-context-strategy` · `product-metrics` ·
`monetization-models` · `auction-monetization` · `cannibalization` · `risk-management` · `model-validation` ·
`trend-analysis` · `pestle-analysis` · `team-org-structure` · `scaling-communication` · `benchmarking` ·
`analytical-reports` · `product-navigator` (навигатор по системе)

Каждый навык = процедура «как сделать» к карте «как думать».

### 3. Личная библиотека (58)

- **Дизайн (7):** `claudable-landing`, `design-ui`, `emil-design-eng`, `frontend-design`,
  `make-interfaces-feel-better`, `refero-design`, `web-design-guidelines`
- **Маркетинг и рост (25):** `ad-creative`, `ads`, `ai-seo`, `analytics`, `churn-prevention`,
  `co-marketing`, `competitors`, `content-strategy`, `copywriting`, `cro`, `customer-research`,
  `emails`, `launch`, `marketing-psychology`, `offers`, `onboarding`, `paywalls`, `pricing`,
  `programmatic-seo`, `prospecting`, `revops`, `sales-enablement`, `seo-audit`, `signup`,
  `site-architecture`
- **Наука и данные (12):** `company-research`, `defuddle`, `exploratory-data-analysis`,
  `hypothesis-generation`, `literature-review`, `peer-review`, `research-lookup`,
  `scientific-critical-thinking`, `scientific-writing`, `statistical-analysis`, `transcribe`, `watch`
- **Документы/медиа (12):** `brief-response`, `docx`, `generate-image`, `infographics`, `markitdown`,
  `matplotlib`, `officecli`, `pdf`, `pptx`, `scientific-visualization`, `video`, `xlsx`
- **Мета (2):** `balanced` (честная многокритериальная дискуссия), `find-skills` (поиск и установка
  навыков под задачу)

### 4. Интеграции (4)

`ph-trends` (тренды Product Hunt → применение к продукту) · `premortem` (предразбор провала) ·
`sdd` (дисциплина разработки самого агента) · `deck` (презентация из six-pager: officecli → PPTX,
HTML-fallback `pfs export --deck`, визуалы Higgsfield, web-версия Lovable)

## Как вызывать (Invocation)

1. **Автоматически** — среда читает `description` навыка и подключает его по формулировке задачи
   («сделай premortem», «оцени лендинг по веб-гайдлайнам»).
2. **Явно** — «используй skill `<имя>`: `<задача>`».
3. **В процессе агента** — по шагам: `pfs step` печатает обязательные карты, а навыки включаются на шагах
   (options → `options` + red-team; decision → `decision-support` + `premortem` — ПОСЛЕ черновика D###
   и ДО утверждения; review → `six-pager` + `brief-response`; research → `deep-research`).

## Правило приоритета

**При конфликте методология из `knowledge/` (карты) приоритетнее процедуры навыка** — расхождение
помечается в журнале. Полный реестр — `docs/SKILLS.md`; список шагов и карт — [[Knowledge-Base]].

## Связь с субагентами и знаниями

Навык даёт **технику**, карта знаний — **методологию**, субагент — **исполнение с ограниченным доступом
и своей моделью**. Пример: premortem (навык) на шаге decision использует шаблоны знаний и запускается
основным агентом или субагентом по профилю `pfs models`.

См. также: [[Subagents]] · [[Knowledge-Base]] · [[Routing-and-Models]]
