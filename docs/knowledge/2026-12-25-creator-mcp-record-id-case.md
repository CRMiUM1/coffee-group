---
id: creator-mcp-record-id-case
claim: "Zoho Creator MCP tool getRecordByID requires the path variable spelled exactly `record_ID`; `record_id` is rejected as a missing mandatory path variable"
scope: platform
confidence: verified
target_skill: zoho-pitfalls
proof:
  failing_call: { tool: "mcp__…ZohoCreator_getRecordByID", outcome: "Mandatory path variable \"record_ID\" is not present in tool body in \"path_variables\" object" }
  change: "path_variables key renamed from record_id to record_ID, same record and same report; an optional query_params.fields was also added"
  succeeding_call: { tool: "mcp__…ZohoCreator_getRecordByID", outcome: "ok" }
first_seen: 2026-12-25
analyst: Ruslan Krykun
sessions: ["95398e4c-d6e"]
confirmations: 1
status: new
---

Воспроизводится, если вызвать `getRecordByID` без загруженной схемы инструмента и угадать имя
ключа по образцу соседних (`account_owner_name`, `app_link_name`, `report_link_name` — все в нижнем
регистре). Ошибка говорит, что переменной нет, хотя она передана в другом регистре: смотреть надо
на написание ключа, а не на значение ID.

Проверено: тот же ID записи и тот же отчёт прошли после переименования ключа. Одновременно
добавился `query_params.fields`, но текст ошибки называет только `record_ID`.

Не покрыто: другие инструменты Creator MCP и прямой REST API Creator.
