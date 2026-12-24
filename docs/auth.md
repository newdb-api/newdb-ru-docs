---
title: "Авторизация: API и MCP NewDB"
description: "Как авторизоваться в API и MCP-сервере NewDB: один токен NewDB для обоих, отдельный ключ MCP или OAuth — где получить, как передать, основные и резервные адреса."
---

# Авторизация: API и MCP NewDB

Для API и для MCP-сервера достаточно одного **токена NewDB** — того же, что приходит по команде `/auth`:

| Подключение | Секрет | Как передать | Где получить |
| :--- | :--- | :--- | :--- |
| **API** (`/v2`) | токен NewDB (UUID) | заголовок `X-API-KEY` или параметр `token` | личный кабинет или команда `/auth` в боте |
| **MCP-сервер** | тот же токен NewDB | заголовок `Authorization: Bearer <токен>` | там же |
| **MCP, отдельный ключ** *(по желанию)* | ключ MCP `ndmcp_…` | заголовок `Authorization: Bearer ndmcp_…` | кабинет MCP [razumos.ru/mcp/cabinet](https://razumos.ru/mcp/cabinet) |
| **MCP в claude.ai / ChatGPT** | вход по e-mail (OAuth) | клиент делает сам | — |

Отдельный ключ MCP нужен, если вы не хотите отдавать AI-агенту токен API: его можно отозвать, не меняя токен, и выпустить несколько ключей для разных агентов. Баланс общий — запросы через MCP списываются с баланса того же аккаунта NewDB.

---

## Адреса: основные и резервные

Основные адреса — на домене newdb.ru. Если он в вашей сети недоступен, используйте резервные: секреты, баланс и данные те же.

| Что | Основной адрес | Резервный адрес |
| :--- | :--- | :--- |
| API | `https://api.newdb.ru/v2` | `https://api.razumos.ru/v2` |
| MCP-сервер | `https://mcp.razumos.ru/mcp` | `https://mcp.razumos.ru/mcp` |
| Проверка MCP | `https://mcp.razumos.ru/mcp/health` | `https://mcp.razumos.ru/health` |
| Личный кабинет | [newdb.ru/miniapp](https://newdb.ru/miniapp) | [api.razumos.ru/miniapp](https://api.razumos.ru/miniapp) |
| Документация | [newdb.ru/docs](https://newdb-api.github.io/newdb-ru-docs/) | [api.razumos.ru/docs](https://api.razumos.ru/docs/) |
| Кабинет MCP | [razumos.ru/mcp/cabinet](https://razumos.ru/mcp/cabinet) | — |
| Оферта | [newdb.ru/oferta](https://newdb.ru/oferta) | [razumos.ru/oferta](https://razumos.ru/oferta) |
| Бот | [t.me/newdb_support_bot](https://t.me/newdb_support_bot) | — |

---

## API: токен

**Получить.** Войдите по e-mail в личный кабинет ([основной](https://newdb.ru/miniapp), [резервный](https://api.razumos.ru/miniapp)) или отправьте `/auth` боту [@newdb_support_bot](https://t.me/newdb_support_bot) — токен придёт на почту. Тестовые запросы выдаются организациям и ИП после проверки реквизитов.

**Передать.** В заголовке `X-API-KEY` (рекомендуется) или параметром `token`:

```bash
curl -X POST 'https://api.newdb.ru/v2' \
  -H 'Content-Type: application/json' \
  -H 'X-API-KEY: <your_token>' \
  -d '{"params": {"method": "egrul", "inn": "7707083893", "country": "ru"}}'

curl --get 'https://api.razumos.ru/v2/balance' --data-urlencode 'token=<your_token>'
```

Запрос без токена или с неверным токеном получает `401`. Полные примеры — в разделе [Пример вызова API](api-example.md).

---

## MCP: токен NewDB или ключ `ndmcp_…`

**Токен NewDB.** Передайте тот же токен, что и в API, в заголовке каждого запроса к MCP-серверу — больше ничего делать не нужно:

```http
Authorization: Bearer <токен NewDB>
Content-Type: application/json
Accept: application/json, text/event-stream
```

**Отдельный ключ MCP (по желанию).** В кабинете [razumos.ru/mcp/cabinet](https://razumos.ru/mcp/cabinet) — вход по коду на e-mail аккаунта NewDB — нажмите «Выпустить ключ MCP». Ключ бесплатный, показывается один раз; потерянный или раскрытый ключ перевыпустите там же. Передаётся так же: `Authorization: Bearer ndmcp_…`.

Claude Code:

```bash
claude mcp add --transport http newdb https://mcp.razumos.ru/mcp \
  --header "Authorization: Bearer <токен NewDB>"
```

Cursor, Windsurf, Claude Desktop, VS Code (`mcp.json` / `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "newdb": {
      "url": "https://mcp.razumos.ru/mcp",
      "headers": { "Authorization": "Bearer <токен NewDB>" }
    }
  }
}
```

Если `api.newdb.ru` недоступен, замените адрес на `https://mcp.razumos.ru/mcp` — токен тот же.

---

## MCP в claude.ai и ChatGPT: вход через OAuth

Эти клиенты не передают заголовки, поэтому вход в них — по OAuth:

1. Добавьте коннектор (Custom connector / MCP) с адресом `https://mcp.razumos.ru/mcp`.
2. Клиент откроет страницу входа: введите e-mail аккаунта NewDB и код из письма, подтвердите доступ.
3. Ключ вставлять не нужно; отозвать доступ можно в [кабинете MCP](https://razumos.ru/mcp/cabinet).

OAuth работает только на адресе `mcp.razumos.ru`. Сведения для клиентов OAuth: [oauth-protected-resource](https://mcp.razumos.ru/.well-known/oauth-protected-resource), [oauth-authorization-server](https://mcp.razumos.ru/.well-known/oauth-authorization-server).

---

## Проверки физических лиц

Методы по физлицам (ФИО, паспорт, ИНН физлица) доступны и в API, и в MCP только после оплаты счёта-оферты с отметкой «Нужны проверки физических лиц» — это согласие с разделом 5 [оферты](https://newdb.ru/oferta) (резервная копия [razumos.ru/oferta](https://razumos.ru/oferta)). Счёт формируется в личном кабинете ([основной](https://newdb.ru/miniapp), [резервный](https://api.razumos.ru/miniapp)) кнопкой «Запросить счёт» или по письму на access@newdb.net. До оплаты такие запросы отклоняются (`403`), баланс не списывается.

---

## Ответы при ошибках авторизации

| Код | Что значит | Что делать |
| :--- | :--- | :--- |
| `401` | нет токена, неверный или отключённый токен, отозванный ключ MCP | проверить токен в личном кабинете или получить его командой `/auth` в боте; передать в `Authorization: Bearer` |
| `403` | проверка физлица без оплаченного счёта-оферты с разделом 5, запрос с запрещённого IP или инструмент закрыт тарифом | см. «Проверки физических лиц»; в MCP — инструмент `mcp_account` объяснит причину |
| `429` | превышен лимит запросов в минуту или много неверных ключей с одного адреса | повторить через минуту |

---

## Связанные разделы

* [MCP-сервер для AI-агентов](mcp.md)
* [Пример вызова API](api-example.md)
* [Тестовый контур (Sandbox)](test-api.md)
