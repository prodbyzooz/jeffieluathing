> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EWaveform"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EWaveform

Schema enum in module `soundsystem_voicecontainers`.

## Summary

- Kind: `enum`
- Module: `soundsystem_voicecontainers`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `Sine` | `0` | `0x00` | - |
| `Square` | `1` | `0x01` | - |
| `Saw` | `2` | `0x02` | - |
| `Triangle` | `3` | `0x03` | - |
| `Noise` | `4` | `0x04` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVoiceContainerStaticAdditiveSynth.CHarmonic](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerStaticAdditiveSynth::CHarmonic) | `m_nWaveform` | soundsystem\_voicecontainers | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [EWaveform](/deadlock/dumped_data/schema/soundsystem_voicecontainers/EWaveform) | enum | identical |

