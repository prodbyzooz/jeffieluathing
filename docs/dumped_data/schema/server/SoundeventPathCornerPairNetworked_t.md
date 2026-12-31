> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SoundeventPathCornerPairNetworked_t"
navbar: dynamic
asidebar: hide
---
# SoundeventPathCornerPairNetworked\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `36 (0x24)`
- Size bytes: `36`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `vP1` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `vP2` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 12 (0x0C) | - | - | - |
| `flPathLengthSqr` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `flP1Pct` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `flP2Pct` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_SoundEventPathCornerEntity](/cs2/dumped_data/schema/client/C_SoundEventPathCornerEntity) | `m_vecCornerPairsNetworked` | client | - |
| [CSoundEventPathCornerEntity](/cs2/dumped_data/schema/server/CSoundEventPathCornerEntity) | `m_vecCornerPairsNetworked` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [SoundeventPathCornerPairNetworked\_t](/deadlock/dumped_data/schema/server/SoundeventPathCornerPairNetworked_t) | class | differs |

