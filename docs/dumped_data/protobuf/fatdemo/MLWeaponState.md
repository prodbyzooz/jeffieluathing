> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MLWeaponState"
navbar: dynamic
asidebar: hide
---
# MLWeaponState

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
| `index` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `type` | [protobuf.EWeaponType](/cs2/dumped_data/protobuf/fatdemo/protobuf.EWeaponType)? | - | - | - | - |
| `ammo_clip` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ammo_clip_max` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ammo_reserve` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `state` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `recoil_index` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [MLPlayerState](/cs2/dumped_data/protobuf/fatdemo/MLPlayerState) | `weapons` | fatdemo | - |

