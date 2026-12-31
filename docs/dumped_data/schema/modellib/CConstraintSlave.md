> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CConstraintSlave"
navbar: dynamic
asidebar: hide
---
# CConstraintSlave

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_qBaseOrientation` | [Quaternion](/cs2/api_reference/mathlib/quaternion#quaternion-1) | 0 (0x00) | - | - | - |
| `m_vBasePosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 16 (0x10) | - | - | - |
| `m_nBoneHash` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flWeight` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_sName` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseConstraint](/cs2/dumped_data/schema/modellib/CBaseConstraint) | `m_slaves` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CConstraintSlave](/deadlock/dumped_data/schema/modellib/CConstraintSlave) | class | differs |

