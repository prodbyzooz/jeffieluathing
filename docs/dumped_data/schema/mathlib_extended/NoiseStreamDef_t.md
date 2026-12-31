> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NoiseStreamDef_t"
navbar: dynamic
asidebar: hide
---
# NoiseStreamDef\_t

Schema class in module `mathlib_extended`.

## Summary

- Kind: `class`
- Module: `mathlib_extended`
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
| `m_nType` | [NoiseStreamType\_t](/cs2/dumped_data/schema/mathlib_extended/NoiseStreamType_t) | 0 (0x00) | - | - | - |
| `m_nModifier` | [NoiseStreamModifier\_t](/cs2/dumped_data/schema/mathlib_extended/NoiseStreamModifier_t) | 4 (0x04) | - | - | - |
| `m_nTurbulence` | [NoiseStreamTurbulence\_t](/cs2/dumped_data/schema/mathlib_extended/NoiseStreamTurbulence_t) | 8 (0x08) | - | - | - |
| `m_flOutputMin` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertyAttributeRange`: "-10000 10000" |
| `m_flOutputMax` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertyAttributeRange`: "-10000 10000" |
| `m_flScale` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MPropertyAttributeRange`: "biased 0.001 100" |
| `m_vOffsetRate` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 24 (0x18) | - | - | - |
| `m_flOffset` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | `MPropertyAttributeRange`: "-1000 1000" |
| `m_nOctaves` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | `MPropertyAttributeRange`: "1 4" |
| `m_flTurbulenceScale` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | `MPropertyAttributeRange`: "0 10" |
| `m_flTurbulenceMix` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | `MPropertyAttributeRange`: "0 1" |
| `m_Oscillators` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[NoiseOscillatorDef\_t](/cs2/dumped_data/schema/mathlib_extended/NoiseOscillatorDef_t)&gt; | 56 (0x38) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNoiseStreamData](/cs2/dumped_data/schema/client/CNoiseStreamData) | `m_Stream` | client | - |
| [CNoiseStreamData](/cs2/dumped_data/schema/server/CNoiseStreamData) | `m_Stream` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | mathlib\_extended | [NoiseStreamDef\_t](/deadlock/dumped_data/schema/mathlib_extended/NoiseStreamDef_t) | class | differs |

