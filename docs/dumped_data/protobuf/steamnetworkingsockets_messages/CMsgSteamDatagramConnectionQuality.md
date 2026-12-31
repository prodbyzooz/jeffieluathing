> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramConnectionQuality"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramConnectionQuality

Protobuf message in module `steamnetworkingsockets_messages`.

## Summary

- Kind: `message`
- Module: `steamnetworkingsockets_messages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `instantaneous` | [CMsgSteamDatagramLinkInstantaneousStats](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramLinkInstantaneousStats)? | - | - | - | - |
| `lifetime` | [CMsgSteamDatagramLinkLifetimeStats](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramLinkLifetimeStats)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamDatagramConnectionClosed](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionClosed) | `quality_relay` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramConnectionClosed](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionClosed) | `quality_e2e` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramConnectionStatsClientToRouter](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionStatsClientToRouter) | `quality_relay` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramConnectionStatsClientToRouter](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionStatsClientToRouter) | `quality_e2e` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramConnectionStatsP2PClientToRouter](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionStatsP2PClientToRouter) | `quality_relay` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramConnectionStatsP2PClientToRouter](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionStatsP2PClientToRouter) | `quality_e2e` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramConnectionStatsP2PRouterToClient](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionStatsP2PRouterToClient) | `quality_relay` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramConnectionStatsP2PRouterToClient](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionStatsP2PRouterToClient) | `quality_e2e` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramConnectionStatsRouterToClient](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionStatsRouterToClient) | `quality_relay` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramConnectionStatsRouterToClient](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionStatsRouterToClient) | `quality_e2e` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramConnectionStatsRouterToServer](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionStatsRouterToServer) | `quality_relay` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramConnectionStatsRouterToServer](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionStatsRouterToServer) | `quality_e2e` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramConnectionStatsServerToRouter](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionStatsServerToRouter) | `quality_relay` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramConnectionStatsServerToRouter](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionStatsServerToRouter) | `quality_e2e` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramNoConnection](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramNoConnection) | `quality_relay` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramNoConnection](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramNoConnection) | `quality_e2e` | steamdatagram\_messages\_sdr | - |
| [CGameNetworkingUI\_ConnectionState](/cs2/dumped_data/protobuf/steammessages_gamenetworkingui/CGameNetworkingUI_ConnectionState) | `e2e_quality_local` | steammessages\_gamenetworkingui | - |
| [CGameNetworkingUI\_ConnectionState](/cs2/dumped_data/protobuf/steammessages_gamenetworkingui/CGameNetworkingUI_ConnectionState) | `e2e_quality_remote` | steammessages\_gamenetworkingui | - |
| [CGameNetworkingUI\_ConnectionState](/cs2/dumped_data/protobuf/steammessages_gamenetworkingui/CGameNetworkingUI_ConnectionState) | `front_quality_local` | steammessages\_gamenetworkingui | - |
| [CGameNetworkingUI\_ConnectionState](/cs2/dumped_data/protobuf/steammessages_gamenetworkingui/CGameNetworkingUI_ConnectionState) | `front_quality_remote` | steammessages\_gamenetworkingui | - |
| [CMsgSteamSockets\_UDP\_Stats](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_udp/CMsgSteamSockets_UDP_Stats) | `stats` | steamnetworkingsockets\_messages\_udp | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamnetworkingsockets\_messages | [CMsgSteamDatagramConnectionQuality](/deadlock/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramConnectionQuality) | class | differs |

