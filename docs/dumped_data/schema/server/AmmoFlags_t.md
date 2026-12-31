> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AmmoFlags_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# AmmoFlags\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 1
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `AMMO_FORCE_DROP_IF_CARRIED` | `1` | `0x01` | `Value`: "1 &lt;&lt; 0" |
| `AMMO_RESERVE_STAYS_WITH_WEAPON` | `2` | `0x02` | `Value`: "1 &lt;&lt; 1" |
| `AMMO_FLAG_MAX` | `2` | `0x02` | `Value`: "1 &lt;&lt; 1"<br />`MPropertySuppressEnumerator`<br />`MEnumeratorIsNotAFlag` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AmmoTypeInfo\_t](/cs2/dumped_data/schema/server/AmmoTypeInfo_t) | `m_nFlags` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [AmmoFlags\_t](/deadlock/dumped_data/schema/server/AmmoFlags_t) | enum | identical |

