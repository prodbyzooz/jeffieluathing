> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AnimParamVectorType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# AnimParamVectorType\_t

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ANIMPARAM_VECTOR_TYPE_NONE` | `0` | `0x00` | `MPropertyFriendlyName`: "None Specified" |
| `ANIMPARAM_VECTOR_TYPE_POSITION_WS` | `1` | `0x01` | `MPropertyFriendlyName`: "World Space Position" |
| `ANIMPARAM_VECTOR_TYPE_POSITION_LS` | `2` | `0x02` | `MPropertyFriendlyName`: "Model Space Position" |
| `ANIMPARAM_VECTOR_TYPE_DIRECTION_WS` | `3` | `0x03` | `MPropertyFriendlyName`: "World Space Direction" |
| `ANIMPARAM_VECTOR_TYPE_DIRECTION_LS` | `4` | `0x04` | `MPropertyFriendlyName`: "Model Space Direction" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVectorAnimParameter](/cs2/dumped_data/schema/animgraphlib/CVectorAnimParameter) | `m_vectorType` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [AnimParamVectorType\_t](/deadlock/dumped_data/schema/animgraphlib/AnimParamVectorType_t) | enum | identical |

