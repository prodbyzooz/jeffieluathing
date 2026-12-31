> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EntityDissolveType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EntityDissolveType\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ENTITY_DISSOLVE_NORMAL` | `0` | `0x00` | - |
| `ENTITY_DISSOLVE_ELECTRICAL` | `1` | `0x01` | - |
| `ENTITY_DISSOLVE_ELECTRICAL_LIGHT` | `2` | `0x02` | - |
| `ENTITY_DISSOLVE_CORE` | `3` | `0x03` | - |
| `ENTITY_DISSOLVE_INVALID` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_EntityDissolve](/cs2/dumped_data/schema/client/C_EntityDissolve) | `m_nDissolveType` | client | - |
| [CEntityDissolve](/cs2/dumped_data/schema/server/CEntityDissolve) | `m_nDissolveType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [EntityDissolveType\_t](/deadlock/dumped_data/schema/server/EntityDissolveType_t) | enum | identical |

