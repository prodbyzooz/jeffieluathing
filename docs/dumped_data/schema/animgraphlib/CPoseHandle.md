> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPoseHandle"
navbar: dynamic
asidebar: hide
---
# CPoseHandle

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_eType` | [PoseType\_t](/cs2/dumped_data/schema/animgraphlib/PoseType_t) | 2 (0x02) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AimMatrixOpFixedSettings\_t](/cs2/dumped_data/schema/animgraphlib/AimMatrixOpFixedSettings_t) | `m_poseCacheHandles` | animgraphlib | - |
| [CFootAdjustmentUpdateNode](/cs2/dumped_data/schema/animgraphlib/CFootAdjustmentUpdateNode) | `m_hBasePoseCacheHandle` | animgraphlib | - |
| [CLeanMatrixUpdateNode](/cs2/dumped_data/schema/animgraphlib/CLeanMatrixUpdateNode) | `m_poses` | animgraphlib | - |
| [CSingleFrameUpdateNode](/cs2/dumped_data/schema/animgraphlib/CSingleFrameUpdateNode) | `m_hPoseCacheHandle` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CPoseHandle](/deadlock/dumped_data/schema/animgraphlib/CPoseHandle) | class | differs |

