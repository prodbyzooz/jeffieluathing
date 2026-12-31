> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgGCCStrike15_v2_MatchmakingGC2ClientReserve"
navbar: dynamic
asidebar: hide
---
# CMsgGCCStrike15\_v2\_MatchmakingGC2ClientReserve

Protobuf message in module `cstrike15_gcmessages`.

## Summary

- Kind: `message`
- Module: `cstrike15_gcmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `serverid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `direct_udp_ip` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `direct_udp_port` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `reservationid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `reservation` | [CMsgGCCStrike15\_v2\_MatchmakingGC2ServerReserve](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ServerReserve)? | - | - | - | - |
| `map` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `server_address` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `gs_ping` | [DataCenterPing](/cs2/dumped_data/protobuf/cstrike15_gcmessages/DataCenterPing)? | - | - | - | - |
| `gs_location_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_ClientRequestJoinFriendData](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_ClientRequestJoinFriendData) | `res` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_ClientRequestJoinServerData](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_ClientRequestJoinServerData) | `res` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ClientAbandon](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ClientAbandon) | `abandoned_match` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ClientHello](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ClientHello) | `ongoingmatch` | cstrike15\_gcmessages | - |

