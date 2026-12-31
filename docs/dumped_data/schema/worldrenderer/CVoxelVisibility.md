> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoxelVisibility"
navbar: dynamic
asidebar: hide
---
# CVoxelVisibility

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `160 (0xA0)`
- Size bytes: `160`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nBaseClusterCount` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_nPVSBytesPerCluster` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_vMinBounds` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 72 (0x48) | - | - | - |
| `m_vMaxBounds` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 84 (0x54) | - | - | - |
| `m_flGridSize` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `m_nSkyVisibilityCluster` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | - |
| `m_nSunVisibilityCluster` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | - |
| `m_NodeBlock` | [VoxelVisBlockOffset\_t](/cs2/dumped_data/schema/worldrenderer/VoxelVisBlockOffset_t) | 108 (0x6C) | - | - | - |
| `m_RegionBlock` | [VoxelVisBlockOffset\_t](/cs2/dumped_data/schema/worldrenderer/VoxelVisBlockOffset_t) | 116 (0x74) | - | - | - |
| `m_EnclosedClusterListBlock` | [VoxelVisBlockOffset\_t](/cs2/dumped_data/schema/worldrenderer/VoxelVisBlockOffset_t) | 124 (0x7C) | - | - | - |
| `m_EnclosedClustersBlock` | [VoxelVisBlockOffset\_t](/cs2/dumped_data/schema/worldrenderer/VoxelVisBlockOffset_t) | 132 (0x84) | - | - | - |
| `m_MasksBlock` | [VoxelVisBlockOffset\_t](/cs2/dumped_data/schema/worldrenderer/VoxelVisBlockOffset_t) | 140 (0x8C) | - | - | - |
| `m_nVisBlocks` | [VoxelVisBlockOffset\_t](/cs2/dumped_data/schema/worldrenderer/VoxelVisBlockOffset_t) | 148 (0x94) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | worldrenderer | [CVoxelVisibility](/deadlock/dumped_data/schema/worldrenderer/CVoxelVisibility) | class | differs |

