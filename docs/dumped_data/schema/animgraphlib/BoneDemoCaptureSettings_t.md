> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "BoneDemoCaptureSettings_t"
navbar: dynamic
asidebar: hide
---
# BoneDemoCaptureSettings\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_boneName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Bone"<br />`MPropertyAttributeChoiceName`: "Bone" |
| `m_flErrorSplineRotationMax` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertySuppressField` |
| `m_flErrorSplineTranslationMax` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertySuppressField` |
| `m_flErrorSplineScaleMax` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertySuppressField` |
| `m_flErrorQuantizationRotationMax` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MPropertySuppressField` |
| `m_flErrorQuantizationTranslationMax` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | `MPropertySuppressField` |
| `m_flErrorQuantizationScaleMax` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | `MPropertySuppressField` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimDemoCaptureSettings](/cs2/dumped_data/schema/animgraphlib/CAnimDemoCaptureSettings) | `m_bones` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [BoneDemoCaptureSettings\_t](/deadlock/dumped_data/schema/animgraphlib/BoneDemoCaptureSettings_t) | class | differs |

