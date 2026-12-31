> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DataCenterPing"
navbar: dynamic
asidebar: hide
---
# DataCenterPing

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
| `data_center_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_ClientRequestWatchInfoFriends](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_ClientRequestWatchInfoFriends) | `data_center_pings` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchmakingClient2ServerPing](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingClient2ServerPing) | `data_center_pings` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ClientReserve](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ClientReserve) | `gs_ping` | cstrike15\_gcmessages | - |

