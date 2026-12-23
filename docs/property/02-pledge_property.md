---
title: "pledge_property — проверка залога по  идентификатору предмета"
description: "Метод NEWDB pledge_property ищет сведения о залогах, лизинге и иных обременениях по  идентификатору предмета в реестре ФНП и Федресурсе."
---

# pledge_property — Проверка залога и обременений по ID (ФНП + Федресурс)

POST `https://api.newdb.ru/v2`

Метод выполняет поиск сведений о залоге, лизинге и других обременениях конкретного предмета по его VIN или идентификатору.  
Используются данные:

- **ФНП** — Реестр уведомлений о залоге движимого имущества;
- **Федресурс** — сообщения о праве залога, договорах лизинга и изменениях к ним.

Поиск осуществляется по параметру `propertyid`, куда можно передать VIN или иной идентификатор предмета залога.

---

**Раздел:** [Имущество](index.md)

## Связанные страницы

- [Обзор раздела имущество](index.md)
- [rosreestr — Проверка объекта недвижимости (Росреестр)](01-rosreestr.md)
- [pledge_vin — Проверка залога и обременений по VIN (ФНП + Федресурс)](03-pledge_vin.md)
- [nspd_cadastr — Получение геоданных по кадастровому номеру](04-nspd_cadastr.md)

## Когда использовать

Используйте метод, когда нужно проверить объект недвижимости, транспорт или сведения о залоге и обременениях.

## Типовые кейсы

- Проверка объекта перед сделкой или выдачей займа
- Получение сведений о залоге, кадастровых данных или геометрии объекта
- Обогащение карточки имущества структурированными данными из внешнего реестра

## Заголовки

```text
Content-Type: application/json
X-API-KEY: <your_token>
```

## Пример запроса (по VIN/ID)

POST /v2 HTTP/1.1  
Host: api.newdb.ru  
Content-Type: application/json  
X-API-KEY: YOUR_TOKEN

```json
{
  "params": {
    "method": "pledge_property",
    "country": "ru",
    "propertyid": "187401"
  },
  "requestId": "00000000-0000-4000-9000-000000000001"
}
```

## Пример ответа (укороченный список `subjects`)

