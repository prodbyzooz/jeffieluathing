> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NavScopeFlags_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# NavScopeFlags\_t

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
| `eNone` | `0` | `0x00` | `Value`: 0<br />`MEnumeratorIsNotAFlag` |
| `eGround` | `1` | `0x01` | `Value`: "1 &lt;&lt; 0" |
| `eAir` | `2` | `0x02` | `Value`: "1 &lt;&lt; 1" |
| `eAll` | `3` | `0x03` | `Value`: "eGround \| eAir"<br />`MEnumeratorIsNotAFlag` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMarkupVolumeTagged\_Nav](/cs2/dumped_data/schema/server/CMarkupVolumeTagged_Nav) | `m_nScopes` | server | - |
| [CMarkupVolumeTagged\_NavGame](/cs2/dumped_data/schema/server/CMarkupVolumeTagged_NavGame) | `m_nScopes` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [NavScopeFlags\_t](/deadlock/dumped_data/schema/server/NavScopeFlags_t) | enum | identical |

