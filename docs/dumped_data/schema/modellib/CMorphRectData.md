> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMorphRectData"
navbar: dynamic
asidebar: hide
---
# CMorphRectData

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
| `m_nXLeftDst` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nYTopDst` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `m_flUWidthSrc` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flVHeightSrc` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_bundleDatas` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CMorphBundleData](/cs2/dumped_data/schema/modellib/CMorphBundleData)&gt; | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMorphData](/cs2/dumped_data/schema/modellib/CMorphData) | `m_morphRectDatas` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CMorphRectData](/deadlock/dumped_data/schema/modellib/CMorphRectData) | class | differs |

