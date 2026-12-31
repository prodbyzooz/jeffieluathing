> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TournamentMatchSetup"
navbar: dynamic
asidebar: hide
---
# TournamentMatchSetup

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
| `team_id_ct` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `team_id_t` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `event_stage_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_MatchmakingStart](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingStart) | `tournament_match` | cstrike15\_gcmessages | - |

