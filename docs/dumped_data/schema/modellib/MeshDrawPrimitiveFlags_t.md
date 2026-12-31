> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MeshDrawPrimitiveFlags_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# MeshDrawPrimitiveFlags\_t

Schema enum in module `modellib`.

## Summary

- Kind: `enum`
- Module: `modellib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 128

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `MESH_DRAW_FLAGS_NONE` | `0` | `0x00` | - |
| `MESH_DRAW_FLAGS_USE_SHADOW_FAST_PATH` | `1` | `0x01` | - |
| `MESH_DRAW_FLAGS_USE_COMPRESSED_NORMAL_TANGENT` | `2` | `0x02` | - |
| `MESH_DRAW_INPUT_LAYOUT_IS_NOT_MATCHED_TO_MATERIAL` | `8` | `0x08` | - |
| `MESH_DRAW_FLAGS_USE_COMPRESSED_PER_VERTEX_LIGHTING` | `16` | `0x10` | - |
| `MESH_DRAW_FLAGS_USE_UNCOMPRESSED_PER_VERTEX_LIGHTING` | `32` | `0x20` | - |
| `MESH_DRAW_FLAGS_CAN_BATCH_WITH_DYNAMIC_SHADER_CONSTANTS` | `64` | `0x40` | - |
| `MESH_DRAW_FLAGS_DRAW_LAST` | `128` | `0x80` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ExtraVertexStreamOverride\_t](/cs2/dumped_data/schema/worldrenderer/ExtraVertexStreamOverride_t) | `m_nAdditionalMeshDrawPrimitiveFlags` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [MeshDrawPrimitiveFlags\_t](/deadlock/dumped_data/schema/modellib/MeshDrawPrimitiveFlags_t) | enum | identical |

