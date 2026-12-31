> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RenderModelSubModelFieldType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# RenderModelSubModelFieldType\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SUBMODEL_AS_BODYGROUP_SUBMODEL` | `0` | `0x00` | `MPropertyFriendlyName`: "BodyGroup SubModel" |
| `SUBMODEL_AS_MESHGROUP_INDEX` | `1` | `0x01` | `MPropertyFriendlyName`: "MeshGroup Index" |
| `SUBMODEL_AS_MESHGROUP_MASK` | `2` | `0x02` | `MPropertyFriendlyName`: "MeshGroup Mask" |
| `SUBMODEL_IGNORED_USE_MODEL_DEFAULT_MESHGROUP_MASK` | `3` | `0x03` | `MPropertyFriendlyName`: "Model Default MeshGroup Mask" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_RenderModels](/cs2/dumped_data/schema/particles/C_OP_RenderModels) | `m_nSubModelFieldType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [RenderModelSubModelFieldType\_t](/deadlock/dumped_data/schema/particles/RenderModelSubModelFieldType_t) | enum | identical |

