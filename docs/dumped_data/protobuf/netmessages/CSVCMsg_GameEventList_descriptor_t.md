> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSVCMsg_GameEventList_descriptor_t"
navbar: dynamic
asidebar: hide
---
# CSVCMsg\_GameEventList\_descriptor\_t

Protobuf message in module `netmessages`.

## Summary

- Kind: `message`
- Module: `netmessages`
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
| `keys` | [CSVCMsg\_GameEventList\_key\_t](/cs2/dumped_data/protobuf/netmessages/CSVCMsg_GameEventList_key_t)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSVCMsg\_GameEventList](/cs2/dumped_data/protobuf/netmessages/CSVCMsg_GameEventList) | `descriptors` | netmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [CSVCMsg\_GameEventList\_descriptor\_t](/deadlock/dumped_data/protobuf/netmessages/CSVCMsg_GameEventList_descriptor_t) | class | differs |

