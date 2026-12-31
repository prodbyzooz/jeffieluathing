> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSVCMsg_GameEvent_key_t"
navbar: dynamic
asidebar: hide
---
# CSVCMsg\_GameEvent\_key\_t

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
| `type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `val_string` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `val_float` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `val_long` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `val_short` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `val_byte` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `val_bool` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `val_uint64` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSVCMsg\_GameEvent](/cs2/dumped_data/protobuf/networkbasetypes/CSVCMsg_GameEvent) | `keys` | networkbasetypes | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | networkbasetypes | [CSVCMsg\_GameEvent\_key\_t](/deadlock/dumped_data/protobuf/networkbasetypes/CSVCMsg_GameEvent_key_t) | class | differs |

