> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RelativeLocationType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# RelativeLocationType\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `WORLD_SPACE_POSITION` | `0` | `0x00` | - |
| `RELATIVE_TO_ENTITY_IN_LOCAL_SPACE` | `1` | `0x01` | - |
| `RELATIVE_TO_ENTITY_YAW_ONLY` | `2` | `0x02` | - |
| `RELATIVE_TO_ENTITY_IN_WORLD_SPACE` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CRelativeLocation](/cs2/dumped_data/schema/server/CRelativeLocation) | `m_Type` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [RelativeLocationType\_t](/deadlock/dumped_data/schema/server/RelativeLocationType_t) | enum | differs |

