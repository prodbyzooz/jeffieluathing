> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVMixDataOffset"
navbar: dynamic
asidebar: hide
---
# CVMixDataOffset

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `4 (0x04)`
- Size bytes: `4`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nOffset` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixCommand](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixCommand) | `m_nOutputSubmix` | soundsystem\_lowlevel | - |
| [CVMixCommand](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixCommand) | `m_nInputSubmix0` | soundsystem\_lowlevel | - |
| [CVMixCommand](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixCommand) | `m_nInputSubmix1` | soundsystem\_lowlevel | - |
| [CVMixCommand](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixCommand) | `m_nInputValue0` | soundsystem\_lowlevel | - |
| [CVMixCommand](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixCommand) | `m_nInputValue1` | soundsystem\_lowlevel | - |
| [CVMixControlMeter](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixControlMeter) | `m_nValueIndex` | soundsystem\_lowlevel | - |
| [CVMixConvolutionProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixConvolutionProcessorDesc) | `m_paramImpulseResponse` | soundsystem\_lowlevel | - |
| [CVMixGraphInput](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixGraphInput) | `m_nOffset` | soundsystem\_lowlevel | - |
| [CVMixNameInputMeter](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixNameInputMeter) | `m_nValueIndex` | soundsystem\_lowlevel | - |
| [CVMixParameterBool](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterBool) | `m_offset` | soundsystem\_lowlevel | - |
| [CVMixParameterEffectName](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterEffectName) | `m_offset` | soundsystem\_lowlevel | - |
| [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | `m_offset` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramTransmission` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioHybridReverbProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioHybridReverbProcessorDesc) | `m_paramReverbTime` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioPathingProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioPathingProcessorDesc) | `m_paramArrayPathingEQ` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioPathingProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioPathingProcessorDesc) | `m_paramArrayPathingCoefficients` | soundsystem\_lowlevel | - |
| [VMixPointerFixupEntry\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixPointerFixupEntry_t) | `m_offset` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [CVMixDataOffset](/deadlock/dumped_data/schema/soundsystem_lowlevel/CVMixDataOffset) | class | differs |

