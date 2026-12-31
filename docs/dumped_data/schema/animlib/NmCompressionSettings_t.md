> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NmCompressionSettings_t"
navbar: dynamic
asidebar: hide
---
# NmCompressionSettings\_t

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_translationRangeX` | [NmCompressionSettings\_t.QuantizationRange\_t](/cs2/dumped_data/schema/animlib/NmCompressionSettings_t::QuantizationRange_t) | 0 (0x00) | - | - | - |
| `m_translationRangeY` | [NmCompressionSettings\_t.QuantizationRange\_t](/cs2/dumped_data/schema/animlib/NmCompressionSettings_t::QuantizationRange_t) | 8 (0x08) | - | - | - |
| `m_translationRangeZ` | [NmCompressionSettings\_t.QuantizationRange\_t](/cs2/dumped_data/schema/animlib/NmCompressionSettings_t::QuantizationRange_t) | 16 (0x10) | - | - | - |
| `m_scaleRange` | [NmCompressionSettings\_t.QuantizationRange\_t](/cs2/dumped_data/schema/animlib/NmCompressionSettings_t::QuantizationRange_t) | 24 (0x18) | - | - | - |
| `m_nTrackReadOffset` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_constantRotation` | [Quaternion](/cs2/api_reference/mathlib/quaternion#quaternion-1) | 48 (0x30) | - | - | - |
| `m_bIsRotationStatic` | [boolean](/cs2/api_reference/lua/base#boolean) | 64 (0x40) | - | - | - |
| `m_bIsTranslationStatic` | [boolean](/cs2/api_reference/lua/base#boolean) | 65 (0x41) | - | - | - |
| `m_bIsScaleStatic` | [boolean](/cs2/api_reference/lua/base#boolean) | 66 (0x42) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmClip](/cs2/dumped_data/schema/animlib/CNmClip) | `m_trackCompressionSettings` | animlib | - |
| [CNmFloatChannelData.ChannelSettings\_t](/cs2/dumped_data/schema/animlib/CNmFloatChannelData::ChannelSettings_t) | `m_range` | animlib | - |
| [NmFloatCurveCompressionSettings\_t](/cs2/dumped_data/schema/animlib/NmFloatCurveCompressionSettings_t) | `m_range` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [NmCompressionSettings\_t](/deadlock/dumped_data/schema/animlib/NmCompressionSettings_t) | class | differs |

