> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AnimParamType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# AnimParamType\_t

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 8

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ANIMPARAM_UNKNOWN` | `0` | `0x00` | - |
| `ANIMPARAM_BOOL` | `1` | `0x01` | - |
| `ANIMPARAM_ENUM` | `2` | `0x02` | - |
| `ANIMPARAM_INT` | `3` | `0x03` | - |
| `ANIMPARAM_FLOAT` | `4` | `0x04` | - |
| `ANIMPARAM_VECTOR` | `5` | `0x05` | - |
| `ANIMPARAM_QUATERNION` | `6` | `0x06` | - |
| `ANIMPARAM_GLOBALSYMBOL` | `7` | `0x07` | - |
| `ANIMPARAM_COUNT` | `8` | `0x08` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | `m_type` | animgraphlib | - |
| [CExpressionActionUpdater](/cs2/dumped_data/schema/animgraphlib/CExpressionActionUpdater) | `m_eParamType` | animgraphlib | - |
| [CVirtualAnimParameter](/cs2/dumped_data/schema/animgraphlib/CVirtualAnimParameter) | `m_eParamType` | animgraphlib | - |
| [ParamSpan\_t](/cs2/dumped_data/schema/animgraphlib/ParamSpan_t) | `m_eParamType` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [AnimParamType\_t](/deadlock/dumped_data/schema/animgraphlib/AnimParamType_t) | enum | identical |

