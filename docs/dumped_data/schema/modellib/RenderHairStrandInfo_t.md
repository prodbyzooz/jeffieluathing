> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RenderHairStrandInfo_t"
navbar: dynamic
asidebar: hide
---
# RenderHairStrandInfo\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nGuideHairIndices_nSurfaceTriIndex` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 0 (0x00) | - | - | - |
| `m_vGuideBary_vBaseBary` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 8 (0x08) | - | - | - |
| `m_vRootOffset_flLengthScale` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 16 (0x10) | - | - | - |
| `m_nPackedBaseUv` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 24 (0x18) | - | - | - |
| `m_nPackedSurfaceNormalOs` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_nPackedSurfaceTangentOs` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_nDataOffset_Segments` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CRenderGroom](/cs2/dumped_data/schema/modellib/CRenderGroom) | `m_hairs` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [RenderHairStrandInfo\_t](/deadlock/dumped_data/schema/modellib/RenderHairStrandInfo_t) | class | differs |

