> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSource2PlayStatsPackedRecordList"
navbar: dynamic
asidebar: hide
---
# CMsgSource2PlayStatsPackedRecordList

Protobuf message in module `source2_steam_stats`.

## Summary

- Kind: `message`
- Module: `source2_steam_stats`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `record_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `field_defs` | [CMsgSource2PlayStatsPackedRecordList\_FieldDef](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2PlayStatsPackedRecordList_FieldDef)\[\] | - | - | - | - |
| `record_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `uint64_vals` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `uint32_vals` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `uint16_vals` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `uint8_vals` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `int64_vals` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `int32_vals` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `int16_vals` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `int8_vals` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `float64_vals` | [number](/cs2/api_reference/lua/base#number)\[\] | - | - | - | - |
| `float32_vals` | [number](/cs2/api_reference/lua/base#number)\[\] | - | - | - | - |
| `bool_vals` | [boolean](/cs2/api_reference/lua/base#boolean)\[\] | - | - | - | - |
| `string_vals` | [string](/cs2/api_reference/lua/base#string)\[\] | - | - | - | - |
| `low_cardinality_string_vals` | [string](/cs2/api_reference/lua/base#string)\[\] | - | - | - | - |
| `utcdatetime_vals` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `steamidtrustbucket_vals` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `trustbucket_vals` | [CMsgSource2PlayStatsPackedRecordList\_SteamIDList](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2PlayStatsPackedRecordList_SteamIDList)\[\] | - | - | - | - |
| `steamid_vals` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSource2Metrics\_RecordPlayStats\_Notification](/cs2/dumped_data/protobuf/source2_steam_stats/CSource2Metrics_RecordPlayStats_Notification) | `record_types` | source2\_steam\_stats | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | source2\_steam\_stats | [CMsgSource2PlayStatsPackedRecordList](/deadlock/dumped_data/protobuf/source2_steam_stats/CMsgSource2PlayStatsPackedRecordList) | class | differs |

