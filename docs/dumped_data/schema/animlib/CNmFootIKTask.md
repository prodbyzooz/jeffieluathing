> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmFootIKTask"
navbar: dynamic
asidebar: hide
---
# CNmFootIKTask

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `320 (0x0140)`
- Size bytes: `320`
- Parent: `CNmPoseTask`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [CNmPoseTask](/cs2/dumped_data/schema/animlib/CNmPoseTask) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nLeftEffectorBoneIdx` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |
| `m_nRightEffectorBoneIdx` | [number](/cs2/api_reference/lua/base#number) | 116 (0x74) | - | - | - |
| `m_leftTargetTransform` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 128 (0x80) | - | - | - |
| `m_rightTargetTransform` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 160 (0xA0) | - | - | - |
| `m_nLeftTargetBoneIdx` | [number](/cs2/api_reference/lua/base#number) | 192 (0xC0) | - | - | - |
| `m_nRightTargetBoneIdx` | [number](/cs2/api_reference/lua/base#number) | 196 (0xC4) | - | - | - |
| `m_leftTarget` | [CNmTarget](/cs2/dumped_data/schema/animlib/CNmTarget) | 208 (0xD0) | - | - | - |
| `m_rightTarget` | [CNmTarget](/cs2/dumped_data/schema/animlib/CNmTarget) | 256 (0x0100) | - | - | - |
| `m_blendMode` | [NmIKBlendMode\_t](/cs2/dumped_data/schema/animlib/NmIKBlendMode_t) | 304 (0x0130) | - | - | - |
| `m_flBlendWeight` | [number](/cs2/api_reference/lua/base#number) | 308 (0x0134) | - | - | - |
| `m_bIsTargetInWorldSpace` | [boolean](/cs2/api_reference/lua/base#boolean) | 312 (0x0138) | - | - | - |
| `m_bIsRunningFromDeserializedData` | [boolean](/cs2/api_reference/lua/base#boolean) | 313 (0x0139) | - | - | - |

## Inherited Fields From CNmPoseTask

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmFootIKTask](/deadlock/dumped_data/schema/animlib/CNmFootIKTask) | class | differs |

