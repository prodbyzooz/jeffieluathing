> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBaseAnimGraphController"
navbar: dynamic
asidebar: hide
---
# CBaseAnimGraphController

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `1616 (0x0650)`
- Size bytes: `1616`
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
| `m_vecSecondarySkeletons` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 56 (0x38) | - | - | - |
| `m_nSecondarySkeletonMasterCount` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_flSoundSyncTime` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `m_nActiveIKChainMask` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `m_hSequence` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |
| `m_flSeqStartTime` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `m_flSeqFixedCycle` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | - |
| `m_nAnimLoopMode` | [AnimLoopMode\_t](/cs2/dumped_data/schema/server/AnimLoopMode_t) | 104 (0x68) | - | - | - |
| `m_flPlaybackRate` | [value.QuantizedFloat](/cs2/api_reference/engine/value#valuequantizedfloat) | 108 (0x6C) | - | - | - |
| `m_nNotifyState` | [SequenceFinishNotifyState\_t](/cs2/dumped_data/schema/server/SequenceFinishNotifyState_t) | 120 (0x78) | - | - | - |
| `m_bNetworkedAnimationInputsChanged` | [boolean](/cs2/api_reference/lua/base#boolean) | 121 (0x79) | - | - | - |
| `m_bNetworkedSequenceChanged` | [boolean](/cs2/api_reference/lua/base#boolean) | 122 (0x7A) | - | - | - |
| `m_bLastUpdateSkipped` | [boolean](/cs2/api_reference/lua/base#boolean) | 123 (0x7B) | - | - | - |
| `m_bSequenceFinished` | [boolean](/cs2/api_reference/lua/base#boolean) | 124 (0x7C) | - | - | - |
| `m_nPrevAnimUpdateTick` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_hGraphDefinitionAG2` | [value.View](/cs2/api_reference/engine/value#valueview) | 800 (0x0320) | - | - | - |
| `m_SerializePoseRecipeAG2Slots` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[AnimGraph2SerializedPoseRecipeSlot\_t](/cs2/dumped_data/schema/server/AnimGraph2SerializedPoseRecipeSlot_t)&gt; | 808 (0x0328) | - | - | `MNotSaved` |
| `m_SerializePoseRecipeAG2Dynamic` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 912 (0x0390) | - | - | `MNotSaved` |
| `m_nSerializePoseRecipeAG2ActiveSlot` | [number](/cs2/api_reference/lua/base#number) | 936 (0x03A8) | - | - | `MNotSaved` |
| `m_nSerializePoseRecipeVersionAG2` | [number](/cs2/api_reference/lua/base#number) | 940 (0x03AC) | - | - | `MNotSaved` |
| `m_nServerGraphInstanceIteration` | [number](/cs2/api_reference/lua/base#number) | 960 (0x03C0) | - | - | - |
| `m_nServerSerializationContextIteration` | [number](/cs2/api_reference/lua/base#number) | 964 (0x03C4) | - | - | - |
| `m_primaryGraphId` | [integer](/cs2/api_reference/lua/base#integer) | 968 (0x03C8) | - | - | - |
| `m_vecExternalGraphIds` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[integer](/cs2/api_reference/lua/base#integer)&gt; | 976 (0x03D0) | - | - | - |
| `m_vecExternalClipIds` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[integer](/cs2/api_reference/lua/base#integer)&gt; | 1000 (0x03E8) | - | - | - |
| `m_sAnimGraph2Identifier` | [string](/cs2/api_reference/lua/base#string) | 1024 (0x0400) | - | - | - |
| `m_pGraphInstanceAG2` | [CAnimGraph2InstancePtr](/cs2/dumped_data/schema/server/CAnimGraph2InstancePtr) | 1032 (0x0408) | - | - | - |
| `m_vecExternalGraphs` | [CExternalAnimGraphList](/cs2/dumped_data/schema/server/CExternalAnimGraphList) | 1576 (0x0628) | - | - | - |

## Inherited Fields From ISkeletonAnimationController

No fields.

## Inherited Fields From CSkeletonAnimationController

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pSkeletonInstance` | [CSkeletonInstance](/cs2/dumped_data/schema/server/CSkeletonInstance)? | 8 (0x08) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBodyComponentBaseAnimGraph](/cs2/dumped_data/schema/server/CBodyComponentBaseAnimGraph) | `m_animationController` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CBaseAnimGraphController](/cs2/dumped_data/schema/client/CBaseAnimGraphController) | class | - |
| Deadlock | server | [CBaseAnimGraphController](/deadlock/dumped_data/schema/server/CBaseAnimGraphController) | class | differs |

