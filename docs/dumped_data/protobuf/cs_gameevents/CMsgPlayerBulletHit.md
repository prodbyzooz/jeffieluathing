> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgPlayerBulletHit"
navbar: dynamic
asidebar: hide
---
# CMsgPlayerBulletHit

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
| `attacker_slot` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `victim_slot` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `victim_pos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `hit_group` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `damage` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `penetration_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `is_kill` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `through_smoke` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |

