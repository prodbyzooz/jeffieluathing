> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FootFixedSettings"
navbar: dynamic
asidebar: hide
---
# FootFixedSettings

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_traceSettings` | [TraceSettings\_t](/cs2/dumped_data/schema/animgraphlib/TraceSettings_t) | 0 (0x00) | - | - | - |
| `m_vFootBaseBindPosePositionMS` | [VectorAligned](/cs2/api_reference/mathlib/vectoraligned#vectoraligned) | 16 (0x10) | - | - | - |
| `m_flFootBaseLength` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flMaxRotationLeft` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_flMaxRotationRight` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_footstepLandedTagIndex` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_bEnableTracing` | [boolean](/cs2/api_reference/lua/base#boolean) | 48 (0x30) | - | - | - |
| `m_flTraceAngleBlend` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_nDisableTagIndex` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_nFootIndex` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFootLockUpdateNode](/cs2/dumped_data/schema/animgraphlib/CFootLockUpdateNode) | `m_footSettings` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [FootFixedSettings](/deadlock/dumped_data/schema/animgraphlib/FootFixedSettings) | class | differs |

