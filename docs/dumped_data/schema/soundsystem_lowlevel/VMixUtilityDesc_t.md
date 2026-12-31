> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixUtilityDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixUtilityDesc\_t

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nOp` | [VMixChannelOperation\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixChannelOperation_t) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Channels" |
| `m_flInputPan` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MPropertyFriendlyName`: "Input Pan"<br />`MPropertyAttributeRange`: "-1 1" |
| `m_flOutputBalance` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Output Balance"<br />`MPropertyAttributeRange`: "-1 1" |
| `m_fldbOutputGain` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertyFriendlyName`: "Output Gain (dB)"<br />`MPropertyAttributeRange`: "-36 0" |
| `m_bBassMono` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `m_flBassFreq` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixUtilityProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixUtilityProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixUtilityDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixUtilityDesc_t) | class | differs |

