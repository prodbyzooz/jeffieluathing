> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgGCCStrike15_ClientDeepStats"
navbar: dynamic
asidebar: hide
---
# CMsgGCCStrike15\_ClientDeepStats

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
| `account_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `range` | [CMsgGCCStrike15\_ClientDeepStats\_DeepStatsRange](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_ClientDeepStats_DeepStatsRange)? | - | - | - | - |
| `matches` | [CMsgGCCStrike15\_ClientDeepStats\_DeepStatsMatch](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_ClientDeepStats_DeepStatsMatch)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSUsrMsg\_DeepStats](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_DeepStats) | `stats` | cstrike15\_usermessages | - |

