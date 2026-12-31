> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMessage_UtilMsg_Response"
navbar: dynamic
asidebar: hide
---
# CUserMessage\_UtilMsg\_Response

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
| `crc2` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `item_count2` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `crc_part` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `crc_part2` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `client_timestamp` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `platform` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `itemdetails` | [CUserMessage\_UtilMsg\_Response\_ItemDetail](/cs2/dumped_data/protobuf/usermessages/CUserMessage_UtilMsg_Response_ItemDetail)\[\] | - | - | - | - |
| `itemgroup` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `total_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `total_count2` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMessage\_UtilMsg\_Response](/deadlock/dumped_data/protobuf/usermessages/CUserMessage_UtilMsg_Response) | class | differs |

