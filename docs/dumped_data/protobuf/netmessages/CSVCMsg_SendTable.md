> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSVCMsg_SendTable"
navbar: dynamic
asidebar: hide
---
# CSVCMsg\_SendTable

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
| `is_end` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `net_table_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `needs_decoder` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `props` | [CSVCMsg\_SendTable\_sendprop\_t](/cs2/dumped_data/protobuf/netmessages/CSVCMsg_SendTable_sendprop_t)\[\] | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [CSVCMsg\_SendTable](/deadlock/dumped_data/protobuf/netmessages/CSVCMsg_SendTable) | class | differs |

