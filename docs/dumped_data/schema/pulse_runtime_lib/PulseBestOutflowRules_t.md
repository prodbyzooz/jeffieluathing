> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PulseBestOutflowRules_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PulseBestOutflowRules\_t

Schema enum in module `pulse_runtime_lib`.

## Summary

- Kind: `enum`
- Module: `pulse_runtime_lib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SORT_BY_NUMBER_OF_VALID_CRITERIA` | `0` | `0x00` | `MPropertyFriendlyName`: "Choose Best"<br />`MPropertyDescription`: "Choose the best outflow with all rules passing, as determined by number of passing rules (specificity)." |
| `SORT_BY_OUTFLOW_INDEX` | `1` | `0x01` | `MPropertyFriendlyName`: "Choose First"<br />`MPropertyDescription`: "Choose the first outflow with all rules passing, from left to right" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_PickBestOutflowSelector](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_PickBestOutflowSelector) | `m_nCheckType` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [PulseBestOutflowRules\_t](/deadlock/dumped_data/schema/pulse_runtime_lib/PulseBestOutflowRules_t) | enum | identical |

