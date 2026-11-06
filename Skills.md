# Skills — 120 навыков
> 🇬🇧 English: [[Skills-EN]]


> Источник: `.claude/skills/` (120 папок), README.md, docs/SKILLS.md. Навыки не заменяют процесс и `pfs` —
> это библиотека техник, которые подключаются там, где нужны.

## Четыре группы (Groups)

```mermaid
flowchart TB
  SK["120 навыков"] --> B["Базовые 13 — шаги процесса"]
  SK --> P["Product-skills 27 — процедуры методов"]
  SK --> L["Личная библиотека ~60 — дизайн · маркетинг · наука · документы/медиа · режимы мышления · мета"]
  SK --> INT["Интеграции 6"]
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

### 3. Личная библиотека (~60)

- **Дизайн:** `design-ui`, `refero-design`, `frontend-design`, `make-interfaces-feel-better`,
  `emil-design-eng`, `web-design-guidelines`, `hallmark` (anti-slop гейты)
- **Маркетинг:** `ads`, `ad-creative`, `seo-audit`, `ai-seo`, `cro`, `pricing`, `offers`, `cold-email`,
  `emails`, `launch`, `content-strategy`, `competitors`, `analytics`, `programmatic-seo`,
  `directory-submissions`, `customer-research`, `marketing-psychology`, `prospecting`, `signup`,
  `onboarding`, `paywalls`, `popups`, `referrals`, `co-marketing`, `public-relations`, `revops`,
  `sales-enablement`, `lead-magnets`, `sms`, `social`, `video`, `image`, `event-prospecting`,
  `company-research` и др.
- **Наука:** `paper-lookup`, `research-lookup`, `literature-review`, `scientific-writing`,
  `scientific-critical-thinking`, `peer-review`, `statistical-analysis`, `statsmodels`, `scikit-learn`,
  `hypothesis-generation`, `pydeseq2`, `biopython`, `rdkit` и др.
- **Документы/медиа:** `pdf`, `docx`, `pptx`, `xlsx`, `markitdown`, `officecli`, `generate-image`, `video`,
  `infographics`, `scientific-slides`, `scientific-schematics`, `scientific-visualization`,
  `latex-posters`, `matplotlib`, `seaborn`
- **Режимы мышления:** `board-of-directors` (совет 5 перспектив + Red Team), `consciousness-council`,
  `balanced`, `what-if-oracle`, `premortem` (предразбор провала), `dhdna-profiler`
- **Мета:** `skill-creator`, `find-skills`, `shap`, `watch`, `transcribe`, `defuddle` и др.

### 4. Интеграции (6)

`hallmark` · `board-of-directors` · `premortem` · `rea` (reverse-engineering страниц и форматов) ·
`sdd` (дисциплина разработки самого агента) · `deck` (презентация из six-pager: officecli → PPTX,
HTML-fallback `pfs export --deck`, визуалы Higgsfield, web-версия Lovable)

## Как вызывать (Invocation)

1. **Автоматически** — среда читает `description` навыка и подключает его по формулировке задачи
   («сделай premortem», «оцени лендинг по веб-гайдлайнам»).
2. **Явно** — «используй skill `<имя>`: `<задача>`».
3. **В процессе агента** — по шагам: `pfs step` печатает обязательные карты, а навыки включаются на шагах
   (options → `options` + red-team + `board-of-directors` для дорогих решений; decision → `decision-support`
   + `premortem` — ПОСЛЕ черновика D### и ДО утверждения; research → `deep-research` / `rea` для JS-страниц).

## Правило приоритета

**При конфликте методология из `knowledge/` (карты) приоритетнее процедуры навыка** — расхождение
помечается в журнале. Полный реестр — `docs/SKILLS.md`; список шагов и карт — [[Knowledge-Base]].

## Связь с субагентами и знаниями

Навык даёт **технику**, карта знаний — **методологию**, субагент — **исполнение с ограниченным доступом
и своей моделью**. Пример: premortem (навык) на шаге decision использует шаблоны знаний и запускается
основным агентом или субагентом по профилю `pfs models`.

См. также: [[Subagents]] · [[Knowledge-Base]] · [[Routing-and-Models]]
