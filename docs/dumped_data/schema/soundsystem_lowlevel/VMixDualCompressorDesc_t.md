> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixDualCompressorDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixDualCompressorDesc\_t

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `52 (0x34)`
- Size bytes: `52`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flRMSTimeMS` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_fldbKneeWidth` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flWetMix` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_bPeakMode` | [boolean](/cs2/api_reference/lua/base#boolean) | 12 (0x0C) | - | - | - |
| `m_bandDesc` | [VMixDynamicsBand\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixDynamicsBand_t) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixDualCompressorProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDualCompressorProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixDualCompressorDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixDualCompressorDesc_t) | class | differs |

