---
title: "kad_event_monitor — процессуальный контроль дела КАД"
description: "Метод NEWDB kad_event_monitor для непрерывного мониторинга арбитражного дела: снимок (snapshot), хронология событий, риски, дельта изменений и рекомендации."
---

# kad_event_monitor — Процессуальный контроль дела (КАД)

POST `https://api.newdb.ru/v2`

Метод **kad_event_monitor** выполняет специализированный процессуальный мониторинг конкретного арбитражного дела по его номеру в КАД (`kad.arbitr.ru`). 

В отличие от общего поиска дел по ИНН, метод формирует детальный **снимок состояния дела (snapshot)**, извлекает и классифицирует процессуальные события (перерывы в заседаниях, отложения, обеспечительные меры, истребование доказательств, апелляции), автоматически извлекает дату, время, зал и адрес назначенного судебного заседания из текстов актов для добавления в календари юристов, вычисляет процессуальные риски, строит практические рекомендации для юриста и рассчитывает **дельту изменений (delta)** относительно предыдущего снимка.

---

**Раздел:** [Юридические лица](index.md)

## Связанные страницы

- [Обзор раздела юридические лица](index.md)
- [arbitr_legal — Проверка арбитражных дел юрлиц (КАД)](01-arbitr_legal.md)
- [pravo_search — Поиск дел в судах общей юрисдикции (ГАС Правосудие)](../gas/02-pravo_search.md)

## Когда использовать

- Постановка ключевых арбитражных споров компании на регулярный автоматический контроль
- Автоматическая синхронизация арбитражных заседаний с календарями юристов (Google Calendar, Outlook, CRM) с точной датой, временем и залом суда
- Отслеживание критичных событий: назначение даты продолжения после перерыва, отложение разбирательства, вынесение определений об оставлении без движения, принятие обеспечительных мер
- Автоматическое выявление новых документов и заседаний через передачу `previous_snapshot` (расчет дельты)
- Формирование оперативных сводок и рекомендаций для юридического отдела

## Типовые кейсы

- **Ежедневный комплаенс арбитражных процессов:** вызов метода по расписанию для отслеживания новых актов и заседаний.
- **Предотвращение пропуска сроков:** автоматический сигнал при оставлении заявления без движения или объявлении перерыва.
- **Интеграция в CRM/ERP и юридические боты:** получение структурированных событий и готового AI-резюме по спору.

## Заголовки

```http
Content-Type: application/json
X-API-KEY: <your_token>
```

---

## Входная схема (request)

```json
{
  "params": {
    "method": "kad_event_monitor",
    "case_number": "string, обязательный, номер дела в КАД",
    "country": "ru",
    "previous_snapshot": "object, optional, предыдущий объект snapshot для вычисления дельты",
    "ai_check": "boolean, optional, default true, ИИ-интерпретация дела и анализ PDF актов"
  },
  "webhook": "https://your.host/webhook",
  "requestId": "uuid (v4), optional"
}
```

`requestId` необязателен; если передан — UUID (v4), иначе API сгенерирует сам.

### Пояснения к полям

- `method` — обязательное значение `kad_event_monitor`.
- `case_number` — **основное обязательное поле**: номер арбитражного дела в КАД (например, `"А40-123456/2024"`, `"А56-795/2024"`). В запросах необходимо использовать именно имя поля `case_number` — по нему в базе данных NewDB построен оптимизированный частичный индекс для мгновенной выборки истории и дельта-сравнения.
- `country` — код страны (`"ru"`).
- `previous_snapshot` — *(опционально)* объект снимка состояния дела. Если параметр не передан явно, система автоматически подтягивает последний успешный снимок по данному `case_number` из истории запросов, что исключает повторное скачивание уже разобранных PDF и снижает время ответа до 2-3 секунд.
- `ai_check` — *(опционально)* общий выключатель ИИ, как в методах `fssp_*` и `arbitr_*` (по умолчанию `true`). При `false` ИИ не вызывается совсем: `ai_interpretation` приходит со `status: "disabled"`, PDF новых актов не анализируются (`card_pdf_analysis` пустой), детерминированные сигналы и дельта работают как обычно.

---

## Пример запроса

```json
{
  "params": {
    "method": "kad_event_monitor",
    "case_number": "А56-795/2024",
    "country": "ru",
    "ai_check": true
  },
  "requestId": "f83a0011-8022-4091-8abc-000000000001"
}
```

---

## Пример ответа

