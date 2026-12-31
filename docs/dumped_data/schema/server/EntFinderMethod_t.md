> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EntFinderMethod_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EntFinderMethod\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ENT_FIND_METHOD_NEAREST` | `0` | `0x00` | - |
| `ENT_FIND_METHOD_FARTHEST` | `1` | `0x01` | - |
| `ENT_FIND_METHOD_RANDOM` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPointEntityFinder](/cs2/dumped_data/schema/server/CPointEntityFinder) | `m_FindMethod` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [EntFinderMethod\_t](/deadlock/dumped_data/schema/server/EntFinderMethod_t) | enum | identical |

