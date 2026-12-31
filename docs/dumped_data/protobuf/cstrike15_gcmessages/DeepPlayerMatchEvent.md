> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DeepPlayerMatchEvent"
navbar: dynamic
asidebar: hide
---
# DeepPlayerMatchEvent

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
| `accountid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `match_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `event_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `event_type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `b_playing_ct` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `user_pos_x` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `user_pos_y` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `user_pos_z` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `user_defidx` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `other_pos_x` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `other_pos_y` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `other_pos_z` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `other_defidx` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `event_data` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_ClientDeepStats\_DeepStatsMatch](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_ClientDeepStats_DeepStatsMatch) | `events` | cstrike15\_gcmessages | - |

