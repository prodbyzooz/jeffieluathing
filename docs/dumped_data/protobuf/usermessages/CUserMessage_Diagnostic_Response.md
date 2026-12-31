> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMessage_Diagnostic_Response"
navbar: dynamic
asidebar: hide
---
# CUserMessage\_Diagnostic\_Response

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
| `diagnostics` | [CUserMessage\_Diagnostic\_Response\_Diagnostic](/cs2/dumped_data/protobuf/usermessages/CUserMessage_Diagnostic_Response_Diagnostic)\[\] | - | - | - | - |
| `build_version` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `instance` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `start_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `osversion` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `platform` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMessage\_Diagnostic\_Response](/deadlock/dumped_data/protobuf/usermessages/CUserMessage_Diagnostic_Response) | class | differs |

