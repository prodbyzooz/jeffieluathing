> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMorphData"
navbar: dynamic
asidebar: hide
---
# CMorphData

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
| `m_morphRectDatas` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CMorphRectData](/cs2/dumped_data/schema/modellib/CMorphRectData)&gt; | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMorphSetData](/cs2/dumped_data/schema/modellib/CMorphSetData) | `m_morphDatas` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CMorphData](/deadlock/dumped_data/schema/modellib/CMorphData) | class | differs |

