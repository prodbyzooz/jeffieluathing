> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDrawCullingData"
navbar: dynamic
asidebar: hide
---
# CDrawCullingData

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_ConeAxis` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 3&gt; | 0 (0x00) | - | - | - |
| `m_ConeCutoff` | [number](/cs2/api_reference/lua/base#number) | 3 (0x03) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMeshletDescriptor](/cs2/dumped_data/schema/modellib/CMeshletDescriptor) | `m_CullingData` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CDrawCullingData](/deadlock/dumped_data/schema/modellib/CDrawCullingData) | class | differs |

