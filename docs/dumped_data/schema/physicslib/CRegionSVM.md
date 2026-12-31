> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CRegionSVM"
navbar: dynamic
asidebar: hide
---
# CRegionSVM

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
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
| `m_Planes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RnPlane\_t](/cs2/dumped_data/schema/physicslib/RnPlane_t)&gt; | 0 (0x00) | - | - | - |
| `m_Nodes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [RnHull\_t](/cs2/dumped_data/schema/physicslib/RnHull_t) | `m_pRegionSVM` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [CRegionSVM](/deadlock/dumped_data/schema/physicslib/CRegionSVM) | class | differs |

