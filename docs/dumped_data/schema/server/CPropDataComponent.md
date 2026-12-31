> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPropDataComponent"
navbar: dynamic
asidebar: hide
---
# CPropDataComponent

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `CEntityComponent`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [CEntityComponent](/cs2/dumped_data/schema/entity2/CEntityComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flDmgModBullet` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flDmgModClub` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flDmgModExplosive` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flDmgModFire` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_iszPhysicsDamageTableName` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `m_iszBasePropData` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |
| `m_nInteractions` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_bSpawnMotionDisabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 52 (0x34) | - | - | - |
| `m_nDisableTakePhysicsDamageSpawnFlag` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_nMotionDisabledSpawnFlag` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |

## Inherited Fields From CEntityComponent

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBreakable](/cs2/dumped_data/schema/server/CBreakable) | `m_CPropDataComponent` | server | - |
| [CBreakableProp](/cs2/dumped_data/schema/server/CBreakableProp) | `m_CPropDataComponent` | server | - |
| [CRagdollProp](/cs2/dumped_data/schema/server/CRagdollProp) | `m_CPropDataComponent` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CPropDataComponent](/cs2/dumped_data/schema/client/CPropDataComponent) | class | - |
| Deadlock | server | [CPropDataComponent](/deadlock/dumped_data/schema/server/CPropDataComponent) | class | differs |

