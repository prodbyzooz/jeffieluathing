> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMorphBundleData"
navbar: dynamic
asidebar: hide
---
# CMorphBundleData

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flULeftSrc` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flVTopSrc` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_offsets` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 8 (0x08) | - | - | - |
| `m_ranges` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 32 (0x20) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMorphRectData](/cs2/dumped_data/schema/modellib/CMorphRectData) | `m_bundleDatas` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CMorphBundleData](/deadlock/dumped_data/schema/modellib/CMorphBundleData) | class | differs |

