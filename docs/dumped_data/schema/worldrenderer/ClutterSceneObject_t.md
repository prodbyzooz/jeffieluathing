> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ClutterSceneObject_t"
navbar: dynamic
asidebar: hide
---
# ClutterSceneObject\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `176 (0xB0)`
- Size bytes: `176`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Bounds` | [AABB\_t](/cs2/api_reference/mathlib/aabb#aabb_t) | 0 (0x00) | - | - | - |
| `m_flags` | [ObjectTypeFlags\_t](/cs2/dumped_data/schema/worldrenderer/ObjectTypeFlags_t) | 24 (0x18) | - | - | - |
| `m_nLayer` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_instancePositions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1)&gt; | 32 (0x20) | - | - | - |
| `m_instanceScales` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 80 (0x50) | - | - | - |
| `m_instanceTintSrgb` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Color](/cs2/api_reference/mathlib/color#color-1)&gt; | 104 (0x68) | - | - | - |
| `m_tiles` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ClutterTile\_t](/cs2/dumped_data/schema/worldrenderer/ClutterTile_t)&gt; | 128 (0x80) | - | - | - |
| `m_renderableModel` | [value.View](/cs2/api_reference/engine/value#valueview) | 152 (0x98) | - | - | - |
| `m_materialGroup` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 160 (0xA0) | - | - | - |
| `m_flBeginCullSize` | [number](/cs2/api_reference/lua/base#number) | 164 (0xA4) | - | - | - |
| `m_flEndCullSize` | [number](/cs2/api_reference/lua/base#number) | 168 (0xA8) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [WorldNode\_t](/cs2/dumped_data/schema/worldrenderer/WorldNode_t) | `m_clutterSceneObjects` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [ClutterSceneObject\_t](/deadlock/dumped_data/schema/scenesystem/ClutterSceneObject_t) | class | differs |

