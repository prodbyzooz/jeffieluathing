> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSUsrMsg_ProcessSpottedEntityUpdate_SpottedEntityUpdate"
navbar: dynamic
asidebar: hide
---
# CCSUsrMsg\_ProcessSpottedEntityUpdate\_SpottedEntityUpdate

Protobuf message in module `cstrike15_usermessages`.

## Summary

- Kind: `message`
- Module: `cstrike15_usermessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `entity_idx` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `class_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `origin_x` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `origin_y` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `origin_z` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `angle_y` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `defuser` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `player_has_defuser` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `player_has_c4` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSUsrMsg\_ProcessSpottedEntityUpdate](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_ProcessSpottedEntityUpdate) | `entity_updates` | cstrike15\_usermessages | - |

