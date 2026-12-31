> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixVocoderDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixVocoderDesc\_t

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
| `m_nBandCount` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flBandwidth` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_fldBModGain` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flFreqRangeStart` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flFreqRangeEnd` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_fldBUnvoicedGain` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flAttackTimeMS` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flReleaseTimeMS` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_nDebugBand` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_bPeakMode` | [boolean](/cs2/api_reference/lua/base#boolean) | 36 (0x24) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixVocoderProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixVocoderProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixVocoderDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixVocoderDesc_t) | class | differs |

