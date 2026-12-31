> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PhysicsRagdollPose_t"
navbar: dynamic
asidebar: hide
---
# PhysicsRagdollPose\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_RelativeTransforms` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CTransform](/cs2/api_reference/mathlib/transform#ctransform)&gt; | 8 (0x08) | - | - | - |
| `m_hOwner` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 32 (0x20) | - | - | - |
| `m_bSetFromDebugHistory` | [boolean](/cs2/api_reference/lua/base#boolean) | 36 (0x24) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseAnimGraph](/cs2/dumped_data/schema/client/CBaseAnimGraph) | `m_RagdollPose` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [PhysicsRagdollPose\_t](/cs2/dumped_data/schema/server/PhysicsRagdollPose_t) | class | - |
| Deadlock | client | [PhysicsRagdollPose\_t](/deadlock/dumped_data/schema/client/PhysicsRagdollPose_t) | class | differs |

