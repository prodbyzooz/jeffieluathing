> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "BeamType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# BeamType\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 6

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `BEAM_INVALID` | `0` | `0x00` | - |
| `BEAM_POINTS` | `1` | `0x01` | - |
| `BEAM_ENTPOINT` | `2` | `0x02` | - |
| `BEAM_ENTS` | `3` | `0x03` | - |
| `xxBEAM_HOSExxunused` | `4` | `0x04` | - |
| `BEAM_SPLINE` | `5` | `0x05` | - |
| `BEAM_LASER` | `6` | `0x06` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_Beam](/cs2/dumped_data/schema/client/C_Beam) | `m_nBeamType` | client | - |
| [CBeam](/cs2/dumped_data/schema/server/CBeam) | `m_nBeamType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [BeamType\_t](/deadlock/dumped_data/schema/server/BeamType_t) | enum | identical |

