> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CParticleSystemDefinition"
navbar: dynamic
asidebar: hide
---
# CParticleSystemDefinition

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `1424 (0x0590)`
- Size bytes: `1424`
- Parent: `IParticleSystemDefinition`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [IParticleSystemDefinition](/cs2/dumped_data/schema/particles/IParticleSystemDefinition) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nBehaviorVersion` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "version"<br />`MPropertySuppressField` |
| `m_PreEmissionOperators` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CParticleFunctionPreEmission](/cs2/dumped_data/schema/particles/CParticleFunctionPreEmission)&gt; | 16 (0x10) | - | - | `MPropertySuppressField` |
| `m_Emitters` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CParticleFunctionEmitter](/cs2/dumped_data/schema/particles/CParticleFunctionEmitter)&gt; | 40 (0x28) | - | - | `MPropertySuppressField` |
| `m_Initializers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CParticleFunctionInitializer](/cs2/dumped_data/schema/particles/CParticleFunctionInitializer)&gt; | 64 (0x40) | - | - | `MPropertySuppressField` |
| `m_Operators` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CParticleFunctionOperator](/cs2/dumped_data/schema/particles/CParticleFunctionOperator)&gt; | 88 (0x58) | - | - | `MPropertySuppressField` |
| `m_ForceGenerators` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CParticleFunctionForce](/cs2/dumped_data/schema/particles/CParticleFunctionForce)&gt; | 112 (0x70) | - | - | `MPropertySuppressField` |
| `m_Constraints` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CParticleFunctionConstraint](/cs2/dumped_data/schema/particles/CParticleFunctionConstraint)&gt; | 136 (0x88) | - | - | `MPropertySuppressField` |
| `m_Renderers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CParticleFunctionRenderer](/cs2/dumped_data/schema/particles/CParticleFunctionRenderer)&gt; | 160 (0xA0) | - | - | `MPropertySuppressField` |
| `m_Children` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ParticleChildrenInfo\_t](/cs2/dumped_data/schema/particles/ParticleChildrenInfo_t)&gt; | 184 (0xB8) | - | - | `MPropertySuppressField` |
| `m_nFirstMultipleOverride_BackwardCompat` | [number](/cs2/api_reference/lua/base#number) | 376 (0x0178) | - | - | `MPropertySuppressField` |
| `m_nInitialParticles` | [number](/cs2/api_reference/lua/base#number) | 600 (0x0258) | - | - | `MPropertyStartGroup`: "+Collection Options"<br />`MPropertyFriendlyName`: "initial particles" |
| `m_nMaxParticles` | [number](/cs2/api_reference/lua/base#number) | 604 (0x025C) | - | - | `MPropertyFriendlyName`: "max particles" |
| `m_nGroupID` | [number](/cs2/api_reference/lua/base#number) | 608 (0x0260) | - | - | `MPropertyFriendlyName`: "group id" |
| `m_BoundingBoxMin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 612 (0x0264) | - | - | `MPropertyStartGroup`: "Bounding Box"<br />`MPropertyFriendlyName`: "bounding box bloat min"<br />`MVectorIsCoordinate` |
| `m_BoundingBoxMax` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 624 (0x0270) | - | - | `MPropertyFriendlyName`: "bounding box bloat max"<br />`MVectorIsCoordinate` |
| `m_flDepthSortBias` | [number](/cs2/api_reference/lua/base#number) | 636 (0x027C) | - | - | `MPropertyFriendlyName`: "bounding box depth sort bias" |
| `m_nSortOverridePositionCP` | [number](/cs2/api_reference/lua/base#number) | 640 (0x0280) | - | - | `MPropertyFriendlyName`: "sort override position CP" |
| `m_bInfiniteBounds` | [boolean](/cs2/api_reference/lua/base#boolean) | 644 (0x0284) | - | - | `MPropertyFriendlyName`: "infinite bounds - don't cull" |
| `m_bEnableNamedValues` | [boolean](/cs2/api_reference/lua/base#boolean) | 645 (0x0285) | - | - | `MPropertyStartGroup`: "Named Values"<br />`MPropertyFriendlyName`: "Enable Named Values (EXPERIMENTAL)" |
| `m_NamedValueDomain` | [string](/cs2/api_reference/lua/base#string) | 648 (0x0288) | - | - | `MPropertyFriendlyName`: "Domain Class"<br />`MPropertyAttributeChoiceName`: "particlefield\_domain"<br />`MPropertyAutoRebuildOnChange`<br />`MPropertySuppressExpr`: "!m\_bEnableNamedValues" |
| `m_NamedValueLocals` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ParticleNamedValueSource\_t](/cs2/dumped_data/schema/particleslib/ParticleNamedValueSource_t)&gt; | 656 (0x0290) | - | - | `MPropertySuppressField` |
| `m_ConstantColor` | [Color](/cs2/api_reference/mathlib/color#color-1) | 680 (0x02A8) | - | - | `MPropertyStartGroup`: "+Base Properties"<br />`MPropertyFriendlyName`: "color"<br />`MPropertyColorPlusAlpha` |
| `m_ConstantNormal` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 684 (0x02AC) | - | - | `MPropertyFriendlyName`: "normal"<br />`MVectorIsCoordinate` |
| `m_flConstantRadius` | [number](/cs2/api_reference/lua/base#number) | 696 (0x02B8) | - | - | `MPropertyFriendlyName`: "radius"<br />`MPropertyAttributeRange`: "biased 0 500" |
| `m_flConstantRotation` | [number](/cs2/api_reference/lua/base#number) | 700 (0x02BC) | - | - | `MPropertyFriendlyName`: "rotation" |
| `m_flConstantRotationSpeed` | [number](/cs2/api_reference/lua/base#number) | 704 (0x02C0) | - | - | `MPropertyFriendlyName`: "rotation speed" |
| `m_flConstantLifespan` | [number](/cs2/api_reference/lua/base#number) | 708 (0x02C4) | - | - | `MPropertyFriendlyName`: "lifetime" |
| `m_nConstantSequenceNumber` | [number](/cs2/api_reference/lua/base#number) | 712 (0x02C8) | - | - | `MPropertyFriendlyName`: "sequence number"<br />`MPropertyAttributeEditor`: "SequencePicker( 1 )" |
| `m_nConstantSequenceNumber1` | [number](/cs2/api_reference/lua/base#number) | 716 (0x02CC) | - | - | `MPropertyFriendlyName`: "sequence number 1"<br />`MPropertyAttributeEditor`: "SequencePicker( 2 )" |
| `m_nSnapshotControlPoint` | [number](/cs2/api_reference/lua/base#number) | 720 (0x02D0) | - | - | `MPropertyStartGroup`: "Snapshot Options" |
| `m_hSnapshot` | [value.View](/cs2/api_reference/engine/value#valueview) | 728 (0x02D8) | - | - | - |
| `m_pszCullReplacementName` | [value.View](/cs2/api_reference/engine/value#valueview) | 736 (0x02E0) | - | - | `MPropertyStartGroup`: "Replacement Options"<br />`MPropertyFriendlyName`: "cull replacement definition" |
| `m_flCullRadius` | [number](/cs2/api_reference/lua/base#number) | 744 (0x02E8) | - | - | `MPropertyFriendlyName`: "cull radius" |
| `m_flCullFillCost` | [number](/cs2/api_reference/lua/base#number) | 748 (0x02EC) | - | - | `MPropertyFriendlyName`: "cull cost" |
| `m_nCullControlPoint` | [number](/cs2/api_reference/lua/base#number) | 752 (0x02F0) | - | - | `MPropertyFriendlyName`: "cull control point" |
| `m_hFallback` | [value.View](/cs2/api_reference/engine/value#valueview) | 760 (0x02F8) | - | - | `MPropertyFriendlyName`: "fallback replacement definition" |
| `m_nFallbackMaxCount` | [number](/cs2/api_reference/lua/base#number) | 768 (0x0300) | - | - | `MPropertyFriendlyName`: "fallback max count" |
| `m_hLowViolenceDef` | [value.View](/cs2/api_reference/engine/value#valueview) | 776 (0x0308) | - | - | `MPropertyFriendlyName`: "low violence definition" |
| `m_hReferenceReplacement` | [value.View](/cs2/api_reference/engine/value#valueview) | 784 (0x0310) | - | - | `MPropertyFriendlyName`: "reference replacement definition" |
| `m_flPreSimulationTime` | [number](/cs2/api_reference/lua/base#number) | 792 (0x0318) | - | - | `MPropertyStartGroup`: "Simulation Options"<br />`MPropertyFriendlyName`: "pre-simulation time" |
| `m_flStopSimulationAfterTime` | [number](/cs2/api_reference/lua/base#number) | 796 (0x031C) | - | - | `MPropertyFriendlyName`: "freeze simulation after time" |
| `m_flMaximumTimeStep` | [number](/cs2/api_reference/lua/base#number) | 800 (0x0320) | - | - | `MPropertyFriendlyName`: "maximum time step" |
| `m_flMaximumSimTime` | [number](/cs2/api_reference/lua/base#number) | 804 (0x0324) | - | - | `MPropertyFriendlyName`: "maximum sim tick rate" |
| `m_flMinimumSimTime` | [number](/cs2/api_reference/lua/base#number) | 808 (0x0328) | - | - | `MPropertyFriendlyName`: "minimum sim tick rate" |
| `m_flMinimumTimeStep` | [number](/cs2/api_reference/lua/base#number) | 812 (0x032C) | - | - | `MPropertyFriendlyName`: "minimum simulation time step" |
| `m_nMinimumFrames` | [number](/cs2/api_reference/lua/base#number) | 816 (0x0330) | - | - | `MPropertyFriendlyName`: "minimum required rendered frames" |
| `m_bIsGPUParticleSystem` | [boolean](/cs2/api_reference/lua/base#boolean) | 820 (0x0334) | - | - | `MPropertyFriendlyName`: "simulated on the GPU"<br />`MPropertySuppressExpr`: "mod != hlx"<br />`MPropertyAutoRebuildOnChange` |
| `m_nMinCPULevel` | [number](/cs2/api_reference/lua/base#number) | 824 (0x0338) | - | - | `MPropertyStartGroup`: "Performance Options"<br />`MPropertyFriendlyName`: "minimum CPU level" |
| `m_nMinGPULevel` | [number](/cs2/api_reference/lua/base#number) | 828 (0x033C) | - | - | `MPropertyFriendlyName`: "minimum GPU level" |
| `m_flNoDrawTimeToGoToSleep` | [number](/cs2/api_reference/lua/base#number) | 832 (0x0340) | - | - | `MPropertyFriendlyName`: "time to sleep when not drawn" |
| `m_flMaxDrawDistance` | [number](/cs2/api_reference/lua/base#number) | 836 (0x0344) | - | - | `MPropertyFriendlyName`: "maximum draw distance" |
| `m_flStartFadeDistance` | [number](/cs2/api_reference/lua/base#number) | 840 (0x0348) | - | - | `MPropertyFriendlyName`: "start fade distance" |
| `m_flMaxCreationDistance` | [number](/cs2/api_reference/lua/base#number) | 844 (0x034C) | - | - | `MPropertyFriendlyName`: "maximum creation distance" |
| `m_nAggregationMinAvailableParticles` | [number](/cs2/api_reference/lua/base#number) | 848 (0x0350) | - | - | `MPropertyFriendlyName`: "minimum free particles to aggregate" |
| `m_flAggregateRadius` | [number](/cs2/api_reference/lua/base#number) | 852 (0x0354) | - | - | `MPropertyFriendlyName`: "aggregation radius" |
| `m_bShouldBatch` | [boolean](/cs2/api_reference/lua/base#boolean) | 856 (0x0358) | - | - | `MPropertyFriendlyName`: "batch particle systems (DO NOT USE)"<br />`MParticleAdvancedField` |
| `m_bShouldHitboxesFallbackToRenderBounds` | [boolean](/cs2/api_reference/lua/base#boolean) | 857 (0x0359) | - | - | `MPropertyFriendlyName`: "Hitboxes fall back to render bounds" |
| `m_bShouldHitboxesFallbackToSnapshot` | [boolean](/cs2/api_reference/lua/base#boolean) | 858 (0x035A) | - | - | `MPropertyFriendlyName`: "Hitboxes fall back to snapshot" |
| `m_bShouldHitboxesFallbackToCollisionHulls` | [boolean](/cs2/api_reference/lua/base#boolean) | 859 (0x035B) | - | - | `MPropertyFriendlyName`: "Hitboxes fall back to collision hulls" |
| `m_nViewModelEffect` | [InheritableBoolType\_t](/cs2/dumped_data/schema/particles/InheritableBoolType_t) | 860 (0x035C) | - | - | `MPropertyStartGroup`: "Rendering Options"<br />`MPropertyFriendlyName`: "view model effect"<br />`MPropertySuppressExpr`: "m\_bScreenSpaceEffect" |
| `m_bScreenSpaceEffect` | [boolean](/cs2/api_reference/lua/base#boolean) | 864 (0x0360) | - | - | `MPropertyFriendlyName`: "screen space effect"<br />`MPropertySuppressExpr`: "m\_nViewModelEffect == INHERITABLE\_BOOL\_TRUE" |
| `m_pszTargetLayerID` | [string](/cs2/api_reference/lua/base#string) | 872 (0x0368) | - | - | `MPropertyFriendlyName`: "target layer ID for rendering" |
| `m_nSkipRenderControlPoint` | [number](/cs2/api_reference/lua/base#number) | 880 (0x0370) | - | - | `MPropertyFriendlyName`: "control point to disable rendering if it is the camera" |
| `m_nAllowRenderControlPoint` | [number](/cs2/api_reference/lua/base#number) | 884 (0x0374) | - | - | `MPropertyFriendlyName`: "control point to only enable rendering if it is the camera" |
| `m_bShouldSort` | [boolean](/cs2/api_reference/lua/base#boolean) | 888 (0x0378) | - | - | `MPropertyFriendlyName`: "sort particles (DEPRECATED - USE RENDERER OPTION)"<br />`MParticleAdvancedField` |
| `m_controlPointConfigurations` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ParticleControlPointConfiguration\_t](/cs2/dumped_data/schema/particles/ParticleControlPointConfiguration_t)&gt; | 960 (0x03C0) | - | - | `MPropertySuppressField` |

## Inherited Fields From IParticleSystemDefinition

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [CParticleSystemDefinition](/deadlock/dumped_data/schema/particles/CParticleSystemDefinition) | class | differs |

