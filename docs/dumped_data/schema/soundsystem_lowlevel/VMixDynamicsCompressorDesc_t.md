> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixDynamicsCompressorDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixDynamicsCompressorDesc\_t

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_fldbOutputGain` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Output Gain (dB)" |
| `m_fldbCompressionThreshold` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MPropertyFriendlyName`: "Threshold (dB)" |
| `m_fldbKneeWidth` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Knee Width (dB)" |
| `m_flCompressionRatio` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertyFriendlyName`: "Compression Ratio" |
| `m_flAttackTimeMS` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Attack time (ms)" |
| `m_flReleaseTimeMS` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MPropertyFriendlyName`: "Release time (ms)" |
| `m_flRMSTimeMS` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Threshold detection time (ms)" |
| `m_flWetMix` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | `MPropertyFriendlyName`: "Dry/Wet" |
| `m_flSCHighPassFreq` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "SideChain Highpass" |
| `m_bPeakMode` | [boolean](/cs2/api_reference/lua/base#boolean) | 36 (0x24) | - | - | `MPropertyFriendlyName`: "Peak mode" |
| `m_bAutoMakeupGain` | [boolean](/cs2/api_reference/lua/base#boolean) | 37 (0x25) | - | - | `MPropertyFriendlyName`: "Auto Make-up Gain" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixDynamicsCompressorProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDynamicsCompressorProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixDynamicsCompressorDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixDynamicsCompressorDesc_t) | class | differs |

