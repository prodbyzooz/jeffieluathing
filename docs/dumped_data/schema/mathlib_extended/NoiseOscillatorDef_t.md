> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NoiseOscillatorDef_t"
navbar: dynamic
asidebar: hide
---
# NoiseOscillatorDef\_t

Schema class in module `mathlib_extended`.

## Summary

- Kind: `class`
- Module: `mathlib_extended`
- Size: `12 (0x0C)`
- Size bytes: `12`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flPhase` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | `MPropertyAttributeRange`: "0 1" |
| `m_flFrequency` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MPropertyAttributeRange`: "biased 0.001 100" |
| `m_flAmplitude` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyAttributeRange`: "-10 10" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [NoiseStreamDef\_t](/cs2/dumped_data/schema/mathlib_extended/NoiseStreamDef_t) | `m_Oscillators` | mathlib\_extended | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | mathlib\_extended | [NoiseOscillatorDef\_t](/deadlock/dumped_data/schema/mathlib_extended/NoiseOscillatorDef_t) | class | differs |

