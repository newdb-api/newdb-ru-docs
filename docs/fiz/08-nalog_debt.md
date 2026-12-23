---
title: "nalog_debt — проверка налоговой задолженности физлица по ИНН"
description: "Метод NEWDB nalog_debt проверяет задолженность физического лица по налогам и сборам по ИНН."
---

# nalog_debt — Проверка налоговой задолженности по ИНН

POST `https://api.newdb.ru/v2`

Метод выполняет проверку налоговой задолженности физического лица по ИНН. Если задолженность найдена, в ответе возвращаются её сумма и дата актуальности; если задолженности нет — пустой список `data`.

Для запроса нужно передавать `innfiz` из 12 цифр.

**Рекомендуем также:** проверка исполнительных производств — [fssp_person](01-fssp_person.md), проверка банкротства — [fedresurs_bankrot](05-fedresurs_bankrot.md).

**Раздел:** [Физические лица](index.md)

## Связанные страницы

- [Обзор раздела физические лица](index.md)
- [arbitr_person — Проверка арбитражных дел (физлица, КАД)](07-arbitr_person.md)
- [elmk_registry — Проверка статуса электронной медицинской книжки](09-elmk_registry.md)
- [pledge_person — Проверка залогов и обременений (ФНП + Федресурс)](06-pledge_person.md)

## Когда использовать

Используйте метод, когда нужно проверить физлицо, документ или связанный с ним государственный реестр по структурированным данным.

## Типовые кейсы

- Проверка анкеты клиента перед onboarding или выдачей услуги
- Автоматическая верификация паспорта, ИНН, задолженностей или ограничений
- Обогащение внутренней карточки физлица данными из внешнего источника

## Заголовки
```http
Content-Type: application/json
X-API-KEY: <your_token>
```

## Входная схема (request)
```json
{
  "params": {
    "innfiz": "string (ИНН физлица, 12 цифр)",
    "country": "ru",
    "method": "nalog_debt"
  },
  "webhook": "https://your.host/whook",
  "requestId": "uuid (v4), optional"
}
```

`requestId` необязателен; если передан — UUID (v4), иначе API сгенерирует сам.

## Параметры

- `innfiz` — ИНН физического лица, 12 цифр. Обязательный параметр.
- `country` — код страны. Для РФ используйте `ru`.
- `method` — имя метода, всегда `nalog_debt`.
- `webhook` — необязательный HTTPS URL для получения результата POST-запросом.
- `requestId` — необязательный идентификатор запроса (UUID). По нему отслеживается состояние запроса.

!!! note "Параметр `inn`"
    Для совместимости метод также принимает ИНН в параметре `inn`, результат будет тем же. Рекомендуемый параметр — `innfiz`.

## Пример запроса
```http
POST /v2 HTTP/1.1
Host: api.newdb.ru
Content-Type: application/json
X-API-KEY: YOUR_TOKEN

{
  "params": {
    "innfiz": "500100732259",
    "country": "ru",
    "method": "nalog_debt"
  },
  "requestId": "00000000-0000-4000-8000-000000000003"
}
```

## Как интерпретировать результат

| `result.status` | `result.data` | `result.meta` | Значение |
|---|---|---|---|
| `200` | `[]` | нет | Задолженность **не обнаружена**: источник ответил «Задолженностей сейчас нет». |
| `200` | `[{"debt": {...}}]` | нет | Задолженность **найдена**, сумма в `debt.amount`. |
| `200` | `[]` | `reason: "account_not_found"` | Налоговый счёт по ИНН **не найден** у источника. Вывод о наличии или отсутствии задолженности сделать нельзя — проверьте ИНН. |
| `500` | `[]` | нет, есть `error` | Данные **не получены** (ошибка или недоступность источника). Повторите запрос. |

!!! warning "Нулевая задолженность"
    При отсутствии задолженности объект `debt` не возвращается — признаком является пустой `data` при `status: 200` и отсутствии `meta`.

