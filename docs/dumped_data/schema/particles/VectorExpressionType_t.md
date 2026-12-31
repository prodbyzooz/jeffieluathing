> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VectorExpressionType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# VectorExpressionType\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 8

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `VECTOR_EXPRESSION_ADD` | `0` | `0x00` | `MPropertyFriendlyName`: "Add" |
| `VECTOR_EXPRESSION_SUBTRACT` | `1` | `0x01` | `MPropertyFriendlyName`: "Subtract" |
| `VECTOR_EXPRESSION_MUL` | `2` | `0x02` | `MPropertyFriendlyName`: "Multiply" |
| `VECTOR_EXPRESSION_DIVIDE` | `3` | `0x03` | `MPropertyFriendlyName`: "Divide" |
| `VECTOR_EXPRESSION_INPUT_1` | `4` | `0x04` | `MPropertyFriendlyName`: "Input 1" |
| `VECTOR_EXPRESSION_MIN` | `5` | `0x05` | `MPropertyFriendlyName`: "Min" |
| `VECTOR_EXPRESSION_MAX` | `6` | `0x06` | `MPropertyFriendlyName`: "Max" |
| `VECTOR_EXPRESSION_CROSSPRODUCT` | `7` | `0x07` | `MPropertyFriendlyName`: "Cross Product" |
| `VECTOR_EXPRESSION_LERP` | `8` | `0x08` | `MPropertyFriendlyName`: "Lerp" |
| `VECTOR_EXPRESSION_UNINITIALIZED` | `-1` | `0xFFFFFFFF` | `MPropertyFriendlyName`: "Uninitialized" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_SetVectorAttributeToVectorExpression](/cs2/dumped_data/schema/particles/C_INIT_SetVectorAttributeToVectorExpression) | `m_nExpression` | particles | - |
| [C\_OP\_SetControlPointToVectorExpression](/cs2/dumped_data/schema/particles/C_OP_SetControlPointToVectorExpression) | `m_nExpression` | particles | - |
| [C\_OP\_SetVectorAttributeToVectorExpression](/cs2/dumped_data/schema/particles/C_OP_SetVectorAttributeToVectorExpression) | `m_nExpression` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [VectorExpressionType\_t](/deadlock/dumped_data/schema/particles/VectorExpressionType_t) | enum | identical |

