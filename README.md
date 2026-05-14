# Bright Agency — демо-репо для S5 Claude Agency Course

Это **выдуманный** репозиторий выдуманного диджитал-агентства с одним выдуманным клиентом — для демо routine'а в S5 курса.

## Что показывает routine

> Каждый понедельник в 09:00 Claude сам:
> 1. находит свежий отчёт по рекламной кампании клиента,
> 2. пишет недельное саммари в стиле бренда,
> 3. кладёт в Notion + пингует аккаунта в Telegram.
>
> Аккаунту остаётся 15 минут ревью вместо 2–3 часов в воскресенье вечером.

## Как воспроизвести у себя

1. Сделать форк репо.
2. Заменить `clients/salom-coffee/` на свою клиентскую папку (бриф + 2–3 прошлых саммари + последний CSV).
3. Открыть проект в Claude desktop app — Code tab.
4. Settings → Scheduled tasks → New routine → имя «weekly-client-summary», расписание Mon 09:00, prompt = содержимое `routines/weekly-client-summary.md`.
5. Подключить Notion MCP через Plugins (нужен ID родительской страницы клиента).
6. (опционально) Подключить Telegram MCP для нотификаций.

## Что внутри

- `CLAUDE.md` — карта проекта, которую читает Claude в начале сессии.
- `clients/salom-coffee/` — пример клиента (бриф + история отчётов и саммари).
- `templates/weekly-summary-template.md` — формат недельного саммари.
- `routines/weekly-client-summary.md` — инструкции для routine'а + setup-ноты.
