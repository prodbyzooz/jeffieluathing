> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimBoneDifference"
navbar: dynamic
asidebar: hide
---
# CAnimBoneDifference

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_parent` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_posError` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 32 (0x20) | - | - | - |
| `m_bHasRotation` | [boolean](/cs2/api_reference/lua/base#boolean) | 44 (0x2C) | - | - | - |
| `m_bHasMovement` | [boolean](/cs2/api_reference/lua/base#boolean) | 45 (0x2D) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimEncodeDifference](/cs2/dumped_data/schema/animationsystem/CAnimEncodeDifference) | `m_boneArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CAnimBoneDifference](/deadlock/dumped_data/schema/animationsystem/CAnimBoneDifference) | class | differs |

