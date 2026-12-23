---
title: "fsin_wanted — проверка физлица в розыске ФСИН"
description: "Метод NEWDB fsin ищет физическое лицо в публичном сервисе ФСИН России «Внимание, розыск!» по ФИО, дате рождения и территориальному органу."
---

# fsin_wanted — Проверка физлица в розыске ФСИН

POST `https://api.newdb.ru/v2`

Метод выполняет поиск физического лица в публичном реестре Федеральной службы исполнения наказаний (ФСИН России) «Внимание, розыск!» и возвращает сведения о найденных ориентировках, фотографии, сведения о приговоре и территориальном органе.

**Раздел:** [Физические лица](index.md)

## Связанные страницы

- [Обзор раздела физические лица](index.md)
- [mvd_wanted — Проверка физлица в розыске МВД](13-mvd_wanted.md)
- [terrorist — Проверка по перечням терроризма, экстремизма и ОМУ](12-terrorist.md)
- [fssp_person — Исполнительные производства ФССП](01-fssp_person.md)

## Когда использовать

- Комплексная проверка физического лица на факт нахождения в розыске ФСИН
- Проверка соискателей, сотрудников СБ и комплаенс-контроль
- Проверка заемщиков и контрагентов в рамках due diligence

## Заголовки

```text
Content-Type: application/json
X-API-KEY: <your_token>
```

## Входная схема

```json
{
  "params": {
    "method": "fsin_wanted",
    "fio": "Смирнов Пётр Васильевич",
    "dob": "01.01.1980",
    "territory": "Свердловская область"
  },
  "requestId": "uuid (v4), optional"
}
```

`requestId` необязателен; если передан — UUID (v4), иначе API сгенерирует сам.

## Параметры запроса

| Поле | Тип | Обязательное | Описание |
| --- | --- | --- | --- |
| `params.method` | `string` | Да | Идентификатор метода: `fsin_wanted` (устаревший алиас `fsin` также поддерживается). |
| `params.fio` | `string` | Да* | Полное ФИО (например, `Смирнов Пётр Васильевич`). *Либо раздельные поля `lastname` и `firstname`. |
| `params.lastname` | `string` | Нет | Фамилия. |
| `params.firstname` | `string` | Нет | Имя. |
| `params.secondname` | `string` | Нет | Отчество. |
| `params.dob` | `string` | Да | Дата рождения в формате `DD.MM.YYYY` или `YYYY-MM-DD`. Без неё запрос отклоняется с ошибкой `Отсутствует обязательный параметр: dob`. |
| `params.territory` | `string` | Нет | Территориальный орган ФСИН (наименование региона или код, например `3448` / `Свердловская область`). По умолчанию поиск по всей РФ. |
| `params.get_details` | `boolean` | Нет | Догружать ли детали ориентировки (полноразмерное фото и текст приговора/статьи). По умолчанию `true`. |

## Пример запроса

```json
{
  "requestId": "00000000-0000-4000-a000-000030000001",
  "params": {
    "method": "fsin_wanted",
    "fio": "Смирнов Пётр Васильевич"
  }
}
```

## Пример ответа

```json
{
  "requestId": "00000000-0000-4000-a000-000030000001",
  "taskId": "task-uuid",
  "params": {
    "method": "fsin_wanted",
    "fio": "Смирнов Пётр Васильевич"
  },
  "status": "success",
  "results": {
    "fsin_wanted": {
      "taskId": "task-uuid",
      "dateupdated": "2026-09-17 13:34:45",
      "result": {
        "status": 200,
        "found": true,
        "total": 1,
        "query": {
          "fio": "Смирнов Пётр Васильевич",
          "dob": "",
          "territory": "",
          "territory_title": ""
        },
        "source": "https://fsin.gov.ru/criminal/",
        "transport": "http",
        "data": [
          {
            "fio": "Смирнов Пётр Васильевич",
            "birth_date": "01.01.1980",
            "birth_place": "Московская область, г. Подольск",
            "publish_date": "17.09.2026",
            "title": "Ориентировка Смирнов Пётр Васильевич",
            "territorial_organ": "Свердловская область (ГУФСИН)",
            "federal_organ": "Уральский федеральный округ",
            "thumbnail": "https://fsin.gov.ru/upload/iblock/example/thumb.jpg",
            "image": "https://fsin.gov.ru/upload/iblock/example/photo.png",
            "detail_url": "https://fsin.gov.ru/criminal/index.php?ELEMENT_ID=000001",
            "element_id": "000001",
            "raw_text": "Смирнов Пётр Васильевич, 01.01.1980 г.р., уроженец Московская область, г. Подольск",
            "crime_info": "Осужден 01.01.2020 приговором Н-ского районного суда по п. \"а\", \"б\",\"в\" ч. 2 ст. 158 УК РФ срок осуждения 5 лет лишения свободы",
            "match": "exact",
            "dob_match": null
          }
        ]
      }
    }
  }
}
```

## Описание полей ответа

| Поле | Тип | Описание |
| --- | --- | --- |
| `status` | `string` | Статус запроса (`success` / `error`). |
| `results.fsin_wanted.result.status` | `integer` | HTTP-статус (`200` при успешном поиске). |
| `results.fsin_wanted.result.found` | `boolean` | `true`, если найдены ориентировки розыска; `false`, если лицо не найдено. |
| `results.fsin_wanted.result.total` | `integer` | Количество найденных ориентировок. |
| `results.fsin_wanted.result.data[].fio` | `string` | ФИО разыскиваемого лица из ориентировки. |
| `results.fsin_wanted.result.data[].birth_date` | `string` | Дата рождения (`DD.MM.YYYY`). |
| `results.fsin_wanted.result.data[].birth_place` | `string` | Место рождения. |
| `results.fsin_wanted.result.data[].publish_date` | `string` | Дата публикации ориентировки на сайте ФСИН. |
| `results.fsin_wanted.result.data[].title` | `string` | Заголовок ориентировки. |
| `results.fsin_wanted.result.data[].territorial_organ` | `string` | Территориальный орган, объявивший розыск (ГУФСИН/УФСИН субъекта РФ). |
| `results.fsin_wanted.result.data[].federal_organ` | `string` | Федеральный округ. |
| `results.fsin_wanted.result.data[].image` | `string` | Ссылка на полноразмерную фотографию разыскиваемого. |
| `results.fsin_wanted.result.data[].thumbnail` | `string` | Ссылка на уменьшенную фотографию из списка. |
| `results.fsin_wanted.result.data[].detail_url` | `string` | Прямая ссылка на ориентировку на официальном портале ФСИН. |
| `results.fsin_wanted.result.data[].crime_info` | `string` | Фабула осуждения, суд, дата приговора, статьи УК РФ и срок наказания. |
| `results.fsin_wanted.result.data[].match` | `string` | Тип совпадения ФИО (`exact`, `tokens`, `partial`). |
| `results.fsin_wanted.result.data[].dob_match` | `boolean/null` | Совпадение даты рождения при указании `dob` в запросе. |

## Совместимость с форматом ZB (`format=zb`)

Метод `fsin` полностью поддерживается конвертерами формата ZB (`format=zb`):
- Преобразуется в стандартный реестровый ответ (`Реестр: "fsin"`, `Найден: true/false`, `Записи: [...]`).
- Автоматически включается в комплексные отчеты физических лиц `flcheck_report` (блок 21 `fsin`) и карточку `person` (`РозыскФСИН: true/false`).
