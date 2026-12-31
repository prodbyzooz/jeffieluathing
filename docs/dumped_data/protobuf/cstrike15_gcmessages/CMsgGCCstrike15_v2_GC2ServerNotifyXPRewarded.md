> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgGCCstrike15_v2_GC2ServerNotifyXPRewarded"
navbar: dynamic
asidebar: hide
---
# CMsgGCCstrike15\_v2\_GC2ServerNotifyXPRewarded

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
| `xp_progress_data` | [XpProgressData](/cs2/dumped_data/protobuf/cstrike15_gcmessages/XpProgressData)\[\] | - | - | - | - |
| `account_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `current_xp` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `current_level` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `upgraded_defidx` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `operation_points_awarded` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `free_rewards` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `xp_trail_remaining` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `xp_trail_xp_needed` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `xp_trail_level` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSUsrMsg\_XpUpdate](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_XpUpdate) | `data` | cstrike15\_usermessages | - |

