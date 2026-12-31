> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PostProcessingBloomParameters_t"
navbar: dynamic
asidebar: hide
---
# PostProcessingBloomParameters\_t

Schema class in module `materialsystem2`.

## Summary

- Kind: `class`
- Module: `materialsystem2`
- Size: `136 (0x88)`
- Size bytes: `136`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_blendMode` | [BloomBlendMode\_t](/cs2/dumped_data/schema/materialsystem2/BloomBlendMode_t) | 0 (0x00) | - | - | - |
| `m_flBloomStrength` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flScreenBloomStrength` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flBlurBloomStrength` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flBloomThreshold` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flBloomThresholdWidth` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flSkyboxBloomStrength` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flBloomStartValue` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flComputeBloomStrength` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flComputeBloomThreshold` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_flComputeBloomRadius` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_flComputeBloomEffectsScale` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_flComputeBloomLensDirtStrength` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_flComputeBloomLensDirtBlackLevel` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_flBlurWeight` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 5&gt; | 56 (0x38) | - | - | - |
| `m_vBlurTint` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1), 5&gt; | 76 (0x4C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PostProcessingResource\_t](/cs2/dumped_data/schema/materialsystem2/PostProcessingResource_t) | `m_bloomParams` | materialsystem2 | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | materialsystem2 | [PostProcessingBloomParameters\_t](/deadlock/dumped_data/schema/materialsystem2/PostProcessingBloomParameters_t) | class | differs |

