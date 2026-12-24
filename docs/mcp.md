---
title: "MCP-сервер NewDB (Model Context Protocol)"
description: "Подключение AI-агентов (Claude, Cursor, Windsurf, VS Code, кастомных LLM-агентов) к проверкам NewDB по протоколу MCP: https://mcp.razumos.ru/mcp, резервный адрес https://mcp.razumos.ru/mcp."
---

# MCP-сервер NewDB (Model Context Protocol)

Эндпоинт: `POST https://mcp.razumos.ru/mcp`  
Проверка состояния: `GET https://mcp.razumos.ru/mcp/health`

MCP-сервер NewDB подключает AI-агентов (**Claude Code**, **Claude Desktop**, **claude.ai**, **Cursor**, **Windsurf**, **VS Code**, кастомные агенты) к проверкам NewDB без собственной обвязки над API. Оба адреса ведут в один и тот же сервер (шлюз RazumOS): токен, баланс и история вызовов общие.

---

## Авторизация

MCP-сервер принимает **токен NewDB** — тот же, что и API: `Authorization: Bearer <токен NewDB>`. Токен выдаётся в личном кабинете [newdb.ru/miniapp](https://newdb.ru/miniapp) (резерв [api.razumos.ru/miniapp](https://api.razumos.ru/miniapp)) или командой `/auth` в боте [@newdb_support_bot](https://t.me/newdb_support_bot). Проверки списываются с баланса NewDB по обычным тарифам API.

По желанию вместо токена можно выпустить отдельный ключ MCP `ndmcp_…` в кабинете [razumos.ru/mcp/cabinet](https://razumos.ru/mcp/cabinet): его можно отозвать, не меняя токен API. Подробно — в разделе [Авторизация: API и MCP](auth.md).

```http
Authorization: Bearer <токен NewDB>
Content-Type: application/json
Accept: application/json, text/event-stream
```

---

## Подключение в AI-клиентах

### Claude Code

```bash
claude mcp add --transport http newdb https://mcp.razumos.ru/mcp \
  --header "Authorization: Bearer <токен NewDB>"
```

### Cursor / Windsurf / Claude Desktop / VS Code (Streamable HTTP)

```json
{
  "mcpServers": {
    "newdb": {
      "url": "https://mcp.razumos.ru/mcp",
      "headers": {
        "Authorization": "Bearer <токен NewDB>"
      }
    }
  }
}
```

Если `api.newdb.ru` не открывается, замените адрес на `https://mcp.razumos.ru/mcp` — токен тот же.

### claude.ai и ChatGPT (вход через OAuth)

Добавьте коннектор с адресом `https://mcp.razumos.ru/mcp`: клиент сам откроет вход по e-mail, ключ вставлять не нужно.

---

## Поддерживаемые версии протокола

JSON-RPC 2.0 поверх Streamable HTTP. Версии MCP: `2026-07-28` (handshake `server/discover`) и `2025-11-25`, `2025-06-18`, `2025-03-26` (handshake `initialize`).

---

## Инструменты NewDB

| Инструмент | Назначение | Основные параметры |
| :--- | :--- | :--- |
| `newdb_list_methods` | Список методов проверок NewDB с кратким описанием | `query` — фильтр, `limit` |
| `newdb_method_schema` | JSON Schema параметров метода | `method` *(обяз.)* |
| `newdb_check` | Запуск любого метода NewDB. Быстрый результат приходит сразу, долгий — `job_id` | `method`, `params` *(обяз.)*, `mode`, `wait_s`, `notify`, `idempotency_key` |
| `newdb_check_company` | Комплексная проверка организации по ИНН (`complex_by_inn`) | `inn` (10 цифр) |
| `newdb_find_court_cases` | Арбитражные дела по ИНН организации или физлица | `inn` |
| `job_get` | Статус и результат долгой проверки | `job_id` *(обяз.)*, `wait_s` |
| `newdb_balance` | Баланс NewDB владельца ключа | — |

Проверки физических лиц открываются после оплаты счёта-оферты с отметкой «Нужны проверки физических лиц» — согласие с разделом 5 [оферты](https://newdb.ru/oferta) (резервная копия [razumos.ru/oferta](https://razumos.ru/oferta)). До этого шлюз отвечает `access_denied` с подсказкой, оплата не списывается; описание этих методов — в закрытой документации для клиентов. Проверки компаний работают сразу.

Общие параметры запуска:

* `mode` — `auto` (по умолчанию) и `sync` ждут результат в пределах бюджета ключа, затем возвращают `job_id`; `async` сразу возвращает `job_id`.
* `wait_s` — сколько секунд ждать в этом вызове (до 200).
* `notify` — `["email"]` или `["telegram"]`: уведомить владельца ключа о готовности.
* `idempotency_key` — повтор с тем же ключом не создаёт второй запрос и не списывает второй раз.

Инструменты Fabula Lex (судебная практика, папки дел) и 1С доступны тому же аккаунту по подписке [MCP Razumos](https://razumos.ru/mcp/connect); попробовать их можно в [демо на 14 дней](https://razumos.ru/mcp/demo). Почему инструмент закрыт, объясняет `mcp_account`.

---

## Примеры JSON-RPC запросов

### 1. Параметры метода (`newdb_method_schema`)

```bash
curl -X POST "https://mcp.razumos.ru/mcp" \
  -H "Authorization: Bearer <токен NewDB>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": "call-1",
    "method": "tools/call",
    "params": {
      "name": "newdb_method_schema",
      "arguments": {"method": "egrul"}
    }
  }'
```

### 2. Запуск проверки (`newdb_check`)

```bash
curl -X POST "https://mcp.razumos.ru/mcp" \
  -H "Authorization: Bearer <токен NewDB>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": "call-2",
    "method": "tools/call",
    "params": {
      "name": "newdb_check",
      "arguments": {
        "method": "arbitr_legal",
        "params": {"inn": "7707083893"}
      }
    }
  }'
```

### 3. Комплексная проверка компании и результат по `job_id`

```bash
curl -X POST "https://mcp.razumos.ru/mcp" \
  -H "Authorization: Bearer <токен NewDB>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": "call-3",
    "method": "tools/call",
    "params": {
      "name": "newdb_check_company",
      "arguments": {"inn": "7707083893", "mode": "async"}
    }
  }'

# затем
curl -X POST "https://mcp.razumos.ru/mcp" \
  -H "Authorization: Bearer <токен NewDB>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc": "2.0", "id": "call-4", "method": "tools/call",
       "params": {"name": "job_get", "arguments": {"job_id": "<job_id из ответа>", "wait_s": 60}}}'
```

---

## Связанные разделы

* Swagger UI и OpenAPI 3.1
* [AI-промпты и ИИ-интерпретация (`ai_check`)](ai_prompts.md)
* [Официальные SDK (Python, Node.js, PHP)](sdk.md)
* [Тестовый контур (Sandbox)](test-api.md)
