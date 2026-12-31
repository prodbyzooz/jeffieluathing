> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSndSeqInstMidiSampler"
navbar: dynamic
asidebar: hide
---
# CSndSeqInstMidiSampler

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `224 (0xE0)`
- Size bytes: `224`
- Parent: `CSndSeqInstBaseSchema`
- Inherited fields: `5`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Midi Sampler"

## Inheritance

- [CSndSeqInstBaseSchema](/cs2/dumped_data/schema/soundsystem/CSndSeqInstBaseSchema) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bIsSoundEvent` | [boolean](/cs2/api_reference/lua/base#boolean) | 32 (0x20) | - | - | - |
| `m_bStopPrevious` | [boolean](/cs2/api_reference/lua/base#boolean) | 33 (0x21) | - | - | - |
| `m_nMinNote` | [number](/cs2/api_reference/lua/base#number) | 34 (0x22) | - | - | - |
| `m_nMaxNote` | [number](/cs2/api_reference/lua/base#number) | 35 (0x23) | - | - | - |
| `m_flMinVelocityAtten` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_flMaxVelocityAtten` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_flAttack` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_flRelease` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_bBeatEnvelopes` | [boolean](/cs2/api_reference/lua/base#boolean) | 52 (0x34) | - | - | - |
| `m_nNextVoiceSlot` | [number](/cs2/api_reference/lua/base#number) | 212 (0xD4) | - | - | - |
| `m_hSoundEventHash` | [number](/cs2/api_reference/lua/base#number) | 216 (0xD8) | - | - | - |

## Inherited Fields From CSndSeqInstBaseSchema

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nType` | [SndSeqInstrumentType\_t](/cs2/dumped_data/schema/soundsystem/SndSeqInstrumentType_t) | 8 (0x08) | - | - | - |
| `m_bStopCurrentEvents` | [boolean](/cs2/api_reference/lua/base#boolean) | 14 (0x0E) | - | - | - |
| `m_flBPM` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flBPMFactor` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flBPMInvFactor` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [CSndSeqInstMidiSampler](/deadlock/dumped_data/schema/soundsystem/CSndSeqInstMidiSampler) | class | differs |

