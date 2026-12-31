> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VectorFloatExpressionType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# VectorFloatExpressionType\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `VECTOR_FLOAT_EXPRESSION_DOTPRODUCT` | `0` | `0x00` | `MPropertyFriendlyName`: "Dot Product" |
| `VECTOR_FLOAT_EXPRESSION_DISTANCE` | `1` | `0x01` | `MPropertyFriendlyName`: "Distance Between" |
| `VECTOR_FLOAT_EXPRESSION_DISTANCESQR` | `2` | `0x02` | `MPropertyFriendlyName`: "Distance Between Squared" |
| `VECTOR_FLOAT_EXPRESSION_INPUT1_LENGTH` | `3` | `0x03` | `MPropertyFriendlyName`: "Input 1 Length" |
| `VECTOR_FLOAT_EXPRESSION_INPUT1_LENGTHSQR` | `4` | `0x04` | `MPropertyFriendlyName`: "Input 1 Length Squared" |
| `VECTOR_FLOAT_EXPRESSION_INPUT1_NOISE` | `5` | `0x05` | `MPropertyFriendlyName`: "Input 1 Noise" |
| `VECTOR_FLOAT_EXPRESSION_UNINITIALIZED` | `-1` | `0xFFFFFFFF` | `MPropertyFriendlyName`: "Uninitialized" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_SetFloatAttributeToVectorExpression](/cs2/dumped_data/schema/particles/C_INIT_SetFloatAttributeToVectorExpression) | `m_nExpression` | particles | - |
| [C\_OP\_SetControlPointFieldFromVectorExpression](/cs2/dumped_data/schema/particles/C_OP_SetControlPointFieldFromVectorExpression) | `m_nExpression` | particles | - |
| [C\_OP\_SetFloatAttributeToVectorExpression](/cs2/dumped_data/schema/particles/C_OP_SetFloatAttributeToVectorExpression) | `m_nExpression` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [VectorFloatExpressionType\_t](/deadlock/dumped_data/schema/particles/VectorFloatExpressionType_t) | enum | identical |

