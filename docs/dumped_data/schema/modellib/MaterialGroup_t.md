> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MaterialGroup_t"
navbar: dynamic
asidebar: hide
---
# MaterialGroup\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_materials` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PermModelData\_t](/cs2/dumped_data/schema/modellib/PermModelData_t) | `m_materialGroups` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [MaterialGroup\_t](/deadlock/dumped_data/schema/modellib/MaterialGroup_t) | class | differs |

