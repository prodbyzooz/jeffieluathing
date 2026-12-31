> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDataGCCStrike15_v2_TournamentGroup"
navbar: dynamic
asidebar: hide
---
# CDataGCCStrike15\_v2\_TournamentGroup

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
| `groupid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `desc` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `picks__deprecated` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `teams` | [CDataGCCStrike15\_v2\_TournamentGroupTeam](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CDataGCCStrike15_v2_TournamentGroupTeam)\[\] | - | - | - | - |
| `stage_ids` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `picklockuntiltime` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `pickableteams` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `points_per_pick` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `picks` | [CDataGCCStrike15\_v2\_TournamentGroup\_Picks](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CDataGCCStrike15_v2_TournamentGroup_Picks)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDataGCCStrike15\_v2\_TournamentSection](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CDataGCCStrike15_v2_TournamentSection) | `groups` | cstrike15\_gcmessages | - |

