> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixDynamics3BandDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixDynamics3BandDesc\_t

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `144 (0x90)`
- Size bytes: `144`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_fldbGainOutput` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flRMSTimeMS` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_fldbKneeWidth` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flDepth` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flWetMix` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flTimeScale` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flLowCutoffFreq` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flHighCutoffFreq` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_bPeakMode` | [boolean](/cs2/api_reference/lua/base#boolean) | 32 (0x20) | - | - | - |
| `m_bandDesc` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[VMixDynamicsBand\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixDynamicsBand_t), 3&gt; | 36 (0x24) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixDynamics3BandProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDynamics3BandProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixDynamics3BandDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixDynamics3BandDesc_t) | class | differs |

