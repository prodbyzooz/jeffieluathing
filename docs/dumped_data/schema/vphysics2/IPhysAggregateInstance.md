> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "IPhysAggregateInstance"
navbar: dynamic
asidebar: hide
---
# IPhysAggregateInstance

Schema class in module `vphysics2`.

## Summary

- Kind: `class`
- Module: `vphysics2`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `IPhysicsBodyList`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [IPhysicsBodyList](/cs2/dumped_data/schema/vphysics2/IPhysicsBodyList) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pSkeleton` | void\*? | 8 (0x08) | - | - | - |
| `m_bIsAxisAligned` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |

## Inherited Fields From IPhysicsBodyList

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CModelState](/cs2/dumped_data/schema/client/CModelState) | `m_pVPhysicsAggregate` | client | - |
| [CModelState](/cs2/dumped_data/schema/server/CModelState) | `m_pVPhysicsAggregate` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | vphysics2 | [IPhysAggregateInstance](/deadlock/dumped_data/schema/vphysics2/IPhysAggregateInstance) | class | differs |

