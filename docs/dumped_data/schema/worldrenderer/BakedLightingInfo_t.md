> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "BakedLightingInfo_t"
navbar: dynamic
asidebar: hide
---
# BakedLightingInfo\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nLightmapVersionNumber` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nLightmapGameVersionNumber` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_vLightmapUvScale` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 8 (0x08) | - | - | - |
| `m_bHasLightmaps` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `m_bBakedShadowsGamma20` | [boolean](/cs2/api_reference/lua/base#boolean) | 17 (0x11) | - | - | - |
| `m_bCompressionEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 18 (0x12) | - | - | - |
| `m_nLPVEncoding` | [number](/cs2/api_reference/lua/base#number) | 19 (0x13) | - | - | - |
| `m_nLightmapEncoding` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_nChartPackIterations` | [number](/cs2/api_reference/lua/base#number) | 21 (0x15) | - | - | - |
| `m_nVradQuality` | [number](/cs2/api_reference/lua/base#number) | 22 (0x16) | - | - | - |
| `m_lightMaps` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 24 (0x18) | - | - | - |
| `m_bakedShadows` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[BakedLightingInfo\_t.BakedShadowAssignment\_t](/cs2/dumped_data/schema/worldrenderer/BakedLightingInfo_t::BakedShadowAssignment_t)&gt; | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [World\_t](/cs2/dumped_data/schema/worldrenderer/World_t) | `m_worldLightingInfo` | worldrenderer | - |
| [WorldBuilderParams\_t](/cs2/dumped_data/schema/worldrenderer/WorldBuilderParams_t) | `m_bakedLightingInfo` | worldrenderer | - |
| [WorldNode\_t](/cs2/dumped_data/schema/worldrenderer/WorldNode_t) | `m_nodeLightingInfo` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [BakedLightingInfo\_t](/deadlock/dumped_data/schema/scenesystem/BakedLightingInfo_t) | class | differs |

