> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VPhysXJoint_t"
navbar: dynamic
asidebar: hide
---
# VPhysXJoint\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `208 (0xD0)`
- Size bytes: `208`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nType` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nBody1` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `m_nBody2` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nFlags` | [number](/cs2/api_reference/lua/base#number) | 6 (0x06) | - | - | - |
| `m_Frame1` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 16 (0x10) | - | - | - |
| `m_Frame2` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 48 (0x30) | - | - | - |
| `m_bEnableCollision` | [boolean](/cs2/api_reference/lua/base#boolean) | 80 (0x50) | - | - | - |
| `m_bIsLinearConstraintDisabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 81 (0x51) | - | - | - |
| `m_bIsAngularConstraintDisabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 82 (0x52) | - | - | - |
| `m_bEnableLinearLimit` | [boolean](/cs2/api_reference/lua/base#boolean) | 83 (0x53) | - | - | - |
| `m_LinearLimit` | [VPhysXRange\_t](/cs2/dumped_data/schema/modellib/VPhysXRange_t) | 84 (0x54) | - | - | - |
| `m_bEnableLinearMotor` | [boolean](/cs2/api_reference/lua/base#boolean) | 92 (0x5C) | - | - | - |
| `m_vLinearTargetVelocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 96 (0x60) | - | - | - |
| `m_flMaxForce` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |
| `m_bEnableSwingLimit` | [boolean](/cs2/api_reference/lua/base#boolean) | 112 (0x70) | - | - | - |
| `m_SwingLimit` | [VPhysXRange\_t](/cs2/dumped_data/schema/modellib/VPhysXRange_t) | 116 (0x74) | - | - | - |
| `m_bEnableTwistLimit` | [boolean](/cs2/api_reference/lua/base#boolean) | 124 (0x7C) | - | - | - |
| `m_TwistLimit` | [VPhysXRange\_t](/cs2/dumped_data/schema/modellib/VPhysXRange_t) | 128 (0x80) | - | - | - |
| `m_bEnableAngularMotor` | [boolean](/cs2/api_reference/lua/base#boolean) | 136 (0x88) | - | - | - |
| `m_vAngularTargetVelocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 140 (0x8C) | - | - | - |
| `m_flMaxTorque` | [number](/cs2/api_reference/lua/base#number) | 152 (0x98) | - | - | - |
| `m_flLinearFrequency` | [number](/cs2/api_reference/lua/base#number) | 156 (0x9C) | - | - | - |
| `m_flLinearDampingRatio` | [number](/cs2/api_reference/lua/base#number) | 160 (0xA0) | - | - | - |
| `m_flAngularFrequency` | [number](/cs2/api_reference/lua/base#number) | 164 (0xA4) | - | - | - |
| `m_flAngularDampingRatio` | [number](/cs2/api_reference/lua/base#number) | 168 (0xA8) | - | - | - |
| `m_flFriction` | [number](/cs2/api_reference/lua/base#number) | 172 (0xAC) | - | - | - |
| `m_flElasticity` | [number](/cs2/api_reference/lua/base#number) | 176 (0xB0) | - | - | - |
| `m_flElasticDamping` | [number](/cs2/api_reference/lua/base#number) | 180 (0xB4) | - | - | - |
| `m_flPlasticity` | [number](/cs2/api_reference/lua/base#number) | 184 (0xB8) | - | - | - |
| `m_Tag` | [string](/cs2/api_reference/lua/base#string) | 192 (0xC0) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VPhysXAggregateData\_t](/cs2/dumped_data/schema/modellib/VPhysXAggregateData_t) | `m_joints` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [VPhysXJoint\_t](/deadlock/dumped_data/schema/modellib/VPhysXJoint_t) | class | differs |

