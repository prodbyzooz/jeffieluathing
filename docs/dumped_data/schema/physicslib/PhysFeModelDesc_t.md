> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PhysFeModelDesc_t"
navbar: dynamic
asidebar: hide
---
# PhysFeModelDesc\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `1832 (0x0728)`
- Size bytes: `1832`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_CtrlHash` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 0 (0x00) | - | - | - |
| `m_CtrlName` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 24 (0x18) | - | - | - |
| `m_nStaticNodeFlags` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_nDynamicNodeFlags` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_flLocalForce` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_flLocalRotation` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_nNodeCount` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_nStaticNodes` | [number](/cs2/api_reference/lua/base#number) | 66 (0x42) | - | - | - |
| `m_nRotLockStaticNodes` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_nFirstPositionDrivenNode` | [number](/cs2/api_reference/lua/base#number) | 70 (0x46) | - | - | - |
| `m_nSimdTriCount1` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_nSimdTriCount2` | [number](/cs2/api_reference/lua/base#number) | 74 (0x4A) | - | - | - |
| `m_nSimdQuadCount1` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |
| `m_nSimdQuadCount2` | [number](/cs2/api_reference/lua/base#number) | 78 (0x4E) | - | - | - |
| `m_nQuadCount1` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_nQuadCount2` | [number](/cs2/api_reference/lua/base#number) | 82 (0x52) | - | - | - |
| `m_nTreeDepth` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `m_nNodeBaseJiggleboneDependsCount` | [number](/cs2/api_reference/lua/base#number) | 86 (0x56) | - | - | - |
| `m_nRopeCount` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `m_Ropes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 96 (0x60) | - | - | - |
| `m_NodeBases` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeNodeBase\_t](/cs2/dumped_data/schema/physicslib/FeNodeBase_t)&gt; | 120 (0x78) | - | - | - |
| `m_SimdNodeBases` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeSimdNodeBase\_t](/cs2/dumped_data/schema/physicslib/FeSimdNodeBase_t)&gt; | 144 (0x90) | - | - | - |
| `m_Quads` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeQuad\_t](/cs2/dumped_data/schema/physicslib/FeQuad_t)&gt; | 168 (0xA8) | - | - | - |
| `m_SimdQuads` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeSimdQuad\_t](/cs2/dumped_data/schema/physicslib/FeSimdQuad_t)&gt; | 192 (0xC0) | - | - | - |
| `m_SimdTris` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeSimdTri\_t](/cs2/dumped_data/schema/physicslib/FeSimdTri_t)&gt; | 216 (0xD8) | - | - | - |
| `m_Prisms` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FePrism\_t](/cs2/dumped_data/schema/physicslib/FePrism_t)&gt; | 240 (0xF0) | - | - | - |
| `m_SimdPrisms` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeSimdPrism\_t](/cs2/dumped_data/schema/physicslib/FeSimdPrism_t)&gt; | 264 (0x0108) | - | - | - |
| `m_SimdRods` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeSimdRodConstraint\_t](/cs2/dumped_data/schema/physicslib/FeSimdRodConstraint_t)&gt; | 288 (0x0120) | - | - | - |
| `m_SimdRodsAnim` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeSimdRodConstraintAnim\_t](/cs2/dumped_data/schema/physicslib/FeSimdRodConstraintAnim_t)&gt; | 312 (0x0138) | - | - | - |
| `m_InitPose` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CTransform](/cs2/api_reference/mathlib/transform#ctransform)&gt; | 336 (0x0150) | - | - | - |
| `m_Rods` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeRodConstraint\_t](/cs2/dumped_data/schema/physicslib/FeRodConstraint_t)&gt; | 360 (0x0168) | - | - | - |
| `m_Twists` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeTwistConstraint\_t](/cs2/dumped_data/schema/physicslib/FeTwistConstraint_t)&gt; | 384 (0x0180) | - | - | - |
| `m_HingeLimits` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeHingeLimit\_t](/cs2/dumped_data/schema/physicslib/FeHingeLimit_t)&gt; | 408 (0x0198) | - | - | - |
| `m_AntiTunnelBytecode` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 432 (0x01B0) | - | - | - |
| `m_DynKinLinks` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeDynKinLink\_t](/cs2/dumped_data/schema/physicslib/FeDynKinLink_t)&gt; | 456 (0x01C8) | - | - | - |
| `m_BoneMergeLinks` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeBoneMergeLink\_t](/cs2/dumped_data/schema/physicslib/FeBoneMergeLink_t)&gt; | 480 (0x01E0) | - | - | - |
| `m_AntiTunnelProbes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeAntiTunnelProbe\_t](/cs2/dumped_data/schema/physicslib/FeAntiTunnelProbe_t)&gt; | 504 (0x01F8) | - | - | - |
| `m_AntiTunnelTargetNodes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 528 (0x0210) | - | - | - |
| `m_NodeStrayBoxes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeNodeStrayBox\_t](/cs2/dumped_data/schema/physicslib/FeNodeStrayBox_t)&gt; | 552 (0x0228) | - | - | - |
| `m_AxialEdges` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeAxialEdgeBend\_t](/cs2/dumped_data/schema/physicslib/FeAxialEdgeBend_t)&gt; | 576 (0x0240) | - | - | - |
| `m_NodeInvMasses` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 600 (0x0258) | - | - | - |
| `m_CtrlOffsets` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeCtrlOffset\_t](/cs2/dumped_data/schema/physicslib/FeCtrlOffset_t)&gt; | 624 (0x0270) | - | - | - |
| `m_CtrlOsOffsets` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeCtrlOsOffset\_t](/cs2/dumped_data/schema/physicslib/FeCtrlOsOffset_t)&gt; | 648 (0x0288) | - | - | - |
| `m_FollowNodes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeFollowNode\_t](/cs2/dumped_data/schema/physicslib/FeFollowNode_t)&gt; | 672 (0x02A0) | - | - | - |
| `m_CollisionPlanes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeCollisionPlane\_t](/cs2/dumped_data/schema/physicslib/FeCollisionPlane_t)&gt; | 696 (0x02B8) | - | - | - |
| `m_NodeIntegrator` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeNodeIntegrator\_t](/cs2/dumped_data/schema/physicslib/FeNodeIntegrator_t)&gt; | 720 (0x02D0) | - | - | - |
| `m_SpringIntegrator` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeSpringIntegrator\_t](/cs2/dumped_data/schema/physicslib/FeSpringIntegrator_t)&gt; | 744 (0x02E8) | - | - | - |
| `m_SimdSpringIntegrator` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeSimdSpringIntegrator\_t](/cs2/dumped_data/schema/physicslib/FeSimdSpringIntegrator_t)&gt; | 768 (0x0300) | - | - | - |
| `m_WorldCollisionParams` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeWorldCollisionParams\_t](/cs2/dumped_data/schema/physicslib/FeWorldCollisionParams_t)&gt; | 792 (0x0318) | - | - | - |
| `m_LegacyStretchForce` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 816 (0x0330) | - | - | - |
| `m_NodeCollisionRadii` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 840 (0x0348) | - | - | - |
| `m_DynNodeFriction` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 864 (0x0360) | - | - | - |
| `m_LocalRotation` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 888 (0x0378) | - | - | - |
| `m_LocalForce` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 912 (0x0390) | - | - | - |
| `m_TaperedCapsuleStretches` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeTaperedCapsuleStretch\_t](/cs2/dumped_data/schema/physicslib/FeTaperedCapsuleStretch_t)&gt; | 936 (0x03A8) | - | - | - |
| `m_TaperedCapsuleRigids` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeTaperedCapsuleRigid\_t](/cs2/dumped_data/schema/physicslib/FeTaperedCapsuleRigid_t)&gt; | 960 (0x03C0) | - | - | - |
| `m_SphereRigids` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeSphereRigid\_t](/cs2/dumped_data/schema/physicslib/FeSphereRigid_t)&gt; | 984 (0x03D8) | - | - | - |
| `m_WorldCollisionNodes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 1008 (0x03F0) | - | - | - |
| `m_TreeParents` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 1032 (0x0408) | - | - | - |
| `m_TreeCollisionMasks` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 1056 (0x0420) | - | - | - |
| `m_TreeChildren` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeTreeChildren\_t](/cs2/dumped_data/schema/physicslib/FeTreeChildren_t)&gt; | 1080 (0x0438) | - | - | - |
| `m_FreeNodes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 1104 (0x0450) | - | - | - |
| `m_FitMatrices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeFitMatrix\_t](/cs2/dumped_data/schema/physicslib/FeFitMatrix_t)&gt; | 1128 (0x0468) | - | - | - |
| `m_FitWeights` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeFitWeight\_t](/cs2/dumped_data/schema/physicslib/FeFitWeight_t)&gt; | 1152 (0x0480) | - | - | - |
| `m_ReverseOffsets` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeNodeReverseOffset\_t](/cs2/dumped_data/schema/physicslib/FeNodeReverseOffset_t)&gt; | 1176 (0x0498) | - | - | - |
| `m_AnimStrayRadii` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeAnimStrayRadius\_t](/cs2/dumped_data/schema/physicslib/FeAnimStrayRadius_t)&gt; | 1200 (0x04B0) | - | - | - |
| `m_SimdAnimStrayRadii` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeSimdAnimStrayRadius\_t](/cs2/dumped_data/schema/physicslib/FeSimdAnimStrayRadius_t)&gt; | 1224 (0x04C8) | - | - | - |
| `m_KelagerBends` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeKelagerBend2\_t](/cs2/dumped_data/schema/physicslib/FeKelagerBend2_t)&gt; | 1248 (0x04E0) | - | - | - |
| `m_CtrlSoftOffsets` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeCtrlSoftOffset\_t](/cs2/dumped_data/schema/physicslib/FeCtrlSoftOffset_t)&gt; | 1272 (0x04F8) | - | - | - |
| `m_JiggleBones` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CFeIndexedJiggleBone](/cs2/dumped_data/schema/physicslib/CFeIndexedJiggleBone)&gt; | 1296 (0x0510) | - | - | - |
| `m_SourceElems` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 1320 (0x0528) | - | - | - |
| `m_GoalDampedSpringIntegrators` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 1344 (0x0540) | - | - | - |
| `m_Tris` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeTri\_t](/cs2/dumped_data/schema/physicslib/FeTri_t)&gt; | 1368 (0x0558) | - | - | - |
| `m_nTriCount1` | [number](/cs2/api_reference/lua/base#number) | 1392 (0x0570) | - | - | - |
| `m_nTriCount2` | [number](/cs2/api_reference/lua/base#number) | 1394 (0x0572) | - | - | - |
| `m_nReservedUint8` | [number](/cs2/api_reference/lua/base#number) | 1396 (0x0574) | - | - | - |
| `m_nExtraPressureIterations` | [number](/cs2/api_reference/lua/base#number) | 1397 (0x0575) | - | - | - |
| `m_nExtraGoalIterations` | [number](/cs2/api_reference/lua/base#number) | 1398 (0x0576) | - | - | - |
| `m_nExtraIterations` | [number](/cs2/api_reference/lua/base#number) | 1399 (0x0577) | - | - | - |
| `m_SDFRigids` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeSDFRigid\_t](/cs2/dumped_data/schema/physicslib/FeSDFRigid_t)&gt; | 1400 (0x0578) | - | - | - |
| `m_BoxRigids` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeBoxRigid\_t](/cs2/dumped_data/schema/physicslib/FeBoxRigid_t)&gt; | 1424 (0x0590) | - | - | - |
| `m_DynNodeVertexSet` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 1448 (0x05A8) | - | - | - |
| `m_VertexSetNames` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 1472 (0x05C0) | - | - | - |
| `m_RigidColliderPriorities` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeRigidColliderIndices\_t](/cs2/dumped_data/schema/physicslib/FeRigidColliderIndices_t)&gt; | 1496 (0x05D8) | - | - | - |
| `m_MorphLayers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeMorphLayerDepr\_t](/cs2/dumped_data/schema/physicslib/FeMorphLayerDepr_t)&gt; | 1520 (0x05F0) | - | - | - |
| `m_MorphSetData` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 1544 (0x0608) | - | - | - |
| `m_VertexMaps` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeVertexMapDesc\_t](/cs2/dumped_data/schema/physicslib/FeVertexMapDesc_t)&gt; | 1568 (0x0620) | - | - | - |
| `m_VertexMapValues` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 1592 (0x0638) | - | - | - |
| `m_Effects` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeEffectDesc\_t](/cs2/dumped_data/schema/physicslib/FeEffectDesc_t)&gt; | 1616 (0x0650) | - | - | - |
| `m_LockToParent` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeCtrlOffset\_t](/cs2/dumped_data/schema/physicslib/FeCtrlOffset_t)&gt; | 1640 (0x0668) | - | - | - |
| `m_LockToGoal` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 1664 (0x0680) | - | - | - |
| `m_SkelParents` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 1688 (0x0698) | - | - | - |
| `m_DynNodeWindBases` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeNodeWindBase\_t](/cs2/dumped_data/schema/physicslib/FeNodeWindBase_t)&gt; | 1712 (0x06B0) | - | - | - |
| `m_SelfCollisionLayers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FeModelSelfCollisionLayer\_t](/cs2/dumped_data/schema/physicslib/FeModelSelfCollisionLayer_t)&gt; | 1736 (0x06C8) | - | - | - |
| `m_flInternalPressure` | [number](/cs2/api_reference/lua/base#number) | 1760 (0x06E0) | - | - | - |
| `m_flDefaultTimeDilation` | [number](/cs2/api_reference/lua/base#number) | 1764 (0x06E4) | - | - | - |
| `m_flWindage` | [number](/cs2/api_reference/lua/base#number) | 1768 (0x06E8) | - | - | - |
| `m_flWindDrag` | [number](/cs2/api_reference/lua/base#number) | 1772 (0x06EC) | - | - | - |
| `m_flDefaultSurfaceStretch` | [number](/cs2/api_reference/lua/base#number) | 1776 (0x06F0) | - | - | - |
| `m_flDefaultThreadStretch` | [number](/cs2/api_reference/lua/base#number) | 1780 (0x06F4) | - | - | - |
| `m_flDefaultGravityScale` | [number](/cs2/api_reference/lua/base#number) | 1784 (0x06F8) | - | - | - |
| `m_flDefaultVelAirDrag` | [number](/cs2/api_reference/lua/base#number) | 1788 (0x06FC) | - | - | - |
| `m_flDefaultExpAirDrag` | [number](/cs2/api_reference/lua/base#number) | 1792 (0x0700) | - | - | - |
| `m_flDefaultVelQuadAirDrag` | [number](/cs2/api_reference/lua/base#number) | 1796 (0x0704) | - | - | - |
| `m_flDefaultExpQuadAirDrag` | [number](/cs2/api_reference/lua/base#number) | 1800 (0x0708) | - | - | - |
| `m_flRodVelocitySmoothRate` | [number](/cs2/api_reference/lua/base#number) | 1804 (0x070C) | - | - | - |
| `m_flQuadVelocitySmoothRate` | [number](/cs2/api_reference/lua/base#number) | 1808 (0x0710) | - | - | - |
| `m_flAddWorldCollisionRadius` | [number](/cs2/api_reference/lua/base#number) | 1812 (0x0714) | - | - | - |
| `m_flDefaultVolumetricSolveAmount` | [number](/cs2/api_reference/lua/base#number) | 1816 (0x0718) | - | - | - |
| `m_flMotionSmoothCDT` | [number](/cs2/api_reference/lua/base#number) | 1820 (0x071C) | - | - | - |
| `m_flLocalDrag1` | [number](/cs2/api_reference/lua/base#number) | 1824 (0x0720) | - | - | - |
| `m_nRodVelocitySmoothIterations` | [number](/cs2/api_reference/lua/base#number) | 1828 (0x0724) | - | - | - |
| `m_nQuadVelocitySmoothIterations` | [number](/cs2/api_reference/lua/base#number) | 1830 (0x0726) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VPhysXAggregateData\_t](/cs2/dumped_data/schema/modellib/VPhysXAggregateData_t) | `m_pFeModel` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [PhysFeModelDesc\_t](/deadlock/dumped_data/schema/physicslib/PhysFeModelDesc_t) | class | differs |

