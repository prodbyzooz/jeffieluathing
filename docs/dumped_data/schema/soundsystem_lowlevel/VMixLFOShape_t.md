> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixLFOShape_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# VMixLFOShape\_t

Schema enum in module `soundsystem_lowlevel`.

## Summary

- Kind: `enum`
- Module: `soundsystem_lowlevel`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `LFO_SHAPE_SINE` | `0` | `0x00` | - |
| `LFO_SHAPE_SQUARE` | `1` | `0x01` | - |
| `LFO_SHAPE_TRI` | `2` | `0x02` | - |
| `LFO_SHAPE_SAW` | `3` | `0x03` | - |
| `LFO_SHAPE_NOISE` | `4` | `0x04` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VMixAutoFilterDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixAutoFilterDesc_t) | `m_nLFOShape` | soundsystem\_lowlevel | - |
| [VMixOscDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixOscDesc_t) | `oscType` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixLFOShape\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixLFOShape_t) | enum | identical |

