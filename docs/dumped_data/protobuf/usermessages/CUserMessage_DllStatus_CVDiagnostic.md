> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMessage_DllStatus_CVDiagnostic"
navbar: dynamic
asidebar: hide
---
# CUserMessage\_DllStatus\_CVDiagnostic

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
| `id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `extended` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `value` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `string_value` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CUserMessage\_DllStatus](/cs2/dumped_data/protobuf/usermessages/CUserMessage_DllStatus) | `diagnostics` | usermessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMessage\_DllStatus\_CVDiagnostic](/deadlock/dumped_data/protobuf/usermessages/CUserMessage_DllStatus_CVDiagnostic) | class | differs |

