> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CConstraintTarget"
navbar: dynamic
asidebar: hide
---
# CConstraintTarget

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_qOffset` | [Quaternion](/cs2/api_reference/mathlib/quaternion#quaternion-1) | 32 (0x20) | - | - | - |
| `m_vOffset` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 48 (0x30) | - | - | - |
| `m_nBoneHash` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_sName` | [string](/cs2/api_reference/lua/base#string) | 64 (0x40) | - | - | - |
| `m_flWeight` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_bIsAttachment` | [boolean](/cs2/api_reference/lua/base#boolean) | 89 (0x59) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseConstraint](/cs2/dumped_data/schema/modellib/CBaseConstraint) | `m_targets` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CConstraintTarget](/deadlock/dumped_data/schema/modellib/CConstraintTarget) | class | differs |

