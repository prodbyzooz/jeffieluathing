> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVMixParameterFloat"
navbar: dynamic
asidebar: hide
---
# CVMixParameterFloat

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
| `m_offset` | [CVMixDataOffset](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDataOffset) | 0 (0x00) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixBaseProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixBaseProcessorDesc) | `m_paramEnable` | soundsystem\_lowlevel | - |
| [CVMixBaseProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixBaseProcessorDesc) | `m_paramMix` | soundsystem\_lowlevel | - |
| [CVMixDelayProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDelayProcessorDesc) | `m_paramCutoffFrequency` | soundsystem\_lowlevel | - |
| [CVMixDelayProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDelayProcessorDesc) | `m_paramDelay` | soundsystem\_lowlevel | - |
| [CVMixDualCompressorProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDualCompressorProcessorDesc) | `m_outParamLevel` | soundsystem\_lowlevel | - |
| [CVMixDualCompressorProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDualCompressorProcessorDesc) | `m_outParamdBLevel` | soundsystem\_lowlevel | - |
| [CVMixDualCompressorProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDualCompressorProcessorDesc) | `m_outParamReduction` | soundsystem\_lowlevel | - |
| [CVMixDynamicsCompressorProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDynamicsCompressorProcessorDesc) | `m_outParamLevel` | soundsystem\_lowlevel | - |
| [CVMixDynamicsCompressorProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDynamicsCompressorProcessorDesc) | `m_outParamdBLevel` | soundsystem\_lowlevel | - |
| [CVMixDynamicsCompressorProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDynamicsCompressorProcessorDesc) | `m_outParamReduction` | soundsystem\_lowlevel | - |
| [CVMixDynamicsProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDynamicsProcessorDesc) | `m_outParamLevel` | soundsystem\_lowlevel | - |
| [CVMixDynamicsProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDynamicsProcessorDesc) | `m_outParamdBLevel` | soundsystem\_lowlevel | - |
| [CVMixEnvelopeProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixEnvelopeProcessorDesc) | `m_outParamLevel` | soundsystem\_lowlevel | - |
| [CVMixEnvelopeProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixEnvelopeProcessorDesc) | `m_outParamdBLevel` | soundsystem\_lowlevel | - |
| [CVMixEQ8ProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixEQ8ProcessorDesc) | `m_paramEQScale` | soundsystem\_lowlevel | - |
| [CVMixFilterProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixFilterProcessorDesc) | `m_paramCutoffFreq` | soundsystem\_lowlevel | - |
| [CVMixFilterProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixFilterProcessorDesc) | `m_paramQ` | soundsystem\_lowlevel | - |
| [CVMixFlangerProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixFlangerProcessorDesc) | `m_paramDelay` | soundsystem\_lowlevel | - |
| [CVMixFlangerProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixFlangerProcessorDesc) | `m_paramModRate` | soundsystem\_lowlevel | - |
| [CVMixFlangerProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixFlangerProcessorDesc) | `m_paramModDepth` | soundsystem\_lowlevel | - |
| [CVMixModDelayProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixModDelayProcessorDesc) | `m_paramCutoffFrequency` | soundsystem\_lowlevel | - |
| [CVMixModDelayProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixModDelayProcessorDesc) | `m_paramDelay` | soundsystem\_lowlevel | - |
| [CVMixModDelayProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixModDelayProcessorDesc) | `m_paramModRate` | soundsystem\_lowlevel | - |
| [CVMixModDelayProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixModDelayProcessorDesc) | `m_paramModDepth` | soundsystem\_lowlevel | - |
| [CVMixOscProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixOscProcessorDesc) | `m_paramFrequency` | soundsystem\_lowlevel | - |
| [CVMixOscProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixOscProcessorDesc) | `m_paramPhase` | soundsystem\_lowlevel | - |
| [CVMixPannerProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixPannerProcessorDesc) | `m_paramPan` | soundsystem\_lowlevel | - |
| [CVMixPitchShiftProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixPitchShiftProcessorDesc) | `m_paramPitchScale` | soundsystem\_lowlevel | - |
| [CVMixShaperProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixShaperProcessorDesc) | `m_paramDrive` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramPositionX` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramPositionY` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramPositionZ` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramRightX` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramRightY` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramRightZ` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramUpX` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramUpY` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramUpZ` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramAheadX` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramAheadY` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramAheadZ` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramApplyDistanceAttenuation` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramApplyAirAbsorption` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramApplyDirectivity` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramApplyOcclusion` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramApplyTransmission` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramDipoleWeight` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramDipolePower` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramOcclusion` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramTransmissionLow` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramTransmissionMid` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramTransmissionHigh` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioDirectProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioDirectProcessorDesc) | `m_paramBand` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioHRTFProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioHRTFProcessorDesc) | `m_paramPositionX` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioHRTFProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioHRTFProcessorDesc) | `m_paramPositionY` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioHRTFProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioHRTFProcessorDesc) | `m_paramPositionZ` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioHRTFProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioHRTFProcessorDesc) | `m_paramInterpolation` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioHRTFProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioHRTFProcessorDesc) | `m_paramDirectMixLevel` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioHRTFProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioHRTFProcessorDesc) | `m_paramPerspectiveCorrection` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioHRTFProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioHRTFProcessorDesc) | `m_paramRelativePosition` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioHRTFProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioHRTFProcessorDesc) | `m_paramDelayLeft` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioHRTFProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioHRTFProcessorDesc) | `m_paramDelayRight` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioHybridReverbProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioHybridReverbProcessorDesc) | `m_paramReverbTimeLow` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioHybridReverbProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioHybridReverbProcessorDesc) | `m_paramReverbTimeMid` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioHybridReverbProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioHybridReverbProcessorDesc) | `m_paramReverbTimeHigh` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioHybridReverbProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioHybridReverbProcessorDesc) | `m_paramBand` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioPathingProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioPathingProcessorDesc) | `m_paramPositionX` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioPathingProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioPathingProcessorDesc) | `m_paramPositionY` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioPathingProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioPathingProcessorDesc) | `m_paramPositionZ` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioPathingProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioPathingProcessorDesc) | `m_paramPathingMixLevel` | soundsystem\_lowlevel | - |
| [CVMixSteamAudioPathingProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioPathingProcessorDesc) | `m_paramBand` | soundsystem\_lowlevel | - |
| [CVMixStereoDelayProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixStereoDelayProcessorDesc) | `m_paramDelayLeft` | soundsystem\_lowlevel | - |
| [CVMixStereoDelayProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixStereoDelayProcessorDesc) | `m_paramDelayRight` | soundsystem\_lowlevel | - |
| [CVMixSubgraphSwitchProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSubgraphSwitchProcessorDesc) | `m_paramSelectionIndex` | soundsystem\_lowlevel | - |
| [CVMixVocoderProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixVocoderProcessorDesc) | `m_paramBandwidth` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [CVMixParameterFloat](/deadlock/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | class | differs |

