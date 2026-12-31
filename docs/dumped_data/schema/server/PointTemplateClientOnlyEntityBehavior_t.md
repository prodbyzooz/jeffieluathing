> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PointTemplateClientOnlyEntityBehavior_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PointTemplateClientOnlyEntityBehavior\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `CREATE_FOR_CURRENTLY_CONNECTED_CLIENTS_ONLY` | `0` | `0x00` | - |
| `CREATE_FOR_CLIENTS_WHO_CONNECT_LATER` | `1` | `0x01` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPointTemplate](/cs2/dumped_data/schema/client/CPointTemplate) | `m_clientOnlyEntityBehavior` | client | - |
| [CPointTemplate](/cs2/dumped_data/schema/server/CPointTemplate) | `m_clientOnlyEntityBehavior` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [PointTemplateClientOnlyEntityBehavior\_t](/deadlock/dumped_data/schema/server/PointTemplateClientOnlyEntityBehavior_t) | enum | identical |

