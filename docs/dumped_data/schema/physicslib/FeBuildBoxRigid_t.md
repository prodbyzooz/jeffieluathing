> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeBuildBoxRigid_t"
navbar: dynamic
asidebar: hide
---
# FeBuildBoxRigid\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `FeBoxRigid_t`
- Inherited fields: `6`
- Product: Counter-Strike 2

## Inheritance

- [FeBoxRigid\_t](/cs2/dumped_data/schema/physicslib/FeBoxRigid_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nPriority` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_nVertexMapHash` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_nAntitunnelGroupBits` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |

## Inherited Fields From FeBoxRigid\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `tmFrame2` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 0 (0x00) | - | - | - |
| `nNode` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `nCollisionMask` | [number](/cs2/api_reference/lua/base#number) | 34 (0x22) | - | - | - |
| `vSize` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 36 (0x24) | - | - | - |
| `nVertexMapIndex` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `nFlags` | [number](/cs2/api_reference/lua/base#number) | 50 (0x32) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeBuildBoxRigid\_t](/deadlock/dumped_data/schema/physicslib/FeBuildBoxRigid_t) | class | differs |

