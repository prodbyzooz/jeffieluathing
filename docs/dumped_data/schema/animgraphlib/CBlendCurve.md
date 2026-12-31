> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBlendCurve"
navbar: dynamic
asidebar: hide
---
# CBlendCurve

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `8 (0x08)`
- Size bytes: `8`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flControlPoint1` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flControlPoint2` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AimMatrixOpFixedSettings\_t](/cs2/dumped_data/schema/animgraphlib/AimMatrixOpFixedSettings_t) | `m_biasAndClampBlendCurve` | animgraphlib | - |
| [CMotionMatchingUpdateNode](/cs2/dumped_data/schema/animgraphlib/CMotionMatchingUpdateNode) | `m_blendCurve` | animgraphlib | - |
| [CSelectorUpdateNode](/cs2/dumped_data/schema/animgraphlib/CSelectorUpdateNode) | `m_blendCurve` | animgraphlib | - |
| [CStateNodeTransitionData](/cs2/dumped_data/schema/animgraphlib/CStateNodeTransitionData) | `m_curve` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CBlendCurve](/deadlock/dumped_data/schema/animgraphlib/CBlendCurve) | class | differs |

