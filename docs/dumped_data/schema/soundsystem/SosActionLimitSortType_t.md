> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SosActionLimitSortType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SosActionLimitSortType\_t

Schema enum in module `soundsystem`.

## Summary

- Kind: `enum`
- Module: `soundsystem`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SOS_LIMIT_SORTTYPE_HIGHEST` | `0` | `0x00` | `MPropertyFriendlyName`: "Stop Highest" |
| `SOS_LIMIT_SORTTYPE_LOWEST` | `1` | `0x01` | `MPropertyFriendlyName`: "Stop Lowest" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSosGroupActionLimitSchema](/cs2/dumped_data/schema/soundsystem/CSosGroupActionLimitSchema) | `m_nSortType` | soundsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [SosActionLimitSortType\_t](/deadlock/dumped_data/schema/soundsystem/SosActionLimitSortType_t) | enum | identical |

