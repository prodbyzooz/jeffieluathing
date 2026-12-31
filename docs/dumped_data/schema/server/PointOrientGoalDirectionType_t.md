> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PointOrientGoalDirectionType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PointOrientGoalDirectionType\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `eAbsOrigin` | `0` | `0x00` | - |
| `eCenter` | `1` | `0x01` | - |
| `eHead` | `2` | `0x02` | - |
| `eForward` | `3` | `0x03` | - |
| `eEyesForward` | `4` | `0x04` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPointOrient](/cs2/dumped_data/schema/client/CPointOrient) | `m_nGoalDirection` | client | - |
| [CPointOrient](/cs2/dumped_data/schema/server/CPointOrient) | `m_nGoalDirection` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [PointOrientGoalDirectionType\_t](/deadlock/dumped_data/schema/server/PointOrientGoalDirectionType_t) | enum | identical |

