> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CClientMsg_ClientUIEvent"
navbar: dynamic
asidebar: hide
---
# CClientMsg\_ClientUIEvent

Protobuf message in module `clientmessages`.

## Summary

- Kind: `message`
- Module: `clientmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `event` | [protobuf.EClientUIEvent](/cs2/dumped_data/protobuf/clientmessages/protobuf.EClientUIEvent)? | - | - | - | - |
| `ent_ehandle` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `client_ehandle` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `data1` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `data2` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | clientmessages | [CClientMsg\_ClientUIEvent](/deadlock/dumped_data/protobuf/clientmessages/CClientMsg_ClientUIEvent) | class | differs |