```json
{
  "params": {
    "method": "kad_event_monitor",
    "case_number": "А56-795/2024",
    "country": "ru",
    "ai_check": true,
    "newdb_qid": "EP0iIP63yfbLMygA"
  },
  "requestId": "f83a0011-8022-4091-8abc-000000000001",
  "datecreated": "2026-08-27 11:34:20",
  "state": "complete",
  "balance": 9800,
  "tasks": 1,
  "is_repeat": false,
  "results": {
    "kad_event_monitor": {
      "taskId": "task-kad-monitor-001",
      "dateupdated": "2026-08-27 11:35:05",
      "result": {
        "status": 200,
        "data": [
          {
            "query_case_number": "А56-795/2024",
            "found": true,
            "snapshot": {
              "case_number": "А40-298016/2025",
              "status": "АС города Москвы",
              "source_url": "https://kad.arbitr.ru/Card/df653c0c-c72e-4f0c-833b-3c3cb21314be",
              "latest_act": {
                "date": "04.06.2026",
                "type": "Определение",
                "signature": "04.06.2026|определение"
              },
              "next_calendar_event": {
                "date": "04.06.2026",
                "description": "Судебное заседание",
                "result": "Отложено",
                "signature": "04.06.2026|судебное заседание|отложено"
              },
              "next_hearing": {
                "date": "10.08.2026",
                "time": "16:20",
                "datetime_iso": "2026-08-10T16:20:00",
                "courtroom": "5029",
                "address": "г. Москва, Большая Тульская, д. 17, этаж 5",
                "type": "Отложенное судебное заседание",
                "is_upcoming": true,
                "is_past": false
              },
              "upcoming_hearings": [
                {
                  "date": "10.08.2026",
                  "time": "16:20",
                  "datetime_iso": "2026-08-10T16:20:00",
                  "courtroom": "5029",
                  "address": "г. Москва, Большая Тульская, д. 17, этаж 5",
                  "type": "Отложенное судебное заседание",
                  "event_date": "04.06.2026",
                  "event_title": "Определение",
                  "event_source": "act"
                }
              ],
              "hearings": [
                {
                  "date": "11.02.2026",
                  "time": "13:10",
                  "courtroom": "5029",
                  "type": "Собеседование и предварительное судебное заседание"
                },
                {
                  "date": "25.03.2026",
                  "time": "09:45",
                  "courtroom": "5029",
                  "type": "Судебное разбирательство"
                },
                {
                  "date": "01.06.2026",
                  "time": "09:45",
                  "courtroom": "5029",
                  "type": "Отложенное судебное заседание"
                },
                {
                  "date": "10.08.2026",
                  "time": "16:20",
                  "courtroom": "5029",
                  "type": "Отложенное судебное заседание"
                }
              ],
              "process_events": [
                {
                  "source": "act",
                  "date": "04.06.2026",
                  "title": "Определение об отложении судебного разбирательства",
                  "result": "",
                  "link": "https://kad.arbitr.ru/Kad/PdfDocument/df653c0c/.../A40-298016-2025_20260604_Opredelenie.pdf",
                  "event_type": "adjournment",
                  "risk": "medium",
                  "recommended_action": "Проверить новую дату заседания и срок представления документов.",
                  "signature": "act|04.06.2026|определение",
                  "has_hearing": true,
                  "hearing": {
                    "date": "10.08.2026",
                    "time": "16:20",
                    "datetime_iso": "2026-08-10T16:20:00",
                    "courtroom": "5029",
                    "address": "г. Москва, Большая Тульская, д. 17, этаж 5",
                    "type": "Отложенное судебное заседание"
                  }
                }
              ],
              "metrics": {
                "acts_count": 6,
                "calendar_events_count": 5,
                "electronic_case_files_count": 12,
                "actionable_events_count": 3,
                "high_risk_events_count": 1,
                "hearing_breaks_count": 0,
                "scheduled_hearings_count": 4,
                "upcoming_hearings_count": 1,
                "has_next_hearing": true,
                "participants_count": 4,
                "has_pdf_ai_analysis": true
              }
            },
            "metrics": {
              "acts_count": 6,
              "calendar_events_count": 5,
              "electronic_case_files_count": 12,
              "actionable_events_count": 3,
              "high_risk_events_count": 1,
              "hearing_breaks_count": 0,
              "scheduled_hearings_count": 4,
              "upcoming_hearings_count": 1,
              "has_next_hearing": true,
              "participants_count": 4,
              "has_pdf_ai_analysis": true
            },
            "interpretation": {
              "scope": "processual_control_only",
              "risk_level": "high",
              "summary": "По делу А40-298016/2025 назначено отложенное судебное заседание на 10.08.2026 в 16:20, зал 5029.",
              "limitations": "Интерпретация построена только по данным карточки КАД и не заменяет анализ полного текста судебных актов юристом."
            },
            "recommended_actions": [
              {
                "event_type": "hearing_scheduled",
                "risk": "high",
                "date": "04.06.2026",
                "action": "Внести в календарь судебное заседание (отложенное разбирательство) на 10.08.2026 в 16:20, зал 5029. Обеспечить явку представителя или направление процессуальных документов."
              },
              {
                "event_type": "adjournment",
                "risk": "medium",
                "date": "04.06.2026",
                "action": "Проверить новую дату заседания и срок представления документов."
              }
            ],
            "delta": {
              "has_previous_snapshot": true,
              "changed": true,
              "summary": "Найдено новых процессуальных событий: 1. Назначено заседание (отложенное судебное заседание): 10.08.2026 в 16:20 (зал 5029).",
              "changes": [
                {
                  "field": "next_hearing",
                  "previous": {
                    "date": "01.06.2026",
                    "time": "09:45",
                    "courtroom": "5029"
                  },
                  "current": {
                    "date": "10.08.2026",
                    "time": "16:20",
                    "courtroom": "5029"
                  }
                }
              ]
            },
            "ai_interpretation": {
              "risk_level": "medium",
              "summary": "Судебный акт первой инстанции вынесен в пользу истца. Требуется контроль срока подачи апелляционной жалобы.",
              "key_findings": [
                "Вынесено итоговое решение суда первой инстанции",
                "Заседаний на будущие даты не назначено"
              ],
              "recommended_actions": [
                "Отслеживать вступление решения в законную силу",
                "Контролировать подачу апелляционных жалоб ответчиком"
              ],
              "deadlines_or_dates": [
                "Срок подачи апелляционной жалобы — 1 месяц со дня изготовления решения в полном объеме"
              ],
              "delta_summary": "Базовый снимок состояния дела",
              "confidence": 0.95,
              "limitations": "Анализ произведен на основании открытых данных карточки дела КАД"
            }
          }
        ]
      }
    }
  }
}
```

