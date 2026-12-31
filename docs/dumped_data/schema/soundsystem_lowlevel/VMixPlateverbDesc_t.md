> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixPlateverbDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixPlateverbDesc\_t

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `28 (0x1C)`
- Size bytes: `28`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flPrefilter` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flInputDiffusion1` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flInputDiffusion2` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flDecay` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flDamp` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flFeedbackDiffusion1` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flFeedbackDiffusion2` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixPlateReverbProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixPlateReverbProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixPlateverbDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixPlateverbDesc_t) | class | differs |

