> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PhysicsRagdollPose_t"
navbar: dynamic
asidebar: hide
---
# PhysicsRagdollPose\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_RelativeTransforms` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CTransform](/cs2/api_reference/mathlib/transform#ctransform)&gt; | 8 (0x08) | - | - | - |
| `m_hOwner` | [value.View](/cs2/api_reference/engine/value#valueview) | 32 (0x20) | - | - | - |
| `m_bSetFromDebugHistory` | [boolean](/cs2/api_reference/lua/base#boolean) | 36 (0x24) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseAnimGraph](/cs2/dumped_data/schema/server/CBaseAnimGraph) | `m_RagdollPose` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [PhysicsRagdollPose\_t](/cs2/dumped_data/schema/client/PhysicsRagdollPose_t) | class | - |
| Deadlock | server | [PhysicsRagdollPose\_t](/deadlock/dumped_data/schema/server/PhysicsRagdollPose_t) | class | differs |

