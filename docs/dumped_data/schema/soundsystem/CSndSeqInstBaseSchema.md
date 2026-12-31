> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSndSeqInstBaseSchema"
navbar: dynamic
asidebar: hide
---
# CSndSeqInstBaseSchema

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyAutoExpandSelf`
- `MPropertyPolymorphicClass`

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nType` | [SndSeqInstrumentType\_t](/cs2/dumped_data/schema/soundsystem/SndSeqInstrumentType_t) | 8 (0x08) | - | - | - |
| `m_bStopCurrentEvents` | [boolean](/cs2/api_reference/lua/base#boolean) | 14 (0x0E) | - | - | - |
| `m_flBPM` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flBPMFactor` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flBPMInvFactor` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSndSeqInstMidiSampler](/cs2/dumped_data/schema/soundsystem/CSndSeqInstMidiSampler) | - | soundsystem | class |
| [CSndSeqInstSndEvtSchema](/cs2/dumped_data/schema/soundsystem/CSndSeqInstSndEvtSchema) | - | soundsystem | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [CSndSeqInstBaseSchema](/deadlock/dumped_data/schema/soundsystem/CSndSeqInstBaseSchema) | class | differs |

