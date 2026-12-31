> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PostProcessingLocalExposureParameters_t"
navbar: dynamic
asidebar: hide
---
# PostProcessingLocalExposureParameters\_t

Schema class in module `materialsystem2`.

## Summary

- Kind: `class`
- Module: `materialsystem2`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_fShadowOffsetEV` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_fHighlightOffsetEV` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_fSigma` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_fBoostLocalContrast` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PostProcessingResource\_t](/cs2/dumped_data/schema/materialsystem2/PostProcessingResource_t) | `m_localExposureParams` | materialsystem2 | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | materialsystem2 | [PostProcessingLocalExposureParameters\_t](/deadlock/dumped_data/schema/materialsystem2/PostProcessingLocalExposureParameters_t) | class | differs |

