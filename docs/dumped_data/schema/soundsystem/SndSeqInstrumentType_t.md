> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SndSeqInstrumentType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SndSeqInstrumentType\_t

Schema enum in module `soundsystem`.

## Summary

- Kind: `enum`
- Module: `soundsystem`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `eSndSeqInstNull` | `0` | `0x00` | - |
| `eSndSeqInstSndEvt` | `1` | `0x01` | - |
| `eSndSeqInstMidiSampler` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSndSeqInstBaseSchema](/cs2/dumped_data/schema/soundsystem/CSndSeqInstBaseSchema) | `m_nType` | soundsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [SndSeqInstrumentType\_t](/deadlock/dumped_data/schema/soundsystem/SndSeqInstrumentType_t) | enum | identical |

