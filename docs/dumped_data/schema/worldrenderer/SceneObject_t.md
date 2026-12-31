> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SceneObject_t"
navbar: dynamic
asidebar: hide
---
# SceneObject\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `144 (0x90)`
- Size bytes: `144`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nObjectID` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_vTransform` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[Vector4D](/cs2/api_reference/mathlib/vector4d#vector4d), 3&gt; | 4 (0x04) | - | - | - |
| `m_flFadeStartDistance` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_flFadeEndDistance` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_vTintColor` | [Vector4D](/cs2/api_reference/mathlib/vector4d#vector4d) | 60 (0x3C) | - | - | - |
| `m_skin` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |
| `m_nObjectTypeFlags` | [ObjectTypeFlags\_t](/cs2/dumped_data/schema/worldrenderer/ObjectTypeFlags_t) | 88 (0x58) | - | - | - |
| `m_vLightingOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 92 (0x5C) | - | - | - |
| `m_nOverlayRenderOrder` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | - |
| `m_nLODOverride` | [number](/cs2/api_reference/lua/base#number) | 106 (0x6A) | - | - | - |
| `m_nCubeMapPrecomputedHandshake` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |
| `m_nLightProbeVolumePrecomputedHandshake` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |
| `m_flEmissiveLightingBoost` | [number](/cs2/api_reference/lua/base#number) | 116 (0x74) | - | - | - |
| `m_renderableModel` | [value.View](/cs2/api_reference/engine/value#valueview) | 128 (0x80) | - | - | - |
| `m_renderable` | [value.View](/cs2/api_reference/engine/value#valueview) | 136 (0x88) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [WorldNode\_t](/cs2/dumped_data/schema/worldrenderer/WorldNode_t) | `m_sceneObjects` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [SceneObject\_t](/deadlock/dumped_data/schema/scenesystem/SceneObject_t) | class | differs |

