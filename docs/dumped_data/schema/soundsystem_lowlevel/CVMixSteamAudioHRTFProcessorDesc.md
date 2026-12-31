> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVMixSteamAudioHRTFProcessorDesc"
navbar: dynamic
asidebar: hide
---
# CVMixSteamAudioHRTFProcessorDesc

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `CVMixBaseProcessorDesc`
- Inherited fields: `7`
- Product: Counter-Strike 2

## Inheritance

- [CVMixBaseProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixBaseProcessorDesc) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_paramPositionX` | [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | 40 (0x28) | - | - | - |
| `m_paramPositionY` | [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | 44 (0x2C) | - | - | - |
| `m_paramPositionZ` | [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | 48 (0x30) | - | - | - |
| `m_paramInterpolation` | [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | 52 (0x34) | - | - | - |
| `m_paramDirectMixLevel` | [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | 56 (0x38) | - | - | - |
| `m_paramPerspectiveCorrection` | [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | 60 (0x3C) | - | - | - |
| `m_paramRelativePosition` | [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | 64 (0x40) | - | - | - |
| `m_paramDelayLeft` | [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | 68 (0x44) | - | - | - |
| `m_paramDelayRight` | [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | 72 (0x48) | - | - | - |

## Inherited Fields From CVMixBaseProcessorDesc

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_nDebugId` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flxfade` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_nChannels` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_bDebugBypass` | [boolean](/cs2/api_reference/lua/base#boolean) | 28 (0x1C) | - | - | - |
| `m_paramEnable` | [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | 32 (0x20) | - | - | - |
| `m_paramMix` | [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | 36 (0x24) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [CVMixSteamAudioHRTFProcessorDesc](/deadlock/dumped_data/schema/soundsystem_lowlevel/CVMixSteamAudioHRTFProcessorDesc) | class | differs |

