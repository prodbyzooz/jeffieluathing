> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SosActionStopType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SosActionStopType\_t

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
| `SOS_STOPTYPE_NONE` | `0` | `0x00` | `MPropertyFriendlyName`: "None" |
| `SOS_STOPTYPE_TIME` | `1` | `0x01` | `MPropertyFriendlyName`: "Elapsed Time" |
| `SOS_STOPTYPE_OPVAR` | `2` | `0x02` | `MPropertyFriendlyName`: "Opvar Float" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSosGroupActionLimitSchema](/cs2/dumped_data/schema/soundsystem/CSosGroupActionLimitSchema) | `m_nStopType` | soundsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [SosActionStopType\_t](/deadlock/dumped_data/schema/soundsystem/SosActionStopType_t) | enum | identical |

