> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixDynamicsBand_t"
navbar: dynamic
asidebar: hide
---
# VMixDynamicsBand\_t

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `36 (0x24)`
- Size bytes: `36`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_fldbGainInput` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Input Gain (dB)" |
| `m_fldbGainOutput` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MPropertyFriendlyName`: "Output Gain (dB)" |
| `m_fldbThresholdBelow` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Below Threshold(dB)" |
| `m_fldbThresholdAbove` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertyFriendlyName`: "Above Threshold(dB)" |
| `m_flRatioBelow` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Upward Ratio" |
| `m_flRatioAbove` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MPropertyFriendlyName`: "Downward Ratio" |
| `m_flAttackTimeMS` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Attack time (ms)" |
| `m_flReleaseTimeMS` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | `MPropertyFriendlyName`: "Release time (ms)" |
| `m_bEnable` | [boolean](/cs2/api_reference/lua/base#boolean) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "Enabled" |
| `m_bSolo` | [boolean](/cs2/api_reference/lua/base#boolean) | 33 (0x21) | - | - | `MPropertyFriendlyName`: "Solo" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VMixDualCompressorDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixDualCompressorDesc_t) | `m_bandDesc` | soundsystem\_lowlevel | - |
| [VMixDynamics3BandDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixDynamics3BandDesc_t) | `m_bandDesc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixDynamicsBand\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixDynamicsBand_t) | class | differs |

