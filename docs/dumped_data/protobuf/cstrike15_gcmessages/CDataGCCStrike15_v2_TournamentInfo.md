> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDataGCCStrike15_v2_TournamentInfo"
navbar: dynamic
asidebar: hide
---
# CDataGCCStrike15\_v2\_TournamentInfo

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
| `sections` | [CDataGCCStrike15\_v2\_TournamentSection](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CDataGCCStrike15_v2_TournamentSection)\[\] | - | - | - | - |
| `tournament_event` | [TournamentEvent](/cs2/dumped_data/protobuf/cstrike15_gcmessages/TournamentEvent)? | - | - | - | - |
| `tournament_teams` | [TournamentTeam](/cs2/dumped_data/protobuf/cstrike15_gcmessages/TournamentTeam)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_MatchList](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchList) | `tournamentinfo` | cstrike15\_gcmessages | - |

