> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CGameNetworkingUI_ConnectionState"
navbar: dynamic
asidebar: hide
---
# CGameNetworkingUI\_ConnectionState

Protobuf message in module `steammessages_gamenetworkingui`.

## Summary

- Kind: `message`
- Module: `steammessages_gamenetworkingui`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `connection_key` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `appid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `connection_id_local` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `identity_local` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `identity_remote` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `connection_state` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `start_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `close_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `close_reason` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `close_message` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `status_loc_token` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `transport_kind` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `sdrpopid_local` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `sdrpopid_remote` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `address_remote` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `p2p_routing` | [CMsgSteamDatagramP2PRoutingSummary](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramP2PRoutingSummary)? | - | - | - | - |
| `ping_interior` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_remote_front` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_default_internet_route` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `e2e_quality_local` | [CMsgSteamDatagramConnectionQuality](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramConnectionQuality)? | - | - | - | - |
| `e2e_quality_remote` | [CMsgSteamDatagramConnectionQuality](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramConnectionQuality)? | - | - | - | - |
| `e2e_quality_remote_instantaneous_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `e2e_quality_remote_lifetime_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `front_quality_local` | [CMsgSteamDatagramConnectionQuality](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramConnectionQuality)? | - | - | - | - |
| `front_quality_remote` | [CMsgSteamDatagramConnectionQuality](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramConnectionQuality)? | - | - | - | - |
| `front_quality_remote_instantaneous_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `front_quality_remote_lifetime_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CGameNetworkingUI\_Message](/cs2/dumped_data/protobuf/steammessages_gamenetworkingui/CGameNetworkingUI_Message) | `connection_state` | steammessages\_gamenetworkingui | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steammessages\_gamenetworkingui | [CGameNetworkingUI\_ConnectionState](/deadlock/dumped_data/protobuf/steammessages_gamenetworkingui/CGameNetworkingUI_ConnectionState) | class | differs |

