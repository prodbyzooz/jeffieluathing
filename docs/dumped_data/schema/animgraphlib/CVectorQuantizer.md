> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVectorQuantizer"
navbar: dynamic
asidebar: hide
---
# CVectorQuantizer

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
| `m_centroidVectors` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 0 (0x00) | - | - | - |
| `m_nCentroids` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_nDimensions` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMotionSearchNode](/cs2/dumped_data/schema/animgraphlib/CMotionSearchNode) | `m_quantizer` | animgraphlib | - |
| [CProductQuantizer](/cs2/dumped_data/schema/animgraphlib/CProductQuantizer) | `m_subQuantizers` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CVectorQuantizer](/deadlock/dumped_data/schema/animgraphlib/CVectorQuantizer) | class | differs |

