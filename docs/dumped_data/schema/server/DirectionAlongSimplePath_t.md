> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DirectionAlongSimplePath_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# DirectionAlongSimplePath\_t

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
| `None` | `0` | `0x00` | - |
| `TGoesUp` | `1` | `0x01` | - |
| `TGoesDown` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPathWithDynamicNodes](/cs2/dumped_data/schema/client/CPathWithDynamicNodes) | `m_eDesiredDirection` | client | - |
| [CPathWithDynamicNodes](/cs2/dumped_data/schema/server/CPathWithDynamicNodes) | `m_eDesiredDirection` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [DirectionAlongSimplePath\_t](/deadlock/dumped_data/schema/server/DirectionAlongSimplePath_t) | enum | identical |

