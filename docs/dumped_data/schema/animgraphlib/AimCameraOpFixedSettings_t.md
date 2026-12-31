> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AimCameraOpFixedSettings_t"
navbar: dynamic
asidebar: hide
---
# AimCameraOpFixedSettings\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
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
| `m_nChainIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nCameraJointIndex` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nPelvisJointIndex` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_nClavicleLeftJointIndex` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_nClavicleRightJointIndex` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nDepenetrationJointIndex` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_propJoints` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAimCameraUpdateNode](/cs2/dumped_data/schema/animgraphlib/CAimCameraUpdateNode) | `m_opFixedSettings` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [AimCameraOpFixedSettings\_t](/deadlock/dumped_data/schema/animgraphlib/AimCameraOpFixedSettings_t) | class | differs |

