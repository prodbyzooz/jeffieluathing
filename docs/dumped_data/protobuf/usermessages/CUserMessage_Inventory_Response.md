> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMessage_Inventory_Response"
navbar: dynamic
asidebar: hide
---
# CUserMessage\_Inventory\_Response

Protobuf message in module `usermessages`.

## Summary

- Kind: `message`
- Module: `usermessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `crc` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `item_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `osversion` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `perf_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `client_timestamp` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `platform` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `inventories` | [CUserMessage\_Inventory\_Response\_InventoryDetail](/cs2/dumped_data/protobuf/usermessages/CUserMessage_Inventory_Response_InventoryDetail)\[\] | - | - | - | - |
| `inventories2` | [CUserMessage\_Inventory\_Response\_InventoryDetail](/cs2/dumped_data/protobuf/usermessages/CUserMessage_Inventory_Response_InventoryDetail)\[\] | - | - | - | - |
| `inventories3` | [CUserMessage\_Inventory\_Response\_InventoryDetail](/cs2/dumped_data/protobuf/usermessages/CUserMessage_Inventory_Response_InventoryDetail)\[\] | - | - | - | - |
| `inv_type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `build_version` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `instance` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `start_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMessage\_Inventory\_Response](/deadlock/dumped_data/protobuf/usermessages/CUserMessage_Inventory_Response) | class | differs |

