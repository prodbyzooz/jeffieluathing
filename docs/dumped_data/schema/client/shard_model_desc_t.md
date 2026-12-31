> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "shard_model_desc_t"
navbar: dynamic
asidebar: hide
---
# shard\_model\_desc\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `128 (0x80)`
- Size bytes: `128`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nModelID` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_hMaterialBase` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |
| `m_hMaterialDamageOverlay` | [value.View](/cs2/api_reference/engine/value#valueview) | 24 (0x18) | - | - | - |
| `m_solid` | [ShardSolid\_t](/cs2/dumped_data/schema/server/ShardSolid_t) | 32 (0x20) | - | - | - |
| `m_vecPanelSize` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 36 (0x24) | - | - | - |
| `m_vecStressPositionA` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 44 (0x2C) | - | - | - |
| `m_vecStressPositionB` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 52 (0x34) | - | - | - |
| `m_vecPanelVertices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Vector2D](/cs2/api_reference/mathlib/vector2#vector2d)&gt; | 64 (0x40) | - | - | - |
| `m_vInitialPanelVertices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Vector4D](/cs2/api_reference/mathlib/vector4d#vector4d)&gt; | 88 (0x58) | - | - | - |
| `m_flGlassHalfThickness` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |
| `m_bHasParent` | [boolean](/cs2/api_reference/lua/base#boolean) | 116 (0x74) | - | - | - |
| `m_bParentFrozen` | [boolean](/cs2/api_reference/lua/base#boolean) | 117 (0x75) | - | - | - |
| `m_SurfacePropStringToken` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 120 (0x78) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_ShatterGlassShardPhysics](/cs2/dumped_data/schema/client/C_ShatterGlassShardPhysics) | `m_ShardDesc` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [shard\_model\_desc\_t](/cs2/dumped_data/schema/server/shard_model_desc_t) | class | - |
| Deadlock | client | [shard\_model\_desc\_t](/deadlock/dumped_data/schema/client/shard_model_desc_t) | class | differs |

