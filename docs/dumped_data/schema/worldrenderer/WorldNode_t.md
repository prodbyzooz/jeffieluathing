> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "WorldNode_t"
navbar: dynamic
asidebar: hide
---
# WorldNode\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `400 (0x0190)`
- Size bytes: `400`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sceneObjects` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[SceneObject\_t](/cs2/dumped_data/schema/worldrenderer/SceneObject_t)&gt; | 0 (0x00) | - | - | - |
| `m_visClusterMembership` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 24 (0x18) | - | - | - |
| `m_aggregateSceneObjects` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[AggregateSceneObject\_t](/cs2/dumped_data/schema/worldrenderer/AggregateSceneObject_t)&gt; | 48 (0x30) | - | - | - |
| `m_clutterSceneObjects` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ClutterSceneObject\_t](/cs2/dumped_data/schema/worldrenderer/ClutterSceneObject_t)&gt; | 72 (0x48) | - | - | - |
| `m_rtProxies` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[AggregateRTProxySceneObject\_t](/cs2/dumped_data/schema/worldrenderer/AggregateRTProxySceneObject_t)&gt; | 96 (0x60) | - | - | - |
| `m_extraVertexStreamOverrides` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ExtraVertexStreamOverride\_t](/cs2/dumped_data/schema/worldrenderer/ExtraVertexStreamOverride_t)&gt; | 120 (0x78) | - | - | - |
| `m_materialOverrides` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MaterialOverride\_t](/cs2/dumped_data/schema/worldrenderer/MaterialOverride_t)&gt; | 144 (0x90) | - | - | - |
| `m_extraVertexStreams` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[WorldNodeOnDiskBufferData\_t](/cs2/dumped_data/schema/worldrenderer/WorldNodeOnDiskBufferData_t)&gt; | 168 (0xA8) | - | - | - |
| `m_aggregateInstanceStreams` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[AggregateInstanceStreamOnDiskData\_t](/cs2/dumped_data/schema/worldrenderer/AggregateInstanceStreamOnDiskData_t)&gt; | 192 (0xC0) | - | - | - |
| `m_vertexAlbedoStreams` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[AggregateVertexAlbedoStreamOnDiskData\_t](/cs2/dumped_data/schema/worldrenderer/AggregateVertexAlbedoStreamOnDiskData_t)&gt; | 216 (0xD8) | - | - | - |
| `m_vertexEmissiveStreams` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[AggregateVertexEmissiveStreamOnDiskData\_t](/cs2/dumped_data/schema/worldrenderer/AggregateVertexEmissiveStreamOnDiskData_t)&gt; | 240 (0xF0) | - | - | - |
| `m_layerNames` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 264 (0x0108) | - | - | - |
| `m_sceneObjectLayerIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 288 (0x0120) | - | - | - |
| `m_grassFileName` | [string](/cs2/api_reference/lua/base#string) | 312 (0x0138) | - | - | - |
| `m_nodeLightingInfo` | [BakedLightingInfo\_t](/cs2/dumped_data/schema/worldrenderer/BakedLightingInfo_t) | 320 (0x0140) | - | - | - |
| `m_bHasBakedGeometryFlag` | [boolean](/cs2/api_reference/lua/base#boolean) | 392 (0x0188) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [WorldNode\_t](/deadlock/dumped_data/schema/scenesystem/WorldNode_t) | class | differs |

