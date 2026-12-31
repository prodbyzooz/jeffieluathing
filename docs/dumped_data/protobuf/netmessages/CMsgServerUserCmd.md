> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgServerUserCmd"
navbar: dynamic
asidebar: hide
---
# CMsgServerUserCmd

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
| `data` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `cmd_number` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `player_slot` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `server_tick_executed` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `client_tick` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `delta_data` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `delta_processed` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSVCMsg\_UserCommands](/cs2/dumped_data/protobuf/netmessages/CSVCMsg_UserCommands) | `commands` | netmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [CMsgServerUserCmd](/deadlock/dumped_data/protobuf/netmessages/CMsgServerUserCmd) | class | differs |

