> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "XpProgressData"
navbar: dynamic
asidebar: hide
---
# XpProgressData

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
| `xp_points` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `xp_category` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCstrike15\_v2\_GC2ServerNotifyXPRewarded](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCstrike15_v2_GC2ServerNotifyXPRewarded) | `xp_progress_data` | cstrike15\_gcmessages | - |
| [PlayerQuestData](/cs2/dumped_data/protobuf/cstrike15_gcmessages/PlayerQuestData) | `xp_progress_data` | cstrike15\_gcmessages | - |

