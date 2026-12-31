> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VPhysXConstraintParams_t"
navbar: dynamic
asidebar: hide
---
# VPhysXConstraintParams\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `248 (0xF8)`
- Size bytes: `248`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nType` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nTranslateMotion` | [number](/cs2/api_reference/lua/base#number) | 1 (0x01) | - | - | - |
| `m_nRotateMotion` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `m_nFlags` | [number](/cs2/api_reference/lua/base#number) | 3 (0x03) | - | - | - |
| `m_anchor` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1), 2&gt; | 4 (0x04) | - | - | - |
| `m_axes` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[QuaternionStorage](/cs2/api_reference/mathlib/quaternion#quaternionstorage), 2&gt; | 28 (0x1C) | - | - | - |
| `m_maxForce` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_maxTorque` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_linearLimitValue` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_linearLimitRestitution` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_linearLimitSpring` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |
| `m_linearLimitDamping` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_twistLowLimitValue` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `m_twistLowLimitRestitution` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `m_twistLowLimitSpring` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |
| `m_twistLowLimitDamping` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `m_twistHighLimitValue` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | - |
| `m_twistHighLimitRestitution` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | - |
| `m_twistHighLimitSpring` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |
| `m_twistHighLimitDamping` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |
| `m_swing1LimitValue` | [number](/cs2/api_reference/lua/base#number) | 116 (0x74) | - | - | - |
| `m_swing1LimitRestitution` | [number](/cs2/api_reference/lua/base#number) | 120 (0x78) | - | - | - |
| `m_swing1LimitSpring` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | - |
| `m_swing1LimitDamping` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_swing2LimitValue` | [number](/cs2/api_reference/lua/base#number) | 132 (0x84) | - | - | - |
| `m_swing2LimitRestitution` | [number](/cs2/api_reference/lua/base#number) | 136 (0x88) | - | - | - |
| `m_swing2LimitSpring` | [number](/cs2/api_reference/lua/base#number) | 140 (0x8C) | - | - | - |
| `m_swing2LimitDamping` | [number](/cs2/api_reference/lua/base#number) | 144 (0x90) | - | - | - |
| `m_goalPosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 148 (0x94) | - | - | - |
| `m_goalOrientation` | [QuaternionStorage](/cs2/api_reference/mathlib/quaternion#quaternionstorage) | 160 (0xA0) | - | - | - |
| `m_goalAngularVelocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 176 (0xB0) | - | - | - |
| `m_driveSpringX` | [number](/cs2/api_reference/lua/base#number) | 188 (0xBC) | - | - | - |
| `m_driveSpringY` | [number](/cs2/api_reference/lua/base#number) | 192 (0xC0) | - | - | - |
| `m_driveSpringZ` | [number](/cs2/api_reference/lua/base#number) | 196 (0xC4) | - | - | - |
| `m_driveDampingX` | [number](/cs2/api_reference/lua/base#number) | 200 (0xC8) | - | - | - |
| `m_driveDampingY` | [number](/cs2/api_reference/lua/base#number) | 204 (0xCC) | - | - | - |
| `m_driveDampingZ` | [number](/cs2/api_reference/lua/base#number) | 208 (0xD0) | - | - | - |
| `m_driveSpringTwist` | [number](/cs2/api_reference/lua/base#number) | 212 (0xD4) | - | - | - |
| `m_driveSpringSwing` | [number](/cs2/api_reference/lua/base#number) | 216 (0xD8) | - | - | - |
| `m_driveSpringSlerp` | [number](/cs2/api_reference/lua/base#number) | 220 (0xDC) | - | - | - |
| `m_driveDampingTwist` | [number](/cs2/api_reference/lua/base#number) | 224 (0xE0) | - | - | - |
| `m_driveDampingSwing` | [number](/cs2/api_reference/lua/base#number) | 228 (0xE4) | - | - | - |
| `m_driveDampingSlerp` | [number](/cs2/api_reference/lua/base#number) | 232 (0xE8) | - | - | - |
| `m_solverIterationCount` | [number](/cs2/api_reference/lua/base#number) | 236 (0xEC) | - | - | - |
| `m_projectionLinearTolerance` | [number](/cs2/api_reference/lua/base#number) | 240 (0xF0) | - | - | - |
| `m_projectionAngularTolerance` | [number](/cs2/api_reference/lua/base#number) | 244 (0xF4) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VPhysXConstraint2\_t](/cs2/dumped_data/schema/modellib/VPhysXConstraint2_t) | `m_params` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [VPhysXConstraintParams\_t](/deadlock/dumped_data/schema/modellib/VPhysXConstraintParams_t) | class | differs |

