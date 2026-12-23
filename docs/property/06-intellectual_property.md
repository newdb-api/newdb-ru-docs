---
title: "intellectual_property — комплексный поиск патентов и товарных знаков (Роспатент / ФИПС)"
description: "Метод NEWDB intellectual_property осуществляет комплексный одновременный поиск зарегистрированных патентов, полезных моделей, программ для ЭВМ, баз данных и товарных знаков в базах Роспатента (ФИПС) по ФИО, компании, бренду или номеру."
---

# intellectual_property — Патенты, товарные знаки и интеллектуальная собственность (Роспатент / ФИПС)

POST `https://api.newdb.ru/v2`

Метод **`intellectual_property`** выполняет оперативный поиск через официальную поисковую платформу Роспатента (**`searchplatform.rospatent.gov.ru`**).

!!! note "Ограничения источника (Товарные знаки)"
    Поиск товарных знаков и заявок (`trademarks`) выполняется через интерфейс **поисковой платформы Роспатента** (`searchplatform.rospatent.gov.ru/trademarks`), а не напрямую по картотеке открытых реестров ФИПС (`www1.fips.ru/registers-doc-view/fips_servlet`):

    - **Индексация новых заявок и регистраций:** `searchplatform.rospatent.gov.ru` индексирует свежие заявки и часть новых регистраций с задержкой относительно карточек `fips.ru`, поэтому для юридически значимой проверки уникальности бренда перед регистрацией рекомендуется дополнительно сверять актуальные бюллетени/реестры ФИПС.
    - **Изобразительные знаки:** обозначения, поданные только в виде изображения (без словесного элемента), не находятся по текстовому запросу.
    - **Сортировка и пагинация:** выдача возвращается в порядке релевантности поисковой платформы Роспатента (по 10 записей на страницу; используйте `limit` от `1` до `100` и `offset` для просмотра следующих страниц).
    - **Статус (`state`):** платформа Роспатента для части зарегистрированных знаков возвращает `"Неизвестен"` вместо `"Действует"` — актуальный юридический статус и делопроизводство доступны по ссылке `public_url` на `www1.fips.ru`.

По умолчанию метод производит **одновременный параллельный поиск сразу по всем категориям** (`search_type: "all"`):

1. **Патенты на изобретения, полезные модели и промышленные образцы** (`patents`): по ФИО автора, патентообладателя или организации.
2. **Программы для ЭВМ, базы данных и топологии интегральных микросхем** (`programs`): по авторам, правообладателям или ключевым словам.
3. **Товарные знаки, знаки обслуживания и заявки на регистрацию** (`trademarks`): по словесному обозначению (названию бренда), заявителю/правообладателю, номеру свидетельства или заявки.

**Раздел:** [Имущество](index.md)

## Связанные страницы

- [Обзор раздела имущество](index.md)
- [intellectual_property в разделе физических лиц](../fiz/18-intellectual_property.md)
- [rosreestr — Проверка объекта недвижимости](01-rosreestr.md)
- [pledge_property — Проверка залога и обременений по ID](02-pledge_property.md)
- [egrul — Сведения ЕГРЮЛ по организации](../legal/04-egrul.md)
- [egrul_ip — Сведения ЕГРИП по индивидуальному предпринимателю](../fiz/11-egrul_ip.md)

## Когда использовать

- **Предварительная проверка прав на бренды и товарные знаки:** первичный скрининг словесных обозначений по базе поисковой платформы Роспатента (для финальной проверки перед регистрацией рекомендуется дополнительно проверять свежие заявки по бюллетеням ФИПС).
- **Оценка нематериальных активов (Due Diligence):** аудит портфеля брендов, товарных знаков и патентов компании перед инвестициями или сделками M&A.
- **Проверка контрагентов и партнеров:** подтверждение реального владения заявленными технологиями, изобретениями, программами ЭВМ и товарными знаками.
- **Проверка квалификации специалистов:** поиск патентов и научных разработок по авторам и ключевым разработчикам.

## Заголовки

```http
Content-Type: application/json
X-API-KEY: <your_token>
```

---

## Параметры запроса

| Параметр | Тип | Обязательный | По умолчанию | Описание |
|---|---|---|---|---|
| `method` | `string` | **Да** | — | Имя метода, всегда `intellectual_property`. |
| `query` | `string` | Нет* | — | Поисковый запрос: ФИО автора/правообладателя, наименование компании или название бренда (от 1 до 1000 символов). |
| `search_type` | `string` | Нет | `"all"` | Режим поиска: `"all"` (все категории), `"patents"` (патенты и образцы), `"trademarks"` (товарные знаки), `"programs"` (программы ЭВМ и БД). |
| `trademark_name` | `string` | Нет | — | Словесное обозначение товарного знака (бренд, название марки). |
| `applicant` | `string` | Нет | — | Наименование заявителя / правообладателя (юридическое лицо, ИП или физлицо). |
| `reg_num` | `string` | Нет | — | Номер государственной регистрации (свидетельства) товарного знака в РФ (например, `833077`). |
| `appl_num` | `string` | Нет | — | Входящий номер заявки на регистрацию в Роспатент (например, `2021720972`). |
| `strict_match` | `boolean` | Нет | авто | Строгое сопоставление по ФИО. Включается автоматически, если `query` — ФИО физлица (2–3 слова кириллицей, без признаков организации); для товарных знаков при этом поиск идёт по полю «Заявитель». Передайте `false`, чтобы получить необработанную выдачу Роспатента. |
| `limit` | `integer` | Нет | `10` | Количество возвращаемых результатов на категорию (от 1 до 100). |
| `offset` | `integer` | Нет | `0` | Смещение для пагинации (целое число >= 0). |

