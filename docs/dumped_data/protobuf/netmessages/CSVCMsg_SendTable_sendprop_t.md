> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSVCMsg_SendTable_sendprop_t"
navbar: dynamic
asidebar: hide
---
# CSVCMsg\_SendTable\_sendprop\_t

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
| `type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `var_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `priority` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `dt_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `num_elements` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `low_value` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `high_value` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `num_bits` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSVCMsg\_SendTable](/cs2/dumped_data/protobuf/netmessages/CSVCMsg_SendTable) | `props` | netmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [CSVCMsg\_SendTable\_sendprop\_t](/deadlock/dumped_data/protobuf/netmessages/CSVCMsg_SendTable_sendprop_t) | class | differs |