```json
{
  "params": {
    "method": "pledge_property",
    "country": "ru",
    "propertyid": "187401",
    "newdb_qid": "EMULIPOwvrO0MygD"
  },
  "requestId": "00000000-0000-4000-9000-000000000001",
  "datecreated": "2025-12-22 17:21:15",
  "state": "complete",
  "balance": 7975,
  "tasks": 1,
  "is_repeat": false,
  "results": {
    "pledge_property": {
      "result": {
        "status": 200,
        "data": [
          {
            "fnp": [
              {
                "source": "ФНП",
                "registry": "Реестр уведомлений о залоге движимого имущества",
                "message_number_and_date": "2016-000-052966-961 от 11.02.2016",
                "reference_number": "2016-000-052966-961",
                "message_type": "Возникновение залога",
                "pledge_subject_ids_raw": "187401",
                "pledgor": "ОАО \"ГПР №1\"",
                "pledgee": "Акционерный коммерческий банк «Банк Москвы» (открытое акционерное общество)",
                "guid": "00000000-0000-4000-9000-000000000002",
                "fnp_url": "https://www.reestr-zalogov.ru/search/notification/00000000-0000-4000-9000-000000000002"
              },
              {
                "source": "ФНП",
                "registry": "Реестр уведомлений о залоге движимого имущества",
                "message_number_and_date": "2021-006-140820-013 от 05.07.2021",
                "reference_number": "2021-006-140820-013",
                "message_type": "Возникновение залога",
                "pledge_subject_ids_raw": "XUS000000A0000003, 15218-1, 15274-1, ...",
                "pledgor": "АКЦИОНЕРНОЕ ОБЩЕСТВО \"МОРДОВЦЕМЕНТ\"",
                "pledgee": "Публичное акционерное общество «Сбербанк России»",
                "guid": "00000000-0000-4000-9000-000000000003",
                "fnp_url": "https://www.reestr-zalogov.ru/search/notification/00000000-0000-4000-9000-000000000003",
                "json_extra": {
                  "registrationTime": "2021-07-05T12:15:00",
                  "referenceNumber": "2021-006-140820-013",
                  "guid": "00000000-0000-4000-9000-000000000003",
                  "pledgors": [
                    "АКЦИОНЕРНОЕ ОБЩЕСТВО \"МОРДОВЦЕМЕНТ\""
                  ],
                  "pledgees": [
                    "Публичное акционерное общество «Сбербанк России»"
                  ],
                  "subjects": [
                    "XUS000000A0000003",
                    "15218-1",
                    "15274-1",
                    "15276-1",
                    "15275-1",
                    "15278-1",
                    "15279-1",
                    "15282-1",
                    "15283-1",
                    "15286-1"
                  ],
                  "fnpUrl": "https://www.reestr-zalogov.ru/search/notification/00000000-0000-4000-9000-000000000003"
                }
              }
            ],
            "fedresurs": [
              {
                "source": "Федресурс",
                "message_number_and_date": "15261912 от 18.04.2023",
                "message_number": "15261912",
                "message_url": "https://fedresurs.ru/sfactmessages/00000000-0000-4000-9000-000000000004",
                "message_type": "Заключение договора финансовой аренды (лизинга)",
                "lessee": "ООО \"АОН+\"",
                "lessor": "Сведения скрыты",
                "found_in_message": "... 1104338000073, ИНН: 4318004332 Договор: 08634-КРВ-23-АМ-Л от 10.03.2023 Предмет финансовой аренды: , 0106013 Специализированная техника, СТ Основной договор: 187401 ...",
                "links": [
                  {
                    "text": "15261912 от 18.04.2023",
                    "url": "https://fedresurs.ru/sfactmessages/00000000-0000-4000-9000-000000000004"
                  }
                ],
                "encumbrance_guid": "00000000-0000-4000-9000-000000000004",
                "encumbrance_publish_date": "2023-04-18T12:00:30.1",
                "encumbrance_type": "FinancialLeaseContract",
                "encumbrance_highlights_text": "1104338000073, ИНН: 4318004332\nДоговор: 08634-КРВ-23-АМ-Л от 10.03.2023\nПредмет финансовой аренды: , 0106013 Специализированная техника, СТ\nОсновной договор: 187401",
                "encumbrance_message_url": "https://fedresurs.ru/message/00000000-0000-4000-9000-000000000004"
              },
              {
                "source": "Федресурс",
                "message_number_and_date": "30997687 от 01.10.2025",
                "message_number": "30997687",
                "message_url": "https://fedresurs.ru/sfactmessages/00000000-0000-4000-9000-000000000005",
                "message_type": "Изменение договора финансовой аренды (лизинга)",
                "lessee": "ООО \"АОН+\"",
                "lessor": "Сведения скрыты",
                "found_in_message": "... 4318004332 Договор: 08634-КРВ-23-АМ-Л от 10.03.2023 Предмет финансовой аренды: XTA000000C0000004, 0106013 Специализированная техника, СТ Основной договор: 187401 ...",
                "links": [
                  {
                    "text": "30997687 от 01.10.2025",
                    "url": "https://fedresurs.ru/sfactmessages/00000000-0000-4000-9000-000000000005"
                  }
                ],
                "encumbrance_guid": "00000000-0000-4000-9000-000000000005",
                "encumbrance_publish_date": "2025-10-01T05:08:22.487244",
                "encumbrance_type": "ChangeFinancialLeaseContract2",
                "encumbrance_highlights_text": "4318004332\nДоговор: 08634-КРВ-23-АМ-Л от 10.03.2023\nПредмет финансовой аренды: XTA000000C0000004, 0106013 Специализированная техника, СТ\nОсновной договор: 187401",
                "encumbrance_message_url": "https://fedresurs.ru/message/00000000-0000-4000-9000-000000000005"
              }
            ],
            "fnp_urls": [
              "https://www.reestr-zalogov.ru/search/notification/00000000-0000-4000-9000-000000000002",
              "https://www.reestr-zalogov.ru/search/notification/00000000-0000-4000-9000-000000000003"
            ]
          }
        ]
      },
      "dateupdated": "2025-12-22 17:21:29"
    }
  }
}
```

## Пример ответа (данные не найдены)

```json
{
  "state": "complete",
  "results": {
    "pledge_property": {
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
  "method": "pledge_property",
  "intent": "Проверка залога и обременений по идентификатору имущества",
  "endpoint": "POST https://api.newdb.ru/v2",
  "required_headers": ["X-API-KEY"],
  "required_fields": ["propertyid", "method", "country"],
  "returns": ["state", "results.pledge_property.result.status", "results.pledge_property.result.data"]
}
```

</details>