*\* В запросе должен быть передан параметр `query` либо хотя бы один из специализированных параметров товарного знака (`trademark_name`, `reg_num`, `appl_num`, `applicant`).*

---

## Примеры вызова

### 1. Комплексный поиск по всем категориям

```http
POST /v2 HTTP/1.1
Host: api.newdb.ru
Content-Type: application/json
X-API-KEY: YOUR_API_TOKEN

{
  "params": {
    "method": "intellectual_property",
    "query": "Яндекс"
  },
  "requestId": "00000000-0000-4000-8000-000000000001"
}
```

**Пример ответа:**

```json
{
  "requestId": "00000000-0000-4000-8000-000000000001",
  "state": "complete",
  "results": {
    "intellectual_property": {
      "taskId": "task-ip-001",
      "dateupdated": "2026-09-15 10:00:00",
      "result": {
        "status": 200,
        "found": true,
        "data": [
          {
            "id": "RU2853751C1_20251226",
            "category": "Изобретение",
            "type": "patent",
            "document_number": "2853751",
            "kind": "C1",
            "publication_date": "2025.12.26",
            "application_number": "2025106327",
            "filing_date": "2025.03.18",
            "title": "СПОСОБ И СИСТЕМА ДЛЯ ИНИЦИИРОВАНИЯ КОРРЕКТИРУЮЩЕГО ДЕЙСТВИЯ НА КЛИЕНТСКОМ УСТРОЙСТВЕ",
            "language": "ru",
            "inventors": ["Петров Пётр Петрович (RU)"],
            "patentees": ["ООО \"ЯНДЕКС\" (RU)"],
            "public_url": "http://www1.fips.ru/fips_servl/fips_servlet?DB=RUPAT&DocNumber=2853751"
          },
          {
            "id": "RU2024600001ПрЭВМ_20240205",
            "category": "Программа для ЭВМ",
            "type": "integral",
            "document_number": "2024600001",
            "kind": "ПрЭВМ",
            "publication_date": "2024.02.05",
            "application_number": "2024611972",
            "title": "Программа для интеграции «Яндекс»",
            "patentees": ["ОБЩЕСТВО С ОГРАНИЧЕННОЙ ОТВЕТСТВЕННОСТЬЮ «ИСХОДНЫЙ КОД» (RU)"],
            "public_url": "http://www1.fips.ru/fips_servl/fips_servlet?DB=EVM&DocNumber=2024600001"
          },
          {
            "id": "TM_1233122",
            "category": "Товарный знак",
            "type": "trademark",
            "regNum": "1233122",
            "regDate": "20260615",
            "ApplicNum": "2025807932",
            "ExpirDate": "20351002",
            "PublicUR": "http://www1.fips.ru/fips_servl/fips_servlet?DB=RUTM&DocNumber=1233122",
            "public_url": "http://www1.fips.ru/fips_servl/fips_servlet?DB=RUTM&DocNumber=1233122",
            "name": "ЯНДЕКС-01",
            "applicant": "Общество с ограниченной ответственностью ЯНДЕКС",
            "trademarkType": "Регистрация",
            "state": "Неизвестен",
            "image": "https://searchplatform.rospatent.gov.ru/datamart/..."
          }
        ],
        "summary": {
          "total": 30,
          "patents_count": 10,
          "programs_count": 10,
          "trademarks_count": 10
        },
        "patents": [
          /* Массив патентов и полезных моделей */
        ],
        "programs": [
          /* Массив программ для ЭВМ и баз данных */
        ],
        "trademarks": [
          /* Массив товарных знаков */
        ],
        "meta": {
          "query": "Яндекс",
          "search_type": "all",
          "total": 1015,
          "patents_total": 606,
          "programs_total": 289,
          "trademarks_total": 120,
          "count": 30,
          "offset": 0,
          "limit": 10,
          "transport": "http",
          "source_url": "https://searchplatform.rospatent.gov.ru"
        }
      }
    }
  }
}
```

---

## AI Summary

<details>
<summary>Компактные метаданные для AI и агентных систем</summary>

```json
{
  "method": "intellectual_property",
  "intent": "Комплексный поиск зарегистрированных патентов, программ ЭВМ, баз данных и товарных знаков в Роспатенте (ФИПС)",
  "endpoint": "POST https://api.newdb.ru/v2",
  "required_headers": ["X-API-KEY"],
  "required_fields": ["method"],
  "optional_fields": [
    "query",
    "search_type",
    "trademark_name",
    "applicant",
    "reg_num",
    "appl_num",
    "strict_match",
    "limit",
    "offset"
  ],
  "returns": [
    "results.intellectual_property.result.status",
    "results.intellectual_property.result.found",
    "results.intellectual_property.result.data",
    "results.intellectual_property.result.summary",
    "results.intellectual_property.result.patents",
    "results.intellectual_property.result.programs",
    "results.intellectual_property.result.trademarks",
    "results.intellectual_property.result.categories",
    "results.intellectual_property.result.meta"
  ]
}
```

</details>
