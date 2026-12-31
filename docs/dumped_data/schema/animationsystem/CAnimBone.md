> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimBone"
navbar: dynamic
asidebar: hide
---
# CAnimBone

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_parent` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_pos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 20 (0x14) | - | - | - |
| `m_quat` | [QuaternionStorage](/cs2/api_reference/mathlib/quaternion#quaternionstorage) | 32 (0x20) | - | - | - |
| `m_scale` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_qAlignment` | [QuaternionStorage](/cs2/api_reference/mathlib/quaternion#quaternionstorage) | 52 (0x34) | - | - | - |
| `m_flags` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimKeyData](/cs2/dumped_data/schema/animationsystem/CAnimKeyData) | `m_boneArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CAnimBone](/deadlock/dumped_data/schema/animationsystem/CAnimBone) | class | differs |

