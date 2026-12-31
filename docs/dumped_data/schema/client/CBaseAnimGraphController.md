> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBaseAnimGraphController"
navbar: dynamic
asidebar: hide
---
# CBaseAnimGraphController

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `1696 (0x06A0)`
- Size bytes: `1696`
- Parent: `CSkeletonAnimationController`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CSkeletonAnimationController](/cs2/dumped_data/schema/server/CSkeletonAnimationController) (class)
- [ISkeletonAnimationController](/cs2/dumped_data/schema/server/ISkeletonAnimationController) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nAnimationAlgorithm` | [AnimationAlgorithm\_t](/cs2/dumped_data/schema/server/AnimationAlgorithm_t) | 24 (0x18) | - | - | - |
| `m_nNextExternalGraphHandle` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_vecSecondarySkeletonSlotIDs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 32 (0x20) | - | - | - |
| `m_vecSecondarySkeletons` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CBaseAnimGraph](/cs2/dumped_data/schema/client/CBaseAnimGraph)&gt; | 56 (0x38) | - | - | - |
| `m_nSecondarySkeletonMasterCount` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_flSoundSyncTime` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `m_nActiveIKChainMask` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |
| `m_hSequence` | [number](/cs2/api_reference/lua/base#number) | 176 (0xB0) | - | - | - |
| `m_flSeqStartTime` | [number](/cs2/api_reference/lua/base#number) | 180 (0xB4) | - | - | - |
| `m_flSeqFixedCycle` | [number](/cs2/api_reference/lua/base#number) | 184 (0xB8) | - | - | - |
| `m_nAnimLoopMode` | [AnimLoopMode\_t](/cs2/dumped_data/schema/server/AnimLoopMode_t) | 188 (0xBC) | - | - | - |
| `m_flPlaybackRate` | [value.QuantizedFloat](/cs2/api_reference/engine/value#valuequantizedfloat) | 192 (0xC0) | - | - | - |
| `m_nNotifyState` | [SequenceFinishNotifyState\_t](/cs2/dumped_data/schema/server/SequenceFinishNotifyState_t) | 204 (0xCC) | - | - | - |
| `m_bNetworkedAnimationInputsChanged` | [boolean](/cs2/api_reference/lua/base#boolean) | 205 (0xCD) | - | - | - |
| `m_bNetworkedSequenceChanged` | [boolean](/cs2/api_reference/lua/base#boolean) | 206 (0xCE) | - | - | - |
| `m_bLastUpdateSkipped` | [boolean](/cs2/api_reference/lua/base#boolean) | 207 (0xCF) | - | - | - |
| `m_bSequenceFinished` | [boolean](/cs2/api_reference/lua/base#boolean) | 208 (0xD0) | - | - | - |
| `m_nPrevAnimUpdateTick` | [number](/cs2/api_reference/lua/base#number) | 212 (0xD4) | - | - | - |
| `m_hGraphDefinitionAG2` | [value.View](/cs2/api_reference/engine/value#valueview) | 880 (0x0370) | - | - | - |
| `m_SerializePoseRecipeAG2Slots` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[AnimGraph2SerializedPoseRecipeSlot\_t](/cs2/dumped_data/schema/client/AnimGraph2SerializedPoseRecipeSlot_t)&gt; | 888 (0x0378) | - | - | `MNotSaved` |
| `m_SerializePoseRecipeAG2Dynamic` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 992 (0x03E0) | - | - | `MNotSaved` |
| `m_nSerializePoseRecipeAG2ActiveSlot` | [number](/cs2/api_reference/lua/base#number) | 1016 (0x03F8) | - | - | `MNotSaved` |
| `m_nSerializePoseRecipeVersionAG2` | [number](/cs2/api_reference/lua/base#number) | 1020 (0x03FC) | - | - | `MNotSaved` |
| `m_nServerGraphInstanceIteration` | [number](/cs2/api_reference/lua/base#number) | 1024 (0x0400) | - | - | - |
| `m_nServerSerializationContextIteration` | [number](/cs2/api_reference/lua/base#number) | 1028 (0x0404) | - | - | - |
| `m_primaryGraphId` | [integer](/cs2/api_reference/lua/base#integer) | 1032 (0x0408) | - | - | - |
| `m_vecExternalGraphIds` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[integer](/cs2/api_reference/lua/base#integer)&gt; | 1040 (0x0410) | - | - | - |
| `m_vecExternalClipIds` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[integer](/cs2/api_reference/lua/base#integer)&gt; | 1064 (0x0428) | - | - | - |
| `m_sAnimGraph2Identifier` | [string](/cs2/api_reference/lua/base#string) | 1088 (0x0440) | - | - | - |
| `m_pGraphInstanceAG2` | [CAnimGraph2InstancePtr](/cs2/dumped_data/schema/server/CAnimGraph2InstancePtr) | 1096 (0x0448) | - | - | - |
| `m_vecExternalGraphs` | [CExternalAnimGraphList](/cs2/dumped_data/schema/server/CExternalAnimGraphList) | 1640 (0x0668) | - | - | - |
| `m_nPrevAnimationAlgorithm` | [AnimationAlgorithm\_t](/cs2/dumped_data/schema/server/AnimationAlgorithm_t) | 1689 (0x0699) | - | - | - |

## Inherited Fields From ISkeletonAnimationController

No fields.

## Inherited Fields From CSkeletonAnimationController

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pSkeletonInstance` | [CSkeletonInstance](/cs2/dumped_data/schema/server/CSkeletonInstance)? | 8 (0x08) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBodyComponentBaseAnimGraph](/cs2/dumped_data/schema/client/CBodyComponentBaseAnimGraph) | `m_animationController` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CBaseAnimGraphController](/cs2/dumped_data/schema/server/CBaseAnimGraphController) | class | - |
| Deadlock | client | [CBaseAnimGraphController](/deadlock/dumped_data/schema/client/CBaseAnimGraphController) | class | differs |

