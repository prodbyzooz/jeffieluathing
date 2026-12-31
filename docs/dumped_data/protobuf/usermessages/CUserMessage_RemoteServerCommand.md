> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMessage_RemoteServerCommand"
navbar: dynamic
asidebar: hide
---
# CUserMessage\_RemoteServerCommand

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
| `command` | [protobuf.CUserMessage\_RemoteServerCommand\_ECommand](/cs2/dumped_data/protobuf/usermessages/protobuf.CUserMessage_RemoteServerCommand_ECommand)? | - | - | - | - |
| `convar` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `value` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMessage\_RemoteServerCommand](/deadlock/dumped_data/protobuf/usermessages/CUserMessage_RemoteServerCommand) | class | differs |

