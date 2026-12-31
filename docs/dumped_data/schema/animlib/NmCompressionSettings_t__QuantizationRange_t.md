> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NmCompressionSettings_t::QuantizationRange_t"
navbar: dynamic
asidebar: hide
---
# NmCompressionSettings\_t::QuantizationRange\_t

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `8 (0x08)`
- Size bytes: `8`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flRangeStart` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flRangeLength` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmFloatChannelData.ChannelSettings\_t](/cs2/dumped_data/schema/animlib/CNmFloatChannelData::ChannelSettings_t) | `m_range` | animlib | - |
| [NmCompressionSettings\_t](/cs2/dumped_data/schema/animlib/NmCompressionSettings_t) | `m_translationRangeX` | animlib | - |
| [NmCompressionSettings\_t](/cs2/dumped_data/schema/animlib/NmCompressionSettings_t) | `m_translationRangeY` | animlib | - |
| [NmCompressionSettings\_t](/cs2/dumped_data/schema/animlib/NmCompressionSettings_t) | `m_translationRangeZ` | animlib | - |
| [NmCompressionSettings\_t](/cs2/dumped_data/schema/animlib/NmCompressionSettings_t) | `m_scaleRange` | animlib | - |
| [NmFloatCurveCompressionSettings\_t](/cs2/dumped_data/schema/animlib/NmFloatCurveCompressionSettings_t) | `m_range` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [NmCompressionSettings\_t::QuantizationRange\_t](/deadlock/dumped_data/schema/animlib/NmCompressionSettings_t::QuantizationRange_t) | class | differs |

