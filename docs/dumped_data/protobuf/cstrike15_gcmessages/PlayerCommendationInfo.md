> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PlayerCommendationInfo"
navbar: dynamic
asidebar: hide
---
# PlayerCommendationInfo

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
| `cmd_friendly` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `cmd_teaching` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `cmd_leader` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_ClientCommendPlayer](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_ClientCommendPlayer) | `commendation` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ClientHello](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ClientHello) | `commendation` | cstrike15\_gcmessages | - |
| [CSOPersonaDataPublic](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CSOPersonaDataPublic) | `commendation` | cstrike15\_gcmessages | - |

