> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDataGCCStrike15_v2_TournamentMatchDraft"
navbar: dynamic
asidebar: hide
---
# CDataGCCStrike15\_v2\_TournamentMatchDraft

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
| `event_stage_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `team_id_0` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `team_id_1` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `maps_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `maps_current` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `team_id_start` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `team_id_veto1` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `team_id_pickn` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `drafts` | [CDataGCCStrike15\_v2\_TournamentMatchDraft\_Entry](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CDataGCCStrike15_v2_TournamentMatchDraft_Entry)\[\] | - | - | - | - |
| `vote_mapid_0` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `vote_mapid_1` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `vote_mapid_2` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `vote_mapid_3` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `vote_mapid_4` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `vote_mapid_5` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `vote_starting_side` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `vote_phase` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `vote_phase_start` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `vote_phase_length` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPreMatchInfoData](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CPreMatchInfoData) | `draft` | cstrike15\_gcmessages | - |

