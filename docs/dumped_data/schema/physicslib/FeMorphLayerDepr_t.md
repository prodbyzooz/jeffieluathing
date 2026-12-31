> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeMorphLayerDepr_t"
navbar: dynamic
asidebar: hide
---
# FeMorphLayerDepr\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `144 (0x90)`
- Size bytes: `144`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_nNameHash` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_Nodes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 16 (0x10) | - | - | - |
| `m_InitPos` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1)&gt; | 40 (0x28) | - | - | - |
| `m_Gravity` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 64 (0x40) | - | - | - |
| `m_GoalStrength` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 88 (0x58) | - | - | - |
| `m_GoalDamping` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 112 (0x70) | - | - | - |
| `m_nFlags` | [number](/cs2/api_reference/lua/base#number) | 136 (0x88) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_MorphLayers` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeMorphLayerDepr\_t](/deadlock/dumped_data/schema/physicslib/FeMorphLayerDepr_t) | class | differs |

