> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeBuildTaperedCapsuleRigid_t"
navbar: dynamic
asidebar: hide
---
# FeBuildTaperedCapsuleRigid\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `FeTaperedCapsuleRigid_t`
- Inherited fields: `5`
- Product: Counter-Strike 2

## Inheritance

- [FeTaperedCapsuleRigid\_t](/cs2/dumped_data/schema/physicslib/FeTaperedCapsuleRigid_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nPriority` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_nVertexMapHash` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_nAntitunnelGroupBits` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |

## Inherited Fields From FeTaperedCapsuleRigid\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `vSphere` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[value.View](/cs2/api_reference/engine/value#valueview), 2&gt; | 0 (0x00) | - | - | - |
| `nNode` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `nCollisionMask` | [number](/cs2/api_reference/lua/base#number) | 34 (0x22) | - | - | - |
| `nVertexMapIndex` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `nFlags` | [number](/cs2/api_reference/lua/base#number) | 38 (0x26) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeBuildTaperedCapsuleRigid\_t](/deadlock/dumped_data/schema/physicslib/FeBuildTaperedCapsuleRigid_t) | class | differs |

