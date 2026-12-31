> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixEQFilterDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixEQFilterDesc\_t

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `20 (0x14)`
- Size bytes: `20`
- Parent: `VMixFilterDesc_t`
- Inherited fields: `6`
- Product: Counter-Strike 2

## Inheritance

- [VMixFilterDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixFilterDesc_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nChannelSet` | [VMixFilterChannelSet\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixFilterChannelSet_t) | 16 (0x10) | - | - | - |

## Inherited Fields From VMixFilterDesc\_t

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
| [VMixEQ8Desc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixEQ8Desc_t) | `m_stages` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixEQFilterDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixEQFilterDesc_t) | class | differs |

