> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixDelayDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixDelayDesc\_t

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
| `m_feedbackFilter` | [VMixFilterDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixFilterDesc_t) | 0 (0x00) | - | - | - |
| `m_bEnableFilter` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `m_flDelay` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flDirectGain` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flDelayGain` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flFeedbackGain` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flWidth` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixDelayProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDelayProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixDelayDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixDelayDesc_t) | class | differs |

