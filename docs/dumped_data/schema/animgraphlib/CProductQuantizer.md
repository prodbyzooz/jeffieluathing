> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CProductQuantizer"
navbar: dynamic
asidebar: hide
---
# CProductQuantizer

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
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
| `m_subQuantizers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CVectorQuantizer](/cs2/dumped_data/schema/animgraphlib/CVectorQuantizer)&gt; | 0 (0x00) | - | - | - |
| `m_nDimensions` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMotionSearchDB](/cs2/dumped_data/schema/animgraphlib/CMotionSearchDB) | `m_residualQuantizer` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CProductQuantizer](/deadlock/dumped_data/schema/animgraphlib/CProductQuantizer) | class | differs |

