> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TournamentEvent"
navbar: dynamic
asidebar: hide
---
# TournamentEvent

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
| `event_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `event_tag` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `event_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `event_time_start` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `event_time_end` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `event_public` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `event_stage_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `event_stage_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `active_section_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDataGCCStrike15\_v2\_TournamentInfo](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CDataGCCStrike15_v2_TournamentInfo) | `tournament_event` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ClientHello](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ClientHello) | `my_current_event` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ClientHello](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ClientHello) | `my_current_event_stages` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ServerReserve](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ServerReserve) | `tournament_event` | cstrike15\_gcmessages | - |

