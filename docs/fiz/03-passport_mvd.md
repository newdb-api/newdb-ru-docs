---
title: "passport_mvd — проверка паспорта РФ на действительность"
description: "Метод NEWDB passport_mvd подтверждает действительность паспорта РФ по серии, номеру и ФИО через базы МВД."
---

# passport_mvd — Проверка паспорта РФ на действительность

POST `https://api.newdb.ru/v2`

Проверяет паспорт РФ по серии/номеру и фамилии, имени.

**Рекомендуем также:** комплексная проверка по паспорту — [complex_by_passport](04-complex_by_passport.md).

**Раздел:** [Физические лица](index.md)

## Связанные страницы

- [Обзор раздела физические лица](index.md)
- [passport_fns — Проверка  паспорта/ИНН через ФНС](02-passport_fns.md)
- [complex_by_passport — Комплексная проверка по данным паспорта](04-complex_by_passport.md)
- [fssp_person — Проверка ФЛ по базе ФССП](01-fssp_person.md)

## Когда использовать

Используйте метод, когда нужно проверить физлицо, документ или связанный с ним государственный реестр по структурированным данным.

## Типовые кейсы

- Проверка анкеты клиента перед onboarding или выдачей услуги
- Автоматическая верификация паспорта, ИНН, задолженностей или ограничений
- Обогащение внутренней карточки физлица данными из внешнего источника

## Заголовки
```
Content-Type: application/json
X-API-KEY: <your_token>
```

## Входная схема (request)
```json
{
  "params": {
    "seria": "string",
    "number": "string",
    "firstname": "string",
    "lastname": "string",
    "secondname": "string, optional",
    "method": "passport_mvd",
    "country": "ru"
  },
  "webhook": "https://your.host/webhook",
  "requestId": "uuid (v4), optional"
}
```

`requestId` необязателен; если передан — UUID (v4), иначе API сгенерирует сам.

| Поле | Обязательное | Описание |
|------|--------------|----------|
| `seria` | да | Серия паспорта — 4 цифры (пробелы допускаются, они удаляются) |
| `number` | да | Номер паспорта — 6 цифр |
| `firstname`, `lastname` | да | Имя и фамилия владельца паспорта |
| `secondname` | нет | Отчество |
| `webhook` | нет | HTTPS-адрес, на который придёт результат |
| `requestId` | нет | Если передан — UUID (v4), иначе API сгенерирует сам |

## Пример запроса

```http
POST /v2 HTTP/1.1
Host: api.newdb.ru
Content-Type: application/json
X-API-KEY: YOUR_TOKEN

{
  "params": {
    "seria": "4510",
    "number": "123456",
    "firstname": "Петр",
    "lastname": "Петров",
    "secondname": "Николаевич",
    "country": "ru",
    "method": "passport_mvd"
  },
  "requestId": "00000000-0000-4000-8000-000000000301"
}
```

## Пример ответа
```json
{
    "params": {
        "seria": "4510",
        "number": "123456",
        "firstname": "Петр",
        "lastname": "Петров",
        "secondname": "Николаевич",
        "country": "ru",
        "method": "passport_mvd"
    },
    "requestId": "00000000-0000-4000-8000-000000000301",
    "tasks": 1,
    "is_repeat": false,
    "results": {
        "passport_mvd": {
            "taskId": "00000000-0000-4000-8000-000000000302",
            "dateupdated": "2025-11-05 08:49:13",
            "result": {
                "status": 200,
                "data": [
                    {
                        "status": "Действительный"
                    }
                ]
            }
        }
    },
    "finished": 1,
    "state": "complete",
    "datecreated": "2025-11-05 08:48:00"
}
```

## AI Summary

<details>
<summary>Компактные метаданные для AI и агентных систем</summary>

```json
{
  "method": "passport_mvd",
  "intent": "Проверка действительности паспорта РФ по базе МВД",
  "endpoint": "POST https://api.newdb.ru/v2",
  "required_headers": ["X-API-KEY"],
  "required_fields": ["seria", "number", "firstname", "lastname", "method", "country"],
  "returns": ["state", "results.passport_mvd.result.status", "results.passport_mvd.result.data"]
}
```

</details>


