> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSVCMsg_GameEvent"
navbar: dynamic
asidebar: hide
---
# CSVCMsg\_GameEvent

Protobuf message in module `networkbasetypes`.

## Summary

- Kind: `message`
- Module: `networkbasetypes`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `event_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `eventid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `keys` | [CSVCMsg\_GameEvent\_key\_t](/cs2/dumped_data/protobuf/networkbasetypes/CSVCMsg_GameEvent_key_t)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSVCMsgList\_GameEvents\_event\_t](/cs2/dumped_data/protobuf/networkbasetypes/CSVCMsgList_GameEvents_event_t) | `event` | networkbasetypes | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | networkbasetypes | [CSVCMsg\_GameEvent](/deadlock/dumped_data/protobuf/networkbasetypes/CSVCMsg_GameEvent) | class | differs |

