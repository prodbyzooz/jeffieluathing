> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgServerNetworkStats_Player"
navbar: dynamic
asidebar: hide
---
# CMsgServerNetworkStats\_Player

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
| `steamid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `remote_addr` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `ping_avg_ms` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `packet_loss_pct` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `is_bot` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `loss_in` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `loss_out` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `engine_latency_ms` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgServerNetworkStats](/cs2/dumped_data/protobuf/netmessages/CMsgServerNetworkStats) | `players` | netmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [CMsgServerNetworkStats\_Player](/deadlock/dumped_data/protobuf/netmessages/CMsgServerNetworkStats_Player) | class | differs |

