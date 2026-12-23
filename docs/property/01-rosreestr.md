---
title: "rosreestr — проверка объекта недвижимости по кадастровому номеру или адресу"
description: "Метод NEWDB rosreestr получает сведения об объекте недвижимости из Росреестра по кадастровому номеру (КН) или текстовому адресу, включая права и обременения."
---

# rosreestr — Проверка объекта недвижимости (Росреестр)

POST `https://api.newdb.ru/v2`

Метод выполняет поиск и получение сведений об объекте недвижимости из Росреестра.  
Поиск можно выполнить:

- по **кадастровому номеру** (например: `77:01:0000000:0001`)
- по **текстовому адресу** (например: `Москва Примерная д.1 кв. 1`)

---

**Раздел:** [Имущество](index.md)

## Связанные страницы

- [Обзор раздела имущество](index.md)
- [pledge_property — Проверка залога и обременений по ID (ФНП + Федресурс)](02-pledge_property.md)
- [pledge_vin — Проверка залога и обременений по VIN (ФНП + Федресурс)](03-pledge_vin.md)
- [nspd_cadastr — Получение геоданных по кадастровому номеру](04-nspd_cadastr.md)

## Когда использовать

Используйте метод, когда нужно проверить объект недвижимости, транспорт или сведения о залоге и обременениях.

## Типовые кейсы

- Проверка объекта перед сделкой или выдачей займа
- Получение сведений о залоге, кадастровых данных или геометрии объекта
- Обогащение карточки имущества структурированными данными из внешнего реестра

## Заголовки

Content-Type: application/json
X-API-KEY: <your_token>

## Входная схема (request)

```json
{
  "params": {
    "address": "string (кадастровый номер или адрес строкой)",
    "method": "rosreestr",
    "country": "ru"
  },
  "webhook": "https://your.host/whook",
  "requestId": "uuid (v4), optional"
}

```

`requestId` необязателен; если передан — UUID (v4), иначе API сгенерирует сам.

## Пример запроса (по кадастровому номеру)

POST /v2 HTTP/1.1
Host: api.newdb.ru
Content-Type: application/json
X-API-KEY: YOUR_TOKEN

```json
{
  "params": {
    "address": "77:01:0000000:0001",
    "method": "rosreestr",
    "country": "ru"
  },
  "webhook":"https://webhook_url/",
  "requestId":"00000000-0000-4000-9000-000000000001"
}
```

## Пример запроса (по адресу)

POST /v2 HTTP/1.1
Host: api.newdb.ru
Content-Type: application/json
X-API-KEY: YOUR_TOKEN

```json
{
  "params": {
    "address": "Москва Примерная д.1 кв. 1",
    "method": "rosreestr",
    "country": "ru"
  },
  "webhook":"https://webhook_url/",
  "requestId":"00000000-0000-4000-9000-000000000002"
}
```

## Пример ответа

```json
{
  "params": {
    "address": "Москва Примерная д.1 кв. 1",
    "method": "rosreestr",
    "country": "ru",
    "newdb_qid": "EOUIIJHP3ZaxMygD"
  },
  "webhook": "https://webhook_url/",
  "requestId": "00000000-0000-4000-9000-000000000002",
  "datecreated": "2025-12-12 16:54:25",
  "state": "complete",
  "balance": 9920,
  "tasks": 1,
  "is_repeat": false,
  "results": {
    "rosreestr": {
      "dateupdated": "2025-12-12 16:55:09",
      "result": {
        "status": 200,
        "data": [
          {
            "objectId": null,
            "databaseName": null,
            "regionKey": null,
            "cadNumber": "77:01:0000000:0001",
            "cadQuarter": "77:01:0000000",
            "status": "1",
            "objType": "002001003000",
            "area": "42.40",
            "address": {
              "region": null,
              "district": null,
              "city": null,
              "cityType": null,
              "urbanDistrict": null,
              "urbanDistrictType": null,
              "sovietVillage": null,
              "sovietVillageType": null,
              "locality": null,
              "localityType": null,
              "street": null,
              "streetType": null,
              "house": null,
              "houseType": null,
              "building": null,
              "buildingType": null,
              "structure": null,
              "structureType": null,
              "apartment": null,
              "apartmentType": null,
              "liter": null,
              "addition": null,
              "address": null,
              "readableAddress": null,
              "fiasGuid": null
            },
            "regDate": "09.04.2014",
            "cancelDate": null,
            "rights": [
              {
                "rightType": "001001000000",
                "rightRegDate": "01.03.2013",
                "rightNumber": "77-77-00/000/2013-001",
                "part": null,
                "ownershipType": null,
                "rightTypeDesc": "Собственность",
                "sharedOwnershipType": false
              }
            ],
            "encumbrances": [
              {
                "startDate": "01.03.2013",
                "encumbranceNumber": "77-77-00/000/2013-002",
                "encumbranceDate": null,
                "type": "022008000000",
                "typeDesc": "Ипотека в силу закона",
                "rightNum": null
              },
              {
                "startDate": "23.08.2021",
                "encumbranceNumber": "77:01:0000000:0001-77/000/2021-2",
                "encumbranceDate": null,
                "type": "022007000000",
                "typeDesc": "Ипотека",
                "rightNum": null
              }
            ],
            "oldNumbers": [
              {
                "numType": "Условный номер",
                "numValue": "77-77-00/000/2012-003"
              },
              {
                "numType": "Инвентарный номер",
                "numValue": "45:000:000:000000000:0001(00001)"
              }
            ],
            "landCategory": null,
            "permittedUse": null,
            "permittedUseByDoc": null,
            "cadCost": "5133262.85",
            "cadCostDate": null,
            "cadCostDeterminationDate": "01.01.2023",
            "cadCostRegistrationDate": "09.12.2023",
            "infoUpdateDate": "06.12.2025",
            "cadEngFIO": null,
            "cadEngCertNumber": null,
            "cadEngPhone": null,
            "floor": null,
            "undergroundFloor": null,
            "levelFloor": "18",
            "ownershipType": null,
            "oksWallMaterial": null,
            "oksCommisioningYear": null,
            "oksYearBuild": null,
            "purpose": "206002000000",
            "childCadNumbers": null,
            "parentCadNumber": null,
            "mainCharacters": [
              {
                "code": "05",
                "description": "Площадь",
                "value": 42.4,
                "unitCode": "012002001000",
                "unitDescription": "кв.м"
              }
            ],
            "objType_text": "Помещение",
            "purpose_text": "Жилое"
          }
        ]
      }
    }
  }
}
```

## Пример ответа (данные не найдены

```json
{
  "state": "complete",
  "results": {
    "rosreestr": {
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
  "method": "rosreestr",
  "intent": "Получение сведений об объекте недвижимости из Росреестра",
  "endpoint": "POST https://api.newdb.ru/v2",
  "required_headers": ["X-API-KEY"],
  "required_fields": ["address", "method", "country"],
  "returns": ["state", "results.rosreestr.result.status", "results.rosreestr.result.data[].rights", "results.rosreestr.result.data[].encumbrances"]
}
```

</details>


