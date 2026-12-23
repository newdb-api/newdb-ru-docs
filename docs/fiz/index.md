---
title: "Физические лица — методы NEWDB"
description: "Обзор методов NEWDB для проверки физических лиц: ФССП, ФНС, паспорт, банкротство, залоги, арбитраж, ИП и специальные реестры."
---

# Физические лица

Раздел содержит методы NEWDB для проверки физических лиц по ФИО, дате рождения, паспортным данным и ИНН.

## Доступные методы

- [fssp_person](01-fssp_person.md) — исполнительные производства ФССП
- [passport_fns](02-passport_fns.md) — проверка паспорта и получение ИНН через ФНС
- [passport_mvd](03-passport_mvd.md) — проверка паспорта РФ на действительность
- [complex_by_passport](04-complex_by_passport.md) — комплексная проверка по паспорту
- [bankrot_person](05-fedresurs_bankrot.md) — банкротство физлица или ИП через Федресурс
- [pledge_person](06-pledge_person.md) — залоги и обременения по физлицу
- [arbitr_person](07-arbitr_person.md) — арбитражные дела физлица в КАД
- [nalog_debt](08-nalog_debt.md) — налоговая задолженность по ИНН
- [elmk_registry](09-elmk_registry.md) — статус электронной медицинской книжки
- [fns_block_person](10-fns_block_person.md) — блокировки счетов физлица по данным ФНС
- [egrul_ip](11-egrul_ip.md) — сведения ЕГРИП и статус ИП
- [terrorist](12-terrorist.md) — проверка по перечням терроризма, экстремизма и ОМУ
- [mvd_wanted](13-mvd_wanted.md) — проверка физлица в розыске МВД
- [inoagent](14-inoagent.md) — проверка физлица в реестре иностранных агентов Минюста
- [self_employed](15-self_employed.md) — проверка статуса самозанятого (НПД) по ИНН в ФНС
- [fns_mass_founders](16-fns_mass_founders.md) — проверка в реестре массовых учредителей ФНС
- [fns_mass_leaders](17-fns_mass_leaders.md) — проверка в реестре массовых руководителей ФНС
- [intellectual_property](18-intellectual_property.md) — поиск патентов и интеллектуальной собственности (Роспатент / ФИПС)
- [disqual](19-disqual.md) — онлайн-поиск в реестре дисквалифицированных лиц ФНС
- [region_inn](20-region_inn.md) — определение региона и субъекта РФ выдачи ИНН
- [court_arbitration](21-court_arbitration.md) — арбитраж по компаниям физлица (ЕГРЮЛ-связи + КАД, скоринг субсидиарного риска)
- [arbitr_debt_sum](22-arbitr_debt_sum.md) — сумма задолженностей физлица по арбитражным делам КАД
- [corporate_restrictions_person / egrul_untrusted](23-egrul_untrusted.md) — корпоративные запреты, 3-летний запрет (ст. 23 129-ФЗ) и недостоверность сведений ЕГРЮЛ
- [fssp_company](24-fssp_company.md) — исполнительные производства ФССП по связанным компаниям физлица
- [driver_license](25-driver_license.md) — проверка водительского удостоверения (Госуслуги / ГИБДД): статус, категории, срок действия, лишение прав
- [fsin_wanted](26-fsin.md) — поиск физического лица в открытой базе розыска ФСИН России
- [opensanctions](27-opensanctions.md) — санкционный и PEP-скрининг физлиц и организаций (OpenSanctions)
- [contracts_person](28-contracts_person.md) — контракты физлица и ИП в госзакупках (44-ФЗ / 223-ФЗ)
- [fssp_case](29-fssp_case.md) — поиск исполнительного производства ФССП по номеру ИП
- [msp_person / msp_fio](30-msp_person.md) — проверка физлица в реестре получателей поддержки МСП (ФНС)
