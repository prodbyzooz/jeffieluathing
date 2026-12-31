> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "JiggleBoneSettings_t"
navbar: dynamic
asidebar: hide
---
# JiggleBoneSettings\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `44 (0x2C)`
- Size bytes: `44`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nBoneIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flSpringStrength` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flMaxTimeStep` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flDamping` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_vBoundsMaxLS` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 16 (0x10) | - | - | - |
| `m_vBoundsMinLS` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 28 (0x1C) | - | - | - |
| `m_eSimSpace` | [JiggleBoneSimSpace](/cs2/dumped_data/schema/animgraphlib/JiggleBoneSimSpace) | 40 (0x28) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [JiggleBoneSettingsList\_t](/cs2/dumped_data/schema/animgraphlib/JiggleBoneSettingsList_t) | `m_boneSettings` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [JiggleBoneSettings\_t](/deadlock/dumped_data/schema/animgraphlib/JiggleBoneSettings_t) | class | differs |

