> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleSetMethod_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleSetMethod\_t

Schema enum in module `particleslib`.

## Summary

- Kind: `enum`
- Module: `particleslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_SET_REPLACE_VALUE` | `0` | `0x00` | `MPropertyFriendlyName`: "Set Value" |
| `PARTICLE_SET_SCALE_INITIAL_VALUE` | `1` | `0x01` | `MPropertyFriendlyName`: "Scale Initial Value" |
| `PARTICLE_SET_ADD_TO_INITIAL_VALUE` | `2` | `0x02` | `MPropertyFriendlyName`: "Add to Initial Value" |
| `PARTICLE_SET_RAMP_CURRENT_VALUE` | `3` | `0x03` | `MPropertyFriendlyName`: "Ramp Current Value at Input Rate Per Second" |
| `PARTICLE_SET_SCALE_CURRENT_VALUE` | `4` | `0x04` | `MPropertyFriendlyName`: "Scale Current Value Raw" |
| `PARTICLE_SET_ADD_TO_CURRENT_VALUE` | `5` | `0x05` | `MPropertyFriendlyName`: "Add to Current Value Raw" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_CheckParticleForWater](/cs2/dumped_data/schema/particles/C_INIT_CheckParticleForWater) | `m_nSetMethod` | particles | - |
| [C\_INIT\_DistanceToCPInit](/cs2/dumped_data/schema/particles/C_INIT_DistanceToCPInit) | `m_nSetMethod` | particles | - |
| [C\_INIT\_DistanceToNeighborCull](/cs2/dumped_data/schema/particles/C_INIT_DistanceToNeighborCull) | `m_nSetMethod` | particles | - |
| [C\_INIT\_InitFloat](/cs2/dumped_data/schema/particles/C_INIT_InitFloat) | `m_nSetMethod` | particles | - |
| [C\_INIT\_InitialSequenceFromModel](/cs2/dumped_data/schema/particles/C_INIT_InitialSequenceFromModel) | `m_nSetMethod` | particles | - |
| [C\_INIT\_InitVec](/cs2/dumped_data/schema/particles/C_INIT_InitVec) | `m_nSetMethod` | particles | - |
| [C\_INIT\_RemapNamedModelElementToScalar](/cs2/dumped_data/schema/particles/C_INIT_RemapNamedModelElementToScalar) | `m_nSetMethod` | particles | - |
| [C\_INIT\_RemapParticleCountToScalar](/cs2/dumped_data/schema/particles/C_INIT_RemapParticleCountToScalar) | `m_nSetMethod` | particles | - |
| [C\_INIT\_RemapScalarToVector](/cs2/dumped_data/schema/particles/C_INIT_RemapScalarToVector) | `m_nSetMethod` | particles | - |
| [C\_INIT\_RemapTransformToVector](/cs2/dumped_data/schema/particles/C_INIT_RemapTransformToVector) | `m_nSetMethod` | particles | - |
| [C\_INIT\_SetAttributeToScalarExpression](/cs2/dumped_data/schema/particles/C_INIT_SetAttributeToScalarExpression) | `m_nSetMethod` | particles | - |
| [C\_INIT\_SetFloatAttributeToVectorExpression](/cs2/dumped_data/schema/particles/C_INIT_SetFloatAttributeToVectorExpression) | `m_nSetMethod` | particles | - |
| [C\_INIT\_SetVectorAttributeToVectorExpression](/cs2/dumped_data/schema/particles/C_INIT_SetVectorAttributeToVectorExpression) | `m_nSetMethod` | particles | - |
| [C\_OP\_ChladniWave](/cs2/dumped_data/schema/particles/C_OP_ChladniWave) | `m_nSetMethod` | particles | - |
| [C\_OP\_CycleScalar](/cs2/dumped_data/schema/particles/C_OP_CycleScalar) | `m_nSetMethod` | particles | - |
| [C\_OP\_CylindricalDistanceToTransform](/cs2/dumped_data/schema/particles/C_OP_CylindricalDistanceToTransform) | `m_nSetMethod` | particles | - |
| [C\_OP\_DifferencePreviousParticle](/cs2/dumped_data/schema/particles/C_OP_DifferencePreviousParticle) | `m_nSetMethod` | particles | - |
| [C\_OP\_DistanceBetweenTransforms](/cs2/dumped_data/schema/particles/C_OP_DistanceBetweenTransforms) | `m_nSetMethod` | particles | - |
| [C\_OP\_DistanceBetweenVecs](/cs2/dumped_data/schema/particles/C_OP_DistanceBetweenVecs) | `m_nSetMethod` | particles | - |
| [C\_OP\_DistanceToTransform](/cs2/dumped_data/schema/particles/C_OP_DistanceToTransform) | `m_nSetMethod` | particles | - |
| [C\_OP\_LerpVector](/cs2/dumped_data/schema/particles/C_OP_LerpVector) | `m_nSetMethod` | particles | - |
| [C\_OP\_PercentageBetweenTransformLerpCPs](/cs2/dumped_data/schema/particles/C_OP_PercentageBetweenTransformLerpCPs) | `m_nSetMethod` | particles | - |
| [C\_OP\_PercentageBetweenTransforms](/cs2/dumped_data/schema/particles/C_OP_PercentageBetweenTransforms) | `m_nSetMethod` | particles | - |
| [C\_OP\_PercentageBetweenTransformsVector](/cs2/dumped_data/schema/particles/C_OP_PercentageBetweenTransformsVector) | `m_nSetMethod` | particles | - |
| [C\_OP\_RemapCPtoScalar](/cs2/dumped_data/schema/particles/C_OP_RemapCPtoScalar) | `m_nSetMethod` | particles | - |
| [C\_OP\_RemapCPtoVector](/cs2/dumped_data/schema/particles/C_OP_RemapCPtoVector) | `m_nSetMethod` | particles | - |
| [C\_OP\_RemapDotProductToScalar](/cs2/dumped_data/schema/particles/C_OP_RemapDotProductToScalar) | `m_nSetMethod` | particles | - |
| [C\_OP\_RemapGravityToVector](/cs2/dumped_data/schema/particles/C_OP_RemapGravityToVector) | `m_nSetMethod` | particles | - |
| [C\_OP\_RemapParticleCountOnScalarEndCap](/cs2/dumped_data/schema/particles/C_OP_RemapParticleCountOnScalarEndCap) | `m_nSetMethod` | particles | - |
| [C\_OP\_RemapParticleCountToScalar](/cs2/dumped_data/schema/particles/C_OP_RemapParticleCountToScalar) | `m_nSetMethod` | particles | - |
| [C\_OP\_RemapSpeed](/cs2/dumped_data/schema/particles/C_OP_RemapSpeed) | `m_nSetMethod` | particles | - |
| [C\_OP\_RemapTransformVisibilityToScalar](/cs2/dumped_data/schema/particles/C_OP_RemapTransformVisibilityToScalar) | `m_nSetMethod` | particles | - |
| [C\_OP\_RemapTransformVisibilityToVector](/cs2/dumped_data/schema/particles/C_OP_RemapTransformVisibilityToVector) | `m_nSetMethod` | particles | - |
| [C\_OP\_ScreenSpaceDistanceToEdge](/cs2/dumped_data/schema/particles/C_OP_ScreenSpaceDistanceToEdge) | `m_nSetMethod` | particles | - |
| [C\_OP\_ScreenSpacePositionOfTarget](/cs2/dumped_data/schema/particles/C_OP_ScreenSpacePositionOfTarget) | `m_nBehindSetMethod` | particles | - |
| [C\_OP\_ScreenSpaceRotateTowardTarget](/cs2/dumped_data/schema/particles/C_OP_ScreenSpaceRotateTowardTarget) | `m_nSetMethod` | particles | - |
| [C\_OP\_SequenceFromModel](/cs2/dumped_data/schema/particles/C_OP_SequenceFromModel) | `m_nSetMethod` | particles | - |
| [C\_OP\_SetAttributeToScalarExpression](/cs2/dumped_data/schema/particles/C_OP_SetAttributeToScalarExpression) | `m_nSetMethod` | particles | - |
| [C\_OP\_SetFloat](/cs2/dumped_data/schema/particles/C_OP_SetFloat) | `m_nSetMethod` | particles | - |
| [C\_OP\_SetFloatAttributeToVectorExpression](/cs2/dumped_data/schema/particles/C_OP_SetFloatAttributeToVectorExpression) | `m_nSetMethod` | particles | - |
| [C\_OP\_SetFloatCollection](/cs2/dumped_data/schema/particles/C_OP_SetFloatCollection) | `m_nSetMethod` | particles | - |
| [C\_OP\_SetVec](/cs2/dumped_data/schema/particles/C_OP_SetVec) | `m_nSetMethod` | particles | - |
| [C\_OP\_SetVectorAttributeToVectorExpression](/cs2/dumped_data/schema/particles/C_OP_SetVectorAttributeToVectorExpression) | `m_nSetMethod` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [ParticleSetMethod\_t](/deadlock/dumped_data/schema/particleslib/ParticleSetMethod_t) | enum | identical |

