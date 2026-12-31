> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ConstraintSoundInfo"
navbar: dynamic
asidebar: hide
---
# ConstraintSoundInfo

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `152 (0x98)`
- Size bytes: `152`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vSampler` | [VelocitySampler](/cs2/dumped_data/schema/server/VelocitySampler) | 8 (0x08) | - | - | `MNotSaved` |
| `m_soundProfile` | [SimpleConstraintSoundProfile](/cs2/dumped_data/schema/server/SimpleConstraintSoundProfile) | 32 (0x20) | - | - | - |
| `m_forwardAxis` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 64 (0x40) | - | - | `MNotSaved` |
| `m_iszTravelSoundFwd` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |
| `m_iszTravelSoundBack` | [string](/cs2/api_reference/lua/base#string) | 88 (0x58) | - | - | - |
| `m_iszReversalSoundSmall` | [string](/cs2/api_reference/lua/base#string) | 120 (0x78) | - | - | - |
| `m_iszReversalSoundMedium` | [string](/cs2/api_reference/lua/base#string) | 128 (0x80) | - | - | - |
| `m_iszReversalSoundLarge` | [string](/cs2/api_reference/lua/base#string) | 136 (0x88) | - | - | - |
| `m_bPlayTravelSound` | [boolean](/cs2/api_reference/lua/base#boolean) | 144 (0x90) | - | - | `MNotSaved` |
| `m_bPlayReversalSound` | [boolean](/cs2/api_reference/lua/base#boolean) | 145 (0x91) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPhysHinge](/cs2/dumped_data/schema/server/CPhysHinge) | `m_soundInfo` | server | - |
| [CPhysSlideConstraint](/cs2/dumped_data/schema/server/CPhysSlideConstraint) | `m_soundInfo` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ConstraintSoundInfo](/deadlock/dumped_data/schema/server/ConstraintSoundInfo) | class | differs |

