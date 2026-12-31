> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "vphysics_save_cphysicsbody_t"
navbar: dynamic
asidebar: hide
---
# vphysics\_save\_cphysicsbody\_t

Schema class in module `vphysics2`.

## Summary

- Kind: `class`
- Module: `vphysics2`
- Size: `232 (0xE8)`
- Size bytes: `232`
- Parent: `RnBodyDesc_t`
- Inherited fields: `36`
- Product: Counter-Strike 2

## Inheritance

- [RnBodyDesc\_t](/cs2/dumped_data/schema/physicslib/RnBodyDesc_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nOldPointer` | [integer](/cs2/api_reference/lua/base#integer) | 224 (0xE0) | - | - | - |

## Inherited Fields From RnBodyDesc\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sDebugName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_vPosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 8 (0x08) | - | - | - |
| `m_qOrientation` | [QuaternionStorage](/cs2/api_reference/mathlib/quaternion#quaternionstorage) | 20 (0x14) | - | - | - |
| `m_vLinearVelocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 36 (0x24) | - | - | - |
| `m_vAngularVelocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 48 (0x30) | - | - | - |
| `m_vLocalMassCenter` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 60 (0x3C) | - | - | - |
| `m_LocalInertiaInv` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1), 3&gt; | 72 (0x48) | - | - | - |
| `m_flMassInv` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |
| `m_flGameMass` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |
| `m_flMassScaleInv` | [number](/cs2/api_reference/lua/base#number) | 116 (0x74) | - | - | - |
| `m_flInertiaScaleInv` | [number](/cs2/api_reference/lua/base#number) | 120 (0x78) | - | - | - |
| `m_flLinearDamping` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | - |
| `m_flAngularDamping` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_flLinearDragScale` | [number](/cs2/api_reference/lua/base#number) | 132 (0x84) | - | - | - |
| `m_flAngularDragScale` | [number](/cs2/api_reference/lua/base#number) | 136 (0x88) | - | - | - |
| `m_flLinearFluidDragScale` | [number](/cs2/api_reference/lua/base#number) | 140 (0x8C) | - | - | - |
| `m_flAngularFluidDragScale` | [number](/cs2/api_reference/lua/base#number) | 144 (0x90) | - | - | - |
| `m_vLastAwakeForceAccum` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 148 (0x94) | - | - | - |
| `m_vLastAwakeTorqueAccum` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 160 (0xA0) | - | - | - |
| `m_flBuoyancyScale` | [number](/cs2/api_reference/lua/base#number) | 172 (0xAC) | - | - | - |
| `m_flGravityScale` | [number](/cs2/api_reference/lua/base#number) | 176 (0xB0) | - | - | - |
| `m_flTimeScale` | [number](/cs2/api_reference/lua/base#number) | 180 (0xB4) | - | - | - |
| `m_nBodyType` | [number](/cs2/api_reference/lua/base#number) | 184 (0xB8) | - | - | - |
| `m_nGameIndex` | [number](/cs2/api_reference/lua/base#number) | 188 (0xBC) | - | - | - |
| `m_nGameFlags` | [number](/cs2/api_reference/lua/base#number) | 192 (0xC0) | - | - | - |
| `m_nMinVelocityIterations` | [number](/cs2/api_reference/lua/base#number) | 196 (0xC4) | - | - | - |
| `m_nMinPositionIterations` | [number](/cs2/api_reference/lua/base#number) | 197 (0xC5) | - | - | - |
| `m_nMassPriority` | [number](/cs2/api_reference/lua/base#number) | 198 (0xC6) | - | - | - |
| `m_bEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 199 (0xC7) | - | - | - |
| `m_bSleeping` | [boolean](/cs2/api_reference/lua/base#boolean) | 200 (0xC8) | - | - | - |
| `m_bIsContinuousEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 201 (0xC9) | - | - | - |
| `m_bDragEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 202 (0xCA) | - | - | - |
| `m_vGravity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 204 (0xCC) | - | - | - |
| `m_bSpeculativeEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 216 (0xD8) | - | - | - |
| `m_bHasShadowController` | [boolean](/cs2/api_reference/lua/base#boolean) | 217 (0xD9) | - | - | - |
| `m_nDynamicContinuousContactBehavior` | [DynamicContinuousContactBehavior\_t](/cs2/dumped_data/schema/physicslib/DynamicContinuousContactBehavior_t) | 218 (0xDA) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | vphysics2 | [vphysics\_save\_cphysicsbody\_t](/deadlock/dumped_data/schema/vphysics2/vphysics_save_cphysicsbody_t) | class | differs |

