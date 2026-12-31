> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "GameServerPing"
navbar: dynamic
asidebar: hide
---
# GameServerPing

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
| `ping` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ip` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `instances` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_MatchmakingClient2ServerPing](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingClient2ServerPing) | `gameserverpings` | cstrike15\_gcmessages | - |

