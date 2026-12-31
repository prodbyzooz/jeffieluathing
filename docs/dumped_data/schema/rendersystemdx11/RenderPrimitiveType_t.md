> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RenderPrimitiveType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# RenderPrimitiveType\_t

Schema enum in module `rendersystemdx11`.

## Summary

- Kind: `enum`
- Module: `rendersystemdx11`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 13

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `RENDER_PRIM_POINTS` | `0` | `0x00` | - |
| `RENDER_PRIM_LINES` | `1` | `0x01` | - |
| `RENDER_PRIM_LINES_WITH_ADJACENCY` | `2` | `0x02` | - |
| `RENDER_PRIM_LINE_STRIP` | `3` | `0x03` | - |
| `RENDER_PRIM_LINE_STRIP_WITH_ADJACENCY` | `4` | `0x04` | - |
| `RENDER_PRIM_TRIANGLES` | `5` | `0x05` | - |
| `RENDER_PRIM_TRIANGLES_WITH_ADJACENCY` | `6` | `0x06` | - |
| `RENDER_PRIM_TRIANGLE_STRIP` | `7` | `0x07` | - |
| `RENDER_PRIM_TRIANGLE_STRIP_WITH_ADJACENCY` | `8` | `0x08` | - |
| `RENDER_PRIM_INSTANCED_QUADS` | `9` | `0x09` | - |
| `RENDER_PRIM_HETEROGENOUS` | `10` | `0x0A` | - |
| `RENDER_PRIM_COMPUTE_SHADER` | `11` | `0x0B` | - |
| `RENDER_PRIM_MESH_SHADER` | `12` | `0x0C` | - |
| `RENDER_PRIM_TYPE_COUNT` | `13` | `0x0D` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMaterialDrawDescriptor](/cs2/dumped_data/schema/modellib/CMaterialDrawDescriptor) | `m_nPrimitiveType` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | rendersystemdx11 | [RenderPrimitiveType\_t](/deadlock/dumped_data/schema/rendersystemdx11/RenderPrimitiveType_t) | enum | identical |

