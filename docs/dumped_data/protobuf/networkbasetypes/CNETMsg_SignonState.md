> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNETMsg_SignonState"
navbar: dynamic
asidebar: hide
---
# CNETMsg\_SignonState

Protobuf message in module `networkbasetypes`.

## Summary

- Kind: `message`
- Module: `networkbasetypes`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `signon_state` | [protobuf.SignonState\_t](/cs2/dumped_data/protobuf/networkbasetypes/protobuf.SignonState_t)? | - | - | - | - |
| `spawn_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `num_server_players` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `players_networkids` | [string](/cs2/api_reference/lua/base#string)\[\] | - | - | - | - |
| `map_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `addons` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | networkbasetypes | [CNETMsg\_SignonState](/deadlock/dumped_data/protobuf/networkbasetypes/CNETMsg_SignonState) | class | differs |

