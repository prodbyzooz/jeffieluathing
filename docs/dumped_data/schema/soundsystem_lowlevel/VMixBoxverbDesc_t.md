> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixBoxverbDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixBoxverbDesc\_t

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flSizeMax` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flSizeMin` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flComplexity` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flDiffusion` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flModDepth` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flModRate` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_bParallel` | [boolean](/cs2/api_reference/lua/base#boolean) | 24 (0x18) | - | - | - |
| `m_filterType` | [VMixFilterDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixFilterDesc_t) | 28 (0x1C) | - | - | - |
| `m_flWidth` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_flHeight` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_flDepth` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_flFeedbackScale` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_flFeedbackWidth` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_flFeedbackHeight` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_flFeedbackDepth` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_flOutputGain` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_flTaps` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixBoxverb2ProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixBoxverb2ProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |
| [CVMixBoxverbProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixBoxverbProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixBoxverbDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixBoxverbDesc_t) | class | differs |

