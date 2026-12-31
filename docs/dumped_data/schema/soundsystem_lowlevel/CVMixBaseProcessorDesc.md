> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVMixBaseProcessorDesc"
navbar: dynamic
asidebar: hide
---
# CVMixBaseProcessorDesc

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
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_nDebugId` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flxfade` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_nChannels` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_bDebugBypass` | [boolean](/cs2/api_reference/lua/base#boolean) | 28 (0x1C) | - | - | - |
| `m_paramEnable` | [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | 32 (0x20) | - | - | - |
| `m_paramMix` | [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | 36 (0x24) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixAutoFilterProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixAutoFilterProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixBoxverb2ProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixBoxverb2ProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixBoxverbProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixBoxverbProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixConvolutionProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixConvolutionProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixDelayProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDelayProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixDiffusorProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDiffusorProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixDualCompressorProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDualCompressorProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixDynamics3BandProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDynamics3BandProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixDynamicsCompressorProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDynamicsCompressorProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixDynamicsProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDynamicsProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixEffectChainProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixEffectChainProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixEnvelopeProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixEnvelopeProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixEQ8ProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixEQ8ProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixFilterProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixFilterProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixFlangerProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixFlangerProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixFreeverbProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixFreeverbProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixModDelayProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixModDelayProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixOscProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixOscProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixPannerProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixPannerProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixPitchShiftProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixPitchShiftProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixPlateReverbProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixPlateReverbProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixPresetDSPProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixPresetDSPProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixShaperProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixShaperProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixSteamAudioHRTFProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioHRTFProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixSteamAudioHybridReverbProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioHybridReverbProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixSteamAudioPathingProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioPathingProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixStereoDelayProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixStereoDelayProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixSubgraphSwitchProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSubgraphSwitchProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixUtilityProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixUtilityProcessorDesc) | - | soundsystem\_lowlevel | class |
| [CVMixVocoderProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixVocoderProcessorDesc) | - | soundsystem\_lowlevel | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [CVMixBaseProcessorDesc](/deadlock/dumped_data/schema/soundsystem_lowlevel/CVMixBaseProcessorDesc) | class | differs |

