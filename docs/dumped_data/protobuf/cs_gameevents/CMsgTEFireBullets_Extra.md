> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgTEFireBullets_Extra"
navbar: dynamic
asidebar: hide
---
# CMsgTEFireBullets\_Extra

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
| `aim_punch` | [QAngle](/cs2/api_reference/mathlib/angle#qangle)? | - | - | - | - |
| `attack_tick_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `attack_tick_frac` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `render_tick_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `render_tick_frac` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `inaccuracy_move` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `inaccuracy_air` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgTEFireBullets](/cs2/dumped_data/protobuf/cs_gameevents/CMsgTEFireBullets) | `extra` | cs\_gameevents | - |

