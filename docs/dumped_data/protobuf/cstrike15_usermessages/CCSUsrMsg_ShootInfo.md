> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSUsrMsg_ShootInfo"
navbar: dynamic
asidebar: hide
---
# CCSUsrMsg\_ShootInfo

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
| `frame_number` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `hitbox_transforms` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform)\[\] | - | - | - | - |
| `shoot_pos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `shoot_dir` | [QAngle](/cs2/api_reference/mathlib/angle#qangle)? | - | - | - | - |

