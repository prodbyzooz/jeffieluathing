> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgTEFireBullets"
navbar: dynamic
asidebar: hide
---
# CMsgTEFireBullets

Protobuf message in module `cs_gameevents`.

## Summary

- Kind: `message`
- Module: `cs_gameevents`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `origin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `angles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle)? | - | - | - | - |
| `weapon_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `mode` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `seed` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `player` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `inaccuracy` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `recoil_index` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `spread` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `sound_type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `item_def_index` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `sound_dsp_effect` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ent_origin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `num_bullets_remaining` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `attack_type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `player_inair` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `player_scoped` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `tick` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `extra` | [CMsgTEFireBullets\_Extra](/cs2/dumped_data/protobuf/cs_gameevents/CMsgTEFireBullets_Extra)? | - | - | - | - |

