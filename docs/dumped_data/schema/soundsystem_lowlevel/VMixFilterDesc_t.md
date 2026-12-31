> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixFilterDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixFilterDesc\_t

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_fldbGain` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flCutoffFreq` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flQ` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_nFilterType` | [VMixFilterType\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixFilterType_t) | 12 (0x0C) | - | - | - |
| `m_nFilterSlope` | [VMixFilterSlope\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixFilterSlope_t) | 13 (0x0D) | - | - | - |
| `m_bEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 14 (0x0E) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixFilterProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixFilterProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |
| [VMixAutoFilterDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixAutoFilterDesc_t) | `m_filter` | soundsystem\_lowlevel | - |
| [VMixBoxverbDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixBoxverbDesc_t) | `m_filterType` | soundsystem\_lowlevel | - |
| [VMixDelayDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixDelayDesc_t) | `m_feedbackFilter` | soundsystem\_lowlevel | - |
| [VMixEQFilterDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixEQFilterDesc_t) | - | soundsystem\_lowlevel | class |
| [VMixModDelayDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixModDelayDesc_t) | `m_feedbackFilter` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixFilterDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixFilterDesc_t) | class | differs |

