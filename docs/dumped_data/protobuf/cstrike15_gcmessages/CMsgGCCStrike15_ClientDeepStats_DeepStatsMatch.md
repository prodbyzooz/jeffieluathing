> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgGCCStrike15_ClientDeepStats_DeepStatsMatch"
navbar: dynamic
asidebar: hide
---
# CMsgGCCStrike15\_ClientDeepStats\_DeepStatsMatch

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
| `player` | [DeepPlayerStatsEntry](/cs2/dumped_data/protobuf/cstrike15_gcmessages/DeepPlayerStatsEntry)? | - | - | - | - |
| `events` | [DeepPlayerMatchEvent](/cs2/dumped_data/protobuf/cstrike15_gcmessages/DeepPlayerMatchEvent)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_ClientDeepStats](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_ClientDeepStats) | `matches` | cstrike15\_gcmessages | - |

