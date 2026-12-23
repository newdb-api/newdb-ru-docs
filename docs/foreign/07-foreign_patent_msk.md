---
title: "patent_msk — проверка патента (Москва)"
description: "Метод NEWDB patent_msk для проверки патента иностранного гражданина в Москве по данным документа."
---

# patent_msk — Патент (Москва)

POST `https://api.newdb.ru/v2`

Метод выполняет проверку патента для Москвы по данным документа, удостоверяющего личность.

**Раздел:** [Иностранные граждане](index.md)

## Связанные страницы

- [Обзор раздела иностранные граждане](index.md)
- [rkl — Проверка по реестру контролируемых лиц](06-foreign_rkl.md)
- [patent_mo — Патент (Московская область)](08-foreign_patent_mo.md)
- [foreign_rnr — Разрешение на работу (РНР)](05-foreign_rnr.md)

## Когда использовать

Используйте метод, когда нужно проверить статус документа или разрешительного основания иностранного гражданина.

## Типовые кейсы

- Проверка ВНЖ, патента, РВП или разрешения на работу перед оформлением
- Контроль миграционных документов в HR или compliance-процессе
- Подтверждение статуса документа по данным анкеты и реквизитам

## Заголовки
```http
Content-Type: application/json
X-API-KEY: <your_token>
```

## Входная схема (request)
```json
{
  "params": {
    "method": "patent_msk",
    "search_mode": "passport",
    "id_doc_seria": "string (optional)",
    "id_doc_number": "string",
    "citizenship": "string (optional)",
    "country": "ru"
  },
  "requestId": "uuid (v4), optional"
}
```

`requestId` необязателен; если передан — UUID (v4), иначе API сгенерирует сам.

## Выбор режима

Режим задаётся search_mode: passport (по умолчанию) или patent. Наличие issue_date не переключает режим. В passport обязателен id_doc_number: полный номер, включая буквы и ведущие нули; id_doc_seria можно не передавать или оставить пустым. При отдельной серии она добавляется перед номером. В patent обязательны patent_serial, patent_number, issue_date.

Ранее режим выбирался автоматически по реквизитам патента. Теперь для таких запросов обязательно добавьте `search_mode: "patent"`.

Примеры паспортов без серии: `id_doc_number: "FA1234567"` (Узбекистан), `id_doc_number: "406000001"` (Таджикистан). Это вымышленные номера; результат проверки не гарантируется.

## Пояснения к полям
- `id_doc_seria` и `id_doc_number` — серия и номер документа, удостоверяющего личность.
- `citizenship` — опциональный параметр.
- Если `citizenship` не передан, проверка выполняется по 3 странам: `Узбекистан`, `Таджикистан`, `Кыргызстан`.

## Пример запроса
```http
POST /v2 HTTP/1.1
Host: api.newdb.ru
Content-Type: application/json
X-API-KEY: YOUR_TOKEN

{
  "params": {
    "method": "patent_msk",
    "id_doc_seria": "FA",
    "id_doc_number": "0000003",
    "citizenship": "Узбекистан",
    "country": "ru"
  },
  "requestId": "00000000-0000-4000-9000-000000000001"
}
```

## Пример ответа
```json
{
  "params": {
    "method": "patent_msk",
    "id_doc_seria": "FA",
    "id_doc_number": "0000003",
    "citizenship": "Узбекистан",
    "country": "ru",
    "newdb_qid": "ENUjIKqUmdTLMygC"
  },
  "requestId": "00000000-0000-4000-9000-000000000001",
  "datecreated": "2026-03-04 23:24:48",
  "state": "complete",
  "balance": 9810,
  "tasks": 1,
  "is_repeat": false,
  "results": {
    "patent_msk": {
      "taskId": "00000000-0000-4000-9000-000000000002",
      "dateupdated": "2026-03-04 23:25:05",
      "result": {
        "status": 200,
        "data": [
          {
            "citizenship": "Узбекистан",
            "message": "Срок действия Вашего патента истек 26.08.2025 Для работы в Москве необходимо оформить новый патент.",
            "status": "expired"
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
  "method": "patent_msk",
  "intent": "Проверка патента иностранного гражданина по Москве",
  "endpoint": "POST https://api.newdb.ru/v2",
  "required_headers": ["X-API-KEY"],
  "required_fields": ["method", "id_doc_seria", "id_doc_number", "citizenship", "country", "requestId"],
  "returns": ["state", "results.patent_msk.result.status", "results.patent_msk.result.data"]
}
```

</details>


