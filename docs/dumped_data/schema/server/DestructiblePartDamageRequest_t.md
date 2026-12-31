> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DestructiblePartDamageRequest_t"
navbar: dynamic
asidebar: hide
---
# DestructiblePartDamageRequest\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `60 (0x3C)`
- Size bytes: `60`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nHitGroup` | [HitGroup\_t](/cs2/dumped_data/schema/server/HitGroup_t) | 0 (0x00) | - | - | - |
| `m_nDamageLevel` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nDesiredHealth` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_nDestroyFlags` | [EDestructibleParts\_DestroyParameterFlags](/cs2/dumped_data/schema/server/EDestructibleParts_DestroyParameterFlags) | 12 (0x0C) | - | - | - |
| `m_nDamageType` | [DamageTypes\_t](/cs2/dumped_data/schema/server/DamageTypes_t) | 16 (0x10) | - | - | - |
| `m_flBreakDamage` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flBreakDamageRadius` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_hAttacker` | [value.View](/cs2/api_reference/engine/value#valueview) | 28 (0x1C) | - | - | - |
| `m_vWsBreakDamageOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 32 (0x20) | - | - | - |
| `m_vWsBreakDamageForce` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 44 (0x2C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CTakeDamageInfo](/cs2/dumped_data/schema/server/CTakeDamageInfo) | `m_DestructibleHitGroupRequests` | server | - |
| [CTakeDamageResult](/cs2/dumped_data/schema/server/CTakeDamageResult) | `m_DestructibleHitGroupRequests` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [DestructiblePartDamageRequest\_t](/deadlock/dumped_data/schema/server/DestructiblePartDamageRequest_t) | class | differs |

