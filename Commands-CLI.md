# Команды CLI — краткая шпаргалка

> Источник: README.md, раздел «CLI». Запуск: `python3 -m tools.pfs --help`.
> Полный справочник с примерами — [[CLI-Reference]].

| Команда | Назначение |
|---|---|
| `pfs new / list / use / status [--brief]` | проекты и состояние |
| `pfs route "<запрос>" [--override --economy --json]` | сценарий, карты, план моделей |
| `pfs questions <шаг\|блок>` | вопросные блоки для настраиваемости стратегии |
| `pfs next` | что решать сейчас: шаг, обязательства, пересмотры, вопросы |
| `pfs step <шаг> in_progress\|done` | отметка шага + обязательные карты знаний |
| `pfs ask / answer / question` | паузы с человеком |
| `pfs source add/list/show/refresh` | источники S###; refresh — дельта sha256 + impact |
| `pfs claim add/list/supersede/retract/rebase` | реестр C### |
| `pfs check [--strict --json] · impact C###` | качество и влияние изменений |
| `pfs decision add/list/due/done/status/rebase` | решения и мониторинг |
| `pfs data profile/cohort/funnel/stats` | анализ таблиц |
| `pfs calc [all\|unit-econ\|growth\|cohort\|market]` | Excel-приложения |
| `pfs export [--six-pager --deck --no-calcs]` | REPORT / SIX_PAGER / HTML-дека |
| `pfs docx <file.md>` | Markdown → Word |
| `pfs interview guide/save · media add · ux scaffold` | интервью, медиа, UX-каркас |
| `pfs kb search/show/index` | поиск по 80+ картам знаний |
| `pfs models [show/pick/use/sync/escalate]` | маршрутизация моделей |
| `pfs cost · log --usd · doctor` | стоимость и диагностика |