## Пример ответа: задолженность не обнаружена
```json
{
  "params": {
    "innfiz": "500100732259",
    "country": "ru",
    "method": "nalog_debt"
  },
  "requestId": "00000000-0000-4000-8000-000000000003",
  "datecreated": "2026-03-15 23:15:44",
  "state": "complete",
  "tasks": 1,
  "is_repeat": false,
  "results": {
    "nalog_debt": {
      "taskId": "00000000-0000-4000-8000-000000000030",
      "dateupdated": "2026-03-15 23:15:59",
      "result": {
        "status": 200,
        "data": []
      }
    }
  },
  "finished": 1
}
```

## Пример ответа: задолженность найдена
```json
{
  "results": {
    "nalog_debt": {
      "taskId": "00000000-0000-4000-8000-000000000030",
      "dateupdated": "2026-03-15 23:15:59",
      "result": {
        "status": 200,
        "data": [
          {
            "debt": {
              "updated_text": "Обновлено 15.03.2026",
              "actual_date": "15.03.2026",
              "inn_on_page": "500100732259",
              "amount": {
                "text": "12 345,67 ₽",
                "value": 12345.67,
                "currency": "RUB"
              },
              "status_text": null
            }
          }
        ]
      }
    }
  }
}
```

## Пример ответа: налоговый счёт не найден
```json
{
  "results": {
    "nalog_debt": {
      "result": {
        "status": 200,
        "data": [],
        "meta": {
          "reason": "account_not_found",
          "status_text": "Мы не смогли найти ваш налоговый счет. Пожалуйста, проверьте корректность введенного ИНН.",
          "inn_on_page": "500100732259"
        }
      }
    }
  }
}
```

## Пример ответа: ошибка источника
```json
{
  "results": {
    "nalog_debt": {
      "result": {
        "status": 500,
        "error": "system source error",
        "data": []
      }
    }
  }
}
```

## Что возвращает метод

- `results.nalog_debt.result.status` — статус выполнения проверки: `200` — источник ответил, `500` — данные не получены.
- `results.nalog_debt.result.data` — список; пустой, если задолженность не найдена.
- `results.nalog_debt.result.data[].debt.amount.value` — сумма задолженности числом.
- `results.nalog_debt.result.data[].debt.amount.text` — сумма задолженности в формате источника.
- `results.nalog_debt.result.data[].debt.amount.currency` — валюта (`RUB`).
- `results.nalog_debt.result.data[].debt.actual_date` — дата, на которую актуальны сведения.
- `results.nalog_debt.result.data[].debt.updated_text` — дата обновления сведений у источника.
- `results.nalog_debt.result.data[].debt.inn_on_page` — ИНН, по которому источник выдал результат.
- `results.nalog_debt.result.data[].debt.status_text` — предупреждение источника (например, о превышении порога задолженности), если есть.
- `results.nalog_debt.result.meta.reason` — причина пустого результата: `account_not_found` — налоговый счёт по ИНН не найден.
- `results.nalog_debt.result.error` — текст ошибки при `status: 500`.

## AI Summary

<details>
<summary>Компактные метаданные для AI и агентных систем</summary>

```json
{
  "method": "nalog_debt",
  "intent": "Проверка налоговой задолженности физического лица по ИНН",
  "endpoint": "POST https://api.newdb.ru/v2",
  "required_headers": ["X-API-KEY"],
  "required_fields": ["innfiz", "country", "method"],
  "optional_fields": ["webhook", "requestId"],
  "returns": ["state", "results.nalog_debt.result.status", "results.nalog_debt.result.data", "results.nalog_debt.result.meta"],
  "interpretation": {
    "status=200, data=[], no meta": "no tax debt found",
    "status=200, data[].debt": "tax debt found, amount in debt.amount",
    "status=200, data=[], meta.reason=account_not_found": "tax account not found, debt status unknown",
    "status=500": "source error, retry the request"
  }
}
```

</details>
