---
title: "fns_block_person — блокировки счетов физлица (ФНС)"
description: "Метод NEWDB fns_block_person проверяет решения ФНС о приостановлении операций по счетам физического лица по ИНН."
---

# fns_block_person — Проверка блокировок счетов физлица (ФНС)

POST `https://api.newdb.ru/v2`

Метод возвращает сведения о решениях ФНС по приостановлению операций по банковским счетам физического лица по ИНН.

Для запроса нужно передавать `innfiz` из 12 цифр.

**Раздел:** [Физические лица](index.md)

## Связанные страницы

- [Обзор раздела физические лица](index.md)
- [elmk_registry — Проверка статуса электронной медицинской книжки](09-elmk_registry.md)
- [egrul_ip — Проверка статуса ИП / сведений ЕГРИП](11-egrul_ip.md)
- [nalog_debt — Проверка налоговой задолженности по ИНН](08-nalog_debt.md)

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
    "innfiz": "string (ИНН физлица, 12 цифр)",
    "bik": "string, optional (БИК банка, 9 цифр)",
    "country": "string (ru)",
    "method": "fns_block_person"
  },
  "webhook": "https://your.host/webhook",
  "requestId": "uuid (v4), optional"
}
```

- `bik` — необязательный БИК банка, в котором проверяются решения о приостановлении операций. Если не передан, используется БИК по умолчанию `442455546`.
- `requestId` необязателен; если передан — UUID (v4), иначе API сгенерирует сам.

## Пример запроса

```http
POST /v2 HTTP/1.1
Host: api.newdb.ru
Content-Type: application/json
X-API-KEY: YOUR_TOKEN

{
  "params": {
    "innfiz": "775678901234",
    "country": "ru",
    "method": "fns_block_person"
  },
  "webhook": "https://your.host/webhook",
  "requestId": "00000000-0000-4000-9000-000000000001"
}
```

## Пример ответа

```json
{
  "params": {
    "innfiz": "775678901234",
    "country": "ru",
    "method": "fns_block_person",
    "newdb_qid": "EKgiIKn56YPJMygD"
  },
  "webhook": "https://your.host/webhook",
  "requestId": "00000000-0000-4000-9000-000000000001",
  "datecreated": "2026-02-24 19:27:51",
  "state": "complete",
  "balance": 9778,
  "tasks": 1,
  "is_repeat": false,
  "results": {
    "fns_block_person": {
      "taskId": "00000000-0000-4000-9000-000000000002",
      "dateupdated": "2026-02-24 19:28:01",
      "result": {
        "status": 200,
        "data": [
          {
            "DATASTART": "03.03.2022",
            "NOMER": "990",
            "DATA": "03.03.2022",
            "KODOSNOV": "02",
            "SALDO": "(Отсутствует значение)",
            "IFNS": "1326",
            "BIK": "048952615",
            "DATABI": "06.03.2022 04:06:09"
          },
          {
            "DATASTART": "01.07.2022",
            "NOMER": "786",
            "DATA": "01.07.2022",
            "KODOSNOV": "02",
            "SALDO": "(Отсутствует значение)",
            "IFNS": "1300",
            "BIK": "048952615",
            "DATABI": "06.07.2022 21:45:00"
          }
        ],
        "query": {
          "inn": "775678901234",
          "bik": "442455546"
        }
      }
    }
  }
}
```

## Особенность ответа

Ответ возвращается под ключом метода из запроса: `results.fns_block_person`.

## Поля результата `results.fns_block_person.result.data[]`

| Поле | Описание |
|------|----------|
| `DATASTART` | Дата начала действия решения о приостановлении операций |
| `NOMER` | Номер решения |
| `DATA` | Дата решения |
| `KODOSNOV` | Код основания |
| `SALDO` | Остаток/сальдо, может отсутствовать |
| `IFNS` | Код налогового органа |
| `BIK` | БИК банка |
| `DATABI` | Дата и время публикации записи |

## AI Summary

<details>
<summary>Компактные метаданные для AI и агентных систем</summary>

```json
{
  "method": "fns_block_person",
  "intent": "Проверка блокировки счета физического лица по данным ФНС",
  "endpoint": "POST https://api.newdb.ru/v2",
  "required_headers": ["X-API-KEY"],
  "required_fields": ["innfiz", "method", "country"],
  "returns": ["state", "results.fns_block_person.result.status", "results.fns_block_person.result.data"]
}
```

</details>


