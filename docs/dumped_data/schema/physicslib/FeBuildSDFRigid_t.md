> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeBuildSDFRigid_t"
navbar: dynamic
asidebar: hide
---
# FeBuildSDFRigid\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `FeSDFRigid_t`
- Inherited fields: `11`
- Product: Counter-Strike 2

## Inheritance

- [FeSDFRigid\_t](/cs2/dumped_data/schema/physicslib/FeSDFRigid_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nPriority` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_nVertexMapHash` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `m_nAntitunnelGroupBits` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |

## Inherited Fields From FeSDFRigid\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `vLocalMin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `vLocalMax` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 12 (0x0C) | - | - | - |
| `flBounciness` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `nNode` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `nCollisionMask` | [number](/cs2/api_reference/lua/base#number) | 30 (0x1E) | - | - | - |
| `nVertexMapIndex` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `nFlags` | [number](/cs2/api_reference/lua/base#number) | 34 (0x22) | - | - | - |
| `m_Distances` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 40 (0x28) | - | - | - |
| `m_nWidth` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_nHeight` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_nDepth` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeBuildSDFRigid\_t](/deadlock/dumped_data/schema/physicslib/FeBuildSDFRigid_t) | class | differs |

