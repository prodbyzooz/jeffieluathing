> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixDynamicsDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixDynamicsDesc\_t

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_fldbGain` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_fldbNoiseGateThreshold` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_fldbCompressionThreshold` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_fldbLimiterThreshold` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_fldbKneeWidth` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flRatio` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flLimiterRatio` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flAttackTimeMS` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flReleaseTimeMS` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flRMSTimeMS` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_flWetMix` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_bPeakMode` | [boolean](/cs2/api_reference/lua/base#boolean) | 44 (0x2C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixDynamicsProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDynamicsProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixDynamicsDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixDynamicsDesc_t) | class | differs |

