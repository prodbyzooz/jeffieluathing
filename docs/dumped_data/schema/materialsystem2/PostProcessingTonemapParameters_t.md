> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PostProcessingTonemapParameters_t"
navbar: dynamic
asidebar: hide
---
# PostProcessingTonemapParameters\_t

Schema class in module `materialsystem2`.

## Summary

- Kind: `class`
- Module: `materialsystem2`
- Size: `60 (0x3C)`
- Size bytes: `60`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flExposureBias` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flShoulderStrength` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flLinearStrength` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flLinearAngle` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flToeStrength` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flToeNum` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flToeDenom` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flWhitePoint` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flLuminanceSource` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flExposureBiasShadows` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_flExposureBiasHighlights` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_flMinShadowLum` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_flMaxShadowLum` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_flMinHighlightLum` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_flMaxHighlightLum` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PostProcessingResource\_t](/cs2/dumped_data/schema/materialsystem2/PostProcessingResource_t) | `m_toneMapParams` | materialsystem2 | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | materialsystem2 | [PostProcessingTonemapParameters\_t](/deadlock/dumped_data/schema/materialsystem2/PostProcessingTonemapParameters_t) | class | differs |

