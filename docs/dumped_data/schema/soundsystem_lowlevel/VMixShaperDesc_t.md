> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixShaperDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixShaperDesc\_t

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `20 (0x14)`
- Size bytes: `20`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nShape` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Shape"<br />`MPropertyAttributeRange`: "0 14" |
| `m_fldbDrive` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MPropertyFriendlyName`: "Drive (dB)"<br />`MPropertyAttributeRange`: "0 36" |
| `m_fldbOutputGain` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Output Gain (dB)"<br />`MPropertyAttributeRange`: "-36 0" |
| `m_flWetMix` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertyFriendlyName`: "Dry/Wet" |
| `m_nOversampleFactor` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Oversampling" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixShaperProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixShaperProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixShaperDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixShaperDesc_t) | class | differs |

