> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "attributeprovidertypes_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# attributeprovidertypes\_t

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
| `PROVIDER_GENERIC` | `0` | `0x00` | - |
| `PROVIDER_WEAPON` | `1` | `0x01` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAttributeManager](/cs2/dumped_data/schema/client/CAttributeManager) | `m_ProviderType` | client | - |
| [CAttributeManager](/cs2/dumped_data/schema/server/CAttributeManager) | `m_ProviderType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [attributeprovidertypes\_t](/deadlock/dumped_data/schema/server/attributeprovidertypes_t) | enum | identical |

