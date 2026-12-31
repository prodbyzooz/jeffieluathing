> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SetStatisticExpressionType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SetStatisticExpressionType\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 6

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SET_EXPRESSION_SUM` | `0` | `0x00` | `MPropertyFriendlyName`: "Sum" |
| `SET_EXPRESSION_MEAN` | `1` | `0x01` | `MPropertyFriendlyName`: "Mean/Average" |
| `SET_EXPRESSION_MEDIAN` | `2` | `0x02` | `MPropertyFriendlyName`: "Median" |
| `SET_EXPRESSION_MODE` | `3` | `0x03` | `MPropertyFriendlyName`: "Mode" |
| `SET_EXPRESSION_STANDARD_DEVIATION` | `4` | `0x04` | `MPropertyFriendlyName`: "Standard Deviation" |
| `SET_EXPRESSION_MIN` | `5` | `0x05` | `MPropertyFriendlyName`: "Min" |
| `SET_EXPRESSION_MAX` | `6` | `0x06` | `MPropertyFriendlyName`: "Max" |
| `SET_EXPRESSION_UNINITIALIZED` | `-1` | `0xFFFFFFFF` | `MPropertyFriendlyName`: "Uninitialized" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_RemapAverageScalarValuetoCP](/cs2/dumped_data/schema/particles/C_OP_RemapAverageScalarValuetoCP) | `m_nExpression` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [SetStatisticExpressionType\_t](/deadlock/dumped_data/schema/particles/SetStatisticExpressionType_t) | enum | identical |

