# NewDB API — документация (newdb.ru)

Публичная документация API [NewDB](https://newdb.ru) — полный список методов проверки компаний, ИП, физических лиц, иностранных граждан и имущества по государственным реестрам РФ:
ЕГРЮЛ/ЕГРИП, ФНС (блокировки счетов, отчётность, массовые руководители и учредители), ФССП, КАД Арбитр,
ГАС «Правосудие», Федресурс, реестр залогов ФНП, ЕИС Закупки, Росреестр и НСПД.

**Сайт документации:** https://newdb-api.github.io/newdb-ru-docs/

- REST API: `https://api.newdb.ru/v2`, ключ в заголовке `X-API-KEY`
- MCP-сервер для ИИ-агентов: `https://mcp.razumos.ru/mcp`
- Тестовый доступ — 100 бесплатных запросов: [newdb.ru](https://newdb.ru)
- SDK: [Python](https://github.com/newdb-api/newdb-python) · [Node.js](https://github.com/newdb-api/newdb-node) · [PHP](https://github.com/newdb-api/newdb-php) · [MCP-сервер](https://github.com/newdb-api/newdb-mcp-server)

## Быстрый пример

```bash
curl -X POST https://api.newdb.ru/v2 \
  -H "Content-Type: application/json" \
  -H "X-API-KEY: YOUR_TOKEN" \
  -d '{"params": {"method": "complex_by_inn", "inn": "7707083893"}, "requestId": "my-request-1"}'
```

## Сборка

Сайт собирается [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) и публикуется GitHub Actions на GitHub Pages
при каждом push в `main`. Локально: `pip install -r requirements.txt && mkdocs serve`.

Содержимое генерируется из основной документации NewDB; правки вносятся в исходник, а не сюда.

Контакт: access@newdb.net · Telegram [@newdb_support_bot](https://t.me/newdb_support_bot)
