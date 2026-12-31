> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CEngineGotvSyncPacket"
navbar: dynamic
asidebar: hide
---
# CEngineGotvSyncPacket

Protobuf message in module `engine_gcmessages`.

## Summary

- Kind: `message`
- Module: `engine_gcmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `match_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `instance_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `signupfragment` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `currentfragment` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tickrate` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `tick` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rtdelay` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `rcvage` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `keyframe_interval` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `cdndelay` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_GotvSyncPacket](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_GotvSyncPacket) | `data` | cstrike15\_gcmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | engine\_gcmessages | [CEngineGotvSyncPacket](/deadlock/dumped_data/protobuf/engine_gcmessages/CEngineGotvSyncPacket) | class | differs |

