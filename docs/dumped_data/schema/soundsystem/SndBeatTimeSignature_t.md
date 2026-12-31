> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SndBeatTimeSignature_t"
navbar: dynamic
asidebar: hide
---
# SndBeatTimeSignature\_t

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `2 (0x02)`
- Size bytes: `2`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `nNumerator` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Numerator" |
| `nDenominator` | [number](/cs2/api_reference/lua/base#number) | 1 (0x01) | - | - | `MPropertyFriendlyName`: "Denominator" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSndBeatPattern](/cs2/dumped_data/schema/soundsystem/CSndBeatPattern) | `m_timeSignature` | soundsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [SndBeatTimeSignature\_t](/deadlock/dumped_data/schema/soundsystem/SndBeatTimeSignature_t) | class | differs |

