> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ObjectTypeFlags_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ObjectTypeFlags\_t

Schema enum in module `worldrenderer`.

## Summary

- Kind: `enum`
- Module: `worldrenderer`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1048576

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `OBJECT_TYPE_NONE` | `0` | `0x00` | - |
| `OBJECT_TYPE_MODEL` | `8` | `0x08` | - |
| `OBJECT_TYPE_BLOCK_LIGHT` | `16` | `0x10` | - |
| `OBJECT_TYPE_NO_SHADOWS` | `32` | `0x20` | - |
| `OBJECT_TYPE_WORLDSPACE_TEXURE_BLEND` | `64` | `0x40` | - |
| `OBJECT_TYPE_DISABLED_IN_LOW_QUALITY` | `128` | `0x80` | - |
| `OBJECT_TYPE_RENDER_WITH_DYNAMIC` | `512` | `0x0200` | - |
| `OBJECT_TYPE_RENDER_TO_CUBEMAPS` | `1024` | `0x0400` | - |
| `OBJECT_TYPE_MODEL_HAS_LODS` | `2048` | `0x0800` | - |
| `OBJECT_TYPE_OVERLAY` | `8192` | `0x2000` | - |
| `OBJECT_TYPE_PRECOMPUTED_VISMEMBERS` | `16384` | `0x4000` | - |
| `OBJECT_TYPE_STATIC_CUBE_MAP` | `32768` | `0x8000` | - |
| `OBJECT_TYPE_DISABLE_VIS_CULLING` | `65536` | `0x010000` | - |
| `OBJECT_TYPE_BAKED_GEOMETRY` | `131072` | `0x020000` | - |
| `OBJECT_TYPE_NEEDS_DYNAMIC_SHADOWS` | `262144` | `0x040000` | - |
| `OBJECT_TYPE_HAS_AGGREGATE_RTPROXY` | `524288` | `0x080000` | - |
| `OBJECT_TYPE_HAS_EMISSIVE_GI` | `1048576` | `0x100000` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AggregateMeshInfo\_t](/cs2/dumped_data/schema/worldrenderer/AggregateMeshInfo_t) | `m_objectFlags` | worldrenderer | - |
| [AggregateSceneObject\_t](/cs2/dumped_data/schema/worldrenderer/AggregateSceneObject_t) | `m_allFlags` | worldrenderer | - |
| [AggregateSceneObject\_t](/cs2/dumped_data/schema/worldrenderer/AggregateSceneObject_t) | `m_anyFlags` | worldrenderer | - |
| [ClutterSceneObject\_t](/cs2/dumped_data/schema/worldrenderer/ClutterSceneObject_t) | `m_flags` | worldrenderer | - |
| [SceneObject\_t](/cs2/dumped_data/schema/worldrenderer/SceneObject_t) | `m_nObjectTypeFlags` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [ObjectTypeFlags\_t](/deadlock/dumped_data/schema/scenesystem/ObjectTypeFlags_t) | enum | differs |

