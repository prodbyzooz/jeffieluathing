> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CShatterGlassShard"
navbar: dynamic
asidebar: hide
---
# CShatterGlassShard

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `184 (0xB8)`
- Size bytes: `184`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hShardHandle` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_vecPanelVertices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Vector2D](/cs2/api_reference/mathlib/vector2#vector2d)&gt; | 16 (0x10) | - | - | `MNotSaved` |
| `m_vLocalPanelSpaceOrigin` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 40 (0x28) | - | - | `MNotSaved` |
| `m_hModel` | [value.View](/cs2/api_reference/engine/value#valueview) | 48 (0x30) | - | - | `MNotSaved` |
| `m_hPhysicsEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 56 (0x38) | - | - | - |
| `m_hParentPanel` | [value.View](/cs2/api_reference/engine/value#valueview) | 60 (0x3C) | - | - | - |
| `m_hParentShard` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_ShatterStressType` | [ShatterGlassStressType](/cs2/dumped_data/schema/server/ShatterGlassStressType) | 68 (0x44) | - | - | - |
| `m_vecStressVelocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 72 (0x48) | - | - | - |
| `m_bCreatedModel` | [boolean](/cs2/api_reference/lua/base#boolean) | 84 (0x54) | - | - | `MNotSaved` |
| `m_flLongestEdge` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | `MNotSaved` |
| `m_flShortestEdge` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | `MNotSaved` |
| `m_flLongestAcross` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | `MNotSaved` |
| `m_flShortestAcross` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | `MNotSaved` |
| `m_flSumOfAllEdges` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | `MNotSaved` |
| `m_flArea` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | `MNotSaved` |
| `m_nOnFrameEdge` | [OnFrame](/cs2/dumped_data/schema/server/OnFrame) | 112 (0x70) | - | - | - |
| `m_nSubShardGeneration` | [number](/cs2/api_reference/lua/base#number) | 116 (0x74) | - | - | - |
| `m_vecAverageVertPosition` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 120 (0x78) | - | - | `MNotSaved` |
| `m_bAverageVertPositionIsValid` | [boolean](/cs2/api_reference/lua/base#boolean) | 128 (0x80) | - | - | `MNotSaved` |
| `m_vecPanelSpaceStressPositionA` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 132 (0x84) | - | - | - |
| `m_vecPanelSpaceStressPositionB` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 140 (0x8C) | - | - | - |
| `m_bStressPositionAIsValid` | [boolean](/cs2/api_reference/lua/base#boolean) | 148 (0x94) | - | - | - |
| `m_bStressPositionBIsValid` | [boolean](/cs2/api_reference/lua/base#boolean) | 149 (0x95) | - | - | - |
| `m_bFlaggedForRemoval` | [boolean](/cs2/api_reference/lua/base#boolean) | 150 (0x96) | - | - | - |
| `m_flPhysicsEntitySpawnedAtTime` | [number](/cs2/api_reference/lua/base#number) | 152 (0x98) | - | - | - |
| `m_hEntityHittingMe` | [value.View](/cs2/api_reference/engine/value#valueview) | 156 (0x9C) | - | - | - |
| `m_vecNeighbors` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 160 (0xA0) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CShatterGlassShard](/deadlock/dumped_data/schema/server/CShatterGlassShard) | class | differs |

