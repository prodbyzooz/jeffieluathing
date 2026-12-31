> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EDestructibleParts_DestroyParameterFlags"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EDestructibleParts\_DestroyParameterFlags

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 64

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `None` | `0` | `0x00` | `Value`: 0<br />`MEnumeratorIsNotAFlag` |
| `GenerateBreakpieces` | `1` | `0x01` | `Value`: "1 &lt;&lt; 0" |
| `SetBodyGroupAndCollisionState` | `2` | `0x02` | `Value`: "1 &lt;&lt; 1" |
| `EnableFlinches` | `4` | `0x04` | `Value`: "1 &lt;&lt; 2" |
| `Default` | `7` | `0x07` | `Value`: "GenerateBreakpieces \| SetBodyGroupAndCollisionState \| EnableFlinches"<br />`MEnumeratorIsNotAFlag` |
| `ForceDamageApply` | `8` | `0x08` | `Value`: "1 &lt;&lt; 3" |
| `IgnoreKillEntityFlag` | `16` | `0x10` | `Value`: "1 &lt;&lt; 4" |
| `IgnoreHealthCheck` | `32` | `0x20` | `Value`: "1 &lt;&lt; 5" |
| `ApplyPhysicsForce` | `64` | `0x40` | `Value`: "1 &lt;&lt; 6" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [DestructiblePartDamageRequest\_t](/cs2/dumped_data/schema/server/DestructiblePartDamageRequest_t) | `m_nDestroyFlags` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [EDestructibleParts\_DestroyParameterFlags](/deadlock/dumped_data/schema/server/EDestructibleParts_DestroyParameterFlags) | enum | identical |

