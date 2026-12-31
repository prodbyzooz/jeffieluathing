> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMessage_DllStatus"
navbar: dynamic
asidebar: hide
---
# CUserMessage\_DllStatus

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
| `file_report` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `command_line` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `total_files` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `process_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `osversion` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `client_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `diagnostics` | [CUserMessage\_DllStatus\_CVDiagnostic](/cs2/dumped_data/protobuf/usermessages/CUserMessage_DllStatus_CVDiagnostic)\[\] | - | - | - | - |
| `modules` | [CUserMessage\_DllStatus\_CModule](/cs2/dumped_data/protobuf/usermessages/CUserMessage_DllStatus_CModule)\[\] | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMessage\_DllStatus](/deadlock/dumped_data/protobuf/usermessages/CUserMessage_DllStatus) | class | differs |

