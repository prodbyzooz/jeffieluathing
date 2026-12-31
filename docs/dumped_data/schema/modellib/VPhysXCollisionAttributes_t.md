> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VPhysXCollisionAttributes_t"
navbar: dynamic
asidebar: hide
---
# VPhysXCollisionAttributes\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `208 (0xD0)`
- Size bytes: `208`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nIncludeDetailLayerCount` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_CollisionGroup` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_InteractAs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 8 (0x08) | - | - | - |
| `m_InteractWith` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 32 (0x20) | - | - | - |
| `m_InteractExclude` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 56 (0x38) | - | - | - |
| `m_DetailLayers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 80 (0x50) | - | - | - |
| `m_CollisionGroupString` | [string](/cs2/api_reference/lua/base#string) | 104 (0x68) | - | - | - |
| `m_InteractAsStrings` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 112 (0x70) | - | - | - |
| `m_InteractWithStrings` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 136 (0x88) | - | - | - |
| `m_InteractExcludeStrings` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 160 (0xA0) | - | - | - |
| `m_DetailLayerStrings` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 184 (0xB8) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VPhysXAggregateData\_t](/cs2/dumped_data/schema/modellib/VPhysXAggregateData_t) | `m_collisionAttributes` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [VPhysXCollisionAttributes\_t](/deadlock/dumped_data/schema/modellib/VPhysXCollisionAttributes_t) | class | differs |

