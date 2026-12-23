---
title: "foreign_rnr — проверка разрешения на работу"
description: "Метод NEWDB foreign_rnr для проверки разрешения на работу (РНР) иностранного гражданина по данным документа."
---

# foreign_rnr — Разрешение на работу (РНР)

POST `https://api.newdb.ru/v2`

Метод выполняет проверку разрешения на работу иностранного гражданина по данным документа.

**Раздел:** [Иностранные граждане](index.md)

## Связанные страницы

- [Обзор раздела иностранные граждане](index.md)
- [foreign_rvp_blank — РВП (бланк)](04-foreign_rvp_blank.md)
- [rkl — Проверка по реестру контролируемых лиц](06-foreign_rkl.md)
- [foreign_rvp_stamp — РВП (штамп в паспорте)](03-foreign_rvp_stamp.md)

## Когда использовать

Используйте метод, когда нужно проверить статус документа или разрешительного основания иностранного гражданина.

## Типовые кейсы

- Проверка ВНЖ, патента, РВП или разрешения на работу перед оформлением
- Контроль миграционных документов в HR или compliance-процессе
- Подтверждение статуса документа по данным анкеты и реквизитам

## Заголовки
```
Content-Type: application/json
X-API-KEY: <your_token>
```

## Входная схема (request)
```json
{
  "params": {
    "method": "foreign_rnr",
    "doctype": "rnr",
    "doc_seria": "string",
    "doc_number": "string",
    "id_doc_seria": "string",
    "id_doc_number": "string",
    "blank_seria": "string",
    "blank_number": "string",
    "country": "ru"
  },
  "requestId": "uuid (v4), optional"
}
```

`requestId` необязателен; если передан — UUID (v4), иначе API сгенерирует сам.


## Пояснения к полям
- `doc_seria` и `doc_number` — реквизиты документа, который проверяем.
- `blank_seria` и `blank_number` — серия и номер бланка.
- `id_doc_seria` и `id_doc_number` — серия и номер документа, удостоверяющего личность.

## Пример запроса
```http
POST /v2 HTTP/1.1
Host: api.newdb.ru
Content-Type: application/json
X-API-KEY: YOUR_TOKEN

{
  "params": {
    "method": "foreign_rnr",
    "doctype": "rnr",
    "doc_seria": "82",
    "doc_number": "0000000001",
    "id_doc_seria": "FA",
    "id_doc_number": "0000001",
    "blank_seria": "РР",
    "blank_number": "0000001",
    "country": "ru"
  },
  "requestId": "00000000-0000-4000-9000-000000000001"
}
```

## Пример ответа
```json
{
  "params": {
    "method": "foreign_rnr",
    "doctype": "rnr",
    "doc_seria": "82",
    "doc_number": "0000000001",
    "id_doc_seria": "FA",
    "id_doc_number": "0000001",
    "blank_seria": "РР",
    "blank_number": "0000001",
    "country": "ru",
    "newdb_qid": "EJoZIP3R7Yy9MygC"
  },
  "requestId": "00000000-0000-4000-9000-000000000001",
  "datecreated": "2026-01-18 17:56:20",
  "state": "complete",
  "balance": 9867,
  "tasks": 1,
  "is_repeat": false,
  "results": {
    "foreign_rnr": {
      "taskId": "00000000-0000-4000-9000-000000000002",
      "dateupdated": "2026-01-18 17:56:51",
      "result": {
        "status": 200,
        "data": [
          {
            "doc_status": "Данные не найдены"
          }
        ]
      }
    }
  }
}
```

## AI Summary

<details>
<summary>Компактные метаданные для AI и агентных систем</summary>

```json
{
  "method": "foreign_rnr",
  "intent": "Проверка разрешения на работу иностранного гражданина",
  "endpoint": "POST https://api.newdb.ru/v2",
  "required_headers": ["X-API-KEY"],
  "required_fields": ["method", "doctype", "doc_seria", "doc_number", "id_doc_seria", "id_doc_number", "blank_seria", "blank_number", "country", "requestId"],
  "returns": ["state", "results.foreign_rnr.result.status", "results.foreign_rnr.result.data"]
}
```

</details>


