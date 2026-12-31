> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDataGCCStrike15_v2_MatchInfo"
navbar: dynamic
asidebar: hide
---
# CDataGCCStrike15\_v2\_MatchInfo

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
| `matchid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `matchtime` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `watchablematchinfo` | [WatchableMatchInfo](/cs2/dumped_data/protobuf/cstrike15_gcmessages/WatchableMatchInfo)? | - | - | - | - |
| `roundstats_legacy` | [CMsgGCCStrike15\_v2\_MatchmakingServerRoundStats](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingServerRoundStats)? | - | - | - | - |
| `roundstatsall` | [CMsgGCCStrike15\_v2\_MatchmakingServerRoundStats](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingServerRoundStats)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_MatchList](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchList) | `matches` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchListTournamentOperatorMgmt](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchListTournamentOperatorMgmt) | `matches` | cstrike15\_gcmessages | - |

