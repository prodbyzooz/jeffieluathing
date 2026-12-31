> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSVCMsg_CreateStringTable"
navbar: dynamic
asidebar: hide
---
# CSVCMsg\_CreateStringTable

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
| `name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `num_entries` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `user_data_fixed_size` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `user_data_size` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `user_data_size_bits` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `string_data` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `data_compressed` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `using_varint_bitcounts` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [CSVCMsg\_CreateStringTable](/deadlock/dumped_data/protobuf/netmessages/CSVCMsg_CreateStringTable) | class | differs |

