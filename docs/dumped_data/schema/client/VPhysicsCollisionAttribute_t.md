> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VPhysicsCollisionAttribute_t"
navbar: dynamic
asidebar: hide
---
# VPhysicsCollisionAttribute\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nInteractsAs` | [integer](/cs2/api_reference/lua/base#integer) | 8 (0x08) | - | - | - |
| `m_nInteractsWith` | [integer](/cs2/api_reference/lua/base#integer) | 16 (0x10) | - | - | - |
| `m_nInteractsExclude` | [integer](/cs2/api_reference/lua/base#integer) | 24 (0x18) | - | - | - |
| `m_nEntityId` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_nOwnerId` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_nHierarchyId` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_nDetailLayerMask` | [number](/cs2/api_reference/lua/base#number) | 42 (0x2A) | - | - | - |
| `m_nDetailLayerMaskType` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_nTargetDetailLayer` | [number](/cs2/api_reference/lua/base#number) | 45 (0x2D) | - | - | - |
| `m_nCollisionGroup` | [number](/cs2/api_reference/lua/base#number) | 46 (0x2E) | - | - | - |
| `m_nCollisionFunctionMask` | [number](/cs2/api_reference/lua/base#number) | 47 (0x2F) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCollisionProperty](/cs2/dumped_data/schema/client/CCollisionProperty) | `m_collisionAttribute` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [VPhysicsCollisionAttribute\_t](/cs2/dumped_data/schema/server/VPhysicsCollisionAttribute_t) | class | - |
| Deadlock | client | [VPhysicsCollisionAttribute\_t](/deadlock/dumped_data/schema/client/VPhysicsCollisionAttribute_t) | class | differs |

