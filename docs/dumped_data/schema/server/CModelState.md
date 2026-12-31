> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CModelState"
navbar: dynamic
asidebar: hide
---
# CModelState

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `656 (0x0290)`
- Size bytes: `656`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hModel` | [value.View](/cs2/api_reference/engine/value#valueview) | 160 (0xA0) | - | - | - |
| `m_ModelName` | [string](/cs2/api_reference/lua/base#string) | 168 (0xA8) | - | - | - |
| `m_pVPhysicsAggregate` | [IPhysAggregateInstance](/cs2/dumped_data/schema/vphysics2/IPhysAggregateInstance)? | 224 (0xE0) | - | - | `MPhysPtr` |
| `m_flRootBoneOffset_x` | [number](/cs2/api_reference/lua/base#number) | 232 (0xE8) | - | - | - |
| `m_flRootBoneOffset_y` | [number](/cs2/api_reference/lua/base#number) | 236 (0xEC) | - | - | - |
| `m_flRootBoneOffset_z` | [number](/cs2/api_reference/lua/base#number) | 240 (0xF0) | - | - | - |
| `m_nRootBoneOffsetResetSerialNumber` | [number](/cs2/api_reference/lua/base#number) | 244 (0xF4) | - | - | - |
| `m_bClientClothCreationSuppressed` | [boolean](/cs2/api_reference/lua/base#boolean) | 245 (0xF5) | - | - | - |
| `m_nAnimStateNoInterpSerialNumber` | [number](/cs2/api_reference/lua/base#number) | 480 (0x01E0) | - | - | - |
| `m_MeshGroupMask` | [integer](/cs2/api_reference/lua/base#integer) | 488 (0x01E8) | - | - | - |
| `m_nBodyGroupChoices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 568 (0x0238) | - | - | - |
| `m_nIdealMotionType` | [number](/cs2/api_reference/lua/base#number) | 642 (0x0282) | - | - | - |
| `m_nForceLOD` | [number](/cs2/api_reference/lua/base#number) | 643 (0x0283) | - | - | - |
| `m_nClothUpdateFlags` | [number](/cs2/api_reference/lua/base#number) | 644 (0x0284) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSkeletonInstance](/cs2/dumped_data/schema/server/CSkeletonInstance) | `m_modelState` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CModelState](/cs2/dumped_data/schema/client/CModelState) | class | - |
| Deadlock | server | [CModelState](/deadlock/dumped_data/schema/server/CModelState) | class | differs |

