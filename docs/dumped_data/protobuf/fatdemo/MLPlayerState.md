> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MLPlayerState"
navbar: dynamic
asidebar: hide
---
# MLPlayerState

Protobuf message in module `fatdemo`.

## Summary

- Kind: `message`
- Module: `fatdemo`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `account_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `player_slot` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `entindex` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `clan` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `team` | [protobuf.ETeam](/cs2/dumped_data/protobuf/fatdemo/protobuf.ETeam)? | - | - | - | - |
| `abspos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `eyeangle` | [QAngle](/cs2/api_reference/mathlib/angle#qangle)? | - | - | - | - |
| `eyeangle_fwd` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `health` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `armor` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `flashed` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `smoked` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `money` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `round_kills` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `round_killhs` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `burning` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `helmet` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `defuse_kit` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `weapons` | [MLWeaponState](/cs2/dumped_data/protobuf/fatdemo/MLWeaponState)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [MLGameState](/cs2/dumped_data/protobuf/fatdemo/MLGameState) | `players` | fatdemo | - |

