> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgServerPeer"
navbar: dynamic
asidebar: hide
---
# CMsgServerPeer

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
| `player_slot` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `steamid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ipc` | [CMsgIPCAddress](/cs2/dumped_data/protobuf/netmessages/CMsgIPCAddress)? | - | - | - | - |
| `they_hear_you` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `you_hear_them` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `is_listenserver_host` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSVCMsg\_PeerList](/cs2/dumped_data/protobuf/netmessages/CSVCMsg_PeerList) | `peer` | netmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [CMsgServerPeer](/deadlock/dumped_data/protobuf/netmessages/CMsgServerPeer) | class | differs |

