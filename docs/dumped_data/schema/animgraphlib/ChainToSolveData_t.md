> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ChainToSolveData_t"
navbar: dynamic
asidebar: hide
---
# ChainToSolveData\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nChainIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_SolverSettings` | [IKSolverSettings\_t](/cs2/dumped_data/schema/animgraphlib/IKSolverSettings_t) | 4 (0x04) | - | - | - |
| `m_TargetSettings` | [IKTargetSettings\_t](/cs2/dumped_data/schema/animgraphlib/IKTargetSettings_t) | 16 (0x10) | - | - | - |
| `m_DebugSetting` | [SolveIKChainAnimNodeDebugSetting](/cs2/dumped_data/schema/animgraphlib/SolveIKChainAnimNodeDebugSetting) | 56 (0x38) | - | - | - |
| `m_flDebugNormalizedValue` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_vDebugOffset` | [VectorAligned](/cs2/api_reference/mathlib/vectoraligned#vectoraligned) | 64 (0x40) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [SolveIKChainPoseOpFixedSettings\_t](/cs2/dumped_data/schema/animgraphlib/SolveIKChainPoseOpFixedSettings_t) | `m_ChainsToSolveData` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [ChainToSolveData\_t](/deadlock/dumped_data/schema/animgraphlib/ChainToSolveData_t) | class | differs |

