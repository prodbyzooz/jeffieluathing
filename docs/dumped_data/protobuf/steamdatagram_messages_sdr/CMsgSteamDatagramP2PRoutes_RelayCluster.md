> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramP2PRoutes_RelayCluster"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramP2PRoutes\_RelayCluster

Protobuf message in module `steamdatagram_messages_sdr`.

## Summary

- Kind: `message`
- Module: `steamdatagram_messages_sdr`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `pop_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_ms` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `score_penalty` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `session_relay_routing_token` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamDatagramP2PRoutes](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramP2PRoutes) | `relay_clusters` | steamdatagram\_messages\_sdr | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramP2PRoutes\_RelayCluster](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramP2PRoutes_RelayCluster) | class | differs |

