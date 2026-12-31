> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVMixModDelayProcessorDesc"
navbar: dynamic
asidebar: hide
---
# CVMixModDelayProcessorDesc

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `104 (0x68)`
- Size bytes: `104`
- Parent: `CVMixBaseProcessorDesc`
- Inherited fields: `7`
- Product: Counter-Strike 2

## Inheritance

- [CVMixBaseProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixBaseProcessorDesc) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_desc` | [VMixModDelayDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixModDelayDesc_t) | 40 (0x28) | - | - | - |
| `m_paramCutoffFrequency` | [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | 88 (0x58) | - | - | - |
| `m_paramDelay` | [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | 92 (0x5C) | - | - | - |
| `m_paramModRate` | [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | 96 (0x60) | - | - | - |
| `m_paramModDepth` | [CVMixParameterFloat](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixParameterFloat) | 100 (0x64) | - | - | - |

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
| Deadlock | soundsystem\_lowlevel | [CVMixModDelayProcessorDesc](/deadlock/dumped_data/schema/soundsystem_lowlevel/CVMixModDelayProcessorDesc) | class | differs |

