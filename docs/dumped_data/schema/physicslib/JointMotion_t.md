> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "JointMotion_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# JointMotion\_t

Schema enum in module `physicslib`.

## Summary

- Kind: `enum`
- Module: `physicslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `JOINT_MOTION_FREE` | `0` | `0x00` | - |
| `JOINT_MOTION_LOCKED` | `1` | `0x01` | - |
| `JOINT_MOTION_COUNT` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CGenericConstraint](/cs2/dumped_data/schema/server/CGenericConstraint) | `m_nLinearMotionX` | server | - |
| [CGenericConstraint](/cs2/dumped_data/schema/server/CGenericConstraint) | `m_nLinearMotionY` | server | - |
| [CGenericConstraint](/cs2/dumped_data/schema/server/CGenericConstraint) | `m_nLinearMotionZ` | server | - |
| [CGenericConstraint](/cs2/dumped_data/schema/server/CGenericConstraint) | `m_nAngularMotionX` | server | - |
| [CGenericConstraint](/cs2/dumped_data/schema/server/CGenericConstraint) | `m_nAngularMotionY` | server | - |
| [CGenericConstraint](/cs2/dumped_data/schema/server/CGenericConstraint) | `m_nAngularMotionZ` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [JointMotion\_t](/deadlock/dumped_data/schema/physicslib/JointMotion_t) | enum | identical |

