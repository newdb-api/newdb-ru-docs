---
title: "foreign_patent — проверка патента"
description: "Метод NEWDB foreign_patent для проверки патента иностранного гражданина по данным документа."
---

# foreign_patent — Патент

POST `https://api.newdb.ru/v2`

Метод выполняет проверку патента иностранного гражданина по данным документа.

**Раздел:** [Иностранные граждане](index.md)

## Связанные страницы

- [Обзор раздела иностранные граждане](index.md)
- [foreign_vng — Вид на жительство (ВНЖ)](01-foreign_vng.md)
- [foreign_rvp_stamp — РВП (штамп в паспорте)](03-foreign_rvp_stamp.md)
- [foreign_rvp_blank — РВП (бланк)](04-foreign_rvp_blank.md)
- [patent_msk — Патент (Москва)](07-foreign_patent_msk.md)
- [patent_mo — Патент (Московская область)](08-foreign_patent_mo.md)

## Когда использовать

Используйте метод, когда нужно проверить патент иностранного гражданина по персональным данным и реквизитам документов.

## Типовые кейсы

- Проверка патента перед трудоустройством
- Контроль миграционных документов в HR или compliance-процессах
- Подтверждение сведений по данным удостоверяющего документа и бланка

## Заголовки
```http
Content-Type: application/json
X-API-KEY: <your_token>
```

## Входная схема (request)
```json
{
  "params": {
    "method": "foreign_patent",
    "doctype": "patent",
    "firstname": "string",
    "lastname": "string",
    "secondname": "string",
    "doc_seria": "string",
    "doc_number": "string",
    "id_doc_seria": "string",
    "id_doc_number": "string",
    "blank_seria": "string",
    "blank_number": "string",
    "dob": "YYYY-MM-DD",
    "country": "ru"
  },
  "requestId": "uuid (v4), optional"
}
```

`requestId` необязателен; если передан — UUID (v4), иначе API сгенерирует сам.

## Пояснения к полям

- `method` — значение `foreign_patent`.
- `doctype` — тип документа, значение `patent`.
- `firstname`, `lastname`, `secondname` — ФИО заявителя.
- `doc_seria`, `doc_number` — серия и номер документа патента.
- `id_doc_seria` — серия документа, удостоверяющего личность. Необязательное поле: если серии нет, не передавайте его.
- `id_doc_number` — номер документа, удостоверяющего личность.
- `blank_seria`, `blank_number` — серия и номер бланка.
- `dob` — дата рождения в формате `YYYY-MM-DD`.
- `country` — страна запроса (`ru`).

## Паспорт без серии

У некоторых паспортов, например у граждан Таджикистана, нет серии. В этом случае не передавайте `id_doc_seria` или передайте пустую строку, а номер паспорта укажите в `id_doc_number`.

Не подставляйте в `id_doc_seria` номер паспорта или `0`: серия участвует в поиске, и патент не будет найден.

```json
{
  "params": {
    "method": "foreign_patent",
    "doctype": "patent",
    "firstname": "Иван",
    "lastname": "Иванов",
    "dob": "1990-01-01",
    "doc_seria": "77",
    "doc_number": "2400000000",
    "blank_seria": "ПР",
    "blank_number": "1234567",
    "id_doc_number": "400000000",
    "country": "ru"
  }
}
```

## Пример запроса
```json
{
  "params": {
    "method": "foreign_patent",
    "doctype": "patent",
    "firstname": "Рустам",
    "lastname": "Каримов",
    "secondname": "Алишер Угли",
    "doc_seria": "",
    "doc_number": "",
    "id_doc_seria": "FA",
    "id_doc_number": "0000001",
    "blank_seria": "РР",
    "blank_number": "0000001",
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
    "method": "foreign_patent",
    "doctype": "patent",
    "firstname": "Рустам",
    "lastname": "Каримов",
    "secondname": "Алишер Угли",
    "doc_seria": "82",
    "doc_number": "0000000001",
    "id_doc_seria": "FA",
    "id_doc_number": "0000001",
    "blank_seria": "РР",
    "blank_number": "0000001",
    "dob": "1985-12-01",
    "country": "ru",
    "newdb_qid": "EJcZIIORoom9MygC"
  },
  "requestId": "00000000-0000-4000-9000-000000000002",
  "datecreated": "2026-01-18 15:50:50",
  "state": "complete",
  "balance": 9874,
  "tasks": 1,
  "is_repeat": false,
  "results": {
    "foreign_patent": {
      "taskId": "00000000-0000-4000-9000-000000000003",
      "dateupdated": "2026-01-18 15:51:20",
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

## Статус в ответе

- `result.status` — HTTP-статус результата проверки.
- `result.data[].doc_status` — итог проверки документа.

## AI Summary

<details>
<summary>Компактные метаданные для AI и агентных систем</summary>

```json
{
  "method": "foreign_patent",
  "intent": "Проверка патента иностранного гражданина",
  "endpoint": "POST https://api.newdb.ru/v2",
  "required_headers": ["X-API-KEY"],
  "required_fields": ["method", "doctype", "doc_seria", "doc_number", "blank_seria", "blank_number", "id_doc_number"],
  "optional_fields": ["firstname", "lastname", "secondname", "dob", "id_doc_seria", "country", "requestId"],
  "returns": ["state", "results.foreign_patent.result.status", "results.foreign_patent.result.data"]
}
```

</details>
