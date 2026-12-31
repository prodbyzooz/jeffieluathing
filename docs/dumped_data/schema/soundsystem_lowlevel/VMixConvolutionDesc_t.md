> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixConvolutionDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixConvolutionDesc\_t

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_fldbGain` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "gain of wet signal (dB)"<br />`MPropertyAttributeRange`: "-36 3" |
| `m_flPreDelayMS` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MPropertyFriendlyName`: "Pre-delay (ms)" |
| `m_flWetMix` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Dry/Wet" |
| `m_fldbLow` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertyFriendlyName`: "Low EQ gain (dB)"<br />`MPropertyAttributeRange`: "-24 24" |
| `m_fldbMid` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Mid EQ gain (dB)"<br />`MPropertyAttributeRange`: "-24 24" |
| `m_fldbHigh` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MPropertyFriendlyName`: "High EQ gain (dB)"<br />`MPropertyAttributeRange`: "-24 24" |
| `m_flLowCutoffFreq` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Low Cutoff Freq (Hz)" |
| `m_flHighCutoffFreq` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | `MPropertyFriendlyName`: "High Cutoff Freq (Hz)" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixConvolutionProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixConvolutionProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixConvolutionDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixConvolutionDesc_t) | class | differs |

