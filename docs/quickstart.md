---
title: "Быстрый старт: первый запрос к API NewDB"
description: "Как отправить первый запрос к API NewDB: синхронный вызов /v2/run, асинхронный POST /v2 с requestId, получение результата, webhook, тестовый контур. Примеры curl и Python."
---

# Быстрый старт

API принимает запрос, находит данные в государственном источнике и возвращает результат в едином формате.
Ниже — проверка компании по ИНН методом [`egrul`](legal/04-egrul.md); остальные методы вызываются так же,
меняются только `method` и параметры.

## 1. Токен

Получите тестовый токен на [newdb.ru](https://newdb.ru/?utm_source=github_docs&utm_medium=quickstart) — 100 бесплатных запросов.
Токен передаётся в заголовке `X-API-KEY` (или параметром `token` в GET-запросах).

## 2. Синхронный запрос

Самый простой способ: соединение держится, пока не будет результата.

```bash
curl --get 'https://api.newdb.ru/v2/run' \
  --data-urlencode 'method=egrul' \
  --data-urlencode 'inn=7707083893' \
  --data-urlencode 'country=ru' \
  --data-urlencode 'token=YOUR_TOKEN'
```

## 3. Асинхронный запрос

Для серверных интеграций и пакетных проверок: отправьте задачу и заберите результат позже.

=== "curl"

    ```bash
    curl -X POST 'https://api.newdb.ru/v2' \
      -H 'Content-Type: application/json' \
      -H 'X-API-KEY: YOUR_TOKEN' \
      -d '{
        "params": {"method": "egrul", "inn": "7707083893", "country": "ru"},
        "requestId": "b4c61a6b-34cc-430e-bbeb-a6518014bca4"
      }'
    ```

=== "Python"

    ```python
    import time
    import uuid

    import requests

    API = "https://api.newdb.ru/v2"
    HEADERS = {"X-API-KEY": "YOUR_TOKEN"}

    body = {"params": {"method": "egrul", "inn": "7707083893", "country": "ru"}, "requestId": str(uuid.uuid4())}
    answer = requests.post(API, json=body, headers=HEADERS, timeout=60).json()
    while answer.get("state") != "complete":
        time.sleep(3)
        answer = requests.post(API, json=body, headers=HEADERS, timeout=60).json()  # тот же requestId
    print(answer["results"]["egrul"]["result"])
    ```

`requestId` лучше формировать на своей стороне (UUIDv4): повторный запрос с тем же `requestId`
не создаёт новую проверку — он возвращает состояние уже созданной задачи.

Ответ, когда проверка готова:

```json
{
  "requestId": "b4c61a6b-34cc-430e-bbeb-a6518014bca4",
  "state": "complete",
  "results": {
    "egrul": {
      "result": {"status": 200, "data": ["..."]}
    }
  }
}
```

Результат можно получить и отдельным GET-запросом:

```bash
curl --get 'https://api.newdb.ru/v2/data' \
  --data-urlencode 'requestId=b4c61a6b-34cc-430e-bbeb-a6518014bca4' \
  --data-urlencode 'token=YOUR_TOKEN'
```

## 4. Webhook вместо опроса

Передайте поле `webhook` на верхнем уровне JSON — NewDB отправит POST на ваш HTTPS-адрес при каждом обновлении
состояния запроса. Повторных отправок нет и уведомление не подписано: если ваш сервер был недоступен, уведомление
потеряется. Обрабатывайте уведомления идемпотентно по `requestId`, а итоговый результат при сомнении забирайте
запросом `GET /v2/data` — он же служит запасным путём, если уведомление не пришло.

```json
{
  "params": {"method": "fssp_legal", "inn": "7707083893", "country": "ru"},
  "requestId": "0f7d1c2a-8a4e-4c55-9d0e-3b1f6a2c9e11",
  "webhook": "https://example.com/newdb/webhook"
}
```

## 5. Тестовый контур

`https://api.newdb.ru/test/v2` принимает те же запросы, мгновенно отвечает синтетическими данными и не списывает баланс —
удобно для автотестов и отладки интеграции.

## Что дальше

- [Комплексная проверка компании одним запросом](legal/06-complex_by_inn.md)
- [MCP-сервер: проверки из Claude, ChatGPT, Cursor](mcp.md)
- [Переход с API Контур.Фокуса](compatibility-kontur.md) и [с API ЗаЧестныйБизнес](compatibility-zachestnyibiznes.md) — ответы в привычном формате
- SDK: [Python](https://github.com/newdb-api/newdb-python), [Node.js](https://github.com/newdb-api/newdb-node), [PHP](https://github.com/newdb-api/newdb-php)
