---
title: "vin_check — Проверка транспортного средства по VIN (Госуслуги)"
description: "Метод NEWDB vin_check проверяет сведения о ТС через Госуслуги: нахождение в розыске, ограничения на регистрацию, залоги в ФНП, розыск ПТС и технические данные."
---

# vin_check — Проверка транспортного средства по VIN (Госуслуги)

POST `https://api.newdb.ru/v2`

Метод выполняет официальную онлайн-проверку транспортного средства через форму портала Госуслуг ([gosuslugi.ru/600308/1/form](https://www.gosuslugi.ru/600308/1/form)).

Метод в режиме реального времени проверяет:

1. **Юридическая чистота и розыск**:
   - Нахождение в розыске (`is_wanted`, `wanted_text`);
   - Розыск ПТС и специальной продукции (`has_pts_wanted`, `wanted_pts_text`).
2. **Ограничения на регистрационные действия**:
   - Наличие запретов и ограничений ГИБДД/ФССП (`has_restrictions`, `restrictions_text`, `restrictions_details`).
3. **Проверка в Федеральной нотариальной палате (ФНП)**:
   - Нахождение ТС в залоге (`is_pledged`, `pledge_text`, `pledge_details`).
4. **Технические данные и идентификация**:
   - VIN, номер кузова/кабины, номер шасси/рамы, марка, модель, год выпуска, цвет, мощность двигателя (л.с. и кВт), объем двигателя, категория ТС, экологический класс, масса.

---

**Раздел:** [Имущество](index.md)

## Связанные страницы

- [Обзор раздела имущество](index.md)
- [pledge_vin — Проверка залога по VIN (ФНП + Федресурс)](03-pledge_vin.md)
- [pledge_property — Проверка залога и обременений по ID (ФНП + Федресурс)](02-pledge_property.md)
- [nspd_cadastr — Получение геоданных по кадастровому номеру](04-nspd_cadastr.md)

---

## Когда использовать

- Комплексная проверка автомобиля перед покупкой, сделкой или автокредитованием.
- Проверка юридической чистоты ТС (отсутствие розыска, ограничений и залогов).
- Проверка залога в реестре Федеральной нотариальной палаты.
- Обогащение карточки транспортного средства техническими характеристиками из базы Госавтоинспекции.

---

## Заголовки

```text
Content-Type: application/json
X-API-KEY: <your_token>
```

---

## Параметры запроса

| Поле | Тип | Обязательный | Описание |
| :--- | :--- | :--- | :--- |
| `vin` | `string` | **Да** | 17-значный идентификационный номер ТС (VIN). Также допускается номер кузова или шасси. |
| `get_screen` | `integer` | Нет | `1` — сделать снимок экрана отчета Госуслуг и вернуть защищенную ссылку на скриншот. `0` — без скриншота (по умолчанию). |

---

## Примеры запросов

### cURL

```bash
curl -X POST https://api.newdb.ru/v2 \
  -H "Content-Type: application/json" \
  -H "X-API-KEY: YOUR_TOKEN" \
  -d '{
    "method": "vin_check",
    "params": {
      "vin": "XTA217030A0000001",
      "get_screen": 0
    }
  }'
```

### Python

```python
import requests

url = "https://api.newdb.ru/v2"
headers = {
    "Content-Type": "application/json",
    "X-API-KEY": "YOUR_TOKEN"
}
payload = {
    "method": "vin_check",
    "params": {
        "vin": "XTA217030A0000001",
        "get_screen": 1
    }
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

### Node.js

```javascript
import axios from 'axios';

const response = await axios.post('https://api.newdb.ru/v2', {
  method: 'vin_check',
  params: {
    vin: 'XTA217030A0000001',
    get_screen: 0
  }
}, {
  headers: {
    'Content-Type': 'application/json',
    'X-API-KEY': 'YOUR_TOKEN'
  }
});

console.log(response.data);
```

---

## Пример успешного ответа (Транспортное средство проверено)

```json
{
  "state": "complete",
  "results": {
    "vin_check": {
      "taskId": "00000000-0000-4000-9000-000000000001",
      "dateupdated": "2026-09-13 22:15:40",
      "result": {
        "status": 200,
        "found": true,
        "data": [
          {
            "vin": "XTA217030A0000001",
            "body_number": "XTA217030A0000001",
            "chassis_number": null,
            "brand_model": "BMW X3",
            "year": "2020",
            "color": "Черный",
            "category": "B",
            "power_hp": "190",
            "power_kw": "140",
            "engine_volume": "1995",
            "engine_type": "Дизельный",
            "eco_class": "Пятый",
            "max_weight": "2420",
            "curb_weight": "1825",
            "is_wanted": false,
            "wanted_text": "Нет",
            "has_restrictions": false,
            "restrictions_text": "Нет",
            "restrictions_details": [],
            "has_pts_wanted": false,
            "wanted_pts_text": "Нет",
            "is_pledged": false,
            "pledge_text": "Нет",
            "pledge_details": [],
            "raw_sections": {
              "technical_data": {
                "Идентификационный номер (VIN)": "XTA217030A0000001",
                "Номер кузова (кабины)": "XTA217030A0000001"
              },
              "legal_clean": {
                "В розыске": "Нет",
                "Ограничения на регистрацию": "Нет",
                "Розыск ПТС": "Нет"
              },
              "fnp_notary": {
                "Находится в залоге": "Нет"
              }
            }
          }
        ]
      }
    }
  },
  "dateupdated": "2026-09-13 22:15:40"
}
```

---

## Пример ответа при обнаружении розыска, ограничений или залога

```json
{
  "state": "complete",
  "results": {
    "vin_check": {
      "taskId": "00000000-0000-4000-9000-000000000002",
      "dateupdated": "2026-09-13 22:15:40",
      "result": {
        "status": 200,
        "found": true,
        "data": [
          {
            "vin": "XTA217030A0000001",
            "body_number": "XTA217030A0000001",
            "chassis_number": null,
            "brand_model": "BMW X3",
            "year": "2020",
            "color": "Черный",
            "is_wanted": true,
            "wanted_text": "Да",
            "has_restrictions": true,
            "restrictions_text": "Запрет на регистрационные действия",
            "restrictions_details": [
              {
                "RestrictionType": "Запрет на регистрационные действия",
                "GIBDDDepart": "ОСП по ЦАО г. Москвы",
                "RestrictionDate": "15.02.2024"
              }
            ],
            "has_pts_wanted": false,
            "wanted_pts_text": "Нет",
            "is_pledged": true,
            "pledge_text": "Находится в залоге",
            "pledge_details": [
              {
                "PledgeNumber": "2023-000-000000-003",
                "PledgeDate": "10.11.2023"
              }
            ]
          }
        ]
      }
    }
  },
  "dateupdated": "2026-09-13 22:15:40"
}
```

---

## Пример ответа, если ТС не найдено

```json
{
  "state": "complete",
  "results": {
    "vin_check": {
      "taskId": "00000000-0000-4000-9000-000000000003",
      "dateupdated": "2026-09-13 22:15:40",
      "result": {
        "status": 200,
        "found": false,
        "data": [],
        "message": "Сведения о ТС не найдены"
      }
    }
  },
  "dateupdated": "2026-09-13 22:15:40"
}
```

---

## Коды ответов

| Код | Описание |
| :--- | :--- |
| `200` | Запрос успешно обработан, результат проверки в `data`. |
| `400` | Ошибка валидации (например, пустой или некорректный VIN). |
| `401` | Неверный или отсутствующий API-ключ `X-API-KEY`. |
| `402` | Недостаточно баланса на аккаунте. |
| `500` | Внутренняя ошибка сервиса или недоступность портала Госуслуг. |
| `503` | Временное ограничение частоты обращений к порталу Госуслуг. |
