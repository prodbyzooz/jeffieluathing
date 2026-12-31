> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixPitchShiftDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixPitchShiftDesc\_t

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
| `m_nGrainSampleCount` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flPitchShift` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nQuality` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_nProcType` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixPitchShiftProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixPitchShiftProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixPitchShiftDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixPitchShiftDesc_t) | class | differs |

