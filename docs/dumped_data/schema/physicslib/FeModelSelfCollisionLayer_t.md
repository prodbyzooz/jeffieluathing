> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeModelSelfCollisionLayer_t"
navbar: dynamic
asidebar: hide
---
# FeModelSelfCollisionLayer\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_Nodes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 8 (0x08) | - | - | - |
| `m_flParentReaction` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_nFlags` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_nEndIdx` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 40 (0x28) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_SelfCollisionLayers` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeModelSelfCollisionLayer\_t](/deadlock/dumped_data/schema/physicslib/FeModelSelfCollisionLayer_t) | class | differs |

