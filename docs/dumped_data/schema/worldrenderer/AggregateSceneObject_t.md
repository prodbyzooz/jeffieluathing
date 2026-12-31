> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AggregateSceneObject_t"
navbar: dynamic
asidebar: hide
---
# AggregateSceneObject\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `120 (0x78)`
- Size bytes: `120`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_allFlags` | [ObjectTypeFlags\_t](/cs2/dumped_data/schema/worldrenderer/ObjectTypeFlags_t) | 0 (0x00) | - | - | - |
| `m_anyFlags` | [ObjectTypeFlags\_t](/cs2/dumped_data/schema/worldrenderer/ObjectTypeFlags_t) | 4 (0x04) | - | - | - |
| `m_nLayer` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_instanceStream` | [number](/cs2/api_reference/lua/base#number) | 10 (0x0A) | - | - | - |
| `m_vertexAlbedoStream` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_vertexEmissiveStream` | [number](/cs2/api_reference/lua/base#number) | 14 (0x0E) | - | - | - |
| `m_aggregateMeshes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[AggregateMeshInfo\_t](/cs2/dumped_data/schema/worldrenderer/AggregateMeshInfo_t)&gt; | 16 (0x10) | - | - | - |
| `m_lodSetups` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[AggregateLODSetup\_t](/cs2/dumped_data/schema/worldrenderer/AggregateLODSetup_t)&gt; | 40 (0x28) | - | - | - |
| `m_visClusterMembership` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 64 (0x40) | - | - | - |
| `m_fragmentTransforms` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[matrix3x4\_t](/cs2/api_reference/mathlib/matrix3x4#matrix3x4_t)&gt; | 88 (0x58) | - | - | - |
| `m_renderableModel` | [value.View](/cs2/api_reference/engine/value#valueview) | 112 (0x70) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [WorldNode\_t](/cs2/dumped_data/schema/worldrenderer/WorldNode_t) | `m_aggregateSceneObjects` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [AggregateSceneObject\_t](/deadlock/dumped_data/schema/scenesystem/AggregateSceneObject_t) | class | differs |

