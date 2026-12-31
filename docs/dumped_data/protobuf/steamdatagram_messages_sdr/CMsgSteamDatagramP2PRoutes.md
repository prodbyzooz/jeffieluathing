> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramP2PRoutes"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramP2PRoutes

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
| `relay_clusters` | [CMsgSteamDatagramP2PRoutes\_RelayCluster](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramP2PRoutes_RelayCluster)\[\] | - | - | - | - |
| `routes` | [CMsgSteamDatagramP2PRoutes\_Route](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramP2PRoutes_Route)\[\] | - | - | - | - |
| `revision` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramP2PRoutes](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramP2PRoutes) | class | differs |

