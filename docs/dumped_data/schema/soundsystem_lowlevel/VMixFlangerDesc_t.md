> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixFlangerDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixFlangerDesc\_t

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
| `m_bPhaseInvert` | [boolean](/cs2/api_reference/lua/base#boolean) | 0 (0x00) | - | - | - |
| `m_flGlideTime` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flDelay` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flOutputGain` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flFeedbackGain` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flFeedforwardGain` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flModRate` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flModDepth` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_bApplyAntialiasing` | [boolean](/cs2/api_reference/lua/base#boolean) | 32 (0x20) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixFlangerProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixFlangerProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixFlangerDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixFlangerDesc_t) | class | differs |

