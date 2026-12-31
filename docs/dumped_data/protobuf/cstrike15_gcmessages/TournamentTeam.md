> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TournamentTeam"
navbar: dynamic
asidebar: hide
---
# TournamentTeam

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
| `team_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `team_tag` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `team_flag` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `team_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `players` | [TournamentPlayer](/cs2/dumped_data/protobuf/cstrike15_gcmessages/TournamentPlayer)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDataGCCStrike15\_v2\_TournamentInfo](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CDataGCCStrike15_v2_TournamentInfo) | `tournament_teams` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchList](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchList) | `streams` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ClientHello](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ClientHello) | `my_current_event_teams` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ClientHello](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ClientHello) | `my_current_team` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ServerReserve](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ServerReserve) | `tournament_teams` | cstrike15\_gcmessages | - |

