> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSource1LegacyGameEventList_descriptor_t"
navbar: dynamic
asidebar: hide
---
# CMsgSource1LegacyGameEventList\_descriptor\_t

Protobuf message in module `gameevents`.

## Summary

- Kind: `message`
- Module: `gameevents`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `eventid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `keys` | [CMsgSource1LegacyGameEventList\_key\_t](/cs2/dumped_data/protobuf/gameevents/CMsgSource1LegacyGameEventList_key_t)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSource1LegacyGameEventList](/cs2/dumped_data/protobuf/gameevents/CMsgSource1LegacyGameEventList) | `descriptors` | gameevents | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | gameevents | [CMsgSource1LegacyGameEventList\_descriptor\_t](/deadlock/dumped_data/protobuf/gameevents/CMsgSource1LegacyGameEventList_descriptor_t) | class | differs |