---

## Структура ключевых блоков

### 1. `snapshot` (Снимок дела)
- Содержит текущий номер дела, суд, ссылку на карточку `kad.arbitr.ru`, последний судебный акт (`latest_act`), ближайшее заседание (`next_calendar_event`), полный реестр классифицированных событий (`process_events`) и агрегированные счетчики (`metrics`).

### 2. Заседания и планирование в календарь (`next_hearing`, `upcoming_hearings`, `hearings`)
- Метод автоматически извлекает дату, время, зал и адрес назначенного судебного заседания из текстов определений КАД:
  - `date` — дата назначенного заседания (`DD.MM.YYYY`);
  - `time` — время заседания (`HH:MM`);
  - `courtroom` — зал судебного заседания или кабинет (например, `"5029"`);
  - `address` — точный адрес суда и этаж (например, `"г. Москва, Большая Тульская, д. 17, этаж 5"`);
  - `type` — процессуальный тип заседания (`Предварительное судебное заседание`, `Судебное разбирательство`, `Отложенное судебное заседание`, `Собеседование`);
  - `datetime_iso` — метка даты и времени в формате ISO 8601 (`"2026-08-10T16:20:00"`) для мгновенного импорта в Google Calendar, Outlook, Битрикс24 или amoCRM.
- `snapshot.next_hearing`: объект ближайшего заседания с флагами `is_upcoming` / `is_past`.
- `snapshot.upcoming_hearings`: массив всех предстоящих заседаний по делу.
- `snapshot.hearings`: полная хронологическая цепочка заседаний по делу.
- `recommended_actions`: автоматически формирует приоритетную задачу для юриста вида:
  `"Внести в календарь судебное заседание (отложенное разбирательство) на 10.08.2026 в 16:20, зал 5029. Обеспечить явку представителя..."`

### 3. `process_events` (Процессуальные события)
Каждое событие размечается категорией и уровнем процессуального риска:
- `event_type`:
  - `hearing_break` — перерыв в судебном заседании (высокий приоритет: продолжение через несколько дней);
  - `adjournment` — отложение судебного разбирательства;
  - `claim_left_without_motion` — оставление иска без движения (риск возврата документов);
  - `interim_measures` — обеспечительные меры (аресты, запреты);
  - `evidence_request` — истребование доказательств судом;
  - `appeal_or_cassation` — обжалование (апелляция/кассация);
  - `decision_or_ruling` — вынесение решения или определения;
  - `informational` — стандартные процессуальные действия.
- `risk`: `"low"`, `"medium"`, `"high"`.
- `recommended_action`: практическая подсказка для юриста.

### 3. `delta` (Разница относительно предыдущего снимка)
- `changed`: булево значение (`true` / `false`), сигнализирующее о наличии изменений.
- `changes`: список измененных полей (новые события `process_events`, сменившийся статус, новый судебный акт).

### 4. `ai_interpretation` (Юридическое резюме от ИИ)
- Структурированный вывод ИИ-анализа: `risk_level`, `summary`, `key_findings`, `recommended_actions`, `deadlines_or_dates`.

---

## AI Summary

<details>
<summary>Компактные метаданные для AI и агентных систем</summary>

```json
{
  "method": "kad_event_monitor",
  "intent": "Процессуальный контроль и мониторинг изменений по конкретному арбитражному делу КАД",
  "endpoint": "POST https://api.newdb.ru/v2",
  "required_headers": ["X-API-KEY"],
  "required_fields": ["method", "case_number", "country"],
  "optional_fields": ["previous_snapshot", "ai_check", "requestId", "webhook"],
  "returns": [
    "state",
    "results.kad_event_monitor.result.status",
    "results.kad_event_monitor.result.data[0].found",
    "results.kad_event_monitor.result.data[0].snapshot",
    "results.kad_event_monitor.result.data[0].metrics",
    "results.kad_event_monitor.result.data[0].interpretation",
    "results.kad_event_monitor.result.data[0].recommended_actions",
    "results.kad_event_monitor.result.data[0].delta",
    "results.kad_event_monitor.result.data[0].ai_interpretation"
  ]
}
```

</details>
