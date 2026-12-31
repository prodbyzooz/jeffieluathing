> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPreMatchInfoData"
navbar: dynamic
asidebar: hide
---
# CPreMatchInfoData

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
| `predictions_pct` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `draft` | [CDataGCCStrike15\_v2\_TournamentMatchDraft](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CDataGCCStrike15_v2_TournamentMatchDraft)? | - | - | - | - |
| `stats` | [CPreMatchInfoData\_TeamStats](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CPreMatchInfoData_TeamStats)\[\] | - | - | - | - |
| `wins` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ServerReserve](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ServerReserve) | `pre_match_data` | cstrike15\_gcmessages | - |

