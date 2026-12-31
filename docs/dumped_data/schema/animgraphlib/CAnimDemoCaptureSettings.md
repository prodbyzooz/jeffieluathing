> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimDemoCaptureSettings"
navbar: dynamic
asidebar: hide
---
# CAnimDemoCaptureSettings

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `128 (0x80)`
- Size bytes: `128`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vecErrorRangeSplineRotation` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Rotation Error Range"<br />`MPropertyGroupName`: "+Spline Settings" |
| `m_vecErrorRangeSplineTranslation` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Translation Error Range"<br />`MPropertyGroupName`: "+Spline Settings" |
| `m_vecErrorRangeSplineScale` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Scale Error Range"<br />`MPropertyGroupName`: "+Spline Settings" |
| `m_flIkRotation_MaxSplineError` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Max IK Rotation Error"<br />`MPropertyGroupName`: "+Spline Settings" |
| `m_flIkTranslation_MaxSplineError` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | `MPropertyFriendlyName`: "Max IK Translation Error"<br />`MPropertyGroupName`: "+Spline Settings" |
| `m_vecErrorRangeQuantizationRotation` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "Rotation Error Range"<br />`MPropertyGroupName`: "+Quantization Settings" |
| `m_vecErrorRangeQuantizationTranslation` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 40 (0x28) | - | - | `MPropertyFriendlyName`: "Translation Error Range"<br />`MPropertyGroupName`: "+Quantization Settings" |
| `m_vecErrorRangeQuantizationScale` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 48 (0x30) | - | - | `MPropertyFriendlyName`: "Scale Error Range"<br />`MPropertyGroupName`: "+Quantization Settings" |
| `m_flIkRotation_MaxQuantizationError` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | `MPropertyFriendlyName`: "Max IK Rotation Error"<br />`MPropertyGroupName`: "+Quantization Settings" |
| `m_flIkTranslation_MaxQuantizationError` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | `MPropertyFriendlyName`: "Max IK Translation Error"<br />`MPropertyGroupName`: "+Quantization Settings" |
| `m_baseSequence` | [string](/cs2/api_reference/lua/base#string) | 64 (0x40) | - | - | `MPropertyFriendlyName`: "Base Sequence"<br />`MPropertyGroupName`: "+Base Pose"<br />`MPropertyAttributeChoiceName`: "Sequence" |
| `m_nBaseSequenceFrame` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | `MPropertyFriendlyName`: "Base Sequence Frame"<br />`MPropertyGroupName`: "+Base Pose" |
| `m_boneSelectionMode` | [EDemoBoneSelectionMode](/cs2/dumped_data/schema/animgraphlib/EDemoBoneSelectionMode) | 76 (0x4C) | - | - | `MPropertyFriendlyName`: "Bone Selection Mode"<br />`MPropertyGroupName`: "+Bones"<br />`MPropertyAutoRebuildOnChange` |
| `m_bones` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[BoneDemoCaptureSettings\_t](/cs2/dumped_data/schema/animgraphlib/BoneDemoCaptureSettings_t)&gt; | 80 (0x50) | - | - | `MPropertyFriendlyName`: "Bones"<br />`MPropertyGroupName`: "+Bones"<br />`MPropertyAttrStateCallback` |
| `m_ikChains` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[IKDemoCaptureSettings\_t](/cs2/dumped_data/schema/animgraphlib/IKDemoCaptureSettings_t)&gt; | 104 (0x68) | - | - | `MPropertyFriendlyName`: "IK Chains" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDemoSettingsComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CDemoSettingsComponentUpdater) | `m_settings` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAnimDemoCaptureSettings](/deadlock/dumped_data/schema/animgraphlib/CAnimDemoCaptureSettings) | class | differs |

