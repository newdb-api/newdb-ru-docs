---
title: "foreign_vng — проверка ВНЖ (вид на жительство)"
description: "Метод NEWDB foreign_vng для проверки вида на жительство (ВНЖ) иностранного гражданина по документам и ФИО."
---

# foreign_vng — Вид на жительство (ВНЖ)

POST `https://api.newdb.ru/v2`

Метод выполняет проверку вида на жительство иностранного гражданина по данным документа и ФИО.

**Раздел:** [Иностранные граждане](index.md)

## Связанные страницы

- [Обзор раздела иностранные граждане](index.md)
- [foreign_patent — Патент](02-foreign_patent.md)
- [foreign_rvp_stamp — РВП (штамп в паспорте)](03-foreign_rvp_stamp.md)
- [foreign_rvp_blank — РВП (бланк)](04-foreign_rvp_blank.md)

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
    "method": "foreign_vng",
    "doctype": "vng",
    "firstname": "string",
    "lastname": "string",
    "doc_seria": "string",
    "doc_number": "string",
    "id_doc_seria": "string",
    "id_doc_number": "string",
    "dob": "YYYY-MM-DD",
    "country": "ru"
  },
  "requestId": "00000000-0000-4000-8000-000000000501"
}
```


## Пояснения к полям
- `doc_seria` и `doc_number` — серия и номер вида на жительство. Серия — только цифры, одно из значений `80`, `81`, `82`, `83`, `90`, `91`; иначе запрос завершится ошибкой валидации.
- `id_doc_seria` и `id_doc_number` — серия и номер документа, удостоверяющего личность. Они не должны совпадать с `doc_seria` и `doc_number`.
- Реквизиты бланка (`blank_seria`, `blank_number`) для ВНЖ не нужны: у ВНЖ-книжки их нет.
- `requestId` необязателен; если передан — UUID (v4), иначе API сгенерирует сам.

## Пример запроса
```http
POST /v2 HTTP/1.1
Host: api.newdb.ru
Content-Type: application/json
X-API-KEY: YOUR_TOKEN

{
  "params": {
    "method": "foreign_vng",
    "doctype": "vng",
    "firstname": "Рустам",
    "lastname": "Каримов",
    "doc_seria": "82",
    "doc_number": "0000000001",
    "id_doc_seria": "FA",
    "id_doc_number": "0000001",
    "dob": "1985-12-01",
    "country": "ru"
  },
  "requestId": "00000000-0000-4000-9000-000000000001"
}
```

## Пример ответа
```json
{
  "params": {
    "method": "foreign_vng",
    "doctype": "vng",
    "firstname": "Рустам",
    "lastname": "Каримов",
    "doc_seria": "82",
    "doc_number": "0000000001",
    "id_doc_seria": "FA",
    "id_doc_number": "0000001",
    "dob": "1985-12-01",
    "country": "ru",
    "newdb_qid": "EJQYIJ7pnYm9MygA"
  },
  "requestId": "00000000-0000-4000-9000-000000000001",
  "datecreated": "2026-01-18 15:49:41",
  "state": "complete",
  "balance": 9875,
  "tasks": 1,
  "is_repeat": false,
  "results": {
    "foreign_vng": {
      "taskId": "00000000-0000-4000-9000-000000000002",
      "dateupdated": "2026-01-18 15:50:13",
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
  "method": "foreign_vng",
  "intent": "Проверка вида на жительство иностранного гражданина",
  "endpoint": "POST https://api.newdb.ru/v2",
  "required_headers": ["X-API-KEY"],
  "required_fields": ["method", "doctype", "firstname", "lastname", "doc_seria", "doc_number", "id_doc_seria", "id_doc_number", "dob", "country"],
  "returns": ["state", "results.foreign_vng.result.status", "results.foreign_vng.result.data"]
}
```

</details>

