> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSVCMsgList_GameEvents_event_t"
navbar: dynamic
asidebar: hide
---
# CSVCMsgList\_GameEvents\_event\_t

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
| `tick` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `event` | [CSVCMsg\_GameEvent](/cs2/dumped_data/protobuf/networkbasetypes/CSVCMsg_GameEvent)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSVCMsgList\_GameEvents](/cs2/dumped_data/protobuf/networkbasetypes/CSVCMsgList_GameEvents) | `events` | networkbasetypes | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | networkbasetypes | [CSVCMsgList\_GameEvents\_event\_t](/deadlock/dumped_data/protobuf/networkbasetypes/CSVCMsgList_GameEvents_event_t) | class | differs |

