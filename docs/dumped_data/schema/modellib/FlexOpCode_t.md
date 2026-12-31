> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FlexOpCode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# FlexOpCode\_t

Schema enum in module `modellib`.

## Summary

- Kind: `enum`
- Module: `modellib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 1
- `Max`: 26

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `FLEX_OP_CONST` | `1` | `0x01` | - |
| `FLEX_OP_FETCH1` | `2` | `0x02` | - |
| `FLEX_OP_FETCH2` | `3` | `0x03` | - |
| `FLEX_OP_ADD` | `4` | `0x04` | - |
| `FLEX_OP_SUB` | `5` | `0x05` | - |
| `FLEX_OP_MUL` | `6` | `0x06` | - |
| `FLEX_OP_DIV` | `7` | `0x07` | - |
| `FLEX_OP_NEG` | `8` | `0x08` | - |
| `FLEX_OP_EXP` | `9` | `0x09` | - |
| `FLEX_OP_OPEN` | `10` | `0x0A` | - |
| `FLEX_OP_CLOSE` | `11` | `0x0B` | - |
| `FLEX_OP_COMMA` | `12` | `0x0C` | - |
| `FLEX_OP_MAX` | `13` | `0x0D` | - |
| `FLEX_OP_MIN` | `14` | `0x0E` | - |
| `FLEX_OP_2WAY_0` | `15` | `0x0F` | - |
| `FLEX_OP_2WAY_1` | `16` | `0x10` | - |
| `FLEX_OP_NWAY` | `17` | `0x11` | - |
| `FLEX_OP_COMBO` | `18` | `0x12` | - |
| `FLEX_OP_DOMINATE` | `19` | `0x13` | - |
| `FLEX_OP_DME_LOWER_EYELID` | `20` | `0x14` | - |
| `FLEX_OP_DME_UPPER_EYELID` | `21` | `0x15` | - |
| `FLEX_OP_SQRT` | `22` | `0x16` | - |
| `FLEX_OP_REMAPVALCLAMPED` | `23` | `0x17` | - |
| `FLEX_OP_SIN` | `24` | `0x18` | - |
| `FLEX_OP_COS` | `25` | `0x19` | - |
| `FLEX_OP_ABS` | `26` | `0x1A` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFlexOp](/cs2/dumped_data/schema/modellib/CFlexOp) | `m_OpCode` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [FlexOpCode\_t](/deadlock/dumped_data/schema/modellib/FlexOpCode_t) | enum | identical |

