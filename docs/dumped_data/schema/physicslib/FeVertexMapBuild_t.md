> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeVertexMapBuild_t"
navbar: dynamic
asidebar: hide
---
# FeVertexMapBuild\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_VertexMapName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_nNameHash` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_Color` | [Color](/cs2/api_reference/mathlib/color#color-1) | 12 (0x0C) | - | - | - |
| `m_flVolumetricSolveStrength` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nScaleSourceNode` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_Weights` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFeVertexMapBuildArray](/cs2/dumped_data/schema/physicslib/CFeVertexMapBuildArray) | `m_Array` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeVertexMapBuild\_t](/deadlock/dumped_data/schema/physicslib/FeVertexMapBuild_t) | class | differs |

