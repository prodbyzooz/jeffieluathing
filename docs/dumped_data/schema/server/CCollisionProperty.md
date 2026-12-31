> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCollisionProperty"
navbar: dynamic
asidebar: hide
---
# CCollisionProperty

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `184 (0xB8)`
- Size bytes: `184`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_collisionAttribute` | [VPhysicsCollisionAttribute\_t](/cs2/dumped_data/schema/server/VPhysicsCollisionAttribute_t) | 16 (0x10) | - | - | - |
| `m_vecMins` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 64 (0x40) | - | - | `MSaveBehavior` |
| `m_vecMaxs` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 76 (0x4C) | - | - | `MSaveBehavior` |
| `m_usSolidFlags` | [number](/cs2/api_reference/lua/base#number) | 90 (0x5A) | - | - | - |
| `m_nSolidType` | [SolidType\_t](/cs2/dumped_data/schema/server/SolidType_t) | 91 (0x5B) | - | - | - |
| `m_triggerBloat` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |
| `m_nSurroundType` | [SurroundingBoundsType\_t](/cs2/dumped_data/schema/server/SurroundingBoundsType_t) | 93 (0x5D) | - | - | - |
| `m_CollisionGroup` | [number](/cs2/api_reference/lua/base#number) | 94 (0x5E) | - | - | - |
| `m_nEnablePhysics` | [number](/cs2/api_reference/lua/base#number) | 95 (0x5F) | - | - | - |
| `m_flBoundingRadius` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `m_vecSpecifiedSurroundingMins` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 100 (0x64) | - | - | - |
| `m_vecSpecifiedSurroundingMaxs` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 112 (0x70) | - | - | - |
| `m_vecSurroundingMaxs` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 124 (0x7C) | - | - | - |
| `m_vecSurroundingMins` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 136 (0x88) | - | - | - |
| `m_vCapsuleCenter1` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 148 (0x94) | - | - | - |
| `m_vCapsuleCenter2` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 160 (0xA0) | - | - | - |
| `m_flCapsuleRadius` | [number](/cs2/api_reference/lua/base#number) | 172 (0xAC) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) | `m_pCollision` | server | - |
| [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) | `m_Collision` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCollisionProperty](/cs2/dumped_data/schema/client/CCollisionProperty) | class | - |
| Deadlock | server | [CCollisionProperty](/deadlock/dumped_data/schema/server/CCollisionProperty) | class | differs |

