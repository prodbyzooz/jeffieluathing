> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleRotationLockType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleRotationLockType\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_ROTATION_LOCK_NONE` | `0` | `0x00` | `MPropertyFriendlyName`: "Don't Set" |
| `PARTICLE_ROTATION_LOCK_ROTATIONS` | `1` | `0x01` | `MPropertyFriendlyName`: "Set Rotations" |
| `PARTICLE_ROTATION_LOCK_NORMAL` | `2` | `0x02` | `MPropertyFriendlyName`: "Set Normal" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_LockToBone](/cs2/dumped_data/schema/particles/C_OP_LockToBone) | `m_nRotationSetType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleRotationLockType\_t](/deadlock/dumped_data/schema/particles/ParticleRotationLockType_t) | enum | identical |

