> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ProtoCoordSizeParams_t"
navbar: dynamic
asidebar: hide
---
# ProtoCoordSizeParams\_t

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
| `coord_integer_bits` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `coord_fractional_bits` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `coord_integer_bits_mp` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `coord_fractional_bits_mp` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `normal_fractional_bits` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `angle_bits` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSVCMsg\_FlattenedSerializer](/cs2/dumped_data/protobuf/netmessages/CSVCMsg_FlattenedSerializer) | `coord_size_params` | netmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [ProtoCoordSizeParams\_t](/deadlock/dumped_data/protobuf/netmessages/ProtoCoordSizeParams_t) | class | differs |

