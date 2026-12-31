> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSolveIKTargetHandle_t"
navbar: dynamic
asidebar: hide
---
# CSolveIKTargetHandle\_t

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
| `m_positionHandle` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 0 (0x00) | - | - | - |
| `m_orientationHandle` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 2 (0x02) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSolveIKChainUpdateNode](/cs2/dumped_data/schema/animgraphlib/CSolveIKChainUpdateNode) | `m_targetHandles` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CSolveIKTargetHandle\_t](/deadlock/dumped_data/schema/animgraphlib/CSolveIKTargetHandle_t) | class | differs |

