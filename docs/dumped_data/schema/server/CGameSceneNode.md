> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CGameSceneNode"
navbar: dynamic
asidebar: hide
---
# CGameSceneNode

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `272 (0x0110)`
- Size bytes: `272`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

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
| `m_pParent` | [CGameSceneNode](/cs2/dumped_data/schema/server/CGameSceneNode)? | 56 (0x38) | - | - | `MNotSaved` |
| `m_pChild` | [CGameSceneNode](/cs2/dumped_data/schema/server/CGameSceneNode)? | 64 (0x40) | - | - | `MNotSaved` |
| `m_pNextSibling` | [CGameSceneNode](/cs2/dumped_data/schema/server/CGameSceneNode)? | 72 (0x48) | - | - | `MNotSaved` |
| `m_hParent` | [CGameSceneNodeHandle](/cs2/dumped_data/schema/server/CGameSceneNodeHandle) | 112 (0x70) | - | - | - |
| `m_vecOrigin` | [CNetworkOriginCellCoordQuantizedVector](/cs2/dumped_data/schema/server/CNetworkOriginCellCoordQuantizedVector) | 128 (0x80) | - | - | - |
| `m_angRotation` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 184 (0xB8) | - | - | - |
| `m_flScale` | [number](/cs2/api_reference/lua/base#number) | 196 (0xC4) | - | - | - |
| `m_vecAbsOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 200 (0xC8) | - | - | - |
| `m_angAbsRotation` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 212 (0xD4) | - | - | - |
| `m_flAbsScale` | [number](/cs2/api_reference/lua/base#number) | 224 (0xE0) | - | - | - |
| `m_nParentAttachmentOrBone` | [number](/cs2/api_reference/lua/base#number) | 228 (0xE4) | - | - | `MNotSaved` |
| `m_bDebugAbsOriginChanges` | [boolean](/cs2/api_reference/lua/base#boolean) | 230 (0xE6) | - | - | `MNotSaved` |
| `m_bDormant` | [boolean](/cs2/api_reference/lua/base#boolean) | 231 (0xE7) | - | - | - |
| `m_bForceParentToBeNetworked` | [boolean](/cs2/api_reference/lua/base#boolean) | 232 (0xE8) | - | - | - |
| `m_nHierarchicalDepth` | [number](/cs2/api_reference/lua/base#number) | 235 (0xEB) | - | - | `MNotSaved` |
| `m_nHierarchyType` | [number](/cs2/api_reference/lua/base#number) | 236 (0xEC) | - | - | `MNotSaved` |
| `m_nDoNotSetAnimTimeInInvalidatePhysicsCount` | [number](/cs2/api_reference/lua/base#number) | 237 (0xED) | - | - | `MNotSaved` |
| `m_name` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 240 (0xF0) | - | - | - |
| `m_hierarchyAttachName` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 260 (0x0104) | - | - | - |
| `m_flClientLocalScale` | [number](/cs2/api_reference/lua/base#number) | 264 (0x0108) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBodyComponent](/cs2/dumped_data/schema/server/CBodyComponent) | `m_pSceneNode` | server | - |
| [CBodyComponentPoint](/cs2/dumped_data/schema/server/CBodyComponentPoint) | `m_sceneNode` | server | - |
| [CSkeletonInstance](/cs2/dumped_data/schema/server/CSkeletonInstance) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CGameSceneNode](/cs2/dumped_data/schema/client/CGameSceneNode) | class | - |
| Deadlock | server | [CGameSceneNode](/deadlock/dumped_data/schema/server/CGameSceneNode) | class | differs |

