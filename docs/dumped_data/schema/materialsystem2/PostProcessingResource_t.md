> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PostProcessingResource_t"
navbar: dynamic
asidebar: hide
---
# PostProcessingResource\_t

Schema class in module `materialsystem2`.

## Summary

- Kind: `class`
- Module: `materialsystem2`
- Size: `344 (0x0158)`
- Size bytes: `344`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bHasTonemapParams` | [boolean](/cs2/api_reference/lua/base#boolean) | 0 (0x00) | - | - | - |
| `m_toneMapParams` | [PostProcessingTonemapParameters\_t](/cs2/dumped_data/schema/materialsystem2/PostProcessingTonemapParameters_t) | 4 (0x04) | - | - | - |
| `m_bHasBloomParams` | [boolean](/cs2/api_reference/lua/base#boolean) | 64 (0x40) | - | - | - |
| `m_bloomParams` | [PostProcessingBloomParameters\_t](/cs2/dumped_data/schema/materialsystem2/PostProcessingBloomParameters_t) | 68 (0x44) | - | - | - |
| `m_bHasVignetteParams` | [boolean](/cs2/api_reference/lua/base#boolean) | 204 (0xCC) | - | - | - |
| `m_vignetteParams` | [PostProcessingVignetteParameters\_t](/cs2/dumped_data/schema/materialsystem2/PostProcessingVignetteParameters_t) | 208 (0xD0) | - | - | - |
| `m_bHasLocalContrastParams` | [boolean](/cs2/api_reference/lua/base#boolean) | 244 (0xF4) | - | - | - |
| `m_localConstrastParams` | [PostProcessingLocalContrastParameters\_t](/cs2/dumped_data/schema/materialsystem2/PostProcessingLocalContrastParameters_t) | 248 (0xF8) | - | - | - |
| `m_nColorCorrectionVolumeDim` | [number](/cs2/api_reference/lua/base#number) | 268 (0x010C) | - | - | - |
| `m_colorCorrectionVolumeData` | [value.View](/cs2/api_reference/engine/value#valueview) | 272 (0x0110) | - | - | - |
| `m_bHasColorCorrection` | [boolean](/cs2/api_reference/lua/base#boolean) | 288 (0x0120) | - | - | - |
| `m_bHasFogScatteringParams` | [boolean](/cs2/api_reference/lua/base#boolean) | 289 (0x0121) | - | - | - |
| `m_fogScatteringParams` | [PostProcessingFogScatteringParameters\_t](/cs2/dumped_data/schema/materialsystem2/PostProcessingFogScatteringParameters_t) | 292 (0x0124) | - | - | - |
| `m_bHasLocalExposureParams` | [boolean](/cs2/api_reference/lua/base#boolean) | 324 (0x0144) | - | - | - |
| `m_localExposureParams` | [PostProcessingLocalExposureParameters\_t](/cs2/dumped_data/schema/materialsystem2/PostProcessingLocalExposureParameters_t) | 328 (0x0148) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | materialsystem2 | [PostProcessingResource\_t](/deadlock/dumped_data/schema/materialsystem2/PostProcessingResource_t) | class | differs |

