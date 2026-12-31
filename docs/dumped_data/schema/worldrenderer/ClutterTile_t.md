> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ClutterTile_t"
navbar: dynamic
asidebar: hide
---
# ClutterTile\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nFirstInstance` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nLastInstance` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_BoundsWs` | [AABB\_t](/cs2/api_reference/mathlib/aabb#aabb_t) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ClutterSceneObject\_t](/cs2/dumped_data/schema/worldrenderer/ClutterSceneObject_t) | `m_tiles` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [ClutterTile\_t](/deadlock/dumped_data/schema/scenesystem/ClutterTile_t) | class | differs |

