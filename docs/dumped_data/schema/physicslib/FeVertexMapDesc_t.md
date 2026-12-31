> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeVertexMapDesc_t"
navbar: dynamic
asidebar: hide
---
# FeVertexMapDesc\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `sName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `nNameHash` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `nColor` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `nFlags` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `nVertexBase` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `nVertexCount` | [number](/cs2/api_reference/lua/base#number) | 22 (0x16) | - | - | - |
| `nMapOffset` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `nNodeListOffset` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `vCenterOfMass` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 32 (0x20) | - | - | - |
| `flVolumetricSolveStrength` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `nScaleSourceNode` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `nNodeListCount` | [number](/cs2/api_reference/lua/base#number) | 50 (0x32) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_VertexMaps` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeVertexMapDesc\_t](/deadlock/dumped_data/schema/physicslib/FeVertexMapDesc_t) | class | differs |

