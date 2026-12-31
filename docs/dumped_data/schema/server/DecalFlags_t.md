> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DecalFlags_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# DecalFlags\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4294967295

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `eNone` | `0` | `0x00` | `Value`: 0<br />`MEnumeratorIsNotAFlag` |
| `eCannotClear` | `1` | `0x01` | `Value`: "1 &lt;&lt; 0" |
| `eDecalProjectToBackfaces` | `2` | `0x02` | `Value`: "1 &lt;&lt; 1" |
| `eAllButCannotClear` | `4294967294` | `0xFFFFFFFE` | `Value`: "eAll & ~eCannotClear"<br />`MEnumeratorIsNotAFlag` |
| `eAll` | `4294967295` | `0xFFFFFFFF` | `Value`: "~eNone"<br />`MEnumeratorIsNotAFlag` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDecalInstance](/cs2/dumped_data/schema/server/CDecalInstance) | `m_nFlags` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [DecalFlags\_t](/deadlock/dumped_data/schema/server/DecalFlags_t) | enum | identical |

