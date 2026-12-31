> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSUsrMsg_DamagePrediction"
navbar: dynamic
asidebar: hide
---
# CCSUsrMsg\_DamagePrediction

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
| `command_num` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `pellet_idx` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `victim_slot` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `victim_starting_health` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `victim_damage` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `shoot_pos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `shoot_dir` | [QAngle](/cs2/api_reference/mathlib/angle#qangle)? | - | - | - | - |
| `aim_punch` | [QAngle](/cs2/api_reference/mathlib/angle#qangle)? | - | - | - | - |

