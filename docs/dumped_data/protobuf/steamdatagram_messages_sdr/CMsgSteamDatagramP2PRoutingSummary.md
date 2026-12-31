> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramP2PRoutingSummary"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramP2PRoutingSummary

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
| `ice` | [CMsgSteamNetworkingICESessionSummary](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamNetworkingICESessionSummary)? | - | - | - | - |
| `sdr` | [CMsgSteamNetworkingP2PSDRRoutingSummary](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamNetworkingP2PSDRRoutingSummary)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamDatagramConnectionClosed](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionClosed) | `p2p_routing_summary` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramConnectionStatsP2PClientToRouter](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionStatsP2PClientToRouter) | `p2p_routing_summary` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramNoConnection](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramNoConnection) | `p2p_routing_summary` | steamdatagram\_messages\_sdr | - |
| [CGameNetworkingUI\_ConnectionState](/cs2/dumped_data/protobuf/steammessages_gamenetworkingui/CGameNetworkingUI_ConnectionState) | `p2p_routing` | steammessages\_gamenetworkingui | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramP2PRoutingSummary](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramP2PRoutingSummary) | class | differs |

