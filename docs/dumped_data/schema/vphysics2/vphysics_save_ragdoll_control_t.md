> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "vphysics_save_ragdoll_control_t"
navbar: dynamic
asidebar: hide
---
# vphysics\_save\_ragdoll\_control\_t

Schema class in module `vphysics2`.

## Summary

- Kind: `class`
- Module: `vphysics2`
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
| `m_flMinSpringFrequency` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flMaxSpringFrequency` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flMaxStretch` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_bSolidCollisionAtZeroWeight` | [boolean](/cs2/api_reference/lua/base#boolean) | 12 (0x0C) | - | - | - |
| `m_bRequiresDynamicBodies` | [boolean](/cs2/api_reference/lua/base#boolean) | 13 (0x0D) | - | - | - |
| `m_bIgnoreTeleport` | [boolean](/cs2/api_reference/lua/base#boolean) | 14 (0x0E) | - | - | - |
| `m_vLinearVelocityAccumulator` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 16 (0x10) | - | - | - |
| `m_vAngularVelocityAccumulator` | [RotationVector](/cs2/api_reference/mathlib/euler#rotationvector) | 28 (0x1C) | - | - | - |
| `m_vForceAccumulator` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 40 (0x28) | - | - | - |
| `m_nBodyCount` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | vphysics2 | [vphysics\_save\_ragdoll\_control\_t](/deadlock/dumped_data/schema/vphysics2/vphysics_save_ragdoll_control_t) | class | differs |

