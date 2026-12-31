> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSkeletonInstance"
navbar: dynamic
asidebar: hide
---
# CSkeletonInstance

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `1168 (0x0490)`
- Size bytes: `1168`
- Parent: `CGameSceneNode`
- Inherited fields: `34`
- Product: Counter-Strike 2

## Inheritance

- [CGameSceneNode](/cs2/dumped_data/schema/client/CGameSceneNode) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_modelState` | [CModelState](/cs2/dumped_data/schema/client/CModelState) | 320 (0x0140) | - | - | - |
| `m_bUseParentRenderBounds` | [boolean](/cs2/api_reference/lua/base#boolean) | 1008 (0x03F0) | - | - | `MNotSaved` |
| `m_bDisableSolidCollisionsForHierarchy` | [boolean](/cs2/api_reference/lua/base#boolean) | 1009 (0x03F1) | - | - | - |
| `m_bDirtyMotionType` | [boolean](/cs2/api_reference/lua/base#boolean) | 1010 (0x03F2) | - | - | `MNotSaved` |
| `m_bIsGeneratingLatchedParentSpaceState` | [boolean](/cs2/api_reference/lua/base#boolean) | 1011 (0x03F3) | - | - | `MNotSaved` |
| `m_materialGroup` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 1016 (0x03F8) | - | - | - |
| `m_nHitboxSet` | [number](/cs2/api_reference/lua/base#number) | 1020 (0x03FC) | - | - | - |

## Inherited Fields From CGameSceneNode

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bDirtyHierarchy` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)"<br />`MNotSaved` |
| `m_bDirtyBoneMergeInfo` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)"<br />`MNotSaved` |
| `m_bNetworkedPositionChanged` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)"<br />`MNotSaved` |
| `m_bNetworkedAnglesChanged` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)"<br />`MNotSaved` |
| `m_bNetworkedScaleChanged` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)"<br />`MNotSaved` |
| `m_bWillBeCallingPostDataUpdate` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)"<br />`MNotSaved` |
| `m_bBoneMergeFlex` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)"<br />`MNotSaved` |
| `m_nLatchAbsOrigin` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "2 (offset not encoded by schema)"<br />`MNotSaved` |
| `m_bDirtyBoneMergeBoneToRoot` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)"<br />`MNotSaved` |
| `m_nodeToWorld` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 16 (0x10) | - | - | `MNotSaved` |
| `m_pOwner` | [CEntityInstance](/cs2/dumped_data/schema/entity2/CEntityInstance)? | 48 (0x30) | - | - | `MNotSaved` |
| `m_pParent` | [CGameSceneNode](/cs2/dumped_data/schema/client/CGameSceneNode)? | 56 (0x38) | - | - | `MNotSaved` |
| `m_pChild` | [CGameSceneNode](/cs2/dumped_data/schema/client/CGameSceneNode)? | 64 (0x40) | - | - | `MNotSaved` |
| `m_pNextSibling` | [CGameSceneNode](/cs2/dumped_data/schema/client/CGameSceneNode)? | 72 (0x48) | - | - | `MNotSaved` |
| `m_hParent` | [CGameSceneNodeHandle](/cs2/dumped_data/schema/client/CGameSceneNodeHandle) | 112 (0x70) | - | - | - |
| `m_vecOrigin` | [CNetworkOriginCellCoordQuantizedVector](/cs2/dumped_data/schema/server/CNetworkOriginCellCoordQuantizedVector) | 128 (0x80) | - | - | - |
| `m_angRotation` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 184 (0xB8) | - | - | - |
| `m_flScale` | [number](/cs2/api_reference/lua/base#number) | 196 (0xC4) | - | - | - |
| `m_vecAbsOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 200 (0xC8) | - | - | - |
| `m_angAbsRotation` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 212 (0xD4) | - | - | - |
| `m_flAbsScale` | [number](/cs2/api_reference/lua/base#number) | 224 (0xE0) | - | - | - |
| `m_vecWrappedLocalOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 228 (0xE4) | - | - | `MNotSaved` |
| `m_angWrappedLocalRotation` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 240 (0xF0) | - | - | `MNotSaved` |
| `m_flWrappedScale` | [number](/cs2/api_reference/lua/base#number) | 252 (0xFC) | - | - | `MNotSaved` |
| `m_nParentAttachmentOrBone` | [number](/cs2/api_reference/lua/base#number) | 256 (0x0100) | - | - | `MNotSaved` |
| `m_bDebugAbsOriginChanges` | [boolean](/cs2/api_reference/lua/base#boolean) | 258 (0x0102) | - | - | `MNotSaved` |
| `m_bDormant` | [boolean](/cs2/api_reference/lua/base#boolean) | 259 (0x0103) | - | - | - |
| `m_bForceParentToBeNetworked` | [boolean](/cs2/api_reference/lua/base#boolean) | 260 (0x0104) | - | - | - |
| `m_nHierarchicalDepth` | [number](/cs2/api_reference/lua/base#number) | 263 (0x0107) | - | - | `MNotSaved` |
| `m_nHierarchyType` | [number](/cs2/api_reference/lua/base#number) | 264 (0x0108) | - | - | `MNotSaved` |
| `m_nDoNotSetAnimTimeInInvalidatePhysicsCount` | [number](/cs2/api_reference/lua/base#number) | 265 (0x0109) | - | - | `MNotSaved` |
| `m_name` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 268 (0x010C) | - | - | - |
| `m_hierarchyAttachName` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 288 (0x0120) | - | - | - |
| `m_flClientLocalScale` | [number](/cs2/api_reference/lua/base#number) | 292 (0x0124) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBodyComponentSkeletonInstance](/cs2/dumped_data/schema/client/CBodyComponentSkeletonInstance) | `m_skeletonInstance` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CSkeletonInstance](/cs2/dumped_data/schema/server/CSkeletonInstance) | class | - |
| Deadlock | client | [CSkeletonInstance](/deadlock/dumped_data/schema/client/CSkeletonInstance) | class | differs |

