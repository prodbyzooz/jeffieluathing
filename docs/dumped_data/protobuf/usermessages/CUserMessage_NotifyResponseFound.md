> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMessage_NotifyResponseFound"
navbar: dynamic
asidebar: hide
---
# CUserMessage\_NotifyResponseFound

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
| `ent_index` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rule_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `response_value` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `response_concept` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `criteria` | [CUserMessage\_NotifyResponseFound\_Criteria](/cs2/dumped_data/protobuf/usermessages/CUserMessage_NotifyResponseFound_Criteria)\[\] | - | - | - | - |
| `int_criteria_names` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `int_criteria_values` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `float_criteria_names` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `float_criteria_values` | [number](/cs2/api_reference/lua/base#number)\[\] | - | - | - | - |
| `symbol_criteria_names` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `symbol_criteria_values` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `speak_result` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMessage\_NotifyResponseFound](/deadlock/dumped_data/protobuf/usermessages/CUserMessage_NotifyResponseFound) | class | differs |

