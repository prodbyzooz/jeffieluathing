> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeBuildSphereRigid_t"
navbar: dynamic
asidebar: hide
---
# FeBuildSphereRigid\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `FeSphereRigid_t`
- Inherited fields: `5`
- Product: Counter-Strike 2

## Inheritance

- [FeSphereRigid\_t](/cs2/dumped_data/schema/physicslib/FeSphereRigid_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nPriority` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_nVertexMapHash` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_nAntitunnelGroupBits` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |

## Inherited Fields From FeSphereRigid\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `vSphere` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `nNode` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `nCollisionMask` | [number](/cs2/api_reference/lua/base#number) | 18 (0x12) | - | - | - |
| `nVertexMapIndex` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `nFlags` | [number](/cs2/api_reference/lua/base#number) | 22 (0x16) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeBuildSphereRigid\_t](/deadlock/dumped_data/schema/physicslib/FeBuildSphereRigid_t) | class | differs |

