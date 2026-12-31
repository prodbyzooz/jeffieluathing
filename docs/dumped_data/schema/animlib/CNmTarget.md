> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmTarget"
navbar: dynamic
asidebar: hide
---
# CNmTarget

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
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
| `m_transform` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 0 (0x00) | - | - | - |
| `m_boneID` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `m_bIsBoneTarget` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | - |
| `m_bIsUsingBoneSpaceOffsets` | [boolean](/cs2/api_reference/lua/base#boolean) | 41 (0x29) | - | - | - |
| `m_bHasOffsets` | [boolean](/cs2/api_reference/lua/base#boolean) | 42 (0x2A) | - | - | - |
| `m_bIsSet` | [boolean](/cs2/api_reference/lua/base#boolean) | 43 (0x2B) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmConstTargetNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmConstTargetNode::CDefinition) | `m_value` | animlib | - |
| [CNmFootIKTask](/cs2/dumped_data/schema/animlib/CNmFootIKTask) | `m_leftTarget` | animlib | - |
| [CNmFootIKTask](/cs2/dumped_data/schema/animlib/CNmFootIKTask) | `m_rightTarget` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmTarget](/deadlock/dumped_data/schema/animlib/CNmTarget) | class | differs |

