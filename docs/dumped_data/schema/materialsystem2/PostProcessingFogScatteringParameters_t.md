> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PostProcessingFogScatteringParameters_t"
navbar: dynamic
asidebar: hide
---
# PostProcessingFogScatteringParameters\_t

Schema class in module `materialsystem2`.

## Summary

- Kind: `class`
- Module: `materialsystem2`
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
| `m_fRadius` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_fScale` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_fCubemapScale` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_fVolumetricScale` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_fGradientScale` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_fWaterScale` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_fWaterDensity` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_fWaterDepthBlurRadius` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PostProcessingResource\_t](/cs2/dumped_data/schema/materialsystem2/PostProcessingResource_t) | `m_fogScatteringParams` | materialsystem2 | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | materialsystem2 | [PostProcessingFogScatteringParameters\_t](/deadlock/dumped_data/schema/materialsystem2/PostProcessingFogScatteringParameters_t) | class | differs |

