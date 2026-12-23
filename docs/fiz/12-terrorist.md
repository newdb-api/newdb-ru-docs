---
title: "terrorist — проверка на причастность к терроризму и распространению ОМУ"
description: "Метод NEWDB terrorist проверяет совпадения по перечням причастных к экстремистской деятельности, терроризму и распространению оружия массового уничтожения."
---

# terrorist — Проверка на причастность к терроризму и распространению ОМУ

POST `https://api.newdb.ru/v2`

Метод выполняет поиск совпадений по ФИО и дате рождения в перечнях лиц, причастных к экстремистской деятельности, терроризму и распространению оружия массового уничтожения.

**Раздел:** [Физические лица](index.md)

## Связанные страницы

- [Обзор раздела физические лица](index.md)
- [egrul_ip — Проверка статуса ИП / сведений ЕГРИП](11-egrul_ip.md)
- [fns_block_person — Проверка блокировок счетов физлица (ФНС)](10-fns_block_person.md)
- [elmk_registry — Проверка статуса электронной медицинской книжки](09-elmk_registry.md)

## Когда использовать

Используйте метод, когда нужно проверить физлицо, документ или связанный с ним государственный реестр по структурированным данным.

## Типовые кейсы

- Проверка анкеты клиента перед onboarding или выдачей услуги
- Автоматическая верификация паспорта, ИНН, задолженностей или ограничений
- Обогащение внутренней карточки физлица данными из внешнего источника

## Заголовки

```text
Content-Type: application/json
X-API-KEY: <your_token>
```

## Входная схема (request)

```json
{
  "params": {
    "lastname": "string",
    "firstname": "string",
    "secondname": "string",
    "dob": "YYYY-MM-DD",
    "country": "string (ru)",
    "method": "terrorist"
  },
  "webhook": "https://your.host/whook",
  "requestId": "uuid (v4), optional"
}
```

`requestId` необязателен; если передан — UUID (v4), иначе API сгенерирует сам.

## Пример запроса

```http
POST /v2 HTTP/1.1
Host: api.newdb.ru
Content-Type: application/json
X-API-KEY: YOUR_TOKEN

{
  "params": {
    "method": "terrorist",
    "lastname": "ИВАНОВ",
    "firstname": "ИВАН",
    "secondname": "ИВАНОВИЧ",
    "dob": "1990-01-01",
    "country": "ru"
  },
  "requestId": "00000000-0000-4000-9000-000000000001"
}
```

## Пример ответа

```json
{
  "params": {
    "method": "terrorist",
    "lastname": "ИВАНОВ",
    "firstname": "ИВАН",
    "secondname": "ИВАНОВИЧ",
    "dob": "1990-01-01",
    "country": "ru"
  },
  "requestId": "00000000-0000-4000-9000-000000000001",
  "datecreated": "2026-03-20 09:00:00",
  "state": "complete",
  "balance": 9696,
  "tasks": 1,
  "is_repeat": false,
  "results": {
    "terrorist": {
      "taskId": "00000000-0000-4000-9000-000000000002",
      "dateupdated": "2026-03-20 09:00:04",
      "result": {
        "status": 200,
        "data": [
          {
            "query": "ИВАНОВ ИВАН ИВАНОВИЧ 01.01.1990 г.р.",
            "suggestions": [
              "0001. ИВАНОВ ИВАН ИВАНОВИЧ*, 01.01.1990 г.р. , Г. МОСКВА;"
            ]
          }
        ]
      }
    }
  }
}
```

## Поля результата `results.terrorist.result.data[]`

| Поле | Описание |
|------|----------|
| `query` | Поисковая строка, сформированная из ФИО и даты рождения |
| `suggestions` | Список найденных совпадений или похожих записей в перечне |

## Пример ответа без совпадений

```json
{
  "state": "complete",
  "results": {
    "terrorist": {
      "result": {
        "status": 200,
        "data": []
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
  "method": "terrorist",
  "intent": "Проверка физического лица по перечням терроризма и ОМУ",
  "endpoint": "POST https://api.newdb.ru/v2",
  "required_headers": ["X-API-KEY"],
  "required_fields": ["firstname", "lastname", "secondname", "dob", "method", "country"],
  "returns": ["state", "results.terrorist.result.status", "results.terrorist.result.data"]
}
```

</details>


